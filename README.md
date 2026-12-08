<div align="center">

[![GSoC write-up](https://img.shields.io/badge/GSoC_2026-Write--up-1f6feb?style=for-the-badge&logo=google&logoColor=white)](https://github.com/ML4SCI/SPINN) [![SkyPrint](https://img.shields.io/badge/SkyPrint-Live_site-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://www.skyprint.photo/)

</div>

---

# George Liao

Hey! My name is George and I’m a student at Brown (from NZ). I’m into ML systems, cloud, storage etc. and basically trying to figure out where the time/memory goes. Last summer I did GSoC (ML4SCI) and worked on some of the data systems for the LZ dark matter experiment here at Brown.

All of these have really started out as something that I wanted to know, hence why I’ve written them up below.
---

## Systems and performance

### [TraceLens: per-process syscall and CPU-wait latency with eBPF](https://github.com/georgezliao/eBPF-Agent)
I wanted to know what the process was really waiting on when it got slow. TraceLens gives per process latency histograms in the kernel and could tell the difference between a slow service, packet loss and a busy disk. In the demo the only thing that moved the stores fsync p99 (from 4.2ms to 33.6ms) was the busy disk.

### [Java limit order book and tail-latency harness](https://github.com/georgezliao/Java-Trading-Engine)
For learning about what causes tail latency in a trading system I had each variant change something on the “hot” path (allocation, book structure, thread hand-off, wait strategy etc) but all had to give the same result (output hash). Some got down to sub-microseconds for p99. The findings document talks about those things which did not make any difference.

### [Fused CUDA kernels for higher-order autodiff](https://github.com/georgezliao/Expanded-GPU-Optimization)
Some variants get down to sub-microsecond p99. The findings doc does cover the things that don’t seem to help.

The PINN stuff made me wonder if the second derivatives really had to be so expensive. I wrote a ‘fused’ CUDA kernel for the Laplacian of a fixed tanh MLP. This is 0.131ms vs 2.109ms with eager autograd at 16k points – but only works for that particular arch.

### [Extent-map defrag in a log-structured disk](https://github.com/georgezliao/small-LSVD-experiment)
In a log structured virtual disk every small overwrite causes the map saying where each block lives to be split up – I wanted to see how bad this got & what defrag actually bought back. So I wrote a simulator which sweeps through fragmentation and looks at the map memory and how many requests a read becomes. A 1MiB read goes from ~1 to ~255 when the volume is fully fragmented. Striping/queue depth hides most of the latency but not the requests.

## ML and scientific computing

### [SPINN: ion-trap electrode optimization (GSoC 2026)](https://github.com/ML4SCI/SPINN)
We are trying to harness the power of PINNs to re-design the electrodes on a Paul Trap. The end result was a factor 16.2 reduction in the field non-linearity compared to an optimised circular reference.

### [Gravitational lensing PINNs](https://github.com/georgezliao/Gravitational-Lensing-PINNs)
Do physics-informed losses help reconstruct a lens's mass from noisy data? In my setup, mostly not. A plain Laplacian regularizer beat both the PINN and the baseline across most of the noise sweep, and the write-up goes into why.

### [Transform-based PINN for a fractional Burgers equation](https://github.com/georgezliao/Fractional-Burgers-Equation-PINN)
The PINN trains on the linear heat equation and then a Cole-Hopf transformation is done to get the Burgers solution. There is one drawback – an error of 1.2% in the heat equation results in an error of 8.5 to 13% in the Burgers equation.

### [HerdLab: LLM-style alpha crowding](https://github.com/georgezliao/llm-trading-crowding)
With more people using this kind of model for quant research I wanted to know if an outsider could see crowding just from looking at the numbers. HerdLab has traders compete against each other and see if someone watching the price/volume can tell when there is going to be a sell-off. This is an un-calibrated synthetic simulation so doesn’t say anything about real markets.

### [RL Robot Tetris](https://github.com/georgezliao/rl-robot-tetris)
I am bad at tetris, so I am training a robot to do it for me. Can an agent learn from rendered pixels as well as one that has the actual board information fed into it? This is still a work in progress but the architecture doc states what parts are placeholder.


## Other stuff

- [SkyPrint](https://www.skyprint.photo/) ([code](https://github.com/georgezliao/SkyPrint2)): shows the climate impact of a flight, including contrails, using contrail modeling and flight data APIs.
- [CSCI 2470 work](https://github.com/georgezliao/CSCI2470-Work) and [Deep-ML](https://github.com/georgezliao/deep-ml): my deep learning coursework, plus Deep-ML practice problems I solved by hand.
- [AMDUG website](https://github.com/georgezliao/amdug-website): the site for Brown's Applied Math undergrad group.

## Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>
