
> The documenttation of barrier instructions in the reference manual for Armv6-M says "... but software must not rely on this behavior" (for DMB, DSB and ISB). Why is that? Doesn't that make them useless?

That warning does not make the barrier instructions useless — it only applies to reserved <opt> bit encodings, not the barrier instructions themselves.

## What the warning actually refers to

In the Armv6-M Architecture Reference Manual, the full context for DMB, DSB, and ISB reads: [1](https://users.ece.utexas.edu/~valvano/mspm0/Arm_Architecture_v6m_Reference_Manual.pdf)

> `<opt>`: Specifies an optional limitation on the DMB operation:
> SY: DMB operation ensures ordering of all accesses, encoded as option == '1111'. Can be omitted.
> All other encodings of the option are reserved. The corresponding instructions execute as system (SY) DMB operations, but software must not rely on this behavior. [1](https://users.ece.utexas.edu/~valvano/mspm0/Arm_Architecture_v6m_Reference_Manual.pdf)

## Why Arm wrote this

* Forward compatibility: Larger or newer Arm architectures (such as Armv7-M, Armv7-A, or Armv8-M) use those other 4-bit option encodings for narrower, domain-specific barriers (like ISH for Inner Shareable, OSH for Outer Shareable, or ST for stores only).
* Hardware simplicity in Armv6-M: Small Cortex-M0/M0+/M1 cores don't have complex multi-core cache coherency domains, so Armv6-M hardware ignores the extra option bits and treats every option value as a full-system (SY) barrier.
* Portability protection: If you hand-assemble an instruction using a reserved option value (like DMB #0x7), it happens to work as DMB SY on an Armv6-M chip. However, if you port that binary or assembly code to a newer Arm core, that bit pattern will execute a weaker barrier—or behave unpredictably—potentially breaking your synchronization. [1](https://developer.arm.com/documentation/dui0588/a/arm-and-thumb-instructions/miscellaneous-instructions/dmb--dsb--and-isb), [2](https://users.ece.utexas.edu/~valvano/mspm0/Arm_Architecture_v6m_Reference_Manual.pdf)

## How to use them safely

As long as you write standard DMB, DSB, or ISB (which defaults to SY, encoding 1111), or explicitly write DMB SY, DSB SY, or ISB SY, the barrier behavior is 100% guaranteed by the architecture. [1](https://users.ece.utexas.edu/~valvano/mspm0/Arm_Architecture_v6m_Reference_Manual.pdf), [2](https://developer.arm.com/documentation/dui0588/a/arm-and-thumb-instructions/miscellaneous-instructions/dmb--dsb--and-isb)

If you're working on a specific Cortex-M0/M0+ driver or porting code, let me know what scenario you're using barriers for (such as DMA transfers, interrupt masking, or peripheral writes) and I can verify whether you need DMB, DSB, or ISB.


> So I can use "DMB SY" for a poor mans synchronization on a multi-core M0?

Yes, DMB SY works for ordering memory accesses between two Cortex-M0/M0+ cores, as long as you pair it with a lock-free algorithm (like a single-producer/single-consumer queue) or a hardware synchronization peripheral.
On a multi-core Cortex-M0+ chip like the Raspberry Pi RP2040, DMB SY guarantees memory ordering across the bus, while hardware spinlocks handle mutual exclusion.

## What DMB SY can and cannot do on multi-core M0

* What it DOES (Memory Ordering): DMB SY prevents the compiler and the bus fabric from reordering memory reads and writes across the barrier. If Core 0 writes payload data to shared SRAM, executes DMB SY, and then sets a data_ready flag, Core 1 is guaranteed to see the payload data once it reads data_ready == 1.
* What it DOES NOT do (Atomic Read-Modify-Write): Armv6-M lacks atomic load/store exclusive instructions (LDREX/STREX) and atomic hardware operations (LDADD, CAS). Because of this, DMB SY alone cannot safely implement a traditional mutex or increment a shared counter from both cores simultaneously—two cores can still read the same value at the exact same cycle and overwrite each other.

## How to implement "poor man's synchronization" safely

To synchronize two M0/M0+ cores without hardware spinlocks, stick to patterns that only require ordered loads and stores:
1. Single-Producer, Single-Consumer (SPSC) Ring Buffer: Core 0 only writes to the head index and payload array; Core 1 only writes to the tail index. Placing a DMB SY between writing the payload and updating head (and between reading head and reading the payload) makes this completely lock-free and safe.
2. Dekker's or Peterson's Algorithm: Because you can rely on DMB SY to enforce sequential consistency on shared flag variables, classical software-only mutual exclusion algorithms (like Peterson's algorithm) will work between two cores, though they waste CPU cycles spinning.
3. Hardware Spinlocks / Mailboxes (Recommended if available): Most multi-core M0/M0+ microcontrollers (such as the RP2040's SIO spinlocks or NXP LPC5411x hardware mutexes) include dedicated peripheral registers that perform atomic test-and-set on read.

## Watch out for the compiler and caches

* Compiler barrier: In C/C++, DMB SY alone won't stop the compiler from reordering variables in registers unless you also include a compiler memory clobber (`__DMB()` in CMSIS, which expands to `asm volatile ("dmb 0xF":::"memory")`).
* Bus/Cache architecture: Cortex-M0/M0+ cores have no internal L1 data cache, so SRAM accesses go straight to the bus matrix. However, if your specific SoC puts an external system cache or write buffer between the cores and shared memory, make sure the shared region is configured as non-cacheable or write-through.

If you tell me which microcontroller you're using (e.g., RP2040) and what data structure you're sharing between the cores, I can share the exact C/CMSIS barrier placement for your setup.

----
> remote procedure call on RP2040

For a remote procedure call (RPC) on the RP2040, the cleanest approach is a shared-memory command mailbox combined with the RP2040's built-in SIO Inter-Processor FIFOs—no DMB SY or spinlocks required for a single caller/callee pair.
The SIO FIFOs are hardware-synchronized, 32-bit, 8-entry deep unidirectional queues (one from Core 0 to Core 1, and one from Core 1 to Core 0) that automatically trigger interrupts (SIO_IRQ_PROC0 / SIO_IRQ_PROC1) and wake sleeping cores (`__wfe()`).

## 1. How the Architecture Works

Because the SIO FIFO guarantees that the receiving core cannot read the 32-bit word until the sending core finishes pushing it—and the Cortex-M0+ has no L1 data cache—a pointer or command ID passed through the FIFO naturally orders your shared SRAM writes:
1. Caller (e.g., Core 0): Writes function ID and arguments into a shared rpc_request_t struct in SRAM.
2. Caller: Executes __dmb() (good defensive practice to prevent compiler/bus reordering) and pushes the pointer (or a trigger token) into the SIO FIFO (multicore_fifo_push_blocking()).
3. Callee (e.g., Core 1): Wakes up via FIFO interrupt or polling (multicore_fifo_pop_blocking()), reads the struct, runs the function, writes the return value back to the struct, executes __dmb(), and pushes an acknowledgment token back through the return FIFO.
4. Caller: Pops the acknowledgment from its FIFO and reads the return value.

## 2. Minimal Bare-Metal / Pico SDK Example

If you are using the Raspberry Pi Pico C/C++ SDK, you can implement a synchronous RPC in ~30 lines:
```c
#include "pico/stdlib.h"
#include "pico/multicore.h"
#include "hardware/sync.h"

typedef struct {
    uint32_t func_id;
    uint32_t arg0;
    uint32_t arg1;
    uint32_t result;
} rpc_call_t;

// Shared mailbox (safe without spinlocks if only Core 0 initiates calls)
static volatile rpc_call_t rpc_mailbox;

// --- Core 1: RPC Server ---
void core1_worker(void) {
    while (true) {
        // Blocks (using WFE) until Core 0 pushes a token
        uint32_t token = multicore_fifo_pop_blocking();
        __dmb();

        if (rpc_mailbox.func_id == 1) {
            rpc_mailbox.result = rpc_mailbox.arg0 + rpc_mailbox.arg1;
        }

        __dmb();
        // Notify Core 0 that the result is ready
        multicore_fifo_push_blocking(token);
    }
}

// --- Core 0: RPC Client ---
uint32_t remote_add(uint32_t a, uint32_t b) {
    rpc_mailbox.func_id = 1;
    rpc_mailbox.arg0 = a;
    rpc_mailbox.arg1 = b;

    __dmb(); // Ensure payload hits SRAM before FIFO push
    multicore_fifo_push_blocking(0x1);

    // Wait for Core 1 to finish
    multicore_fifo_pop_blocking();
    __dmb(); // Ensure result is read after FIFO pop

    return rpc_mailbox.result;
}
```
Använd koden med försiktighet.

## 3. When You Actually Need Hardware Spinlocks

The mailbox pattern above works with just __dmb() and the SIO FIFO only if a single context initiates RPCs at a time. You will need one of the RP2040's 32 hardware spinlocks (spin_lock_blocking()) if:
* Multiple ISRs or threads on Core 0 can trigger an RPC concurrently (otherwise an ISR could overwrite rpc_mailbox mid-call).
* Bidirectional RPCs happen at the exact same time (Core 0 calls Core 1 while Core 1 calls Core 0—use two separate mailbox structs to avoid deadlock).

## Watch Out for Pico SDK Flash Lockouts

If Core 0 ever writes to onboard QSPI flash (e.g., via flash_range_program()), Core 1 must be paused or running entirely from RAM, and the Pico SDK's multicore_lockout utility uses the SIO FIFOs under the hood. If you use multicore_lockout_victim_init(), reserve the FIFO exclusively for lockout or multiplex your RPC messages with a dedicated header byte.

If you tell me whether your RPCs are synchronous or asynchronous, if interrupts can trigger them, and whether you're using the Pico SDK or pure bare-metal, I can tailor the locking or queue structure (e.g., an SPSC ring buffer for async calls).


----
> my RPCs can be either synchronous or asynchronous: they are not viable from within an interrupt, I am implementing my own OS (so bare metal)

For a bare-metal OS supporting both synchronous and asynchronous RPCs (callable from thread context only, never ISRs), use a pair of Single-Producer, Single-Consumer (SPSC) lock-free ring buffers in shared SRAM, paired with the RP2040’s SIO FIFOs as a low-power doorbell/interrupt trigger.

Because ISRs never initiate RPCs, you avoid reentrancy hazards within a single core, and an SPSC ring buffer eliminates the need for hardware spinlocks entirely—relying purely on DMB SY for memory ordering.

## 1. Why SPSC Ring Buffers + SIO Doorbell?

* Handles Async Queuing: Unlike a single mailbox, a ring buffer lets a core fire off multiple asynchronous RPCs without blocking until the queue is full.
* Zero Spinlocks Needed: Because each core has its own dedicated outbound ring buffer (core0_to_core1 and core1_to_core0), only the producer ever writes head, and only the consumer ever writes tail.
* Clean OS Scheduler Integration: Instead of busy-waiting (WFE), your OS can suspend a thread waiting for a synchronous RPC response and wake it inside the SIO_IRQ_PROCx handler when the completion arrives.
* Avoids FIFO Deadlock: The RP2040 SIO FIFOs are only 8 words deep. If both cores push 8 synchronous calls simultaneously, the hardware FIFOs deadlock. Using the FIFO strictly as a 1-word "doorbell" (only pushing when transitioning from empty to non-empty, or draining it completely in the ISR) prevents hardware FIFO overflow regardless of how many RPCs are queued in SRAM.

## 2. Core Data Structures

Each RPC packet holds a reference to the calling OS thread (caller_tcb) and a completion flag so the same mechanism handles both sync and async calls:
```c
#include <stdint.h>
#include <stdbool.h>

#define RPC_QUEUE_SIZE 16 // Must be a power of 2

typedef struct tcb tcb_t; // Forward declaration of your OS Thread Control Block

typedef enum {
    RPC_FLAG_ASYNC = 0,
    RPC_FLAG_SYNC  = (1 << 0),
    RPC_FLAG_DONE  = (1 << 1),
} rpc_flags_t;

typedef struct {
    uint32_t func_id;
    uint32_t args[3];
    uint32_t result;
    volatile uint32_t flags;
    tcb_t *caller_tcb; // Thread to wake up if RPC_FLAG_SYNC is set
} rpc_msg_t;

typedef struct {
    rpc_msg_t *slots[RPC_QUEUE_SIZE];
    volatile uint32_t head; // Written ONLY by producer core
    volatile uint32_t tail; // Written ONLY by consumer core
} spsc_ring_t;

// Two unidirectional rings: [0] = Core 0 -> Core 1, [1] = Core 1 -> Core 0
static spsc_ring_t rpc_rings[2];
```
Använd koden med försiktighet.
(Note: Passing pointers rpc_msg_t* in the ring allows synchronous callers to allocate rpc_msg_t directly on their own thread stack, while async callers can pass a pointer from a static pool or heap.)

## 3. Bare-Metal RP2040 SIO Registers

Without the Pico SDK, you interact directly with the SIO base (0xD0000000):
```c
#define SIO_BASE        0xD0000000u
#define SIO_CPUID       (*(volatile uint32_t *)(SIO_BASE + 0x000))
#define SIO_FIFO_ST     (*(volatile uint32_t *)(SIO_BASE + 0x050))
#define SIO_FIFO_WR     (*(volatile uint32_t *)(SIO_BASE + 0x054))
#define SIO_FIFO_RD     (*(volatile uint32_t *)(SIO_BASE + 0x058))

#define SIO_FIFO_ST_VLD (1u << 0) // RX FIFO not empty
#define SIO_FIFO_ST_RDY (1u << 1) // TX FIFO not full

static inline void dmb_sy(void) {
    __asm__ volatile ("dmb sy" ::: "memory");
}

static inline void sio_ring_doorbell(void) {
    // Only push if TX FIFO isn't full (it's just a wakeup signal)
    if (SIO_FIFO_ST & SIO_FIFO_ST_RDY) {
        SIO_FIFO_WR = 1;
    }
}
```
Använd koden med försiktighet.

## 4. Sending & Receiving with DMB SY


### Sending an RPC (Thread Context)

If multiple threads on the same core can call rpc_send(), disable local interrupts briefly (cpsid i) while claiming a slot in the core's outbound ring—no cross-core spinlock needed.
```c
bool rpc_submit(rpc_msg_t *msg) {
    uint32_t core = SIO_CPUID;
    spsc_ring_t *tx_ring = &rpc_rings[core];

    // Critical section on LOCAL core only (protects against local thread preemption)
    uint32_t primask;
    __asm__ volatile ("mrs %0, primask \n cpsid i" : "=r"(primask) :: "memory");

    uint32_t head = tx_ring->head;
    uint32_t next_head = (head + 1) & (RPC_QUEUE_SIZE - 1);

    if (next_head == tx_ring->tail) {
        __asm__ volatile ("msr primask, %0" :: "r"(primask) : "memory");
        return false; // Ring full
    }

    tx_ring->slots[head] = msg;
    dmb_sy(); // Ensure msg contents & slot pointer hit SRAM before updating head
    tx_ring->head = next_head;

    __asm__ volatile ("msr primask, %0" :: "r"(primask) : "memory");

    // Wake the remote core
    sio_ring_doorbell();

    if (msg->flags & RPC_FLAG_SYNC) {
        // Yield current thread in your OS scheduler until ISR clears block on RPC_FLAG_DONE
        os_thread_block_on_rpc(msg);
        dmb_sy(); // Ensure result written by remote core is visible
    }

    return true;
}
```
Använd koden med försiktighet.

### Handling Incoming Requests & Completions (SIO_IRQ_PROC0 / SIO_IRQ_PROC1)

On the RP2040, SIO_IRQ_PROC0 is IRQ 15 and SIO_IRQ_PROC1 is IRQ 16. Inside the ISR, drain the hardware FIFO completely, then process all pending messages in the inbound SRAM ring:
```c
void sio_irq_handler(void) {
    // 1. Drain the hardware doorbell FIFO and clear sticky error flags
    while (SIO_FIFO_ST & SIO_FIFO_ST_VLD) {
        (void)SIO_FIFO_RD;
    }
    SIO_FIFO_ST = 0xFF;

    uint32_t core = SIO_CPUID;
    spsc_ring_t *rx_ring = &rpc_rings[core ^ 1]; // Read from the OTHER core's TX ring

    while (rx_ring->tail != rx_ring->head) {
        dmb_sy(); // Ensure we read fresh msg data after observing updated head

        uint32_t tail = rx_ring->tail;
        rpc_msg_t *msg = rx_ring->slots[tail];

        // Advance tail
        dmb_sy();
        rx_ring->tail = (tail + 1) & (RPC_QUEUE_SIZE - 1);

        if (msg->flags & RPC_FLAG_DONE) {
            // This is a reply to a synchronous RPC we sent earlier
            if (msg->caller_tcb != NULL) {
                os_thread_unblock(msg->caller_tcb);
            }
        } else {
            // This is a new incoming RPC request to execute on this core
            os_dispatch_incoming_rpc(msg);
        }
    }
}
```
Använd koden med försiktighet.

## 5. Handling Synchronous Replies Cleanly

When the receiving core finishes executing msg:
1. If `!(msg->flags & RPC_FLAG_SYNC)`: It was an async fire-and-forget call; free or recycle msg on the worker side (or run a completion callback if desired).
2. If msg->flags & RPC_FLAG_SYNC:
	* Write `msg->result`.
	* Set `msg->flags |= RPC_FLAG_DONE`.
	* Push `msg` back into the worker core's outbound `rpc_rings[core]` and ring the doorbell.
	* The original core's `sio_irq_handler` sees `RPC_FLAG_DONE` and unblocks `msg->caller_tcb`.

### Key OS Design Caveats on RP2040

* Dedicated RPC Worker Thread vs. ISR Execution: If the RPC function is short (e.g., reading a peripheral register owned by Core 1), you can execute it directly inside sio_irq_handler. If it is slow or can block, `os_dispatch_incoming_rpc()` should push msg onto a local worker thread queue on the target core so you don't starve other interrupts.
* Flash Write Coordination: If your OS ever writes to external QSPI flash, remember that both cores execute XIP code from flash by default. Your RPC subsystem can double as your flash-lockout mechanism: send a high-priority sync RPC to the other core telling it to disable interrupts and spin in a `__attribute__((section(".time_critical")))` RAM function until flash programming finishes.

If you'd like to refine this further, let me know:
* Where incoming RPCs should execute on the target core (directly in the SIO ISR or in a dedicated OS worker thread)
* How your OS manages memory for async payloads (static pool, slab allocator, or fixed-size inline arguments)
I can tailor the lifecycle and cleanup flow to match your kernel's design.

----
> can we do it without the FIFO?

Yes, you can do it completely without the SIO FIFOs by replacing the FIFO doorbell with the Arm SEV (Send Event) instruction.
On the RP2040, the SEV instruction executed on one core automatically asserts the RXEV (Receive Event) input on the other core. If the target core is sleeping in a low-power WFE (Wait For Event) state, SEV wakes it immediately.

## How SEV + WFE Works Without the FIFO

Instead of pushing a dummy word into the SIO FIFO to wake the remote core, your SPSC ring buffer in SRAM holds the entire state, and SEV acts as a zero-overhead hardware wake-up signal:
1. Sender (Core A): Writes msg to its outbound SPSC ring buffer, executes DMB SY, updates head, executes another DMB SY, and runs `__asm__ volatile ("sev")`.
2. Receiver (Core B): Runs a loop (either as its idle thread or a dedicated RPC worker thread) that checks rx_ring->tail != rx_ring->head. If empty, it executes __asm__ volatile ("wfe").

## Important Caveat: No Preemptive Interrupt Wake-Up

The biggest trade-off of dropping the SIO FIFO is how the remote core wakes up:
* With SIO FIFO: SIO_IRQ_PROCx triggers a hardware interrupt, preempting whatever user thread is currently running on the target core so your RPC is handled immediately.
* With SEV + WFE (No FIFO): SEV does not trigger an interrupt—it only wakes a core from WFE (or sets its 1-bit internal event register so its next WFE returns immediately). If the target core is busy running a compute-heavy thread that never calls WFE, it won't see the RPC until its next scheduler tick (e.g., SysTick) checks the ring buffer.

## Minimal SEV / WFE Doorbell Pattern

If you want to avoid the FIFO and poll the ring buffer in your OS idle loop and SysTick handler:
```c
static inline void dmb_sy(void) {
    __asm__ volatile ("dmb sy" ::: "memory");
}

static inline void wake_other_core(void) {
    dmb_sy(); // Ensure updated 'head' index is visible before signaling
    __asm__ volatile ("sev" ::: "memory");
}

// Called inside your target core's idle loop (and optionally in SysTick_Handler)
void rpc_poll_rx(void) {
    uint32_t core = SIO_CPUID;
    spsc_ring_t *rx_ring = &rpc_rings[core ^ 1];

    while (rx_ring->tail != rx_ring->head) {
        dmb_sy();
        uint32_t tail = rx_ring->tail;
        rpc_msg_t *msg = rx_ring->slots[tail];

        dmb_sy();
        rx_ring->tail = (tail + 1) & (RPC_QUEUE_SIZE - 1);

        if (msg->flags & RPC_FLAG_DONE) {
            if (msg->caller_tcb != NULL) {
                os_thread_unblock(msg->caller_tcb);
            }
        } else {
            os_dispatch_incoming_rpc(msg);
        }
    }
}

void os_idle_loop(void) {
    while (1) {
        rpc_poll_rx();
        // Check again right before WFE to prevent missed-wakeup race
        if (rpc_rings[SIO_CPUID ^ 1].tail == rpc_rings[SIO_CPUID ^ 1].head) {
            __asm__ volatile ("wfe");
        }
    }
}
```
Använd koden med försiktighet.

## Alternative: Using an Unused Peripheral IRQ as a Software Doorbell

If you need immediate preemptive interrupt wake-ups without touching the SIO FIFOs (for example, to keep the FIFOs 100% free for Pico SDK multicore lockout), you can trigger any unused NVIC interrupt on the target core via software:
* Enable an unused IRQ number (e.g., an unused DMA or PWM IRQ slot) in the target core's NVIC_ISER.
* From the sender core, write that IRQ bit to NVIC_ISPR (Interrupt Set-Pending Register).
* Note: Because NVIC_ISPR is banked per core on the RP2040, a core can only set its own NVIC_ISPR—meaning you still need SEV + SysTick (or the SIO FIFO) to cross the core boundary. Thus, SIO FIFO is the only hardware mechanism on the RP2040 that directly triggers an NVIC interrupt on the opposite core.

If you tell me why you want to avoid the SIO FIFO (e.g., reserving it for flash lockout, reducing latency, or keeping your OS portable to other chips) and whether busy threads need to be preempted immediately when an RPC arrives, I can recommend the best wake-up strategy.


----
> I would like to rely entirely on normal load/store and barrier (DMB), in part as an academic interest but also for testing of memory ordering sequences

You can build a complete, 100% portable, multi-core RPC layer on the RP2040 using nothing more than normal loads, stores, and DMB SY—no FIFOs, no SEV/WFE, and no hardware spinlocks.

Because the RP2040 has two Cortex-M0+ cores sharing an uncached, sequentially coherent AHB-Lite crossbar to SRAM, normal aligned 32-bit loads and stores are atomic at the bus level, and DMB SY provides full sequentially consistent ordering across both cores.

## 1. The Pure Load/Store + DMB SY Memory Model

In standard C11 memory-model terms, every shared variable interaction in your RPC engine maps cleanly to Acquire-Release or Sequentially Consistent semantics on Armv6-M:
* Store-Release (atomic_store_explicit(..., memory_order_release)):
```c
dmb_sy();          // All prior loads/stores complete before the store below
*ptr = val;        // Normal 32-bit STR
```
Använd koden med försiktighet.
* Load-Acquire (atomic_load_explicit(..., memory_order_acquire)):
```c
uint32_t val = *ptr; // Normal 32-bit LDR
dmb_sy();            // All subsequent loads/stores happen after the load above
```
Använd koden med försiktighet.
* Full Fence (atomic_thread_fence(memory_order_seq_cst)):
```c
dmb_sy();
```
Använd koden med försiktighet.

Because Armv6-M has no out-of-order execution or store buffers that violate bus order once DMB SY completes, pairing a Store-Release on the producer with a Load-Acquire on the consumer guarantees happens-before ordering for all payload data.

## 2. Pure Load/Store RPC Architecture

To avoid hardware FIFOs and SEV, your OS scheduler simply calls rpc_poll() during SysTick (and/or in the idle loop). If a thread makes a synchronous RPC call, the OS either yields to other ready threads while polling msg->done, or spins on msg->done if no other threads are runnable.

### Data Structures

Keep all synchronization variables 32-bit aligned (uint32_t) so every access compiles to a single LDR or STR instruction:
```c
#include <stdint.h>
#include <stdbool.h>

#define RPC_RING_SIZE 16u // Power of 2

typedef struct tcb tcb_t;

typedef struct {
    uint32_t func_id;
    uint32_t args[3];
    uint32_t result;
    uint32_t is_sync;        // 1 = caller waits on 'done', 0 = fire-and-forget
    volatile uint32_t done;  // 0 = pending, 1 = complete (written by callee)
    tcb_t *caller_tcb;       // Optional: for OS scheduler wake-up
} rpc_msg_t;

typedef struct {
    rpc_msg_t * volatile slots[RPC_RING_SIZE];
    volatile uint32_t head;  // Written ONLY by producer core
    volatile uint32_t tail;  // Written ONLY by consumer core
} rpc_spsc_t;

//: Core 0 -> Core 1
//: Core 1 -> Core 0
static rpc_spsc_t g_rpc_rings[2];
```
Använd koden med försiktighet.

## 3. Exact Barrier Placement (Producer & Consumer)

Notice how every barrier corresponds directly to a theoretical Acquire or Release edge—ideal for testing memory-ordering invariants:
```c
static inline void dmb_sy(void) {
    __asm__ volatile ("dmb sy" ::: "memory");
}

static inline uint32_t load_acquire(const volatile uint32_t *addr) {
    uint32_t val = *addr;
    dmb_sy();
    return val;
}

static inline void store_release(volatile uint32_t *addr, uint32_t val) {
    dmb_sy();
    *addr = val;
}

// --- Producer: Submit RPC from current core ---
bool rpc_call(uint32_t core_id, rpc_msg_t *msg) {
    rpc_spsc_t *tx = &g_rpc_rings[core_id];

    // If multiple threads on the SAME core can call rpc_call(), protect
    // local head reservation against local preemption (no cross-core lock needed)
    uint32_t primask;
    __asm__ volatile ("mrs %0, primask \n cpsid i" : "=r"(primask) :: "memory");

    uint32_t head = tx->head; // Single writer, relaxed load is valid
    uint32_t next_head = (head + 1u) & (RPC_RING_SIZE - 1u);

    // Load-Acquire on 'tail' ensures consumer has finished reading old slot
    if (next_head == load_acquire(&tx->tail)) {
        __asm__ volatile ("msr primask, %0" :: "r"(primask) : "memory");
        return false; // Queue full
    }

    msg->done = 0;
    tx->slots[head] = msg;

    // Store-Release on 'head' publishes msg payload and slot pointer to remote core
    store_release(&tx->head, next_head);

    __asm__ volatile ("msr primask, %0" :: "r"(primask) : "memory");

    if (msg->is_sync) {
        // Wait for remote core to set msg->done = 1 via Store-Release
        while (load_acquire(&msg->done) == 0u) {
            // In your OS: yield CPU to another runnable thread here,
            // and poll incoming RPCs so two cores calling each other synchronously
            // cannot deadlock!
            rpc_poll(core_id);
            os_yield();
        }
        // load_acquire(&msg->done) guarantees msg->result is now visible
    }

    return true;
}

// --- Consumer: Poll incoming RPCs (called from SysTick / idle / yield) ---
void rpc_poll(uint32_t core_id) {
    rpc_spsc_t *rx = &g_rpc_rings[core_id ^ 1u];

    uint32_t tail = rx->tail; // Single writer, relaxed load is valid

    // Load-Acquire on 'head' pairs with producer's Store-Release on 'head'
    while (tail != load_acquire(&rx->head)) {
        rpc_msg_t *msg = rx->slots[tail];

        uint32_t next_tail = (tail + 1u) & (RPC_RING_SIZE - 1u);

        // Execute the RPC handler (or copy msg before releasing the ring slot!)
        msg->result = os_execute_rpc(msg->func_id, msg->args);

        // Store-Release on 'tail' frees the slot for the producer
        store_release(&rx->tail, next_tail);
        tail = next_tail;

        if (msg->is_sync) {
            // Store-Release on 'done' publishes msg->result to the waiting caller
            store_release(&msg->done, 1u);
        } else {
            os_free_async_msg(msg);
        }
    }
}
```
Använd koden med försiktighet.

## 4. Subtle Details for Memory-Ordering Experiments

If you are using this to test and verify memory-ordering sequences, keep these four nuances in mind:
1. Why msg must be executed (or copied) before updating rx->tail:
Once the consumer executes store_release(&rx->tail, next_tail), the producer is legally allowed to reuse that ring slot—and if the producer allocated msg on a stack or pool, you must not touch msg after releasing the slot unless the caller is blocked waiting on msg->done. Executing os_execute_rpc(msg) before advancing rx->tail (or copying msg onto the consumer's local stack first) keeps ownership strictly disjoint.
2. Deadlock prevention on mutual synchronous RPCs:
Because you aren't using hardware interrupts to preempt threads, if Core 0 makes a synchronous RPC to Core 1 at the exact same moment Core 1 makes a synchronous RPC to Core 0, spinning in a tight while (!msg->done) loop without calling rpc_poll() will deadlock both cores. Calling rpc_poll() inside the wait loop guarantees forward progress.
3. Why you can't easily observe reordering on RP2040 hardware alone:
On the RP2040 specifically, the Cortex-M0+ executes instructions strictly in order with no speculative loads and no write buffer that reorders stores on the AHB bus. Therefore, removing a DMB SY on an RP2040 will rarely trigger a hardware memory-reordering bug—instead, compiler instruction reordering (-O2 / -O3) is what will break your code if you omit the "memory" clobber in dmb_sy().
4. Testing with C11 <stdatomic.h>:
If you compile with -std=c11 on arm-none-eabi-gcc targeting cortex-m0plus, GCC natively lowers atomic_load_explicit(..., memory_order_acquire) and atomic_store_explicit(..., memory_order_release) into normal LDR/STR + dmb sy instructions—giving you a clean baseline to compare against your hand-written barrier sequences.

If you're designing specific litmus tests (like Message Passing (MP), Store Buffering (SB), or Dekker/Peterson mutual exclusion across both cores), let me know which memory-ordering pattern you want to stress-test and I can help structure the test harness.

----
> I plan on writing a Armv6-M simulator so I can control interleavings of cores, this should help testing

Writing a custom Armv6-M simulator with controllable core interleavings is one of the best ways to verify lock-free RPCs—and because Armv6-M has only ~56 Thumb instructions, it is surprisingly clean to implement.

To actually catch subtle memory-ordering bugs (rather than just testing sequential interleaving), build your simulator with a per-core store buffer, not just round-robin instruction stepping.

## 1. Why a Per-Core Store Buffer Matters in Your Simulator

If your simulator simply interleaves instruction execution directly against a single shared memory array (Sequential Consistency), missing DMB SY instructions will never fail. Under pure sequential interleaving, every store becomes globally visible the instant it executes.

To reproduce real weakly-ordered memory behavior (like the Message Passing or Store Buffering litmus tests) and catch missing barriers:
* Give each simulated core a FIFO Store Buffer: When Core A executes STR, append (address, value, byte_mask) to Core A's private store buffer instead of writing straight to shared SRAM.
* Store Forwarding on Loads: When Core A executes LDR, check Core A's own store buffer first (newest entry wins) before reading from shared SRAM. Core B, however, cannot see Core A's store buffer until entries drain to SRAM.
* Drain Rules:
	* Normal execution: Your scheduler can randomly choose when to flush the oldest entry from a core's store buffer to SRAM (e.g., 0, 1, or N entries per step).
	* DMB SY / DSB SY: Immediately flushes all pending entries in that core's store buffer to shared SRAM before allowing any subsequent memory instruction to execute.
	* (Optional advanced mode) Allow out-of-order draining to different addresses between barriers to simulate non-FIFO write buffers.

## 2. Core Armv6-M Simulator Design Tips

Armv6-M (Cortex-M0/M0+) is ideal for a custom emulator because of its small surface area:
* Instruction Set: Only 16-bit Thumb instructions plus six 32-bit Thumb-2 instructions (BL, MRS, MSR, DMB, DSB, ISB). You can decode the entire ISA with a 65,536-entry lookup table for 16-bit opcodes.
* Single-Copy Atomicity: Enforce 32-bit word atomicity for aligned LDR/STR and byte/halfword atomicity for LDRB/STRB/LDRH/STRH. You can also add an assertion check that traps if a shared synchronization variable is ever accessed unaligned.
* RP2040 SIO Stubs: Map 0xD0000000 (SIO_CPUID) to return 0 or 1 depending on the active core context so your exact RP2040 bare-metal binary runs unmodified inside the simulator.

## 3. Systematic Interleaving Strategies

Once your simulator supports controllable stepping and store-buffer flushes, three testing modes will uncover almost every concurrency bug:
1. Randomized Fuzzing (PCT / Random Walk): At each step, randomly pick Core 0 step, Core 1 step, or "flush 1 store-buffer entry from Core X". Run 100,000 iterations with a deterministic PRNG seed so any failure is 100% reproducible.
2. Preemption / Context-Switch Injection: Trigger simulated SysTick interrupts right before and right after every DMB SY instruction to test single-core thread preemption racing with cross-core ring buffer updates.
3. Stateless Model Checking (DPOR): For small unit tests (like 2 RPCs in flight), explore all distinct interleavings up to a bounded depth, pruning equivalent paths where cores access disjoint memory addresses.

If you'd like to dive into the simulator implementation, let me know:
* Which language you plan to write the simulator in (e.g., C, Rust, C++, Python)
* Whether you want to load raw ELF/BIN files compiled with arm-none-eabi-gcc

I can share a clean skeleton for the Thumb decoder loop and store-buffer model.


----
> I actual want to make an out-of-order simulator for Armv6-M just for fun

Building an out-of-order (OoO) execution engine for Armv6-M is a fantastic project—because Armv6-M has so few instructions and registers, you get to focus 100% of your energy on classic Tomasulo / ROB microarchitecture (register renaming, reservation stations, speculative branching, and memory disambiguation) without drowning in ISA complexity.

Even though no real Cortex-M0+ is out-of-order, running an OoO Armv6-M core is actually the ultimate stress test for your DMB SY RPC code: it simulates the full Armv6-M architectural weak memory model rather than the mild in-order behavior of the RP2040.

## 1. Why Armv6-M is an Ideal Target for an OoO Engine

* Tiny Architectural Register File: Only R0–R12, SP (banked MSP/PSP), LR, PC, xPSR (flags N, Z, C, V), and PRIMASK. Mapping 17 architectural registers onto, say, 64 physical registers in a Register Alias Table (RAT) is clean and easy to visualize.
* Uniform Flag Semantics: Almost all 16-bit Thumb ALU instructions (ADDS, SUBS, ANDS, LSLS, etc.) unconditionally write NZCV (or NZ), whereas the few high-register variants (ADD Rd, Rm) don't touch flags. Treating NZCV as just another renamed physical register makes out-of-order flag resolution trivial.
* Clean Serialization Boundary: DMB SY, DSB SY, ISB SY, MRS, MSR, and CPSID/CPSIE are rare compared to ALU/memory ops, so you can cleanly model ISB/MSR as pipeline-flushing/serializing instructions while keeping DMB inside the Load/Store Queue.

## 2. Core Pipeline Stages to Build

A classic MIPS R10000 / modern unified-PRF style pipeline works great for Armv6-M:
1. Fetch & Decode: Fetch 16-bit (or 32-bit BL/DMB/MRS/MSR) Thumb instructions, predict branches (even a simple static backward-taken/forward-not-taken predictor is enough to exercise speculative recovery!), and decode into micro-ops (uops).
2. Rename & Dispatch:
	* Map source registers (Rs1, Rs2, NZCV_in) via the Frontend RAT to Physical Registers (P0..P63).
	* Allocate a free destination Physical Register (P_dst) and a Reorder Buffer (ROB) entry.
	* Push the uop into a unified Issue Queue / Reservation Station (and into the Load/Store Queue if it's a memory or DMB instruction).
3. Issue & Execute (Out-of-Order):
	* Any uop whose source physical register ready bits are all 1 can wake up and issue to an ALU, Multiplier, or AGU (Address Generation Unit) out of program order.
	* When an ALU finishes, it writes its result to the Physical Register File (PRF) and broadcasts its P_dst tag on the Common Data Bus (CDB) to wake dependent uops.
4. Commit / Retire (In-Order):
	* At the head of the ROB, once an instruction is marked complete and fault-free, commit it in program order: update the Retirement RAT and free the previous physical register mapped to that architectural register.
	* Branch Misprediction Recovery: Simply copy the Retirement RAT back over the Frontend RAT, flush the ROB and LSQ entries younger than the branch, and redirect PC.

3. Implementing DMB SY in the Load/Store Queue (LSQ)

This is where your RPC memory-ordering tests really come alive. Split the LSQ into a Load Queue (LQ) and Store Queue (SQ):
* Speculative Loads: Loads can execute out of order as soon as their address is computed, snooping older entries in the SQ for store-to-load forwarding and checking shared SRAM for the rest.
* Memory Ordering Violation Check: When an older STR finally computes its address, scan younger completed loads in the LQ. If a younger LDR already read from that same address before the older STR resolved, trigger a memory-order squash (flush from the offending load onward and replay).
* Committed Store Buffer: Stores never modify shared SRAM speculatively. Only after a STR retires at the head of the ROB does it move from the SQ into a Post-Retirement Store Buffer that drains asynchronously to shared SRAM.
* How DMB SY Works in the LSQ:
	* Insert DMB SY into both the LQ and SQ as a fence marker.
	* In the LQ: No load younger than DMB SY may issue until all loads and stores older than DMB SY have completed.
	* In the SQ: No store younger than DMB SY may drain from the Post-Retirement Store Buffer to shared SRAM until all stores older than DMB SY have drained to SRAM.
With this exact rule set, if you remove a single DMB SY from your RPC ring buffer, your OoO simulator will naturally reorder loads past loads or drain head before slots[head]—reproducing real weak-memory bugs on demand!

## 4. Fun Debugging & Visualization Touch

Because you're building this for fun and memory-ordering exploration, consider adding a cycle-by-cycle trace / pipeline diagram logger (printing F D I E C stages per ROB entry, just like gem5's O3PipeView) or a JSON trace dump. Watching two OoO cores speculatively load stale ring-buffer pointers and then seeing DMB SY hold back younger loads until the fence clears is deeply satisfying.

If you want to start prototyping this, let me know:
* Your preferred implementation language (e.g., Rust, C++, C, Zig, or Python)
* Whether you want to start with a single-core OoO pipeline first or jump straight into dual-core shared-memory testing

I can lay out the exact data structures for the ROB, RAT, and Load/Store Queue to get you running quickly.
