<p align="center"><a href="https://docs.kalico.gg"><img align="center" src="docs/logo/kalico-big.png" alt="Kalico Logo"></a></p>

[![Action Status](https://github.com/KalicoCrew/kalico/actions/workflows/ci-build_test.yaml/badge.svg?branch=main)](https://github.com/KalicoCrew/kalico/actions/workflows/ci-build_test.yaml)

# Welcome to the Rested-Kalico Project!

**Rested-Kalico** is a clean-slate, Python-free implementation inspired by [Kalico](https://github.com/KalicoCrew/kalico), built from the ground up in **Rust** for modern CNC and 3D printer control.

## Vision & Architecture

Traditional firmware architectures suffer from interpreter overhead, garbage collection pauses, and non-deterministic scheduling. **Rested-Kalico** eliminates Python from the control path entirely, leveraging Linux kernel real-time capabilities to achieve deterministic, low-jitter motion execution:

- **100% Rust Userspace:** Eliminates Python runtime overhead and legacy C bindings in favor of memory-safe, zero-cost abstractions.
- **CPU Isolation & Affinity:** Designed to pin real-time motion planning and hardware I/O loops to dedicated isolated cores (`isolcpus`, `nohz_full`, `rcu_nocbs`), keeping housekeeping and network workloads separate.
- **`PREEMPT_RT` Ready:** Built to run with real-time scheduling policies (`SCHED_FIFO`) and locked memory (`mlockall`) for deterministic cycle times.
- **Modern Hardware Topology:** Engineered to evolve beyond traditional microcontroller bottlenecks toward deterministic, high-speed hardware interfaces (including FPGA-based peripheral backplanes).

## Project Status

Initially conceived as a direct port from Python to Rust, the project is actively evolving into a standalone, deterministic real-time control engine for CNC and additive manufacturing hardware.
