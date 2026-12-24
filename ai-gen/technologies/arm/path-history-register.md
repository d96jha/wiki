> path history register

A Path History Register (PHR) is a hardware shift register inside a modern CPU's branch predictor that records partial memory addresses of recent branch instructions (or their target addresses) to track the exact execution path a program took to reach its current point.

Whenever a branch executes, a few bits from its instruction address or target address are shifted into the register.

## Why does a CPU need a Path History Register?

* Distinguishes converging paths: Two completely different execution paths (such as different if branches or function call sites) can end up with the exact same sequence of taken/not-taken outcomes right before meeting at the same shared function. A PHR tells them apart by knowing where execution came from.
* Reduces aliasing: Combining (usually hashing or XORing) the PHR with the current Program Counter (PC) generates a much more unique index into the predictor's tables, preventing unrelated branches from overwriting each other's prediction history.
* Powers modern predictors: Advanced algorithms like TAGE and perceptron/neural predictors rely on path history to detect correlations stretching back across hundreds or even thousands of executed branches.

## Path History Register vs. Branch History Register (BHR)

| Feature | Branch History Register (BHR) | Path History Register (PHR) |
|---------|-------------------------|--------------|
| What it stores | Outcomes (1 bit per branch: Taken = 1, Not Taken = 0). | Address bits from the branch instruction or its target address. |
| Core focus | Whether previous branches were taken. | Which specific blocks of code executed along the way. |
| Main limitation | Different code paths can produce identical patterns of 1s and 0s. | Requires more bits or tighter folding/hashing to cover deep history. |

