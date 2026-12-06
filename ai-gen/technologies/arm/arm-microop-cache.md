
Context: I was watching "Advent of μarchitecture", day 5 [The DSB (uop cache)](https://www.youtube.com/watch?v=IPAgF1GvgII): naturally I wondered how it works for Arm

> Does out of order Arm cores use a micro op cache?

Yes, modern high-performance out-of-order Arm cores use a micro-op (or macro-op) cache, though this has not always been the case.
Historically, Arm designs skipped micro-op caches because fixed-length 32-bit RISC instructions are much simpler and cheaper to decode than variable-length x86 instructions. However, as out-of-order pipelines grew wider, major Arm microarchitectures adopted decoded caches to boost throughput and save power:
* Arm Cortex and Neoverse. Beginning with architectures like the Cortex-A77, Cortex-X1, and Neoverse V1, Arm introduced a Macro-Op (MOP) cache. Rather than caching fully split micro-ops, it stores partially decoded macro-ops—which can represent fused instructions or operations that later split into multiple micro-ops during dispatch. This lets the front end bypass the L1 instruction cache and main decoders for frequently executed loops, saving power and increasing dispatch width. [1](/goto?url=CAESeAHEIkXXwqlZ59aWrTlWLTaYIX5jdPcLKfx4neiVU9Sh-t7diuG-wLl5ZHRd98G0MSS0PjHly_nJUKo0KBf4hef0TChTI1iAZn5cd8HcSiLegF8LNI5uoe9hMPTBZkQNUkU0krgZsYXhr18SdWILzS7pju_OxZbBuA)
* Apple Silicon. Apple's custom out-of-order Arm cores (such as the M-series and A-series) generally do not use a traditional micro-op cache. Instead, Apple builds exceptionally wide parallel decoders (up to 8 to 10 instructions wide) fed directly from a large, fast L1 instruction cache—an approach made practical by the uniform 32-bit length of Arm A64 instructions. [1](/goto?url=CAESzAEBxCJF1-HpCCGYPn8y3lpG1lmV_X6CA2fpBGUCZBL8Zjs5rnrMdfkSEG89_L-SO3VSLQNr7mA5ZN8iUVV_VhUuCYhO26XHMDlL1MLysCimKsdGfeY4P5lK4pI-MehVcFACo3AEkkKaLtsTXv2ZRSdglvTiQWRcZfsTzEOHLFPQPkFXTOoNmU2cjjh-g0JscN3eg0VAqvlef-AMHS22ytefnXbe0H5W-JLjUNIrB2o5K0n7OSIE476ba1TMwULujG-zRM8HMcLVI-Bjif4)
* Older or smaller out-of-order Arm cores. Earlier out-of-order designs (such as the Cortex-A72 or Cortex-A76) and smaller efficiency-focused out-of-order cores (like the Cortex-A510/A520, which have limited out-of-order capabilities, or older Cortex-A15) rely purely on standard L1 instruction caches and traditional decoders without a dedicated decoded op cache.

## Why Arm uses them differently than x86

* Power efficiency over decode bottlenecks. On x86 processors (like Intel and AMD), variable instruction lengths (1 to 15 bytes) create a severe bottleneck when finding instruction boundaries, making a micro-op cache essential for high performance. On Arm, the fixed 32-bit instruction size makes wide decoding easy; therefore, Arm primarily uses a MOP cache to power-gate the fetch and decode stages during tight loops rather than to overcome decode limits. [1](/goto?url=CAESzAEBxCJF1-HpCCGYPn8y3lpG1lmV_X6CA2fpBGUCZBL8Zjs5rnrMdfkSEG89_L-SO3VSLQNr7mA5ZN8iUVV_VhUuCYhO26XHMDlL1MLysCimKsdGfeY4P5lK4pI-MehVcFACo3AEkkKaLtsTXv2ZRSdglvTiQWRcZfsTzEOHLFPQPkFXTOoNmU2cjjh-g0JscN3eg0VAqvlef-AMHS22ytefnXbe0H5W-JLjUNIrB2o5K0n7OSIE476ba1TMwULujG-zRM8HMcLVI-Bjif4)

Are you looking into a specific Arm core (like a Cortex-X, Neoverse, or Apple M-series chip) or comparing Arm vs. x86 front-end designs? Let me know and I can share exact cache sizes and pipeline widths.

----
follow up:
> So this is basically the power efficiency advantage that remains for Arm when moving to truly high performance cores?

Not exactly—while simpler instruction decoding is one advantage, it is a relatively small piece of the overall power picture in high-performance cores.

In a modern wide out-of-order CPU (whether Arm or x86), the vast majority of power and silicon area goes to the execution engine, out-of-order scheduling structures, branch predictors, and caches—not the instruction decoders. Once an instruction is decoded into internal micro-ops, an x86 core and an Arm core look very similar under the hood.

## Why decoding isn't the whole story

* Front-end power is a small fraction of total power. In high-performance cores, large reorder buffers (ROBs), register files, complex load/store queues, and massive multi-level caches dominate energy consumption. Saving power on instruction decoding helps, especially when bypassing a micro-op cache, but it doesn't single-handedly give Arm a massive efficiency lead.
* Silicon area trade-offs. Skipping a micro-op cache (as Apple does) saves die area and avoids the power needed to look up and maintain that extra cache structure, while keeping wide parallel decoding affordable because every A64 instruction is exactly 32 bits long.

## Where Arm's real efficiency advantages come from

When Arm cores outperform x86 on performance-per-watt at the high end, it usually comes down to architectural cleanliness and system-level design rather than just decoding:
* No legacy baggage. x86 must carry decades of backward compatibility—including complex segmented memory modes, legacy instruction encodings, and strict memory ordering rules (TSO). Arm's A64 (64-bit) ISA was designed from a clean slate with a weaker memory model, which lets the hardware reorder memory operations much more aggressively without burning extra power on complex memory-ordering checks.
* Larger, cleaner register file. Arm64 provides 31 general-purpose registers compared to 16 in standard x86-64 (though Intel's upcoming APX extension expands this to 32). Having more registers reduces how often the CPU has to spill temporary data to the L1 cache, saving energy on memory traffic.
* Microarchitectural choices and process nodes. Much of the real-world efficiency gap attributed to "Arm" actually comes from specific implementations—like Apple's giant, wide-and-slow core philosophy (running wider pipelines at lower clock speeds rather than pushing extreme frequencies) combined with early access to leading-edge TSMC manufacturing nodes.

If you're interested, we can dive into:
* Memory ordering models (Arm's weak ordering vs. x86's TSO)
* Wide-and-slow vs. narrow-and-fast core design trade-offs
* Intel APX and x86 modernization efforts

Let me know which area you'd like to explore next.
