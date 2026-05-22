# NVIDIA AI Infrastructure Certifications -- Study Guide and Practice Materials

A comprehensive, community-driven repository for passing the **NVIDIA Certified Associate: AI Infrastructure and Operations (NCA-AIIO)** and **NVIDIA Certified Professional: AI Infrastructure (NCP-AII)** certifications.

This repository contains study guides, Anki flashcard decks, command references, troubleshooting workflows, and hands-on lab pointers -- everything needed to pass both exams on the first attempt.

---

## About the Author

I passed both the NCA-AIIO and NCP-AII certifications and built this repository from the materials I used during preparation. I am also a contributor to [DC Lab Sim](https://www.dclabsim.com/), an interactive training environment that simulates NVIDIA data center infrastructure.

---

## Repository Structure

```
nvidia-ai-infra-certs/
|
|-- README.md                          <-- You are here
|-- ANKI-IMPORT-GUIDE.md               <-- How to import and use the Anki decks
|
|-- nca-aiio/                          <-- Associate-level certification
|   |-- NCA-AIIO-STUDY-GUIDE.md        <-- Full study guide for the NCA-AIIO exam
|   |-- anki/
|   |   |-- NCA-AIIO-prep.apkg         <-- Anki package (62 cards, ready to import)
|   |   |-- NCA-AIIO-anki-deck.txt     <-- Plain-text version of the deck
|   |-- hands-on/
|       |-- AWS-GPU-Deployment-Guide.md <-- Step-by-step GPU deployment on AWS
|
|-- ncp-aii/                           <-- Professional-level certification
|   |-- NCP-AII-STUDY-GUIDE.md         <-- Full study guide for the NCP-AII exam
|   |-- COMMAND-REFERENCE.md           <-- Categorized command cheat sheet
|   |-- XID-ERROR-REFERENCE.md         <-- XID error triage and resolution guide
|   |-- Xid-Catalog.xlsx              <-- Full XID catalog (172 errors, 4 GPU gens)
|   |-- NCP-AII-Certification-Mindmap.pdf  <-- Visual mindmap of all exam domains
|   |-- anki/
|       |-- NCP-AII_v2.0.txt           <-- 75-question Anki deck (scenario-based)
|       |-- NCP-AII_v2.1.txt           <-- 75-question Anki deck (refined scenarios)
|       |-- ncp_aii_anki_deck.csv       <-- CSV format deck (pipe-separated)
|
|-- LICENSE
```

---

## Certification Overview

NVIDIA offers two certification levels for infrastructure professionals. The Associate is the entry point; the Professional is the advanced credential for hands-on engineers.

### Side-by-Side Comparison

| Detail | NCA-AIIO (Associate) | NCP-AII (Professional) |
|--------|---------------------|----------------------|
| **Questions** | 50 | 70--75 |
| **Duration** | 60 minutes | 120 minutes |
| **Passing Score** | Not disclosed | 70% |
| **Cost** | $125 USD | $400 USD |
| **Format** | Online, remotely proctored | Online, remotely proctored |
| **Validity** | 2 years | 2 years |
| **Prerequisites** | Basic data center knowledge | 2--3 years data center experience with NVIDIA hardware |
| **Depth** | Conceptual -- "what is it and why" | Operational -- "how to deploy, diagnose, and fix it" |
| **Question Style** | Knowledge recall, concept comparison | Scenario-based troubleshooting, command selection |

### Certification Path

```
NCA-AIIO (Associate)
  |
  |-- Foundational knowledge of GPU computing, NVIDIA stack, AI operations
  |-- Recommended starting point for all candidates
  |
  v
NCP-AII (Professional)
  |
  |-- Cluster bring-up, verification, troubleshooting, and optimization
  |-- Requires operational experience with DGX/HGX systems
```

### Other NVIDIA Certifications (Infrastructure Track)

| Level | Certification | Focus |
|-------|--------------|-------|
| Associate | NCA-AIIO | AI Infrastructure and Operations |
| Professional | NCP-AII | AI Infrastructure |
| Professional | NCP-AIO | AI Operations |
| Professional | NCP-AIN | AI Networking |

---

## NCA-AIIO: Associate Certification

**Target audience**: IT professionals, DevOps engineers, system administrators, and anyone beginning their career in AI infrastructure.

### Exam Domains

- Accelerated computing use cases
- AI, Machine Learning, and Deep Learning fundamentals
- GPU architecture (CUDA cores, Tensor cores, memory hierarchy)
- NVIDIA software suite (AI Enterprise, CUDA Toolkit, Container Toolkit)
- Infrastructure and operations (power, cooling, networking, storage)
- Virtualization (vGPU, MIG, containers, Kubernetes)
- Cluster management and job scheduling (Slurm, Kubernetes)

### Study Materials in This Repo

| Resource | Path | Description |
|----------|------|-------------|
| Study Guide | [`nca-aiio/NCA-AIIO-STUDY-GUIDE.md`](nca-aiio/NCA-AIIO-STUDY-GUIDE.md) | Complete exam guide with all domains covered |
| Anki Deck (.apkg) | [`nca-aiio/anki/NCA-AIIO-prep.apkg`](nca-aiio/anki/NCA-AIIO-prep.apkg) | 62 flashcards, ready to import into Anki |
| Anki Deck (.txt) | [`nca-aiio/anki/NCA-AIIO-anki-deck.txt`](nca-aiio/anki/NCA-AIIO-anki-deck.txt) | Plain-text version for custom import |
| Hands-On Lab | [`nca-aiio/hands-on/AWS-GPU-Deployment-Guide.md`](nca-aiio/hands-on/AWS-GPU-Deployment-Guide.md) | Deploy GPU instances on AWS (25--35 min) |

### Preparation Strategy

1. Complete the official [AI Infrastructure and Operations Fundamentals](https://www.coursera.org/learn/ai-infrastructure-operations-fundamentals) course on Coursera
2. Read the [NCA-AIIO Study Guide](nca-aiio/NCA-AIIO-STUDY-GUIDE.md) in this repo
3. Import the Anki deck and study 15--30 minutes daily for 4--6 weeks
4. Practice with a real GPU environment (see [Hands-On Practice](#hands-on-practice) below)
5. Review weak areas and take the exam

---

## NCP-AII: Professional Certification

**Target audience**: Data center engineers, GPU cluster administrators, and infrastructure professionals with hands-on NVIDIA hardware experience.

### Exam Domains and Weights

| # | Domain | Weight | What to Expect |
|---|--------|--------|---------------|
| 1 | Cluster Test and Verification | 33% | HPL, NCCL-Tests, DCGM diagnostics, firmware verification, burn-in testing |
| 2 | System and Server Bring-Up | 31% | Deployment sequence, BMC/OOB config, firmware upgrades, Fabric Manager, cabling |
| 3 | Control Plane Installation | 19% | Base Command Manager, OS provisioning, driver management, NGC CLI, containers |
| 4 | Troubleshoot and Optimize | 12% | XID error triage, hardware fault identification, performance tuning |
| 5 | Physical Layer Management | 5% | BlueField DPU configuration, MIG setup |

**Strategy**: Domains 1 and 2 account for 64% of the exam. Master these first.

### Study Materials in This Repo

| Resource | Path | Description |
|----------|------|-------------|
| Study Guide | [`ncp-aii/NCP-AII-STUDY-GUIDE.md`](ncp-aii/NCP-AII-STUDY-GUIDE.md) | Complete exam guide with all 5 domains |
| Command Reference | [`ncp-aii/COMMAND-REFERENCE.md`](ncp-aii/COMMAND-REFERENCE.md) | Every command you need, categorized by scenario |
| XID Error Reference | [`ncp-aii/XID-ERROR-REFERENCE.md`](ncp-aii/XID-ERROR-REFERENCE.md) | Full XID triage guide with decision flow |
| XID Catalog | [`ncp-aii/Xid-Catalog.xlsx`](ncp-aii/Xid-Catalog.xlsx) | 172 XID errors across A100/H100/B100/GB200 |
| Mindmap (PDF) | [`ncp-aii/NCP-AII-Certification-Mindmap.pdf`](ncp-aii/NCP-AII-Certification-Mindmap.pdf) | Visual overview of Fabric Manager, GPU tools, NVLink |
| Anki Deck v2.0 | [`ncp-aii/anki/NCP-AII_v2.0.txt`](ncp-aii/anki/NCP-AII_v2.0.txt) | 75 scenario-based questions |
| Anki Deck v2.1 | [`ncp-aii/anki/NCP-AII_v2.1.txt`](ncp-aii/anki/NCP-AII_v2.1.txt) | 75 refined scenario-based questions |
| Anki Deck (CSV) | [`ncp-aii/anki/ncp_aii_anki_deck.csv`](ncp-aii/anki/ncp_aii_anki_deck.csv) | Pipe-separated format for custom import |

### Preparation Strategy

1. If you have not passed NCA-AIIO, start there -- it builds the foundation
2. Read the [NCP-AII Study Guide](ncp-aii/NCP-AII-STUDY-GUIDE.md) cover to cover
3. Memorize the [Command Reference](ncp-aii/COMMAND-REFERENCE.md) -- you will need exact commands on the exam
4. Study the [XID Error Reference](ncp-aii/XID-ERROR-REFERENCE.md) until the triage flow is automatic
5. Import both Anki decks (v2.0 and v2.1) and study daily for 6--8 weeks
6. Practice with [DC Lab Sim](https://www.dclabsim.com/) for hands-on scenarios
7. Review the [Mindmap PDF](ncp-aii/NCP-AII-Certification-Mindmap.pdf) for visual recall before the exam

---

## Anki Flashcard Decks

All practice questions in this repository are formatted for [Anki](https://apps.ankiweb.net/), a free spaced-repetition flashcard application. Anki uses a scientifically proven algorithm to schedule reviews at optimal intervals, maximizing retention with minimal daily time investment.

### Available Decks

| Deck | File | Cards | Format | Covers |
|------|------|-------|--------|--------|
| NCA-AIIO | `nca-aiio/anki/NCA-AIIO-prep.apkg` | 62 | Anki package | All NCA-AIIO domains |
| NCA-AIIO (text) | `nca-aiio/anki/NCA-AIIO-anki-deck.txt` | 62 | Tab-separated text | Same content, importable format |
| NCP-AII v2.0 | `ncp-aii/anki/NCP-AII_v2.0.txt` | 75 | Tab-separated text | Scenario-based, all 5 domains |
| NCP-AII v2.1 | `ncp-aii/anki/NCP-AII_v2.1.txt` | 75 | Tab-separated text | Refined scenarios, all 5 domains |
| NCP-AII (CSV) | `ncp-aii/anki/ncp_aii_anki_deck.csv` | 75 | Pipe-separated CSV | Alternative import format |

### How to Import

See the full **[Anki Import Guide](ANKI-IMPORT-GUIDE.md)** for step-by-step instructions covering desktop, mobile, and web sync.

**Quick start (desktop)**:

1. Install Anki from https://apps.ankiweb.net/
2. For `.apkg` files: double-click the file or use File > Import
3. For `.txt` files: File > Import, select the file, verify "Tab" separator and "HTML" checkbox are enabled
4. Start studying -- Anki handles the review schedule automatically

---

## Hands-On Practice

Hands-on experience is critical for the NCP-AII exam and strongly recommended for the NCA-AIIO. There are two paths:

### DC Lab Sim (Recommended)

**[https://www.dclabsim.com/](https://www.dclabsim.com/)**

DC Lab Sim is an interactive, browser-based training environment that simulates NVIDIA data center infrastructure. I am a contributor to this project.

**What it provides**:
- Simulated DGX/HGX system environments
- NVIDIA command-line tool practice (`nvidia-smi`, `dcgmi`, `nvsm`, Fabric Manager)
- Troubleshooting scenarios (XID errors, NVLink failures, thermal events)
- Cluster validation workflows (HPL, NCCL-Tests, burn-in)
- No hardware required -- runs entirely in the browser

**Why it matters for certification**:
- The NCP-AII exam is heavily scenario-based. Candidates who have run these commands in a simulated environment perform significantly better than those who only read about them.
- Covers the exact tools and workflows tested in Domains 1--4.
- Free to use for individual learners.

### AWS GPU Deployment

For candidates who prefer real hardware, the [`AWS-GPU-Deployment-Guide.md`](nca-aiio/hands-on/AWS-GPU-Deployment-Guide.md) walks through:

- Launching EC2 GPU instances (g6, p4d, p5 families)
- Installing and verifying NVIDIA drivers
- Configuring Docker with NVIDIA Container Toolkit
- Running containerized GPU workloads
- Estimated time: 25--35 minutes
- Requires an AWS account with EC2 permissions

---

## Study Plan: Both Certifications

### If Taking NCA-AIIO Only (4--6 Weeks)

| Week | Focus | Activities |
|------|-------|-----------|
| 1--2 | Foundation | GPU architecture, NVIDIA software stack, Coursera course modules 1--2 |
| 3--4 | Core Knowledge | AI/ML frameworks, virtualization (MIG, vGPU), Coursera modules 3--4 |
| 5--6 | Operations and Review | Scheduling, cluster management, full Anki review, hands-on labs |

### If Taking NCP-AII Only (6--8 Weeks)

| Week | Focus | Activities |
|------|-------|-----------|
| 1--2 | Foundation | Review NCA-AIIO concepts, study Domain 2 (Bring-Up), memorize commands |
| 3--4 | Deep Dive | Domain 1 (Cluster Test), XID error catalog, NCCL/HPL workflows |
| 5--6 | Control Plane and Troubleshooting | Domain 3 (BCM, containers), Domain 4 (XID triage, performance) |
| 7--8 | Final Review | Domain 5 (MIG, DPU), full Anki review, DC Lab Sim practice |

### If Taking Both Certifications (10--12 Weeks)

| Week | Focus | Activities |
|------|-------|-----------|
| 1--4 | NCA-AIIO | Follow the NCA-AIIO plan above, take the exam at week 4--5 |
| 5--6 | Bridge | Transition from conceptual to operational knowledge, start NCP-AII commands |
| 7--10 | NCP-AII | Follow the NCP-AII plan (weeks 1--4 above) |
| 11--12 | Final Review | Full review, practice exams, DC Lab Sim scenarios, take the exam |

---

## Exam Day Tips

### General (Both Exams)

- Flag difficult questions and return to them -- do not spend more than 2 minutes on any single question
- Answer every question -- there is no penalty for incorrect answers
- Read all four options before selecting -- the exam includes plausible distractors
- Eliminate obviously wrong answers first, then reason between the remaining options
- Ensure a stable internet connection, quiet room, and valid government-issued ID

### NCA-AIIO Specific

- 50 questions in 60 minutes = approximately 1.2 minutes per question
- Focus on understanding "why" a technology exists, not just "what" it is
- Know the difference between GPU and CPU workloads, training vs. inference, InfiniBand vs. Ethernet

### NCP-AII Specific

- 70--75 questions in 120 minutes = approximately 1.7 minutes per question
- Domains 1 and 2 are 64% of the exam -- these are your highest-ROI study areas
- XID errors will appear on the exam -- know critical XIDs (13, 31, 48, 63, 64, 74, 79, 92, 94, 95, 119, 144--150)
- Know which tool to use for each scenario: `nvidia-smi` vs. DCGM vs. NVSM vs. BCM vs. Fabric Manager
- Understand the ECC error progression: SBE (correctable) > row remap (XID 63) > remap failure (XID 64) > DBE (XID 48) > contained (94) vs. uncontained (95)
- Fabric Manager questions are common -- know `systemctl` commands and what happens when it is not running

---

## Official Resources

### NVIDIA Documentation

| Resource | URL |
|----------|-----|
| Certification Portal | https://www.nvidia.com/en-us/learn/certification/ |
| NCA-AIIO Exam Page | https://www.nvidia.com/en-us/learn/certification/ai-infrastructure-operations-associate/ |
| NCP-AII Exam Page | https://www.nvidia.com/en-us/learn/certification/ai-infrastructure-professional/ |
| GPU Debug Guidelines | https://docs.nvidia.com/deploy/gpu-debug-guidelines/index.html |
| DCGM Documentation | https://docs.nvidia.com/datacenter/dcgm/latest/ |
| Base Command Manager | https://docs.nvidia.com/base-command-manager/ |
| Fabric Manager User Guide | https://docs.nvidia.com/datacenter/tesla/fabric-manager-user-guide/ |
| DOCA SDK | https://docs.nvidia.com/doca/sdk/ |
| NCCL Documentation | https://docs.nvidia.com/deeplearning/nccl/ |
| Container Toolkit | https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/ |

### Training

| Resource | URL |
|----------|-----|
| AI Infrastructure Fundamentals (Coursera) | https://www.coursera.org/learn/ai-infrastructure-operations-fundamentals |
| DC Lab Sim (Hands-On Practice) | https://www.dclabsim.com/ |

### Community

| Resource | URL |
|----------|-----|
| NVIDIA Developer Forums | https://forums.developer.nvidia.com/ |
| NCP-AII Prep Blog (vmik.net) | https://en.vmik.net/2026/03/nvidia-ncp-aii-prep/ |
| NCP-AII Study Guide (FlashGenius) | https://flashgenius.net/blog-article/ncp-aii-certification-the-complete-2025-nvidia-ai-infrastructure-guide-to-get-certified |

---

## Contributing

Contributions are welcome. If you have additional practice questions, study notes, or corrections:

1. Fork this repository
2. Create a feature branch (`git checkout -b add-ncp-aio-materials`)
3. Commit your changes
4. Open a Pull Request

Please do not include actual exam questions -- all content must respect the NVIDIA NDA. The practice questions in this repository are original, scenario-based questions designed to test the same knowledge domains as the real exam.

---

## Disclaimer

This repository contains unofficial study materials created for personal exam preparation. It is not affiliated with, endorsed by, or sponsored by NVIDIA Corporation. All NVIDIA trademarks, logos, and certification names are property of NVIDIA Corporation.

Always refer to official NVIDIA documentation and training materials for the most accurate and up-to-date information.

---

## License

This repository is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