(Note: You will not find PHRs in Michael Abrash's 1994 book Zen of Code Optimization, as early Pentium CPUs relied on much simpler static rules and basic 2-bit local Branch Target Buffers — path history registers became standard in later microarchitectures.)

Would you like to explore any part of this further? I can walk through:
* How PHR works inside specific predictors like TAGE or Gshare
* How to write branch-friendly C/C++ code for modern CPUs
* How the original 1990s Pentium branch predictor worked (as covered in Abrash's book)

----
> similar branch predictors in Arm and disc-v

Both Arm and RISC-V high-performance cores use path-history-backed TAGE (TAgged GEometric history length) predictors and folded path/branch history registers—conceptually identical to the PHR-driven designs found in modern x86 processors.

Because Arm and RISC-V are Instruction Set Architectures (ISAs) rather than fixed microarchitectures, the exact implementation depends on the specific core design—ranging from simple 2-bit counters in small microcontrollers to multi-stage TAGE-SC-L predictors in flagship out-of-order cores.

## How Arm implements path-based branch prediction

* High-performance Cortex-A & Neoverse cores: Modern out-of-order Arm cores (such as the Cortex-A76/A78, Cortex-X series, and Neoverse V/N lines) rely on TAGE-based conditional predictors paired with ITTAGE (Indirect Target TAGE) for indirect branches. They maintain long global/path history registers (often folded across hundreds or thousands of branches) hashed with the Program Counter to index tagged prediction tables.
* Apple Silicon (Arm64): Apple’s custom Arm cores (such as the M-series and A-series) use decoupled front-ends with massive, deep-history TAGE/perceptron-style predictors that track long execution paths across fetch blocks to keep wide execution pipelines fed.
* Efficiency & microcontroller cores: Smaller cores like the Arm Cortex-A510 use a compact dynamic branch history predictor paired with an indirect predictor and return stack, while Cortex-M microcontrollers either omit branch prediction entirely or use simple static rules.

## How RISC-V implements path-based branch prediction

* XiangShan (Open-Source High-Performance RV64): The XiangShan Branch Prediction Unit is one of the best-documented open-source equivalents to modern x86/Arm front-ends. It uses a multi-stage decoupled BPU featuring a fast Micro-TAGE (uTAGE) in stage 1 backed by a full TAGE-SC (TAGE + Statistical Corrector) and ITTAGE in stage 3, fed by dedicated branch folding history registers that hash path and direction history on the fly.
* RISC-V BOOM (Berkeley Out-of-Order Machine): As detailed in the RISCV-BOOM Backing Predictor documentation, BOOM implements a two-level front-end with a fast single-cycle Next-Line Predictor followed by a configurable Backing Predictor supporting TAGE (with circular shift registers for folded history) or GShare, alongside branch rename snapshots to recover speculative history on mispredictions.
* Commercial Out-of-Order RISC-V Cores: High-performance commercial designs (such as SiFive's P670/P870 and Ventana's Veyron cores) similarly employ decoupled front-ends with deep-history TAGE and indirect target predictors.

## Side-by-side comparison

| Feature / Tier | Arm Examples	RISC-V Examples | History & Predictor Style |
|----------------|------------------------------|---------------------------|
| Flagship Out-of-Order | Cortex-X4 / X925, Neoverse V2/V3, Apple M-series | XiangShan (Nanhu / Kunminghu), SiFive P870	TAGE / TAGE-SC + ITTAGE using | folded path & global history registers. |
| Mid-Range Out-of-Order | Cortex-A76 / A78 / A720 | RISC-V BOOM, SiFive P670 | TAGE or GShare with circular shift registers and Branch Target Buffers (BTB). |
| In-Order / Embedded | Cortex-A510, Cortex-R / Cortex-M | Rocket Core, CVA6 (Ariane) | GShare, Bimodal (2-bit counters), or Static (minimal or no path history). |

Would you like to look closer at any of these implementations? We could explore:
* How "folded history" circular shift registers work in TAGE (used in both XiangShan and BOOM)
* Security implications on Arm and RISC-V, such as Spectre-style branch history injection attacks
* Inspecting the actual open-source Chisel RTL code for XiangShan's or BOOM's history registers

----
> Inspecting the actual open-source Chisel RTL code for XiangShan's or BOOM's history registers

In both XiangShan and RISC-V BOOM, maintaining a single massive shift register and XOR-folding hundreds of bits every clock cycle would create an unacceptably long combinational critical path. Instead, both Chisel codebases use incremental Circular Shift Registers (CSRs) that update folded history in O(1) logic depth per cycle.

## 1. XiangShan (BPU.scala & FoldedHistory.scala)

In `OpenXiangShan/XiangShan` (`src/main/scala/xiangshan/frontend/`), history tracking is split into two mechanisms at the top level of the Branch Prediction Unit (BPU.scala):
1. A raw circular buffer (ghv + ghist_ptr) for exact recovery.
2. Parallel FoldedHistory registers for single-cycle table indexing.

### How the Chisel RTL avoids shifting 256 bits

As documented in the OpenVerify XiangShan BPU Top Module guide, XiangShan never shifts its 256-bit ghv register during normal operation. Instead, `ghist_ptr` decrements on each branch, and sub-predictors receive a circularly shifted view:
```scala
// Conceptual Chisel structure in XiangShan's BPU top level:
val ghv = RegInit(0.U(HistoryLength.W))
val ghist_ptr = RegInit(0.U(log2Ceil(HistoryLength).W))

// Speculative update generators (prioritized: s0 stall < s1 < s2 < s3 < external redirect)
val ghistPtrGen = new PhyPriorityMuxGenerator[UInt]
val foldedGhGen = Seq.fill(numFoldedHist)(new PhyPriorityMuxGenerator[UInt])
```
Använd koden med försiktighet.

### Incremental Folded History Update (FoldedHistory.update)

When folding an L-bit history into a W-bit index (for example, folding 119 bits of history into an 11-bit TAGE table index), shifting a new bit newBit into the history only affects two positions in the folded register:
* Bit 0: receives newBit (XORed with whatever wrapped around from bit W-1).
* Bit L % W: cancels out the oldest bit oldestBit that just fell off the end of the L-bit history window.

In XiangShan's FoldedHistory class, this translates directly into a circular left rotation plus two XORs:
```scala
class FoldedHistory(val histLen: Int, val compLen: Int) extends Bundle {
  val folded_hist = UInt(compLen.W)

  def update(ghv: UInt, ghist_ptr: UInt, taken: Bool, numBr: UInt): FoldedHistory = {
    // 1. Circularly rotate left by 1 (or 2 if two branches resolved in the fetch block)
    val rotated = Cat(folded_hist(compLen - 2, 0), folded_hist(compLen - 1))
    
    // 2. Locate the exact bit falling out of the `histLen` window
    val oldestPos = (ghist_ptr + histLen.U) % HistoryLength.U
    val oldestBit = ghv(oldestPos)
    
    // 3. XOR-in the new outcome at bit 0 and XOR-out the expiring bit at (histLen % compLen)
    val flipMask = (taken.asUInt << 0) | (oldestBit.asUInt << (histLen % compLen))
    val next = Wire(new FoldedHistory(histLen, compLen))
    next.folded_hist := rotated ^ flipMask
    next
  }
}
```
Använd koden med försiktighet.

(Because reading `ghv(oldestPos)` and updating `ghist_ptr` in the same cycle adds mux latency, Kunminghu also maintains `ahead_fh_oldest_bits` — pre-fetching the expiring bits one cycle ahead of time.)

## 2. RISC-V BOOM (tage.scala & bpd.scala)

In `riscv-boom/riscv-boom` (`src/main/scala/ifu/bpd/`), BOOM implements TAGE's folded history registers using a dedicated Chisel helper class called CircularShiftRegister inside tage.scala.

### How BOOM folds Path + Global History

Unlike a pure direction-only GHR, BOOM mixes fetch-packet PC bits with branch outcomes when updating its history (discussed in BOOM Issue nr 128), giving it path sensitivity across fetch blocks:

```scala
// CircularShiftRegister in BOOM's tage.scala
class CircularShiftRegister(val length: Int, val shift: Int) extends Module {
  val io = IO(new Bundle {
    val seed  = Input(UInt(length.W))
    val shift = Input(Bool())
    val in    = Input(Bool())
    val out   = Output(UInt(length.W))
  })

  val reg = RegInit(0.U(length.W))
  // Circularly rotate by `shift` bits and XOR the incoming bit
  val next = Cat(reg(length - 1 - shift, 0), reg(length - 1, length - shift)) ^ io.in
  when (io.shift) {
    reg := next
  }
  io.out := reg
}
```
Använd koden med försiktighet.

### Speculative Recovery via Rename Snapshots

When a branch mispredicts in the Execute stage, both cores must roll back speculative path/branch history without stalling:
* BOOM (bpd.scala & Fetch Target Queue): Takes a snapshot of the Global History Register (and CSR states) at branch rename/dispatch. On a misprediction redirect, the snapshot is restored and patched with the corrected branch direction.
* XiangShan (BPU.scala & FTQ): Stores the ghist_ptr and folded history metadata inside the Fetch Target Queue (FTQ) entry for each prediction block. When an external redirect (do_redirect) fires, foldedGhGen and ghistPtrGen select the FTQ's saved state at highest priority and replay the single corrected branch outcome.

Would you like to examine another piece of the RTL? We can look at:
* How TAGE uses these folded registers to compute table indices and tags in tage.scala / Tage.scala
* How the Fetch Target Queue (FTQ) snapshots and restores history on a misprediction
* How ITTAGE folds target addresses for indirect jumps (jalr)

----
> scala?

Yes, Chisel (Constructing Hardware in a Scala Embedded Language) is built directly on top of Scala, so the hardware descriptions in both XiangShan and RISC-V BOOM are valid Scala programs.

## How Scala generates hardware in Chisel

* Scala is the meta-programming layer: Standard Scala constructs (class, val, for loops, Seq, if/else on Scala Int or Boolean) run at compile/elaboration time to generate and wire together hardware blocks — letting engineers write parameterized designs (e.g., generating 12 TAGE tables of different history lengths in a loop).
* Chisel types represent actual circuits: Hardware-specific types (UInt, Bool, RegInit, Wire, Cat, when) build an internal hardware graph (FIRRTL), which is then compiled down to SystemVerilog / Verilog for synthesis, FPGA mapping, or simulation.

Would you like to explore how Chisel works in practice, such as:
* How a Chisel snippet compiles down to generated Verilog
* Why RISC-V projects (like Rocket, BOOM, and XiangShan) chose Chisel over SystemVerilog
* A side-by-side comparison of Chisel vs. SystemVerilog for a circular shift register

----
> install scala support on homebrew

The cleanest way to install full Scala support via Homebrew is to install Coursier (the official Scala installer and artifact manager) and run its setup command, which installs scala, scalac, scala-cli, sbt, scalafmt, and a compatible JDK. [1](https://get-coursier.io/docs/cli-installation), [2](https://www.yannmoisan.com/install-scala.html)

## 1. Install the full Scala toolchain (Recommended)

Run these two commands in your terminal: [1](https://github.com/scala/scala3/issues/27261)
```bash
brew install coursier
coursier setup
```
Använd koden med försiktighet.
* What coursier setup does: It checks for a Java Virtual Machine (installing one if needed), downloads the standard Scala CLI tools (scala, scala-cli, sbt, scalafmt), and adds them to your shell's PATH.
* Apply PATH changes: Restart your terminal (or run source `~/.zprofile`) and verify with `scala -version`. [1](https://scalacenter.github.io/snake-workshop/docs/installation/mac/scala-setup/), [2](https://stackoverflow.com/questions/73750923/trouble-trying-to-install-scala-on-mac-m1), [3](https://www.yannmoisan.com/install-scala.html)

## 2. Minimal alternative (Compiler & REPL only)

If you only want the standalone Scala compiler and runner without Coursier or sbt: [1](https://www.scala-lang.org/download/)
```bash
brew install scala
```
Använd koden med försiktighet.

## 3. Extra tools if you want to build Chisel (XiangShan / BOOM)

If you plan to compile Chisel hardware projects locally, install the build tools and Verilog simulator used by those repositories: [1](https://www.chisel-lang.org/docs/installation), [2](https://github.com/chipsalliance/chisel/blob/main/SETUP.md), [3](https://mill-build.org/mill/0.11.x/Scala_Installation_IDE_Support.html)

```bash
brew install sbt mill verilator
```
Använd koden med försiktighet.
* Quick test with scala-cli: Per the Chisel installation guide, once scala-cli is installed you can download and run a single-file Chisel example that emits SystemVerilog without setting up a full project: [1](https://www.chisel-lang.org/docs/installation)
```bash
curl -O -L https://github.com/chipsalliance/chisel/releases/latest/download/chisel-example.scala
scala-cli chisel-example.scala
```
Använd koden med försiktighet.

Would you like help setting up any of the next steps? We can cover:
* Configuring IDE support (Metals language server in VS Code or IntelliJ IDEA)
* Running a Chisel circular shift register locally and inspecting the generated SystemVerilog
* Cloning and compiling BOOM or XiangShan's BPU to run RTL simulations

----
> Cloning and compiling BOOM or XiangShan's BPU to run RTL simulations

If you want to inspect and simulate the Branch Prediction Unit (BPU) on a Mac, I recommend starting with XiangShan's mill unit tests, as they compile and run the BPU components directly without needing a full RISC-V cross-compiler or tens of gigabytes of RAM.

Compiling a full out-of-order core in Verilator is heavy — XiangShan's full DefaultConfig requires ~100 GB of RAM during Verilator C++ compilation, and BOOM requires setting up the full Chipyard SoC framework. Running targeted BPU tests bypasses most of that overhead. [1](https://docs.boom-core.org/), [2](https://github.com/OpenXiangShan/XiangShan), [3](https://chipyard.readthedocs.io/en/latest/chipyard-basics/initial-repo-setup/)

## Option 1: XiangShan BPU Unit Tests (Fastest on macOS)

OpenXiangShan/XiangShan uses the mill build tool and includes ScalaTest/ChiselTest suites specifically for its branch predictor components under src/test/scala/xiangshan/frontend/bpu/. [1](https://github.com/OpenXiangShan/XiangShan)
1. Clone and initialize submodules:
   ```bash
   git clone https://github.com
   cd XiangShan
   make init
   ```
   Använd koden med försiktighet.
2. Run a targeted BPU unit test with mill:
   Instead of compiling the entire CPU, run an individual predictor test directly:
   ```bash
   mill -i xiangshan.test.testOnly xiangshan.frontend.bpu.SaturateCounterTest
   ```
   Använd koden med försiktighet.

   (You can browse `src/test/scala/xiangshan/frontend/bpu/` to see other available test suites for TAGE, folded history, and BPU submodules, and pass their class name to testOnly.) [1](https://github.com/OpenXiangShan/XiangShan)
3. Full-core Verilator simulation (Optional, requires smaller config on a laptop):
   If you want to run a full core binary with waveforms (.fst/.vcd), override CONFIG to MinimalConfig so it fits in standard laptop RAM:
   ```bash
   make emu CONFIG=MinimalConfig EMU_THREADS=4 EMU_TRACE=1 -j$(sysctl -n hw.ncpu)
   ./build/emu -i ./ready-to-run/coremark-2-iteration.bin --diff ./ready-to-run/riscv64-nemu-interpreter-so --dump-wave
   ```
   Använd koden med försiktighet.

   (Note: If riscv64-nemu-interpreter-so complains about Linux ELF format on macOS, drop the --diff flag to run the Verilator RTL simulation standalone without co-simulation.) [1](https://docs.xiangshan.cc/projects/user-guide/en/kunminghu-v2r2a/verification/verilator/), [2](https://tutorial.xiangshan.cc/hpca25/slides/20250302-HPCA25-3-Dev-Tools.pdf)

## Option 2: RISC-V BOOM via Chipyard (Full SoC Flow)

RISC-V BOOM lives inside UC Berkeley's Chipyard template repository. On macOS, Chipyard requires GNU core utilities (gnu-sed, coreutils, make) and a Conda environment. [1](https://github.com/ucb-bar/chipyard/issues/1886), [2](https://docs.boom-core.org/), [3](https://chipyard.readthedocs.io/en/latest/chipyard-basics/initial-repo-setup/)
1. Install macOS GNU prerequisites via Homebrew:
   ```bash
   brew install gnu-sed coreutils make dtc
   ```
   Använd koden med försiktighet.
   Ensure Homebrew's GNU binaries precede macOS's BSD tools in your PATH.
2. Clone Chipyard and initialize submodules:
   ```bash
   git clone https://github.com/ucb-bar/chipyard.git
   cd chipyard
   ./build-setup.sh riscv-tools -s 6 -s 7 -s 8 -s 9
   source ./env.sh
   ```
   Använd koden med försiktighet.

   (Check `./build-setup.sh --help` for the exact `-s` skip flags to skip FireSim/FPGA tools you don't need.)
3. Build and run a SmallBoomConfig Verilator simulator:
   ```bash
   cd sims/verilator
   make CONFIG=SmallBoomConfig -j$(sysctl -n hw.ncpu)
   ./simulator-chipyard.harness-SmallBoomConfig $RISCV/riscv64-unknown-elf/share/riscv-tests/isa/rv64ui-p-simple
   ```
   Använd koden med försiktighet.

To generate waveforms for viewing in GTKWave or Surfer, compile with `make debug CONFIG=SmallBoomConfig` and pass `+vcdfile=boom.vcd` when running the simulator. [1](https://chipyard.readthedocs.io/en/latest/chipyard-basics/initial-repo-setup/), [2](https://github.com/ucb-bar/chipyard/issues/1886)

## Quick Comparison

| Aspect | XiangShan (mill BPU tests) | BOOM (Chipyard + Verilator) |
|--------|----------------------------|-----------------------------|
| Setup time | ~5–10 minutes (git clone + mill) | ~30–60+ minutes (Conda + RISC-V GCC toolchain) |
| Memory needed | ~4–8 GB RAM for unit tests | ~16–32 GB RAM for SmallBoomConfig |
| Best for | Iterating on FoldedHistory / Tage.scala RTL directly | Watching BPU signals interact with fetch/rename/commit in a waveform |

Would you like help with the next step once you get it running? We can look at:
* Writing a custom Chisel test that feeds synthetic branch patterns into FoldedHistory or TAGE and dumps a waveform
* Opening and inspecting the generated .vcd/.fst waveforms with surfer or gtkwave on macOS
* Extracting standalone SystemVerilog from just the BPU module without building the rest of the core
