# NCP-AII Command Reference

A categorized reference of every command and tool tested on the NVIDIA NCP-AII exam. Organized by operational scenario for rapid lookup during study.

---

## 1. GPU Health and Status

### nvidia-smi

The primary GPU monitoring and management utility.

```bash
# Full GPU status (all fields)
nvidia-smi -q

# List all GPUs with names and UUIDs
nvidia-smi --list-gpus

# GPU topology matrix (NVLink vs PCIe connectivity)
nvidia-smi topo -m

# ECC status and error counts
nvidia-smi -q -d ECC

# PCIe link generation and width
nvidia-smi -q -d PCIE

# Temperature and thermal throttling
nvidia-smi -q -d TEMPERATURE

# Clock frequencies
nvidia-smi -q -d CLOCK

# Retired memory pages (ECC-related)
nvidia-smi --query-gpu=retired_pages.pending,retired_pages.double_bit.count --format=csv

# NVLink status
nvidia-smi nvlink --status

# Enable persistence mode (keep driver loaded between GPU operations)
nvidia-smi -pm 1

# Set GPU power limit (watts)
nvidia-smi -pl <watts>

# Continuous monitoring (refresh every 1 second)
nvidia-smi dmon -s pucvmet -d 1

# Query specific fields in CSV format
nvidia-smi --query-gpu=name,temperature.gpu,utilization.gpu,memory.used --format=csv
```

**Exam relevance**: Know which `-d` flag to use for each scenario. The exam tests whether you select the correct display filter (ECC, PCIE, TEMPERATURE, CLOCK) for a given troubleshooting situation.

### Multi-Instance GPU (MIG)

```bash
# Enable MIG mode on GPU 0
nvidia-smi -i 0 -mig 1

# List available GPU Instance profiles
nvidia-smi mig -lgip

# Create GPU Instances (example: 7 x 1g.10gb on H100)
nvidia-smi mig -cgi 19,19,19,19,19,19,19 -i 0

# Create Compute Instances within all GPU Instances
nvidia-smi mig -cci -i 0

# List GPU Instances
nvidia-smi mig -lgi

# List Compute Instances
nvidia-smi mig -lci

# Destroy all GPU Instances
nvidia-smi mig -dgi -i 0

# Disable MIG mode
nvidia-smi -i 0 -mig 0
```

**Exam relevance**: Know the three-step MIG sequence: enable MIG mode, create GPU Instances, create Compute Instances. Profile IDs vary by GPU model.

---

## 2. DCGM (Data Center GPU Manager)

### Diagnostics

```bash
# Level 1: Quick deployment check (seconds)
dcgmi diag -r 1

# Level 2: Targeted stress tests (minutes)
dcgmi diag -r 2

# Level 3: Comprehensive hardware validation (extended)
dcgmi diag -r 3
```

**When to use each level**:
- Level 1: Pre-flight check before launching a training job
- Level 2: Post-maintenance validation
- Level 3: Initial cluster bring-up or after suspected hardware failure

### Monitoring

```bash
# Real-time GPU monitoring (continuous)
dcgmi dmon -e 155,150,203,204,1001,1002,1003,1004,1005

# GPU discovery (list devices)
dcgmi discovery -l

# Health monitoring watches
dcgmi health -c -g 0

# Group management
dcgmi group -c "my-group"
dcgmi group -a <gpu-id> -g <group-id>

# Policy-based monitoring
dcgmi policy -s -g <group-id>
```

**Exam relevance**: Understand that DCGM covers GPU health only, not InfiniBand fabric or storage. Know the difference between diagnostic levels.

---

## 3. Fabric Manager

Coordinates NVSwitch initialization for multi-GPU NVLink communication. Required on all systems with NVSwitch (DGX, HGX).

