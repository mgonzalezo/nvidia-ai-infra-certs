# NCA-AIIO Study Guide

Complete study guide for the **NVIDIA Certified Associate: AI Infrastructure and Operations (NCA-AIIO)** exam.

---

## Exam Overview

| Detail | Value |
|--------|-------|
| **Questions** | 50 |
| **Duration** | 60 minutes |
| **Passing Score** | Not publicly disclosed |
| **Cost** | $125 USD |
| **Format** | Online, remotely proctored |
| **Validity** | 2 years from issuance |
| **Prerequisites** | Basic understanding of data center infrastructure |
| **Question Types** | Multiple choice (single answer), multiple select, scenario-based |

---

## Domain 1: AI, Machine Learning, and Deep Learning Fundamentals

### Key Distinctions

| Concept | Definition |
|---------|-----------|
| **Artificial Intelligence** | Broad field encompassing any system that mimics human intelligence |
| **Machine Learning** | Subset of AI: systems that learn patterns from data without explicit programming |
| **Deep Learning** | Subset of ML: uses multi-layer neural networks to learn hierarchical representations |

### Training vs Inference

| Aspect | Training | Inference |
|--------|----------|-----------|
| Goal | Learn model parameters from data | Generate predictions from trained model |
| Compute | High throughput, large batch sizes | Low latency, real-time response |
| Duration | Hours to weeks | Milliseconds per request |
| GPU requirement | Multiple GPUs, multi-node | Single GPU or MIG partition |
| Network requirement | High bandwidth (gradient sync) | Low latency |
| Scaling | Multi-node architecture (model too large for single GPU) | Horizontal scaling for throughput |

### Frameworks

- **TensorFlow**: Google's framework for production ML
- **PyTorch**: Meta's framework, dominant in research
- **JAX**: Google's numerical computing library, growing in research
- **TensorRT**: NVIDIA inference optimizer (not a training framework)
- **RAPIDS**: NVIDIA GPU-accelerated data science (pandas/scikit-learn alternatives)
- **NVIDIA NeMo**: Framework for building and training large language models
- **NVIDIA NIMs**: Pre-packaged models with dependencies for fast, simple deployment
- **NVIDIA Merlin**: Recommender systems framework

### Key Architecture

- **Transformer model**: Foundation for Large Language Models (LLMs), uses self-attention mechanisms (BERT, GPT)

---

## Domain 2: GPU Architecture

### GPU vs CPU

| Feature | GPU | CPU |
|---------|-----|-----|
| Cores | Thousands (simple, parallel) | Few (complex, sequential) |
| Best for | Parallel computation (matrix ops, training) | Serial tasks, complex logic |
| Memory | HBM (High Bandwidth Memory) | DDR |
| Throughput | High | Lower (for parallel tasks) |

### GPU Core Types

| Core Type | Purpose |
|-----------|---------|
| **CUDA Cores** | General-purpose parallel computing |
| **Tensor Cores** | Matrix multiply-accumulate for AI training/inference (much faster than CUDA cores for this) |
| **RT Cores** | Ray tracing (realistic lighting simulation) |

### GPU Generations

| Architecture | Generation | Key Feature |
|-------------|-----------|-------------|
| Ampere | A100 | MIG (up to 7 instances), NVLink 3.0, 3rd-gen Tensor Cores |
| Hopper | H100 | Transformer Engine, NVLink 4.0, 4th-gen Tensor Cores |
| Blackwell | B100/B200/GB200 | NVLink 5.0, 5th-gen Tensor Cores, NVLink Switch |

### Memory Hierarchy

- **HBM** (High Bandwidth Memory): On-package GPU memory, highest bandwidth
- **VRAM**: Video RAM, the total addressable GPU memory
- **L2 Cache**: On-chip, shared across all SMs
- **Shared Memory**: Per-SM, programmer-managed

### Multi-GPU Communication

| Technology | Scope | Bandwidth |
|-----------|-------|-----------|
| **NVLink** | GPU-to-GPU within a node | 600--1800 GB/s (generation-dependent) |
| **NVSwitch** | All-to-all GPU connectivity within a node | Full bisection bandwidth |
| **PCIe** | GPU to CPU, fallback GPU-to-GPU | 32--64 GB/s |
| **InfiniBand** | Node-to-node | 200--400 Gbps (HDR/NDR) |

