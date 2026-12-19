<p align="center">
  <img src="assets/banner.svg" alt="Awesome Disconnected & Tactical Edge Computing — Air-Gapped Kubernetes, DDIL Operations, Tactical Edge OS & Edge AI" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-llueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Disconnected-Tactical-Edge-Computing/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Disconnected-Tactical-Edge-Computing/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Disconnected-Tactical-Edge-Computing?style=flat-square" alt="Last Commit" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Disconnected & Tactical Edge Computing

> **Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects for Air-Gapped Kubernetes, DDIL (Denied, Degraded, Intermittent, Limited) Operations, Tactical Edge OS, Offline Artifact Packaging & Local Edge AI Inference.**

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Disconnected & Tactical Edge Computing**. These tools enable resilient compute, container orchestration, peer-to-peer state synchronization, hardened immutable operating systems, air-gapped DevSecOps packaging, and local AI inference across forward-deployed military hardware, remote industrial sites, vessels, and Denied, Degraded, Intermittent, and Limited (DDIL) network environments.

**Examples** include Microsoft Azure Stack Edge, AWS Snowcone/Snowball Edge, Anduril Lattice OS, Red Hat OpenShift, Palantir Edge AI, Chainguard, SUSE Rancher Prime, Spectro Cloud, Second Front Systems, and Scale Computing.

