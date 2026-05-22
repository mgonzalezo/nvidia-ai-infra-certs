# NCP-AII Study Guide

Complete study guide for the **NVIDIA Certified Professional: AI Infrastructure (NCP-AII)** exam.

---

## Exam Overview

| Detail | Value |
|--------|-------|
| **Questions** | 70--75 |
| **Duration** | 120 minutes |
| **Passing Score** | 70% (straight percentage, no scaled scoring) |
| **Cost** | $400 USD |
| **Format** | Online, remotely proctored |
| **Language** | English only |
| **Validity** | 2 years from issuance |
| **Prerequisites** | 2--3 years data center experience with NVIDIA hardware |

---

## Domain 1: Cluster Test and Verification (33%)

This is the single largest domain. Expect approximately 24 questions on testing tools, validation workflows, and interpreting benchmark results.

### Key Tools

| Tool | Purpose | Key Command |
|------|---------|-------------|
| HPL | GPU compute stress test (TFLOPS) | Run on full cluster, compare against expected peak |
| NCCL-Tests | Multi-GPU/multi-node communication | `all_reduce_perf`, `all_gather_perf` |
| DCGM | GPU health monitoring and diagnostics | `dcgmi diag -r 3` (Level 3 = full diagnostic) |
| nvidia-smi | GPU status, utilization, ECC, temperature | `nvidia-smi -q`, `nvidia-smi topo -m` |
| NVSM | DGX system-level fleet management | `nvsm show health` |
| ClusterKit | Automated node health assessments | Multi-faceted cluster readiness verification |
| Field Diagnostics | Deep hardware validation | Run when XID errors suggest potential HW fault |
| fio | Storage I/O benchmarking | Sequential/random read/write throughput |

### Cluster Validation Sequence (Bottom-Up)

This order is critical for the exam. Each layer confirms the foundation for the next:

1. **Single-GPU health check** -- `nvidia-smi`, `dcgmi diag -r 1`
2. **Intra-node NVLink validation** -- `nvidia-smi topo -m` (should show "NV", not "SYS")
3. **Inter-node NCCL tests** -- `all_reduce_perf` across all nodes
4. **HPL benchmark** -- Verify expected TFLOPS for the configuration
5. **Burn-in test** -- NeMo or NCCL sustained workload for hours/days

### NCCL Bandwidth Interpretation

- **busbw** (bus bandwidth) is the correct metric for comparison. Formula for all_reduce: `busbw = algbw * 2(N-1)/N`
- Normal intra-node bandwidth + degraded inter-node bandwidth = InfiniBand fabric issue
- Normal bandwidth on 15 of 16 nodes = check the HCA/cable on the underperforming node
- Gradually decreasing TFLOPS during HPL = thermal throttling

### DCGM Diagnostic Levels

| Level | Scope | Duration | Use Case |
|-------|-------|----------|----------|
| `-r 1` | Quick deployment check | Seconds | Pre-flight before launching jobs |
| `-r 2` | Memory stress, PCIe bandwidth | Minutes | Post-maintenance validation |
| `-r 3` | Extended stress, prolonged memory/compute exercises | Extended | Initial bring-up, suspected HW failure |

### Verification Checklist

- Firmware versions match expected baseline across all nodes
- All GPUs visible and healthy (`nvidia-smi`)
- NVLink/NVSwitch topology correct (`nvidia-smi topo -m`)
- PCIe link width/speed at expected values (x16, Gen4/Gen5)
- ECC enabled, no uncorrectable errors
- GPU memory fully available (no excessive retired pages)
- NCCL bandwidth meets expected thresholds
- HPL achieves expected TFLOPS
- Storage I/O throughput validated (`fio`)
- Thermal readings within operating range

### InfiniBand Verification

- `ibstat`: HCA port state (Active/Down), link rate (HDR/NDR)
- `perfquery`: Port error counters (symbol errors, link downed events)
- `mlxlink -d <dev> -c -e`: BER (Bit Error Rate) cable signal quality test
- Qualified transceiver list: Unqualified transceivers can cause signal integrity issues even if they physically fit
- `ib_write_lat`: Lowest achievable latency (RDMA write bypasses remote CPU)

### East-West vs North-South Traffic

- **East-West**: GPU-to-GPU traffic within the compute fabric (NVLink, InfiniBand)
- **North-South**: Traffic between the cluster and external networks/storage

---

## Domain 2: System and Server Bring-Up (31%)

Expect approximately 22 questions on deployment sequences, hardware platforms, firmware management, and infrastructure setup.

### Bring-Up Sequence

1. **Physical Layer** -- Rack, power, cooling, cable routing verification
2. **BMC/OOB Configuration** -- Redfish/IPMI, dedicated management VLAN
3. **Firmware Updates** -- GPU, NVSwitch, NIC, BMC aligned to release matrix
4. **OS Installation** -- Typically Ubuntu/RHEL, kernel version compatibility
5. **Driver Stack** -- NVIDIA driver > CUDA Toolkit > Fabric Manager > DCGM > Container Toolkit
6. **Validation** -- `nvidia-smi`, DCGM health checks, topology verification

