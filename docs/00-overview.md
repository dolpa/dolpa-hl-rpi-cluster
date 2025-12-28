# Overview
## Raspberry Pi Cluster Lab — Technical Overview

This repository is a **from-scratch infrastructure lab** built around a small cluster of Raspberry Pi nodes. The goal is to learn and practice real operational workflows (networking → OS → hardening → containers → orchestration → CI workloads) on hardware that is cheap enough to break on purpose.

This document is the “map before the journey”: what the lab is, how it is intended to be structured, and what kinds of constraints shape every decision.

---

## Project Goal (In One Sentence)

Build a small, reproducible Raspberry Pi cluster that behaves like a tiny data center, so we can practice automation, operations, and orchestration with realistic constraints.

---

## System At a Glance

The project targets a simple, repeatable topology:

- **8 × Raspberry Pi 3 Model B+** (identical hardware; roles assigned by software)
- **1 × management/control node** (initially)
- **7 × worker nodes** (initially)
- **One “boring” Network Hub** (no fancy routing required)

The lab is intentionally small, but the concepts scale to “real” environments:

- Image and bootstrap machines consistently
- Converge configuration via automation (idempotent runs)
- Keep baseline security sensible
- Run container workloads
- Compare orchestrators (Kubernetes vs Swarm)
- Attach real CI workloads (Jenkins agents)

---

## Constraints (The Point, Not the Problem)

Raspberry Pi 3 Model B+ forces trade-offs you will also see in production—just sooner and cheaper:

- **CPU/RAM**: 4 cores, **1 GB RAM** per node (resource pressure is normal)
- **Network**: **100 Mbps Ethernet** (bandwidth is a design input)
- **Storage**: microSD (latency, write amplification, and wear matter)
- **Architecture**: ARM (some images/tools differ from x86_64)

Design implication: assume resource limits are real, plan for contention, and treat observability (logs/metrics) as a first-class requirement.

---

## Reference Architecture (Layers)

Think of the cluster as a set of layers. Each document in this repository tends to “own” one layer.

1. **Physical layer**
	- power, cooling, cabling, switch, SD cards
2. **Network layer**
	- addressing plan, DNS, time sync, hostname conventions
3. **OS baseline**
	- minimal server install, packages, kernel settings
4. **Hardening baseline**
	- SSH policy, firewall, updates, least privilege
5. **Container runtime**
	- Docker / containerd-style runtime basics
6. **Orchestration layer**
	- Kubernetes (lightweight lab-friendly approach) *or* Docker Swarm (for comparison)
7. **Workloads and operations**
	- Jenkins agents, test workloads, upgrades, failure drills

---

## Role Assignment (Control vs Worker)

The cluster starts with a simple split:

- **Control/management node**: cluster control-plane services (or swarm manager), shared utilities, and “operator” tooling
- **Worker nodes**: run workloads (CI agents, test deployments, services)

The exact set of roles changes depending on which orchestration path you take (Kubernetes vs Swarm). The project deliberately keeps the hardware homogeneous so you can reassign roles and test failure scenarios.

---

## Security Posture (Lab-Grade, Not Toy-Grade)

This is a learning lab, but it should still follow sane defaults:

- **SSH keys over passwords** (and disable password auth when possible)
- **Least privilege** for users/services
- **Firewall policy** that starts “closed” and opens only what you need
- **Updates** applied regularly (manual or unattended, depending on preference)
- **Secrets** treated as secrets (avoid committing credentials, prefer env/vars/secret stores)

Nothing here is presented as “production policy,” but the habits are production-adjacent.

---

## What You Can Use the Cluster For

This cluster is intended to support hands-on work in these areas:

- Running containerized workloads under constrained resources
- Comparing orchestration approaches:
  - **Kubernetes** (lightweight distributions or minimal installs)
  - **Docker Swarm** (for contrast and historical context)
- Using nodes as **Jenkins build agents** (real CI pressure on CPU/RAM/network)
- Practicing operational workflows:
  - provisioning and re-provisioning
  - upgrades/rollbacks
  - node failure and recovery
  - basic monitoring/log collection

---

## Documentation Map

This repository is organized as a sequence. Start here, then follow the docs in order:
- [01-hardware.md](00-overview.md) — Raspberry Pi Cluster Lab — Technical overview
- [01-hardware.md](01-hardware.md) — bill of materials and practical build notes
- [02-networking.md](02-networking.md) — IP plan, DNS/time sync, hostnames
- [03-os-installation.md](03-os-installation.md) — base OS install approach
- [04-hardening.md](04-hardening.md) — SSH, firewall, baseline security
- [05-container-runtime.md](05-container-runtime.md) — container runtime setup and validation
- [06-kubernetes.md](06-kubernetes.md) — Kubernetes lab setup path
- [07-jenkins-agents.md](07-jenkins-agents.md) — CI agents on ARM, scaling and limits
- [08-docker-swarm.md](08-docker-swarm.md) — Swarm setup for comparison
- [09-cloud-integration.md](09-cloud-integration.md) — hybrid experiments and integrations

Some of these documents are currently placeholders; this overview defines the intended shape so the implementation can grow without losing coherence.

---

## Next Step

If you’re ready to build, proceed to [01-hardware.md](01-hardware.md).
