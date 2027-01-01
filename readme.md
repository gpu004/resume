# FNU Tushar

Brooklyn, New York, United States<br>
[Email](mailto:tushardzig@gmail.com) · [Website](https://dahiya.pages.dev/) · [GitHub](https://github.com/gpu004) · [LinkedIn](https://www.linkedin.com/in/dahiya-tushar/) · [X](https://x.com/gpu004) · Resume PDFs: [General](basic/resume.pdf), [Systems](systems/resume.pdf), [GPU and ML](gpu-ml/resume.pdf)

## Experience

### Instructor (ReproZip and AQuery) and Grader, Advanced Database Systems

**New York University**<br>
*September 2026 - Present · New York, NY*

- Taught graduate students to run and analyze time-series queries in AQuery and q/kdb+ and to reproduce database experiments with ReproZip.
- Reviewed and graded graduate-level database assignments and projects on query performance, indexing strategies, transaction processing, and distributed system implementations.

### Quantitative Developer

**Qdata, Sirius International Holding**<br>
*April 2025 - June 2026 · Abu Dhabi, UAE*

- Built and tested automated trading strategies for dozens of MetaTrader 5 accounts, with multi-leg position management, configurable execution rules, and dashboards for monitoring trades.
- Automated the deployment of 1,000+ concurrent AWS ECS workers using Terraform and connected them to on-premises servers over VPN, keeping restricted data on local infrastructure.
- Optimized SHA-256 CNF generation and SAT solvers in C++11/17, and built distributed worker coordination using CORBA/OmniORB for parallel computation.

### RL Environments (Contract)

**Confidential Fintech Client**<br>
*January 2026 - May 2026 · Abu Dhabi, UAE (Remote)*

- Developed reinforcement-learning environments in Harbor for training and evaluating OpenAI and Anthropic models, including the task definitions, reward functions, and evaluation pipelines.
- Built end-to-end marketplaces for a fintech platform for financializing and trading real-world assets.

### Backend and Data Engineer

**Zator**<br>
*December 2024 - March 2025*

- Developed data streaming pipelines in Go and Rust to ingest JSON and Protobuf data from APIs and Solana RPC.
- Built Kafka streaming workflows with custom producers and consumers to filter and process data in real time.

### Young Research Fellow

**iHub-Data, IIIT Hyderabad**<br>
*July 2024 - November 2024*

- Built a real-time IoT system to collect sensor data with MQTT, Fastify, and SQLite and display machine learning results in interactive visualizations.
- Researched and implemented on-device ML inference in React Native using a custom ML Kit wrapper, react-native-fast-tflite for TensorFlow Lite, and onnx-runtime-react-native for ONNX.

## Education

### New York University

Master of Science in Computer Science<br>
*September 2026 - May 2028*

### National Institute of Engineering, Mysore

Bachelor of Engineering in Information Science and Engineering<br>
*January 2021 - August 2024*

## Projects

### [openchaos](https://github.com/gpu004/openchaos)

- Built a Rust library that tests tokio services on a simulated network and disk, injecting crashes, network cuts, and message delays, then removing the faults a failure does not need.
- Reproduced a known log-divergence bug in openraft 0.10.0-alpha.37 on a three-node cluster; across 40 searches, it took a median of 27 simulated runs to find.

### [turbo](https://github.com/gpu004/turbo)

- Built a distributed job queue in TypeScript and Effect that stores each queue in Cloudflare R2, with one Durable Object broker per queue batching concurrent requests into conditional writes.
- Implemented at-least-once execution with expiring leases, fencing tokens, and idempotent pushes, and model-checked the commit protocol in TLA+.

### [GPU Napkin Math](https://github.com/gpu004/napkin-math-gpu)

- Built a Rust CLI for GPU roofline estimates and LLM prefill/decode analysis, modeling FLOPs, HBM traffic, KV-cache capacity, transfer latency, and multi-GPU memory fit.
- Added GPU cost modeling with utilization, startup and idle time, billing increments, and dated cloud prices to compare workload cost and tokens per dollar.
- Built Rust/CUDA microbenchmarks on Modal for A100, H100, B200, and B300; measured 1.42 PFLOP/s dense BF16 GEMM and 6.49 TB/s HBM copy bandwidth on B300, with correctness checks and separate vendor ceilings.

### [VLIW/SIMD Kernel Optimization](https://github.com/gpu004/original_performance_takehome)

- Optimized Anthropic's simulated tree-traversal kernel from 147,734 to 2,910 cycles, a 50.8x speedup, using eight SIMD streams, register-resident state, software pipelining, and fused multiply-add instructions.
- Verified output correctness against the unchanged upstream frozen simulator and documented optimization steps and remaining gather-load bottlenecks.

### [OCaml Ledger State Machine](https://github.com/gpu004/6666)

- Rewrote TigerBeetle's ledger state machine in OCaml as an experiment, covering accounts, transfers, linked rollback, and queries, with equivalence scenarios and QCheck property tests.

### [benchpress](https://github.com/gpu004/benchpress)

- Built a Python harness that times cloud sandboxes from launch to a checksum-verified result; a pilot on Tesser, Modal, and E2B verified all 84 workload commands.

### [Monkey Interpreter](https://github.com/gpu004/automatic-disco)

- Built a tree-walking interpreter in Go with no external dependencies, supporting integers, booleans, functions, closures, conditionals, and lexical scoping.