```bash
# Check service status
systemctl status nvidia-fabricmanager

# Start the service
systemctl start nvidia-fabricmanager

# Enable auto-start on boot AND start immediately
systemctl enable --now nvidia-fabricmanager

# Stop the service
systemctl stop nvidia-fabricmanager

# View logs
journalctl -u nvidia-fabricmanager

# Follow logs in real time
journalctl -u nvidia-fabricmanager -f
```

**Exam relevance**: If `nvidia-smi topo -m` shows "SYS" instead of "NV" for all GPU pairs, Fabric Manager is not running. This is a common exam scenario.

---

## 4. NVSM (NVIDIA System Management)

System-level health monitoring for DGX systems.

```bash
# Overall system health
nvsm show health

# Power subsystem status
nvsm show power

# Active alerts
nvsm show alerts

# Power mode configuration
nvsm show powermode

# Component firmware versions
nvsm show components
```

**Exam relevance**: After hardware replacement (PSU, fan), use `nvsm show health` for a comprehensive system verification.

---

## 5. Kernel Module Verification

```bash
# Check loaded NVIDIA kernel modules
lsmod | grep nvidia

# Expected modules: nvidia, nvidia_drm, nvidia_modeset, nvidia_uvm

# Check driver version
cat /proc/driver/nvidia/version
```

---

## 6. InfiniBand Fabric

### Link Status

```bash
# HCA port state, link rate, GUID
ibstat

# Brief link status
ibstatus

# Port error counters (symbol errors, link downed events)
perfquery

# Fabric-wide diagnostics
ibdiagnet
```

### Cable and Signal Quality

```bash
# BER (Bit Error Rate) eye-opening test
mlxlink -d <device> -c -e

# Firmware version on Mellanox/NVIDIA HCA or DPU
mlxfwmanager

# Firmware query
mstflint -d <device> q full
```

### Bandwidth and Latency Testing

```bash
# Write bandwidth between two nodes
ib_write_bw

# Write latency (lowest achievable latency)
ib_write_lat

# Read bandwidth
ib_read_bw

# Read latency
ib_read_lat
```

**Exam relevance**: `ib_write_lat` gives the lowest latency (RDMA write bypasses remote CPU). Know the difference between bandwidth and latency tests.

---

## 7. NCCL-Tests

Collective communication benchmarks for multi-GPU/multi-node validation.

```bash
# All-reduce performance (primary test for distributed training)
all_reduce_perf -b 8 -e 256M -f 2 -g <gpus_per_node>

# All-gather performance
all_gather_perf -b 8 -e 256M -f 2 -g <gpus_per_node>

# Enable GPU Direct RDMA
export NCCL_NET_GDR_LEVEL=5

# Debug NCCL communication
export NCCL_DEBUG=INFO
```

**Key metric**: `busbw` (bus bandwidth) is the normalized per-GPU throughput. For all_reduce with N GPUs: `busbw = algbw * 2(N-1)/N`. Compare this against theoretical NVLink or network bandwidth.

**Exam relevance**: Normal intra-node + degraded inter-node bandwidth = InfiniBand fabric issue. Normal all nodes except one = check that node's HCA/cable.

---

## 8. HPL (High Performance Linpack)

GPU compute stress test measuring floating-point performance in TFLOPS.

```bash
# Run HPL (typically launched via container)
docker run --gpus all --rm nvcr.io/nvidia/hpc-benchmarks:latest \
  mpirun --np <num_gpus> ./hpl.sh
```

**Exam relevance**: HPL validates GPU compute, not networking or storage. Gradually decreasing TFLOPS with rising temperatures = thermal throttling.

---

## 9. Storage Benchmarks

```bash
# Storage I/O benchmarking (sequential read/write, random IOPS)
fio --name=test --rw=randread --bs=4k --numjobs=8 --size=1G --time_based --runtime=60
```

**Exam relevance**: `fio` is for storage. HPL is for compute. NCCL is for GPU-to-GPU communication. The exam tests whether you select the correct tool.

---

## 10. Container Operations