---

## Domain 3: NVIDIA Software Stack

### Core Components

| Component | Purpose |
|-----------|---------|
| **NVIDIA Driver** | GPU kernel driver, interfaces GPU hardware with OS |
| **CUDA Toolkit** | Parallel programming platform for GPU compute (C++/Python extensions) |
| **NVIDIA AI Enterprise** | Enterprise software suite with licensing, support, certified containers |
| **Container Toolkit** | Enables GPU access from containers (Docker, Podman, containerd, CRI-O) |
| **DCGM** | Data Center GPU Manager: monitor GPU health, performance, and power |
| **CUDA** | Platform enabling parallel programming in C++/Python |

### GPU Operator (Kubernetes)

Automates deployment of all NVIDIA components on Kubernetes:
- GPU drivers (containerized)
- Container Toolkit
- Device plugin (exposes GPUs as Kubernetes resources)
- DCGM (monitoring)

Two key components included: **GPU Drivers** and **DCGM**.

### DGX OS

Built on **Ubuntu LTS**.

---

## Domain 4: Infrastructure and Operations

### Data Center Constraints

The three main constraints in high-density GPU data centers:

1. **Power** -- GPU servers draw significant wattage (10--20 kW per node)
2. **Cooling** -- Heat removal is critical; hot/cold aisle containment required
3. **Physical Space** -- Rack density, cable management

### PUE (Power Usage Effectiveness)

- PUE = Total Facility Power / IT Equipment Power
- Ideal value: **1.2** (indicates high efficiency)
- PUE of 1.0 = perfect (all power goes to IT equipment, impossible in practice)

### Network Architecture

| Technology | Use Case | Key Feature |
|-----------|----------|-------------|
| **InfiniBand** | AI cluster compute fabric | Low latency (microsecond-scale), high bandwidth, RDMA |
| **Ethernet** | General networking, management | Ubiquitous, lower cost |

Three key features of InfiniBand: **Low Latency, High Bandwidth, CPU Offloads**.

### Network Fabrics in an AI Cluster

Typically **4 distinct network fabrics**:
1. Compute (InfiniBand/RoCE) -- GPU-to-GPU traffic
2. Storage -- Data access to parallel file systems
3. In-band Management -- OS-level management traffic
4. Out-of-Band Management -- BMC/IPMI, independent of OS

### RDMA and GPUDirect

| Technology | Purpose |
|-----------|---------|
| **RDMA** | Direct memory access between nodes, bypassing CPU/OS |
| **GPUDirect RDMA** | Direct data transfer between GPU and network (bypassing CPU/OS) |
| **GPUDirect Storage** | Direct data transfer between GPU and storage (bypassing CPU) |

RDMA key advantage: Hardware offloading on network adapters reduces CPU utilization.

### DGX Hardware

| Fact | DGX A100 | DGX H100 |
|------|----------|----------|
| ConnectX-6 VPI cards | 8 | -- |
| ConnectX-7 cards | -- | 8 |
| 1 GbE in-band ports | 0 | 0 |
| 1 GbE OOB (BMC) ports | 1 | 1 |

**Important**: DGX systems have **0** 1 GbE in-band network connections. The 1 GbE port is for Out-of-Band (BMC) management only.

### Out-of-Band Management

Managing devices independently of the production network. Provides access even when the host OS is unresponsive.

### On-Premises vs Cloud

| Factor | On-Premises | Cloud |
|--------|------------|-------|
| Cost model | CapEx (upfront investment) | OpEx (pay-as-you-go) |
| Key advantage | Data security and sovereignty | Lower barrier to entry |
| Scaling | Fixed capacity | Elastic |
| Demand spikes | Limited by hardware | Use **Hybrid Cloud** model |

Performance can vary across cloud providers with identical instances due to provider-specific optimizations and software stack variations.

---

## Domain 5: Virtualization and Multi-Tenancy

### GPU Virtualization Technologies

| Technology | Purpose |
|-----------|---------|
| **NVIDIA vGPU** | Virtual GPU technology for multi-tenant virtualization |
| **MIG** (Multi-Instance GPU) | Hardware partitioning into isolated instances (up to 7 on H100) |
| **GPU Passthrough** | Dedicating an entire physical GPU to a single VM |