### Software Stack Installation Order

The installation follows dependency order:

```
OS (Ubuntu/RHEL)
    |
    v
GPU Kernel Driver
    |
    v
CUDA Toolkit (depends on driver)
    |
    v
Fabric Manager (depends on driver, required for NVSwitch systems)
    |
    v
DCGM (depends on driver)
    |
    v
Container Toolkit (depends on driver + container runtime)
```

### Fabric Manager

- Coordinates NVSwitch initialization for GPU-to-GPU NVLink communication
- Required on all systems with NVSwitch (DGX, HGX)
- If not running: `nvidia-smi topo -m` shows "SYS" instead of "NV" for all GPU pairs
- Start and enable: `systemctl enable --now nvidia-fabricmanager`
- Logs: `journalctl -u nvidia-fabricmanager`
- "NVSwitch device not found" = firmware/Fabric Manager version mismatch

### Hardware Platforms

| Platform | GPUs | NVLink | Use Case |
|----------|------|--------|----------|
| DGX A100 | 8x A100 | NVLink 3.0 (600 GB/s) | Training/Inference |
| DGX H100 | 8x H100 | NVLink 4.0 (900 GB/s) | Large-scale training |
| DGX B200 | 8x B200 | NVLink 5.0 | Next-gen training |
| DGX GB200 NVL72 | 72x Blackwell | NVLink 5.0 + NVLink Switch | Massive-scale training |
| HGX | OEM configurations | Varies | Flexible deployments |

### NVLink Switch System (GB200 NVL72)

External switch extending NVLink connectivity across multiple compute trays at rack scale. Connects all 72 GPUs with NVLink 5.0 bandwidth, eliminating InfiniBand within the rack.

### Firmware Management

- All components (GPU VBIOS, NVSwitch, BMC, NIC/DPU) must be at compatible versions per NVIDIA's compatibility matrix
- Update sequence: all components per matrix > reboot > verify with `nvsm show components` > validate health
- Mismatched firmware can cause boot failures, NVLink issues, or silent data corruption
- BMC firmware update order: BMC > SBIOS > OS Drivers/NICs

### BMC/Out-of-Band Management

- **Redfish**: Modern RESTful API (JSON + TLS), role-based access control
- **IPMI**: Legacy binary protocol with known security limitations
- BMCs must be on a dedicated, isolated management VLAN
- Never connect BMCs to the public internet
- CATERR (Catastrophic Error) in BMC SEL = CPU hardware failure (IERR or Machine Check Exception)

### Physical Infrastructure

- DGX H100: Air-cooled, front-to-back airflow, hot/cold aisle separation
- DGX GB200 NVL72: Liquid-cooled (chilled water connections)
- N+1 power redundancy: N PSUs required + 1 hot spare
- Fat-tree InfiniBand topology: Full bisection bandwidth, non-blocking

### Key System Configuration

- **Persistence mode** (`nvidia-smi -pm 1`): Keeps GPU driver loaded between operations, reduces initialization latency
- **BIOS settings**: Must be standardized across all nodes (NVIDIA recommended baseline)
- **TPM**: Hardware-based security for secure boot, measured boot, cryptographic key storage
- **SR-IOV**: Must be enabled in BIOS for vGPU and hardware-isolated MIG
- **QSA adapter**: QSFP to SFP adapter for connecting different form-factor ports

---

## Domain 3: Control Plane Installation (19%)

Expect approximately 14 questions on cluster management software, container infrastructure, and provisioning.

### Base Command Manager (BCM)

- Cluster lifecycle management: OS provisioning, software deployment, monitoring
- PXE boot-based provisioning: Nodes network-boot from BCM head node
- Golden OS image ensures identical software stacks across all nodes
- HA mode: Primary/secondary head nodes for management plane redundancy

### Container Infrastructure

| Component | Purpose |
|-----------|---------|
| NVIDIA Container Toolkit | GPU access from containers (Docker, containerd, CRI-O, Podman) |
| NGC CLI | Access NVIDIA GPU Cloud containers and models (requires API key) |
| GPU Operator | Automates all NVIDIA components on Kubernetes (driver, toolkit, device plugin, DCGM) |
| Enroot | Unprivileged container runtime for HPC |
| Pyxis | Slurm SPANK plugin enabling `srun --container-image` |

### GPU Access in Containers

```bash
# All GPUs
docker run --rm --gpus all nvidia/cuda:12.1-base nvidia-smi

# Specific GPUs (0 and 2)
docker run --rm --gpus '"device=0,2"' nvidia/cuda:12.1-base nvidia-smi
```

End-to-end verification: Running `nvidia-smi` inside a container with `--gpus all` proves GPU device access, driver/library injection, and runtime integration all work.

### Slurm GPU Scheduling

- GPU resources defined in `gres.conf` (GRES = Generic RESource)
- Container-native jobs via Enroot + Pyxis
- `srun --container-image=nvcr.io/nvidia/pytorch:latest ./train.py`

### DOCA SDK

- Software framework for BlueField DPU data path programming
- APIs for networking (OVS offload), storage (NVMe-oF, virtio-blk), security (IPsec, firewall)

