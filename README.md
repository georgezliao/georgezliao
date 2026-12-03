<div align="center">

[![GSoC write-up](https://img.shields.io/badge/GSoC_2026-Write--up-1f6feb?style=for-the-badge&logo=google&logoColor=white)](https://github.com/ML4SCI/SPINN) [![SkyPrint](https://img.shields.io/badge/SkyPrint-Live_site-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://www.skyprint.photo/)

</div>

---

# George Liao

Hi! I'm George, a student at Brown from New Zealand. I'm mostly into ML systems, cloud, and storage, and basically figuring out where the time and memory actually go. Last summer I did Google Summer of Code with ML4SCI and worked on data systems for the LZ dark matter experiment at Brown.

Most of these started as a question I wanted answered, so that's how I've written them up below.

---

## Systems and performance

### [Extent-map defrag in a log-structured disk](https://github.com/georgezliao/small-LSVD-experiment)
In a log-structured virtual disk, every small overwrite splits the map that says where each block lives, so I wanted to see how bad that gets and what defrag actually buys back. I built a simulator that sweeps fragmentation and measures map memory and how many requests a read turns into. A 1 MiB read goes from about 1 request to about 255 when the volume is fully fragmented, and striping and queue depth hide most of that latency but not the extra requests.

### [TraceLens: per-process syscall and CPU-wait latency with eBPF](https://github.com/georgezliao/eBPF-Agent)
I wanted to know what a process is actually waiting on when it gets slow. TraceLens keeps per-process latency histograms in the kernel and can tell a slow service, packet loss, and a busy disk apart. In the demo, only the busy disk moves the store's fsync p99, from 4.2 ms to 33.6 ms.

### [Java limit order book and tail-latency harness](https://github.com/georgezliao/Java-Trading-Engine)
I wanted to learn what drives tail latency in a trading system, so each variant changes one thing on the hot path (allocation, book structure, thread handoff, wait strategy) and has to produce the same output hash as the baseline. Some variants get down to sub-microsecond p99, and the findings doc covers the changes that didn't help too.

### [Fused CUDA kernels for higher-order autodiff](https://github.com/georgezliao/Expanded-GPU-Optimization)
My PINN work made me curious whether second derivatives had to be so expensive. So I wrote a fused CUDA kernel for the Laplacian of a fixed tanh MLP. At 16K points the residual takes 0.131 ms vs 2.109 ms with eager autograd, but it only works for that one architecture.

## ML and scientific computing

### [SPINN: ion-trap electrode optimization (GSoC 2026)](https://github.com/ML4SCI/SPINN)
I tried to get a PINN to redesign the electrodes of a Paul trap. The first optimizer kept finding ways to improve its own score without improving the physics, so a lot of the summer went into figuring out what a trustworthy check looks like. The final shape cut field nonlinearity by 16.2x vs an optimized circular reference.

### [Gravitational lensing PINNs](https://github.com/georgezliao/Gravitational-Lensing-PINNs)
Do physics-informed losses help reconstruct a lens's mass from noisy data? In my setup, mostly not. A plain Laplacian regularizer beat both the PINN and the baseline across most of the noise sweep, and the write-up goes into why.

### [Transform-based PINN for a fractional Burgers equation](https://github.com/georgezliao/Fractional-Burgers-Equation-PINN)
Instead of training on the nonlinear fractional equation directly, the PINN learns the linear heat equation and a Cole-Hopf transform turns it back into the Burgers solution. One catch: 1.2% error in the heat solution becomes 8.5 to 13% after the transform.

### [HerdLab: LLM-style alpha crowding](https://github.com/georgezliao/llm-trading-crowding)
More people are using similar models for quant research, so I wanted to see whether an outsider could spot crowding from public data alone. HerdLab simulates competing trading agents and tests whether an observer can predict synchronized selling from prices and volume. It's an uncalibrated synthetic sim, so it says nothing about real markets.

### [RL Robot Tetris](https://github.com/georgezliao/rl-robot-tetris)
I'm bad at Tetris so I'm training a robot to do it for me. The real question is whether an agent learning from rendered pixels can keep up with one that gets engineered board features. Still in progress, and the architecture doc says which parts are placeholders.

### [Chicken Coop seeding (CSCI 2470)](https://github.com/georgezliao/chicken-coop/tree/add-seed-option)
For a class adaptation of a dominance-hierarchy RL paper, I needed reproducible runs, so I added a `--seed` option. It turned out episode pairings were still drawing from the OS, so two runs with the same seed differed from generation 0 until I fixed that.

## Other stuff

- [SkyPrint](https://www.skyprint.photo/) ([code](https://github.com/georgezliao/SkyPrint2)): shows the climate impact of a flight, including contrails, using contrail modeling and flight data APIs.
- [CSCI 2470 work](https://github.com/georgezliao/CSCI2470-Work) and [Deep-ML](https://github.com/georgezliao/deep-ml): my deep learning coursework, plus Deep-ML practice problems I solved by hand.
- [AMDUG website](https://github.com/georgezliao/amdug-website): the site for Brown's Applied Math undergrad group.

## Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>