**Best for multi-tenant GPU virtualization**: NVIDIA vGPU Technology.

### MIG (Multi-Instance GPU)

- Maximum instances on H100: **7**
- Each instance has dedicated compute, memory, and cache
- Hardware-level isolation (not software-based)
- Use case: Multi-tenant inference, development environments

### Container Orchestration

- **Kubernetes**: Standard container orchestration for AI clusters
- Key features: Advanced scheduling capabilities, load balancing
- GPU workloads in Kubernetes: Use GPU Operator with dynamic scheduling
- **Containers** ensure consistent application execution environments

---

## Domain 6: Cluster Management and Scheduling

### Job Scheduling

| Scheduler | Context |
|-----------|---------|
| **Slurm** | Traditional HPC job scheduler, assists with resource allocation |
| **Kubernetes** | Container orchestration with GPU scheduling |
| **Run:AI** | GPU workload management platform |

A job scheduler is important in resource-constrained clusters because it **efficiently allocates resources and optimizes execution**.

### Monitoring

| Tool | Purpose |
|------|---------|
| **DCGM** | Enterprise-scale GPU monitoring (health, performance, power) |
| **nvidia-smi** | Individual GPU status and utilization |
| **GPU Operator** | Kubernetes-based dynamic GPU scheduling |

- GPU utilization: **Percentage of time the GPU is actively processing data**
- Identify underutilized GPUs: Check **GPU Core Utilization** metric
- Identify resource contention in multi-tenant clusters: Check **GPU Utilization Across Jobs**
- Optimize GPU utilization: Use **NVIDIA MIG** to partition GPUs
- Balance uneven workload utilization: Use **GPU Operator with Kubernetes** for dynamic scheduling

### Base Command Manager

NVIDIA's tool for enterprise-scale AI infrastructure management.

---

## Domain 7: Industry Use Cases

| Industry | AI Application |
|----------|---------------|
| Healthcare | Medical imaging, drug discovery |
| Financial Services | Fraud detection, algorithmic trading |
| Autonomous Vehicles | Perception, planning, simulation |
| Manufacturing | Predictive maintenance |
| NLP | Chatbots, translation |
| Computer Vision | Object detection, segmentation |

### Infrastructure Mapping

| Use Case | Recommended GPU |
|----------|----------------|
| Training self-driving car networks | NVIDIA H100 |
| Real-time collaboration/rendering | NVIDIA Certified Server with RTX GPUs |
| Inference with latency spikes (fraud detection) | Implement Model Parallelism |

### DPU (Data Processing Unit)

**Purpose**: Offload, accelerate, and isolate infrastructure workloads (Network/Security/Storage) from the host CPU.

---

## Key Distinctions to Memorize

| Question Pattern | Answer |
|-----------------|--------|
| What checks GPU utilization on DGX? | `nvidia-smi` |
| What is enterprise-scale GPU monitoring? | NVIDIA DCGM |
| What identifies GPU utilization imbalances? | NVIDIA DCGM |
| What enables multi-GPU training distribution? | CUDA (supported by NCCL) |
| What enables GPU access in containers? | NVIDIA Container Toolkit |
| What enables GPU access to storage without CPU? | GPUDirect Storage |
| What is the critical network factor for distributed training? | InfiniBand with RDMA |
| What is the standard container orchestration for AI? | Kubernetes |
| Training vs inference architecture difference? | Training = Throughput. Inference = Low Latency |
| Network architecture: training vs inference? | Training = High Bandwidth. Inference = Low Latency |
| What drove AI adoption? | High-powered GPUs + large amounts of data |

---

## Study Resources

| Resource | URL |
|----------|-----|
| Official Coursera Course | https://www.coursera.org/learn/ai-infrastructure-operations-fundamentals |
| Certification Portal | https://www.nvidia.com/en-us/learn/certification/ai-infrastructure-operations-associate/ |
| CUDA Toolkit Docs | https://docs.nvidia.com/cuda/ |
| Container Toolkit Docs | https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/ |
| AI Enterprise Docs | https://docs.nvidia.com/ai-enterprise/ |
| DC Lab Sim (Hands-On) | https://www.dclabsim.com/ |
| Anki Flashcard Deck | [`anki/NCA-AIIO-prep.apkg`](anki/NCA-AIIO-prep.apkg) |
