# NCP-AII XID Error Reference

XID errors are NVIDIA's GPU error reporting mechanism, logged by the kernel driver via the system journal. Understanding XID errors -- their severity, meaning, and resolution -- is critical for the NCP-AII exam and daily GPU infrastructure operations.

This guide covers the most exam-relevant XIDs, the resolution action hierarchy, and a decision flow for rapid triage.

---

## How XID Errors Appear in Logs

XID errors are logged in the kernel ring buffer (`dmesg`) and system journal with this format:

```
NVRM: Xid (PCI:0000:41:00): 48, pid=12345, ...
```

The **PCI BDF** (Bus:Device.Function) identifies which physical GPU generated the error. Map the BDF to a physical slot using `nvidia-smi -q` or the system's hardware documentation.

---

## Critical XIDs for the Exam

### Application-Level Errors

| XID | Name | Severity | Action | Notes |
|-----|------|----------|--------|-------|
| 13 | Graphics Engine Exception | Application | `RESTART_APP` | If repeating on same TPC/GPC, suspect hardware -- run `dcgmi diag -r 3` |
| 31 | GPU Memory Page Fault | Application | `RESTART_APP` | If repeating on same GPU, possible HW issue |
| 32 | Invalid Push Buffer | Application | `RESTART_APP` | Typically application-level |
| 69 | Graphics SEM Access Violation | Application | `RESTART_APP` | |
| 72 | D3 Hot Sequence Violation | Application | `RESTART_APP` | |

### ECC Memory Errors

| XID | Name | Severity | Action | Notes |
|-----|------|----------|--------|-------|
| 48 | Double-Bit ECC Error (DBE) | Critical HW | `RESET_GPU` or `DRAIN_AND_RESET` | Solo: `RESET_GPU`. With XID 63 or 64: `DRAIN_AND_RESET` |
| 63 | GPU Memory Row Remapping | Informational | `IGNORE` | Self-healing -- track retired page count over time |
| 64 | GPU Memory Remapping Failure | HW Degradation | `RESET_GPU` | Spare memory rows exhausted -- GPU is degrading |
| 92 | High Single-Bit Error Rate | Warning | `IGNORE` | Monitor trend. Persistent = run Field Diagnostics |
| 94 | Contained Memory Error | Recoverable | `RESTART_APP` | Error isolated to one application context |
| 95 | Uncontained Memory Error | Critical | `RESET_GPU` | Error may have corrupted multiple GPU contexts |

### ECC Error Progression

This is the lifecycle of GPU memory degradation. Understand this chain:

```
Single-Bit Error (correctable, silent)
    |
    v
XID 92 -- High SBE Rate (IGNORE, but monitor)
    |
    v
XID 63 -- Row Remapping (self-healing, IGNORE, track count)
    |
    v
XID 64 -- Remapping Failure (spare rows exhausted, RESET_GPU)
    |
    v
XID 48 -- Double-Bit Error (uncorrectable, RESET_GPU or DRAIN_AND_RESET)
    |
    v
XID 94 -- Contained Error (isolated to one app, RESTART_APP)
    OR
XID 95 -- Uncontained Error (multi-context corruption, RESET_GPU)
```

### NVLink Errors

| XID | Name | Severity | Action | Notes |
|-----|------|----------|--------|-------|
| 74 | NVLink Error (A100/H100) | Link | Decode hex registers per resolution workflow | |
| 144--150 | NVLink5 Errors (B100/GB200) | Varies | Decode subcomponent, IntrInfo, errorStatus per XID 144--150 table | |

### Fatal System Errors

| XID | Name | Severity | Action | Notes |
|-----|------|----------|--------|-------|
| 45 | Preemptive Cleanup | Secondary | Solo: `RESTART_FM`. With other XID: follow that XID | Always check for a companion XID |
| 62 | Internal Microcontroller Halt | Fatal | `RESET_GPU` | |
| 79 | GPU Fallen Off the Bus | Fatal HW | `RESTART_BM` | GPU lost PCIe connectivity. Check physical seating, riser, PSU |
| 119 | GSP RPC Timeout | Fatal | `RESET_GPU` | GSP = GPU System Processor (on-die microcontroller) |
| 120 | GSP Error | Fatal | `RESET_GPU` | |
| 154 | GPU Recovery Action Changed | Meta | Follow derived action | |

---

## Resolution Action Hierarchy

Actions are ordered from least to most disruptive:

