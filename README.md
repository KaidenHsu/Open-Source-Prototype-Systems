# Open Source Prototype Systems

In this course, a prototype system is built in stages, from a simple processor core to a multicore system with shared memory. As resources are shared across cores, the focus shifts to cache coherence and synchronization. Workload behavior is then analyzed to determine where specialized hardware can improve performance and efficiency. Together, these stages illustrate what goes into building a robust, performant host-prototype system.

## CPU Core Pipeline and Memory Subsystem

| Assignment | Description |
| --- | :--- |
| [Project 1][1-1] | RV32I Single-Cycle Baseline Processor |
| [Week 3 Lab][2-1] | RV32I Smoke Test and Linker Script |
| [Project 2-1][1-2] | RV32I Five-Stage Pipelined Processor with Cache Subsystem |
| [Week 6 Lab][2-2] | Cache Behavior Traces: 3C Model, Locality, and Write Reuse |

## Multicore Cache Coherence and Synchronization

| Assignment | Description |
| --- | :--- |
| [Week 10 Lab][2-3] | Debugging a Broken Snooping Invalidation Interface |
| [Week 11 Lab 1][2-4] | Dual-Core Cache Coherence Prototype System Stabilization |
| [Week 11 Lab 2][2-5] | Producer-Consumer: Dual-CPU pthread Synchronization via Release-Acquire Atomics |
| [Project 2-2][1-3] | Histogram Binning: Control Flow Reduction and Privatization |
| [Project 3][1-4] | Histogram Binning: Data Layouts on a Dual-Core MSI-Coherent Processor |

## Workload Characterization and Optimization

| Assignment | Description |
| --- | :--- |
| [Week 12 Lab][2-6] | Histogram Binning: Evaluating Custom Instructions across Input Distributions and Cache Sizes |
| [Week 13 Lab][2-7] | McPAT Energy Analysis: Cache Size and Frequency Sensitivity across Workloads |

## Accelerator Design, Security, and Bus Arbitration

| Assignment | Description |
| --- | :--- |
| [Project 4][1-5] | 2D Convolution Acceleration and Gem5 Custom Instruction Simulation |
| [Week 14 Lab][2-8] | Timing Side-Channel Security: Early-Exit Leakage in a Token Comparator |
| [Week 15 Lab][2-9] | Fair-Shared Accelerator Arbitration: Round-Robin and Aging |

[1-1]: projects/project1/
[1-2]: projects/project2_1/
[1-3]: projects/project2_2/
[1-4]: projects/project3/
[1-5]: projects/project4/
[2-1]: labs/w03/
[2-2]: labs/w06/
[2-3]: labs/w10/
[2-4]: labs/w11_1/
[2-5]: labs/w11_2/
[2-6]: labs/w12/
[2-7]: labs/w13/
[2-8]: labs/w14/
[2-9]: labs/w15/

<p align="center"><img src="images/RISCV.png" alt="RISCV" /></p>
