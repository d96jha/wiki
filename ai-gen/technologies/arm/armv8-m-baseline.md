
# Armv8-M Baseline
Armv8-M Baseline (used in the Cortex-M23) is an upward-compatible upgrade to Armv6-M (Cortex-M0/M0+/M1) that introduces TrustZone security, hardware division, atomic memory operations, stack limit checking, and key Armv7-M instructions while keeping a low gate count. [1](https://community.arm.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-21-42/8461.Whitepaper-_2D00_-ARMv8_2D00_M-Architecture-Technical-Overview.pdf), [2](https://support.arm.com/documentation/107706/0100/Introduction-to-the-Armv8-M-exception-Model/Compatibility-between-Armv6-M--Armv7-M--and-Armv8-M-architectures), [3](https://community.arm.com/cfs-file/__key/telligent-evolution-components-attachments/01-2142-00-00-00-00-66-90/ARMv8_2D00_M_5F00_Architecture_5F00_Technical_5F00_Overview.pdf)

## New Security & System Architecture

* TrustZone for Armv8-M (Optional). Splits execution into Secure and Non-secure states to isolate sensitive firmware and crypto keys without needing a separate security chip.
* Stack Limit Checking. Adds dedicated stack limit registers (MSPLIM and PSPLIM) to trigger a fault immediately on stack overflow rather than silently corrupting memory.
* Updated MPU (PMSAv8). Replaces the power-of-two region sizing of Armv6-M with a base-and-limit comparator model, making memory region alignment much more flexible.
* Expanded Interrupt Capacity. Increases maximum external interrupts from 32 up to 240 (or 480 in later revisions).
* eXecute-Only-Memory (XOM) Support. Allows code regions to be executed without being read as data, protecting proprietary IP. [1](https://www.iar.com/blog/an-introduction-to-armv8-m-architecture-in-cortex-m23-and-cortex-m33), [2](https://community.arm.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-21-42/8461.Whitepaper-_2D00_-ARMv8_2D00_M-Architecture-Technical-Overview.pdf), [3](https://support.arm.com/documentation/107656/0101/Introduction-to-Armv8-M-architecture/Baseline-and-Mainline), [4](https://community.arm.com/cfs-file/__key/telligent-evolution-components-attachments/01-2142-00-00-00-00-66-90/ARMv8_2D00_M_5F00_Architecture_5F00_Technical_5F00_Overview.pdf), [5](https://embeddedsecurity.io/sec-arm-arch-core), [6](https://en.eeworld.com.cn/news/mcu/eic552713.html)

## New Instructions

Armv8-M Baseline pulls several high-value instructions from Armv7-M and Armv8-A to improve performance and concurrency: [1](https://en.wikipedia.org/wiki/ARM_architecture_family), [2](https://stackoverflow.com/questions/67050798/what-new-instructions-does-armv8-m-baseline-provide-over-armv6-m), [3](https://community.arm.com/cfs-file/__key/telligent-evolution-components-attachments/01-2142-00-00-00-00-66-90/ARMv8_2D00_M_5F00_Architecture_5F00_Technical_5F00_Overview.pdf)

| Category | New Instructions | Purpose & Impact |
|----------|------------------|------------------|
| Hardware Divide | SDIV, UDIV | Executes signed/unsigned integer division in hardware instead of slow software runtime libraries. |
| Branching | CBZ, CBNZ, 32-bit B | Adds 16-bit compare-and-branch instructions and extends unconditional branch reach. |
| Immediate Loading | MOVW, MOVT | Loads 16-bit and 32-bit constants directly into registers without literal pool memory reads (enabling XOM). |
| Exclusive Access | LDREX, STREX, CLREX (plus byte/halfword variants) | Supports lock-free synchronization and semaphores in multi-core or RTOS environments. |
| C11 Atomics | LDA, STL, LDAEX, STLEX (plus byte/halfword variants) | Adds load-acquire and store-release semantics to support C11/C++11 _Atomic operations. |
| TrustZone Security | SG, BXNS, BLXNS, TT, TTT, TTA, TTAT | Manages Secure/Non-secure state transitions and tests target memory permissions (when Security Extension is present). |

See `~/Documents/DDI0553B_o_armv8m_arm.pdf`.

## What Stayed the Same

To preserve ultra-low power and minimal silicon area, Armv8-M Baseline intentionally excludes several Armv7-M / Armv8-M Mainline features: [1](https://en.wikipedia.org/wiki/ARM_Cortex-M), [2](https://armkeil.blob.core.windows.net/developer/Files/pdf/product-brief/arm-cortex-m-processor-comparison-table.pdf), [3](https://en.eeworld.com.cn/news/mcu/eic552713.html)
* No DSP or Floating-Point Units. Still lacks hardware FPU and SIMD/DSP instructions.
* Limited Thumb-2. Still omits instructions like IT (If-Then) blocks and 64-bit result multiplies (SMULL/UMULL).
* Single Fault Handler. Continues to rely solely on HardFault rather than separate MemManage, BusFault, and UsageFault handlers. [1](https://armkeil.blob.core.windows.net/developer/Files/pdf/product-brief/arm-cortex-m-processor-comparison-table.pdf), [2](https://en.wikipedia.org/wiki/ARM_Cortex-M), [3](https://en.eeworld.com.cn/news/mcu/eic552713.html)

If you are planning a migration or comparing specific microcontrollers, I can:
* Compare Armv8-M Baseline (Cortex-M23) against Armv8-M Mainline (Cortex-M33)
* Explain how TrustZone state transitions work in practice
* Walk through porting C/assembly code from Cortex-M0+ to Cortex-M23

----
> Explain how TrustZone state transitions work in practice

In Armv8-M, TrustZone state transitions are hardware-enforced directly by memory addresses—there are no expensive hypervisor context switches or special system-call traps required.

Instead of flipping a control register bit to change security states, the processor's current security state (Secure or Non-secure) is determined automatically by the address of the instruction currently executing.

## 1. How Memory Maps Define Security States

The 4 GB address space is partitioned into two main types of regions using the Security Attribution Unit (SAU) (an internal programmable unit) and/or an Implementation Defined Attribution Unit (IDAU) (external chip-level logic):
* Non-secure (NS) Memory: Holds standard application code, RTOS, and untrusted network stacks. When the Program Counter (PC) fetches instructions from here, the CPU is in the Non-secure state.
* Secure (S) Memory: Holds cryptographic keys, secure bootloaders, and trusted firmware. When PC fetches from here, the CPU is in the Secure state and can access both Secure and Non-secure memory.
* Non-secure Callable (NSC) Memory: A small, specially marked Secure region that acts as a controlled "airlock" or gateway for Non-secure code to request Secure services.

## 2. Calling Secure Code from Non-secure Code

Non-secure code cannot arbitrarily jump into Secure memory—doing so triggers an immediate SecureFault. To enter the Secure state, it must go through a Secure Gateway:
1. Branch to Veneer (BL): Non-secure code calls a veneer function located in NSC memory using a standard Branch with Link (BL).
2. Execute Secure Gateway (SG): The very first instruction at that NSC address must be the SG instruction. Because the CPU is coming from NS memory and lands on an SG instruction inside NSC memory, the hardware transitions the CPU to the Secure state. (If the CPU lands on anything other than SG when coming from NS memory, it triggers a SecureFault).
3. Branch to Secure Function (B.W): The veneer immediately jumps to the actual Secure function in standard Secure memory.
4. Return to Non-secure (`BXNS`): When the Secure function finishes, it cannot use a normal return (`BX LR`). Instead, it executes `BXNS LR` (Branch with Exchange to Non-secure). Before jumping back, the Secure software clears any sensitive data from CPU registers so it doesn't leak to the Non-secure side.

Note: Compilers automate steps 1, 2, and 4 when you declare a C function with `__attribute__((cmse_nonsecure_entry))`.

## 3. Calling Non-secure Code from Secure Code

Occasionally, Secure firmware needs to invoke a callback function located in Non-secure memory:
1. Sanitize Registers: Secure firmware scrubs sensitive data from general-purpose registers and status flags.
2. Branch with Link (BLXNS): Secure code executes BLXNS (Branch with Link and Exchange to Non-secure) targeting the Non-secure address (with bit 0 of the target address cleared to 0 to indicate a transition to NS).
3. Hardware Stack Protection: The CPU automatically pushes the true Secure return address onto the Secure stack, places a special magic value (FNC_RETURN, e.g., 0xFEFFFFFF) into the Link Register (LR), and switches to the Non-secure state.
4. Automatic Return: When the Non-secure callback finishes and executes a standard return (BX LR), the CPU sees the FNC_RETURN value, pops the real return address off the Secure stack, and safely transitions back to the Secure state.

## 4. Interrupts Across Security Boundaries

The Nested Vectored Interrupt Controller (NVIC) handles interrupts seamlessly across states without software intervention:
* If an interrupt targets the same state: It behaves like a standard Cortex-M interrupt.
* If a Secure interrupt fires while running Non-secure code: Hardware automatically saves the Non-secure context, switches to the Secure stack (MSP_S), and runs the Secure ISR.
* If a Non-secure interrupt fires while running Secure code: Hardware automatically pushes all Secure CPU registers onto the Secure stack, zeroes out all CPU registers (to prevent data leakage to the NS handler), switches to the Non-secure stack, and jumps to the NS ISR. When the NS ISR finishes, hardware restores the Secure registers and resumes Secure execution.

## Practical C Code Example (ARM CMSE)

Using the Cortex-M Security Extensions (CMSE) compiler intrinsics, a developer writes transitions in standard C without touching assembly:
```c
#include <arm_cmse.h>

/* 1. Secure API exposed to Non-secure world */
__attribute__((cmse_nonsecure_entry))
int32_t secure_sign_data(uint8_t *ns_buffer, size_t len) {
    // CRITICAL: Always verify that pointers passed from NS actually point to NS memory!
    // Otherwise, NS code could trick Secure code into reading/overwriting Secure secrets.
    if (cmse_check_address_range(ns_buffer, len, CMSE_NONSECURE) == NULL) {
        return -1; // Security violation: pointer points to Secure memory
    }

    // Perform cryptographic signing using Secure keys...
    return 0;
}
```
Använd koden med försiktighet.

The compiler automatically places the `SG` instruction in the NSC veneer, generates the `BXNS` return instruction, and clears caller-saved registers before returning.

If you want to dive deeper into implementing this on hardware, I can:
* Explain pointer validation vulnerabilities (`TT` instruction and `cmse_check_address_range`) in detail
* Walk through how dual stack pointers (MSP_S/PSP_S vs. MSP_NS/PSP_NS) are banked and configured at boot
* Show a memory map layout (Flash/SRAM partitioning) for a typical TrustZone project

----
> Show a memory map layout (Flash/SRAM partitioning) for a typical TrustZone project

In a typical Armv8-M microcontroller (such as an STM32L5/U5, NXP LPC55Sxx, or Nordic nRF9160), memory is partitioned across two address views: a Non-secure alias and a Secure alias (often separated by address bit 28, e.g., 0x0800_0000 for Non-secure Flash vs. 0x0C00_0000 for Secure Flash).

Hardware controllers (like the SAU, IDAU, and memory protection controllers) enforce that each physical block of Flash and SRAM belongs exclusively to either the Secure or Non-secure world.

## Typical Flash & SRAM Layout (Example: 512 KB Flash, 256 KB SRAM)

```text
================================================================================
                         FLASH MEMORY (512 KB Physical)
================================================================================
   Secure Alias         Non-Secure Alias         Size & Security Attribute
  (0x0C00_0000+)         (0x0800_0000+)
+------------------+   +------------------+

|  Secure Boot &   |   |                  |
|  Root of Trust   |   |  (Access Blocked |   ~16 KB  [Secure]
|                  |   |   SecureFault)   |   Immutable bootloader & keys
+------------------+   +------------------+

|  Secure Firmware |   |                  |
|  (Crypto, PSA    |   |  (Access Blocked |   ~108 KB [Secure]
|   Services, ISRs)|   |   SecureFault)   |   Trusted runtime & drivers
+------------------+   +------------------+

|  NSC Veneers     |   |                  |
|  (SG Entry Pts)  |   |  (Access Blocked |   ~4 KB   [Non-Secure Callable]
|                  |   |   via Data Read) |   Gateway table for NS calls
+------------------+   +------------------+

|                  |   |  NS Application  |
|  (Accessible by  |   |  (RTOS, Network  |   ~384 KB [Non-Secure]
|   Secure Code)   |   |   Stack, UI)     |   Main user application
+------------------+   +------------------+

================================================================================
                         SRAM MEMORY (256 KB Physical)
================================================================================
   Secure Alias         Non-Secure Alias         Size & Security Attribute
  (0x3000_0000+)         (0x2000_0000+)
+------------------+   +------------------+

|  Secure Data,    |   |                  |
|  Key Storage &   |   |  (Access Blocked |   ~64 KB  [Secure]
|  MSP_S / PSP_S   |   |   SecureFault)   |   Secure stacks & private heap
+------------------+   +------------------+

|                  |   |  Shared Buffers  |   ~16 KB  [Non-Secure]
|  (Accessible by  |   |  (IPC / Crypto   |   Data passed between NS & S
|   Secure Code)   |   |   Input/Output)  |
+------------------+   +------------------+

|                  |   |  NS Application  |
|  (Accessible by  |   |  Data, Heap &    |   ~176 KB [Non-Secure]
|   Secure Code)   |   |  MSP_NS / PSP_NS |   Main RTOS tasks & app RAM
+------------------+   +------------------+
```

## How Each Partition Works in Practice

1. Secure Boot & Root of Trust (0x0C00_0000)
   * Reset Vector: Out of reset, the CPU always boots into the Secure state and fetches its initial Stack Pointer (MSP_S) and Reset Handler from the start of Secure Flash.
   * Initialization: This code verifies firmware signatures, programs the SAU (Security Attribution Unit) and MPC (Memory Protection Controller) registers to lock down the memory boundaries above, and then jumps to the Non-secure Reset Handler.
2. Secure Firmware (0x0C00_4000)
   * Holds trusted services (e.g., TF-M / PSA Certified crypto, secure storage, attestation) and Secure interrupt vectors (VTOR_S).
   * Any attempt by Non-secure code to read, write, or jump directly to this region triggers an immediate SecureFault.
3. Non-Secure Callable (NSC) Veneers (0x0C01_F000)
   * A small region (often aligned to 32 bytes or a Flash sector boundary) placed at the very end of the Secure Flash block.
   * The linker generates a veneer library (cmse_implib.o) containing SG + B.W jump instructions here, which is linked into the Non-secure project so the Non-secure linker knows the exact addresses to call.
4. Non-Secure Application (0x0802_0000)
   * Contains the Non-secure Vector Table (VTOR_NS), RTOS, and standard application code.
   * Notice the address shift: while physically contiguous after the NSC region in Flash, the Non-secure CPU accesses it via the Non-secure alias (0x0802_0000 instead of 0x0C02_0000).
5. SRAM & Shared Buffers (0x3000_0000 vs. 0x2000_0000)
   * SRAM is split into blocks (typically 4 KB or 8 KB chunks depending on the chip's Memory Protection Controller).
   * Data Exchange: Because Secure code can read and write Non-secure SRAM (but not vice versa), shared buffers for passing data into Secure crypto APIs must always live in Non-secure SRAM.

## Peripherals Follow the Same Pattern

Peripherals are mapped into the 0x4000_0000 (Non-secure) and 0x5000_0000 (Secure) address ranges:
* Secure Peripherals (0x5000_0000+): Hardware AES/RNG engines, tamper detection, and specific GPIO pins (e.g., an alarm LED or secure sensor bus) are locked to the Secure world.
* Non-Secure Peripherals (0x4000_0000+): Standard UARTs, USB, timers, and Wi-Fi/BLE radios are assigned to the Non-secure world so the RTOS can manage them directly without Secure intervention.

If you are setting up a project or linker scripts, I can:
* Show how GNU LD linker scripts split and link the Secure and Non-secure projects (including the cmse_implib veneer file)
* Explain how the boot handoff transitions execution from Secure main() to Non-secure main()
* Walk through peripheral isolation and how DMA interacts with TrustZone memory boundaries

----
> Walk through peripheral isolation and how DMA interacts with TrustZone memory boundaries

In Armv8-M, peripheral isolation and DMA security are handled outside the CPU core by bus-level hardware filters, because the CPU's internal Security Attribution Unit (SAU) only checks accesses made by the processor itself—not by DMA controllers or other bus masters.

To prevent a compromised Non-secure driver from using DMA to read Secure SRAM or control a Secure peripheral, Armv8-M chips use a combination of Peripheral Protection Controllers (PPCs), Memory Protection Controllers (MPCs), and Security-Aware DMA controllers.

## 1. Peripheral Isolation (PPC & Dual Address Aliases)

Just like Flash and SRAM, peripherals on the AHB/APB bus are exposed at two different base addresses—typically 0x4000_0000 (Non-secure alias) and 0x5000_0000 (Secure alias).

However, changing the address bit alone does not bypass security. A hardware Peripheral Protection Controller (PPC) (called GTZC on STM32, AHB Secure Controller on NXP, or SPU on Nordic) sits in front of the peripherals and enforces two rules configured by Secure firmware at boot:
* Secure-Assigned Peripherals (e.g., Crypto/AES engine, TRNG, Tamper, or a specific SPI bus):
   * Accessible only via the Secure alias (0x5000_0000+) when the bus transaction carries the Secure attribute.
   * Any access to the Non-secure alias (0x4000_0000+) is blocked and triggers a bus error or SecureFault.
* Non-Secure-Assigned Peripherals (e.g., standard UART, USB, general timers):
   * Accessible via the Non-secure alias (0x4000_0000+) by Non-secure software.
   * Crucial detail: Even Secure software must access a Non-secure-assigned peripheral through its Non-secure alias (0x4000_0000+). Attempting to access a Non-secure peripheral through its Secure alias (0x5000_0000+) is blocked by the PPC to prevent bus aliasing hazards.

## Sharing a Single Peripheral (e.g., GPIO Ports)

While most peripherals (like a UART or SPI block) are assigned entirely to one world, GPIO ports are usually split pin-by-pin. A dedicated security register per GPIO port lets Secure firmware lock specific pins (e.g., PA0 for a tamper switch or secure LED) to the Secure world while leaving the remaining pins (PA1–PA15) controllable by the Non-secure RTOS.

## 2. How DMA Interacts with TrustZone Boundaries

A DMA controller is an independent bus master—it reads and writes memory without involving the CPU. Without security awareness, Non-secure firmware could configure a DMA channel with a source address in Secure SRAM (0x3000_0000) and a destination in a Non-secure UART data register, exfiltrating cryptographic keys.

Armv8-M systems prevent this using a two-layer defense:

## Layer 1: Security-Aware DMA Channels (Source Attribution)

Modern TrustZone MCUs feature DMA controllers where each individual DMA channel can be configured as Secure or Non-secure (and privileged or unprivileged) by Secure firmware at boot:
* Non-secure DMA Channel: Every bus read/write generated by this channel is tagged on the AHB/AXI bus with HNONSEC = 1 (Non-secure). It is physically incapable of asserting a Secure bus transaction, regardless of what target address Non-secure software writes into the DMA's source/destination registers.
* Secure DMA Channel: Tagged with HNONSEC = 0 (Secure). Its configuration registers are hidden from Non-secure code, allowing Secure firmware to transfer data to/from Secure SRAM and Secure peripherals safely.

## Layer 2: Bus-Level Memory Protection Controllers (MPC)

Because the CPU's SAU only governs CPU instruction/data fetches, SRAM and Flash blocks have their own bus-level Memory Protection Controllers (MPCs) (also called Watermarks or Block-Based Memory Protection).

At boot, Secure firmware mirrors the CPU's SAU memory map into the MPC hardware:

```text
[ CPU Core (SAU) ] ──(Bus Transaction + HNONSEC bit)──┐
                                                      ├──► [ Bus Matrix ] ──► [ MPC / PPC ] ──► SRAM / Peripherals
[ DMA Controller ] ──(Bus Transaction + HNONSEC bit)──┘
```

When a Non-secure DMA channel attempts to read from a Secure SRAM address:
1. The DMA outputs the address along with HNONSEC = 1.
2. The SRAM's MPC checks its block permission table, sees that the target address belongs to the Secure world, and rejects the transaction.
3. The DMA transfer aborts with a transfer error, and an illegal access interrupt is raised to the Secure world—zero bytes of Secure SRAM ever leave the memory controller.

## 3. Common Pitfalls When Using DMA with TrustZone

* Passing Secure Pointers to Secure DMA on Behalf of NS Code: If Non-secure code calls a Secure service to perform a DMA transfer into a user buffer, the Secure service must still validate the buffer address with cmse_check_address_range(..., CMSE_NONSECURE). Otherwise, a Secure DMA channel (which has HNONSEC = 0) would gladly overwrite Secure SRAM on behalf of the Non-secure caller ("confused deputy" attack).
* Mismatch Between SAU and MPC: If you update the CPU's SAU memory map dynamically at runtime (e.g., to hand over a buffer), you must also update the corresponding MPC registers—otherwise, the CPU will allow the access while the DMA/bus controller blocks it (or vice versa).
* Interrupt Routing: A DMA channel assigned to the Non-secure world must also have its NVIC interrupt line routed to the Non-secure state (NVIC_ITNS), otherwise the Non-secure RTOS will never receive the transfer-complete IRQ.

If you are implementing this on a specific microcontroller family or RTOS, I can:
* Walk through how to configure peripheral/DMA security registers on a specific vendor platform (e.g., STM32 GTZC, NXP AHB Secure Controller, or Nordic SPU)
* Show the C startup sequence for handing execution from Secure main() to Non-secure main()
* Explain how TF-M (Trusted Firmware-M) abstracts peripheral and PSA service isolation