```bash
# Run container with all GPUs
docker run --rm --gpus all nvidia/cuda:12.1-base nvidia-smi

# Run container with specific GPUs (0 and 2)
docker run --rm --gpus '"device=0,2"' nvidia/cuda:12.1-base nvidia-smi

# Verify Container Toolkit is functional (end-to-end test)
docker run --rm --gpus all nvidia/cuda:latest nvidia-smi
```

**Exam relevance**: `--gpus '"device=0,2"'` is the correct syntax for GPU restriction. `--device /dev/nvidia0` bypasses the Container Toolkit.

---

## 11. NGC CLI

```bash
# Configure NGC CLI (requires API key from ngc.nvidia.com)
ngc config set

# Pull a container image
ngc registry image pull nvcr.io/nvidia/pytorch:latest
```

**Exam relevance**: "Authentication failed" after `ngc config set` = missing or invalid API key from the NGC web portal.

---

## 12. Slurm GPU Scheduling

```bash
# Submit a GPU job
srun --gres=gpu:1 ./my_training_script.py

# Container-native job (requires Enroot + Pyxis)
srun --container-image=nvcr.io/nvidia/pytorch:latest ./train.py
```

**Exam relevance**: GPU scheduling requires `gres.conf` configuration. Enroot provides the container runtime; Pyxis is the Slurm SPANK plugin for `--container-image`.

---

## 13. BMC and Out-of-Band Management

```bash
# Redfish API: query firmware inventory (BlueField DPU or server BMC)
curl -k -u admin:password https://<bmc-ip>/redfish/v1/UpdateService/FirmwareInventory

# IPMI chassis power status
ipmitool -H <bmc-ip> -U admin -P password chassis power status
```

**Exam relevance**: Redfish is the modern, RESTful BMC management protocol (JSON + TLS). IPMI is the legacy binary protocol. BMCs belong on a dedicated management VLAN, never on the compute or public network.

---

## 14. Switch Management (Spectrum)

```bash
# ASIC firmware version (authoritative for firmware compliance)
show asic-version

# System software version
show version

# Port link status
show interfaces status

# Running configuration
show running-config
```

**Exam relevance**: `show asic-version` verifies per-ASIC firmware. `show version` only shows the system OS version.

---

## 15. BlueField DPU

```bash
# DPU firmware query
mlxfwmanager

# RShim interface (host-side DPU management)
# Provides virtual serial console and network interface over PCIe

# BFB image installation (BlueField Boot Stream)
bfb-install --bfb <image.bfb> --rshim rshim0
```

**Exam relevance**: RShim provides host-side management for DPU initial setup and troubleshooting. BlueField-3 in SuperNIC/Spectrum-X E/W fabric uses NIC mode, not full DPU mode.

---

## Quick Lookup: "Which Tool For This Scenario?"

| Scenario | Tool |
|----------|------|
| GPU health and status | `nvidia-smi` |
| GPU topology (NVLink vs PCIe) | `nvidia-smi topo -m` |
| ECC error counts | `nvidia-smi -q -d ECC` |
| Comprehensive GPU diagnostics | `dcgmi diag -r 3` |
| Real-time GPU monitoring | `dcgmi dmon` |
| NVSwitch/NVLink initialization | Fabric Manager (`systemctl`) |
| DGX system-level health | `nvsm show health` |
| InfiniBand link status | `ibstat` |
| InfiniBand port error counters | `perfquery` |
| InfiniBand cable BER test | `mlxlink -d <dev> -c -e` |
| Multi-GPU communication benchmark | NCCL `all_reduce_perf` |
| GPU compute benchmark (TFLOPS) | HPL |
| Storage I/O benchmark | `fio` |
| Container GPU access verification | `docker run --gpus all ... nvidia-smi` |
| Cluster lifecycle management | Base Command Manager |
| HCA/DPU firmware version | `mlxfwmanager` |
| Kernel module verification | `lsmod \| grep nvidia` |
| Switch ASIC firmware | `show asic-version` |