### Storage

- **GPU Direct Storage (GDS)**: Direct DMA between NVMe storage and GPU memory, bypassing CPU
- Parallel file systems: Lustre, GPFS, WekaFS on NVMe backends
- Reduces checkpoint load times and training data pipeline latency

### Spectrum-X East/West Fabric

- BlueField-3 devices configured in **NIC mode** (not full DPU mode) for SuperNIC
- SuperNIC acceleration: congestion control, adaptive routing

### Kubernetes HA Control Plane

Startup sequence: `etcd` (establish quorum) > `kube-apiserver` > `kube-controller-manager` / `kube-scheduler`

Worker node "NotReady" with expired x509 certificate: Manually approve pending CSR with `kubectl certificate approve <csr-name>`.

---

## Domain 4: Troubleshoot and Optimize (12%)

Expect approximately 9 questions on XID error triage, hardware fault identification, and performance diagnosis.

See the full [XID Error Reference](XID-ERROR-REFERENCE.md) for the complete triage guide.

### Critical XIDs to Know Cold

| XID | Meaning | Action |
|-----|---------|--------|
| 13 | Graphics Engine Exception | `RESTART_APP` (repeating = HW suspect) |
| 48 | Double-Bit ECC Error | `RESET_GPU` or `DRAIN_AND_RESET` |
| 63 | Row Remapping (self-healing) | `IGNORE` (track count) |
| 64 | Remap Failure | `RESET_GPU` |
| 79 | GPU Fallen Off the Bus | `RESTART_BM` + inspect hardware |
| 92 | High SBE Rate | `IGNORE` (monitor) |
| 94 | Contained Memory Error | `RESTART_APP` |
| 95 | Uncontained Memory Error | `RESET_GPU` |
| 119 | GSP RPC Timeout | `RESET_GPU` |

### Key Troubleshooting Patterns

- **Thermal throttling**: Fans at 100% but GPUs still throttling = data center cooling issue (ambient temp, airflow, blanking panels)
- **PCIe x8 instead of x16**: Physical seating issue, riser card fault, or slot defect
- **XID 13 repeating on same TPC/GPC**: Potential hardware defect in that GPU
- **Contained vs Uncontained**: XID 94 = isolated to one app (RESTART_APP). XID 95 = multi-context corruption (RESET_GPU)
- **GSP** (GPU System Processor): On-die microcontroller running driver firmware. XID 119 = RPC timeout = RESET_GPU

### GPU Identification in Logs

XID messages include PCI BDF: `Xid (PCI:0000:41:00): 48`. Map to physical slot via `nvidia-smi -q`. PCI BDF is the authoritative identifier (CUDA device index can change between reboots).

---

## Domain 5: Physical Layer Management (5%)

Expect approximately 4 questions on MIG and BlueField DPU.

### Multi-Instance GPU (MIG)

- Hardware partitioning: splits one GPU into up to 7 isolated instances
- Each instance has dedicated compute, memory, and L2 cache
- Available on A100, H100, and Blackwell GPUs
- Three-step setup: enable MIG mode > create GPU Instances > create Compute Instances

```bash
nvidia-smi -i 0 -mig 1
nvidia-smi mig -cgi 19,19,19,19,19,19,19 -i 0
nvidia-smi mig -cci -i 0
```

### BlueField DPU

- Offloads infrastructure services (networking, storage, security) from host CPU
- Programmable via DOCA SDK
- **RShim**: Host-side management interface for initial DPU setup (virtual serial console + network over PCIe)
- BFB (BlueField Boot Stream) image installation: `bfb-install --bfb <image.bfb> --rshim rshim0`
- Firmware query: `mlxfwmanager`
- Redfish API for BMC firmware inventory: `/redfish/v1/UpdateService/FirmwareInventory`

---

## Study Priority

Given the domain weights:

| Priority | Domain | Weight | Study Hours (of 100) |
|----------|--------|--------|---------------------|
| 1 | Cluster Test and Verification | 33% | 33 |
| 2 | System and Server Bring-Up | 31% | 31 |
| 3 | Control Plane Installation | 19% | 19 |
| 4 | Troubleshoot and Optimize | 12% | 12 |
| 5 | Physical Layer Management | 5% | 5 |

Domains 1 and 2 combined represent 64% of the exam. An engineer who masters these two domains and performs averagely on the remaining three will still pass.

---

## Additional Resources

| Resource | URL |
|----------|-----|
| Command Reference | [COMMAND-REFERENCE.md](COMMAND-REFERENCE.md) |
| XID Error Reference | [XID-ERROR-REFERENCE.md](XID-ERROR-REFERENCE.md) |
| NVIDIA GPU Debug Guidelines | https://docs.nvidia.com/deploy/gpu-debug-guidelines/index.html |
| DCGM Documentation | https://docs.nvidia.com/datacenter/dcgm/latest/ |
| Fabric Manager User Guide | https://docs.nvidia.com/datacenter/tesla/fabric-manager-user-guide/ |
| DC Lab Sim (Hands-On) | https://www.dclabsim.com/ |