```
IGNORE                    No action needed (informational event)
    |
RESTART_APP               Restart the affected application only
    |
RESTART_FM                Restart Fabric Manager service
    |
RESTART_VM                Restart the virtual machine (vGPU environments)
    |
RESET_GPU                 GPU reset (nvidia-smi -r or driver-level reset)
    |
DRAIN_AND_RESET           Drain all workloads from the GPU, then reset
    |
RESTART_BM                Full bare-metal server reboot
    |
RUN_FIELDDIAG             Run NVIDIA Field Diagnostics for hardware validation
    |
CHECK_MECHANICALS         Inspect physical seating, cables, connectors
    |
CHECK_APP/CUDA            Likely application-level bug (CUDA error, bad kernel)
    |
UPDATE_SWFW               Update firmware and software to latest validated version
    |
CONTACT_SUPPORT           Escalate to NVIDIA enterprise support
```

---

## XID Triage Decision Flow

Use this flow when an XID error appears in logs:

```
XID Error Occurs
    |
    +--> Is it a known IGNORE XID (63, 92)?
    |       |
    |       +--> Yes --> Log it, monitor trend, continue
    |
    +--> Is it application-level (13, 31, 32, 69, 72)?
    |       |
    |       +--> RESTART_APP
    |       |
    |       +--> Repeating on same GPU/TPC/GPC?
    |               |
    |               +--> Yes --> Possible HW defect --> RUN_FIELDDIAG
    |
    +--> Is it ECC-related (48, 63, 64, 92, 94, 95)?
    |       |
    |       +--> XID 92 (high SBE rate) --> IGNORE (monitor)
    |       +--> XID 63 (row remap OK) --> IGNORE (track count)
    |       +--> XID 64 (remap failed) --> RESET_GPU
    |       +--> XID 94 (contained) --> RESTART_APP
    |       +--> XID 95 (uncontained) --> RESET_GPU
    |       +--> XID 48 (DBE):
    |               +--> Solo --> RESET_GPU
    |               +--> With XID 63 or 64 --> DRAIN_AND_RESET
    |
    +--> Is it NVLink (74, 144-150)?
    |       |
    |       +--> Decode hex registers per resolution workflow
    |       +--> Persistent after decode --> CHECK_MECHANICALS
    |
    +--> XID 79 (fallen off bus)
    |       |
    |       +--> RESTART_BM
    |       +--> Inspect: PCIe slot, riser card, power cables, GPU seating
    |
    +--> XID 119/120 (GSP)
    |       |
    |       +--> RESET_GPU
    |       +--> Persistent --> UPDATE_SWFW or CONTACT_SUPPORT
    |
    +--> XID 45 (preemptive cleanup)
            |
            +--> Solo (no other XID) --> RESTART_FM
            +--> With companion XID --> Follow the companion XID's action
```

---

## Post-Recovery Verification

After any GPU reset or server reboot following an XID error:

1. Confirm GPU is visible: `nvidia-smi`
2. Check for pending retired pages: `nvidia-smi --query-gpu=retired_pages.pending --format=csv`
3. Verify ECC is enabled: `nvidia-smi -q -d ECC`
4. Run quick diagnostic: `dcgmi diag -r 1`
5. Verify NVLink topology: `nvidia-smi topo -m` (should show "NV", not "SYS")
6. Check Fabric Manager: `systemctl status nvidia-fabricmanager`

Only return the GPU to production after all checks pass.

---

## Identifying the Physical GPU

XID messages include the PCI BDF address:

```
Xid (PCI:0000:41:00): 48
```

Map `0000:41:00` to a physical GPU:

```bash
nvidia-smi -q | grep -A 5 "Bus Id"
```

The PCI BDF is the authoritative physical identifier. CUDA device indices can change between reboots.

---

## GPU Memory Concepts

| Term | Definition |
|------|-----------|
| ECC | Error Correcting Code -- detects and corrects single-bit errors in GPU memory |
| SBE | Single-Bit Error -- correctable, tracked in counters, does not affect data |
| DBE | Double-Bit Error -- uncorrectable, causes XID 48, data is corrupted |
| Row Remapping | Hardware mechanism to retire bad memory rows (XID 63), limited spare capacity |
| Contained Error | Memory error isolated to one application (XID 94) |
| Uncontained Error | Memory error potentially affecting multiple GPU contexts (XID 95) |
| Poison | Marking memory as unusable after an uncorrectable error |
| Retired Pages | Memory pages permanently taken out of service due to uncorrectable errors |

---

## SRAM Error Threshold Flag

The SRAM Error Threshold flag (visible in `nvidia-smi` or NSM) indicates that the cumulative SRAM ECC error count has exceeded NVIDIA's predefined threshold. When this flag is set:

1. The GPU should be evaluated with Field Diagnostics
2. Hardware degradation is likely
3. The GPU may need replacement

This flag is separate from DRAM/HBM ECC errors. It covers SRAM structures within the GPU die (register files, caches, shared memory).

---

## Additional Reference

The `Xid-Catalog.xlsx` file in this directory contains the complete catalog of 172 XID error codes with:

- Applicability per GPU generation (A100, H100, B100, GB200)
- Resolution bucket for each code
- Trigger conditions
- NVLink5-specific decode tables (XID 144--150)