**Open-source emphasis**: Heavily expanded with major active projects for self-hosting, lightweight Kubernetes distributions (`K3s`, `MicroK8s`, `Talos`, `k0s`), air-gapped GitOps bundlers (`Zarf`, `Hauler`, `Fleet`), edge orchestration frameworks (`KubeEdge`, `OpenYurt`, `Akri`), local-first CRDT/mesh sync engines (`Syncthing`, `Yjs`, `Automerge`), and local Edge AI (`Ollama`, `llama.cpp`) — ideal for defense software engineers, edge architects, SREs, and embedded/IoT systems developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **edge computing and tactical/disconnected edge infrastructure market** is estimated at **$25 billion to $31 billion+ in 2026** (with edge AI software alone projected at ~$20.7 billion and growing at >34% CAGR). The sector is **moderately fragmented**: hyperscalers (AWS, Microsoft) and defense primes/unicorns (Palantir, Anduril) dominate large-scale enterprise and government contracts, while specialized Kubernetes, DevSecOps, and immutable OS vendors (Chainguard, Spectro Cloud, SUSE, Red Hat, Second Front, Scale Computing) compete across distinct air-gapped and DDIL niches rather than a single winner-take-all platform.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Microsoft Azure Stack Edge](https://microsoft.com)** | Cloud-managed, ruggedized edge computing appliance with integrated hardware GPU acceleration for running local Kubernetes workloads and AI inference offline. | Starts at ~$399/month (baseline HaaS appliance); Pro GPU models $2,000–$3,000+/month + Azure storage/compute | Azure Free Account: $200 credit for 30 days + 12 months/always-free cloud services (physical appliance requires paid subscription upon shipping) | ~$360B+ annual revenue (quarterly $92.3B; Azure >$100B/yr) |
| **[AWS Snowcone & AWS Snowball Edge](https://amazon.com)** | Ruggedized, portable edge computing and data transfer appliances running local EC2 instances, AWS IoT Greengrass, and S3-compatible storage in completely disconnected locations. | Snowcone starts at ~$60/job (10 days onsite + shipping); Snowball Edge Storage Optimized starts at ~$1,800/job (up to 100 TB, 15 days onsite) | No permanent free tier; new AWS accounts receive up to $200 promotional credits (Snow family jobs incur service & shipping fees from day 1) | >$100B+ annual AWS revenue |
| **[Anduril Lattice OS & Tactical Edge Nodes](https://anduril.com)** | Autonomous edge command-and-control platform operating across distributed sensors, drones, and ruggedized field nodes in bandwidth-constrained and contested environments. | Custom enterprise/government contracts only (scoped by sensors, users, and operational area) | Free Lattice Sandbox for authorized developers (isolated SDK/API testing with simulated data; no public operational trial) | ~$61B valuation (Series H, 2026); ~$2.2B–$4.3B est. revenue |
| **[Red Hat OpenShift & Red Hat Device Edge](https://redhat.com)** | Enterprise Kubernetes platform supporting disconnected registry mirroring, single-node OpenShift (SNO), and MicroShift for resource-constrained tactical edge devices. | OpenShift Kubernetes Engine starts at ~€600–€1,000/core-pair/year; OCP starts at ~€2,600/core-pair/year; Managed (ROSA/ARO) ~$0.171/hr per 4 worker vCPUs | 60-day free software trial (non-production, user pays cloud/infra); Developer Sandbox & OKD are permanently free | >$6B+ annual revenue (acquired by IBM for $34B) |
| **[Palantir Edge AI & Tactical Edge Deployments](https://palantir.com)** | Mission-critical edge software stack deploying Foundry ontologies, sensor fusion, and AI models onto ruggedized forward-deployed hardware with asynchronous cloud synchronization when connectivity returns. | Custom enterprise contracts only (typically multi-million dollar commitments scoped via Bootcamps) | No self-serve free tier or standard free trial; offers sponsored/low-cost evaluation pilots (AIP Bootcamps) | ~$8.15B revenue guidance (2026) |
| **[Chainguard (Chainguard Images & Enforce)](https://chainguard.dev)** | Software supply-chain security platform providing minimal, distroless, zero-CVE hardened container images and cryptographic SLSA attestations ideal for air-gapped edge deployments. | Team Plan starts at $500/month; Containers Catalog starts at ~$19,000/year (10-engineer team) | Free-forever Starter Plan: up to 5 users, 5 fixed container images, 100 GB/month image downloads, 50,000 package pulls/month (7-day release cooldown, no CVE SLA) | $3.5B valuation; ~$100M+ ARR (2026) |
| **[SUSE Rancher Prime & Edge](https://rancher.com)** | Enterprise Kubernetes management suite supporting lightweight edge clusters (K3s/RKE2), SLE Micro immutable OS, and air-gapped Fleet GitOps synchronization. | Entry enterprise bundles start at ~$2,000–$7,500+/year (core-pair/vCPU-pair); SUSE Rancher for AWS starts at ~$168/month base + per-vCPU fee | 30-day free trial (e.g., SUSE Rancher for AWS); Community Rancher is permanently free (no enterprise SLAs, 24x7 support, or SUSE Application Collection) | ~$700M–$1B+ annual revenue (~€1.84B–€2B pre-delisting valuation) |
| **[Spectro Cloud (Palette Edge)](https://spectrocloud.com)** | Enterprise Kubernetes management platform built for disconnected edge fleets offering immutable OS + K8s image building, zero-touch onboarding, and local autonomous lifecycle management. | ~$40 per kCh (Kilocore Hour) on cloud marketplaces; Edge/Bare Metal priced per physical node; PaletteAI priced per GPU | No permanent free tier or self-serve trial; guided PoC/demo available via sales or cloud marketplaces | $1B valuation (Series D, 2026); ~$10M–$50M+ est. revenue |
| **[Second Front Systems (Game Warden)](https://secondfront.com)** | Accredited DevSecOps platform enabling software teams to package, secure, and deploy cloud-native applications into classified, air-gapped, and tactical edge environments. | Custom enterprise/government contracts via AWS Marketplace or Carahsoft (scoped by DoD IL5/FedRAMP High compliance & workload volume) | No self-serve free trial; qualified evaluation environments available upon formal sales/partner scoping | ~$750M–$785M valuation; ~$28M est. annual revenue |
| **[Scale Computing (SC//Platform)](https://scalecomputing.com)** | Self-healing hyperconverged edge computing and virtualization platform engineered for autonomous operation at remote retail, industrial, and tactical sites without local IT staff. | Software/core subscriptions start at ~$189–$249/core/year; bundled node configurations start at ~$3,300/node/year | No permanent free tier; gated PoC/trial available by request via sales or channel partners | ~$134M–$188M est. valuation; ~$27M est. ARR |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Ollama](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  High-efficiency open-source LLM inference engine running quantized foundation models locally on edge CPUs and ruggedized GPUs with zero external API dependencies.

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social&color=white)](https://github.com/ggml-org/llama.cpp/stargazers)  
  Lightweight C/C++ LLM inference engine enabling fast, offline, low-memory AI execution across disconnected tactical hardware.

- **[Syncthing](https://github.com/syncthing/syncthing)** [![GitHub_Stars](https://img.shields.io/github/stars/syncthing/syncthing?style=social&color=white)](https://github.com/syncthing/syncthing/stargazers)  
  Continuous, decentralized, peer-to-peer open-source file synchronization engine capable of syncing mission datasets and artifacts across local LAN/mesh links with zero internet access.

- **[K3s (Rancher / CNCF)](https://github.com/k3s-io/k3s)** [![GitHub_Stars](https://img.shields.io/github/stars/k3s-io/k3s?style=social&color=white)](https://github.com/k3s-io/k3s/stargazers)  
  Lightweight, CNCF-certified Kubernetes distribution packaged as a single <100MB binary with an air-gap image bundle mode, purpose-built for resource-constrained edge and tactical nodes.

- **[Osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  Lightweight open-source endpoint security and SQL telemetry agent capable of auditing disconnected edge nodes offline.

- **[Yjs](https://github.com/yjs/yjs)** [![GitHub_Stars](https://img.shields.io/github/stars/yjs/yjs?style=social&color=white)](https://github.com/yjs/yjs/stargazers)  
  High-performance Conflict-Free Replicated Data Type (CRDT) library enabling tactical edge apps to collaborate offline and automatically merge divergent state upon reconnection.

- **[NATS & JetStream](https://github.com/nats-io/nats-server)** [![GitHub_Stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  Ultra-lightweight, high-performance open-source messaging system supporting leaf nodes and store-and-forward JetStream replication across intermittent DDIL edge-to-cloud links.

- **[rqlite](https://github.com/rqlite/rqlite)** [![GitHub_Stars](https://img.shields.io/github/stars/rqlite/rqlite?style=social&color=white)](https://github.com/rqlite/rqlite/stargazers)  
  Lightweight, distributed relational database built on SQLite and Raft consensus for resilient, zero-ops state storage across small edge clusters.

- **[Talos Linux](https://github.com/siderolabs/talos)** [![GitHub_Stars](https://img.shields.io/github/stars/siderolabs/talos?style=social&color=white)](https://github.com/siderolabs/talos/stargazers)  
  Modern, immutable, API-driven open-source Linux OS designed specifically for Kubernetes—eliminating SSH, shell access, and configuration drift on remote edge hardware.

- **[Skopeo](https://github.com/containers/skopeo)** [![GitHub_Stars](https://img.shields.io/github/stars/containers/skopeo?style=social&color=white)](https://github.com/containers/skopeo/stargazers)  
  Essential open-source command-line utility for inspecting, signing, and syncing container images between online registries, local OCI directories, and air-gapped edge registries.

- **[WasmEdge](https://github.com/WasmEdge/WasmEdge)** [![GitHub_Stars](https://img.shields.io/github/stars/WasmEdge/WasmEdge?style=social&color=white)](https://github.com/WasmEdge/WasmEdge/stargazers)  
  Lightweight, high-performance WebAssembly runtime optimized for cloud-native edge computing, IoT, and serverless workloads on resource-constrained devices.

- **[MicroK8s (Canonical)](https://github.com/canonical/microk8s)** [![GitHub_Stars](https://img.shields.io/github/stars/canonical/microk8s?style=social&color=white)](https://github.com/canonical/microk8s/stargazers)  
  Zero-ops, low-footprint open-source Kubernetes distribution featuring single-command offline side-loading and high-availability clustering for edge appliances.

- **[Meshtastic](https://github.com/meshtastic/firmware)** [![GitHub_Stars](https://img.shields.io/github/stars/meshtastic/firmware?style=social&color=white)](https://github.com/meshtastic/firmware/stargazers)  
  Open-source, off-grid LoRa mesh networking firmware providing long-range, low-power encrypted telemetry and GPS data transport in communications-denied terrain.

- **[Longhorn](https://github.com/longhorn/longhorn)** [![GitHub_Stars](https://img.shields.io/github/stars/longhorn/longhorn?style=social&color=white)](https://github.com/longhorn/longhorn/stargazers)  
  Cloud-native distributed block storage for Kubernetes designed for resilient, replicated persistent volumes on edge and air-gapped clusters.

- **[KubeEdge](https://github.com/kubeedge/kubeedge)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeedge/kubeedge?style=social&color=white)](https://github.com/kubeedge/kubeedge/stargazers)  
  CNCF graduated open-source system extending native containerized application orchestration to edge hosts, featuring local autonomy and metadata persistence during cloud disconnects.

- **[Automerge](https://github.com/automerge/automerge)** [![GitHub_Stars](https://img.shields.io/github/stars/automerge/automerge?style=social&color=white)](https://github.com/automerge/automerge/stargazers)  
  Open-source CRDT library for building local-first, offline-capable applications that synchronize state seamlessly when network connectivity returns.

- **[k0s](https://github.com/k0sproject/k0s)** [![GitHub_Stars](https://img.shields.io/github/stars/k0sproject/k0s?style=social&color=white)](https://github.com/k0sproject/k0s/stargazers)  
  Zero-friction, single-binary Kubernetes distribution with air-gap bundle support, ideal for edge, IoT, and disconnected deployments.

- **[Harvester](https://github.com/harvester/harvester)** [![GitHub_Stars](https://img.shields.io/github/stars/harvester/harvester?style=social&color=white)](https://github.com/harvester/harvester/stargazers)  
  Modern open-source Hyperconverged Infrastructure (HCI) solution built on Kubernetes, KubeVirt, and Longhorn providing unified VM and container orchestration on edge bare metal.

- **[LiteFS (Fly.io)](https://github.com/superfly/litefs)** [![GitHub_Stars](https://img.shields.io/github/stars/superfly/litefs?style=social&color=white)](https://github.com/superfly/litefs/stargazers)  
  FUSE-based distributed file system that transparently replicates SQLite databases across edge nodes with point-in-time recovery.

- **[Eclipse Zenoh](https://github.com/eclipse-zenoh/zenoh)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-zenoh/zenoh?style=social&color=white)](https://github.com/eclipse-zenoh/zenoh/stargazers)  
  Zero-overhead open-source pub/sub, storage, and query protocol written in Rust unifying data in motion and data at rest across microcontrollers, edge robots, and cloud clusters.

- **[Zot](https://github.com/project-zot/zot)** [![GitHub_Stars](https://img.shields.io/github/stars/project-zot/zot?style=social&color=white)](https://github.com/project-zot/zot/stargazers)  
  Lightweight, vendor-neutral, OCI-native open-source container image registry written in Go with built-in vulnerability scanning and minimal footprint for disconnected edge nodes.

- **[Zarf (Defense Unicorns)](https://github.com/zarf-dev/zarf)** [![GitHub_Stars](https://img.shields.io/github/stars/zarf-dev/zarf?style=social&color=white)](https://github.com/zarf-dev/zarf/stargazers)  
  Flagship open-source DevSecOps tool built specifically for air-gapped environments to declaratively package container images, Helm charts, Git repos, and manifests into single portable tarballs for disconnected deployment.

- **[OpenYurt](https://github.com/openyurtio/openyurt)** [![GitHub_Stars](https://img.shields.io/github/stars/openyurtio/openyurt?style=social&color=white)](https://github.com/openyurtio/openyurt/stargazers)  
  CNCF open-source edge computing platform originally created at Alibaba that turns standard Kubernetes clusters into edge-capable architectures with autonomous node survival mode.

- **[Kairos](https://github.com/kairos-io/kairos)** [![GitHub_Stars](https://img.shields.io/github/stars/kairos-io/kairos?style=social&color=white)](https://github.com/kairos-io/kairos/stargazers)  
  CNCF open-source immutable Linux meta-distribution transforming standard Ubuntu, Alpine, Rocky, or Debian images into bootable, P2P-mesh-capable edge Kubernetes nodes.

- **[Rancher Fleet](https://github.com/rancher/fleet)** [![GitHub_Stars](https://img.shields.io/github/stars/rancher/fleet?style=social&color=white)](https://github.com/rancher/fleet/stargazers)  
  GitOps-driven container management and deployment engine designed to manage up to a million Kubernetes clusters across edge and air-gapped environments.

- **[Flatcar Container Linux](https://github.com/flatcar/Flatcar)** [![GitHub_Stars](https://img.shields.io/github/stars/flatcar/Flatcar?style=social&color=white)](https://github.com/flatcar/Flatcar/stargazers)  
  Community-driven, immutable, minimal Linux OS designed for running containers securely at the edge with atomic A/B partition updates and ignition provisioning.

- **[Akri](https://github.com/project-akri/akri)** [![GitHub_Stars](https://img.shields.io/github/stars/project-akri/akri?style=social&color=white)](https://github.com/project-akri/akri/stargazers)  
  CNCF open-source Kubernetes resource interface that automatically discovers leaf IoT devices, IP cameras, USB sensors, and OPC-UA equipment at the edge and exposes them to pods.

- **[MicroShift (Red Hat)](https://github.com/openshift/microshift)** [![GitHub_Stars](https://img.shields.io/github/stars/openshift/microshift?style=social&color=white)](https://github.com/openshift/microshift/stargazers)  
  Lightweight open-source Kubernetes distribution optimized for small-form-factor edge devices and field-deployed compute nodes with minimal CPU and memory overhead.

- **[Hauler (Rancher Government Solutions)](https://github.com/hauler-dev/hauler)** [![GitHub_Stars](https://img.shields.io/github/stars/hauler-dev/hauler?style=social&color=white)](https://github.com/hauler-dev/hauler/stargazers)  
  Open-source "Airgap Swiss Army Knife" simplifying the collection, verification, and transport of OCI container images, Helm charts, and static files across disconnected boundaries.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Disconnected-Tactical-Edge-Computing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Disconnected-Tactical-Edge-Computing&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Disconnected & Tactical Edge Computing**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your team, SREs, and edge architecture community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and maintenance!
