# Awesome-Disconnected-Tactical-Edge-Computing

# Top Disconnected & Tactical Edge Computing Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Air-Gapped Kubernetes, DDIL (Denied, Degraded, Intermittent, Limited) Operations, Tactical Edge OS, Offline Artifact Packaging & Edge AI Inference*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Disconnected & Tactical Edge Computing**. These tools enable resilient compute, container orchestration, peer-to-peer state synchronization, hardened immutable operating systems, air-gapped DevSecOps packaging, and local AI inference across forward-deployed military hardware, remote industrial sites, vessels, and Denied, Degraded, Intermittent, and Limited (DDIL) network environments.

**Examples** include Palantir Tactical Edge Deployments, Anduril, Second Front Systems, Chainguard, Spectro Cloud, Rancher, Red Hat OpenShift, AWS Snowcone, Azure Stack Edge, and Scale Computing (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, lightweight Kubernetes distributions (K3s, MicroK8s, Talos), air-gapped GitOps bundlers (Zarf, Hauler), edge orchestration frameworks (KubeEdge, OpenYurt), and local-first CRDT/mesh sync engines — ideal for defense software engineers, edge architects, SREs, and embedded/IoT systems developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Edge AI & Tactical Edge Deployments](https://palantir.com)**  
  Mission-critical edge software stack deploying Foundry ontologies, sensor fusion, and AI models onto ruggedized forward-deployed hardware with asynchronous cloud synchronization when connectivity returns.

- **[Anduril Lattice OS & Tactical Edge Nodes](https://anduril.com)**  
  Autonomous edge command-and-control platform operating across distributed sensors, drones, and ruggedized field nodes in bandwidth-constrained and contested environments.

- **[Second Front Systems (Game Warden)](https://secondfront.com)**  
  Accredited DevSecOps platform enabling software teams to package, secure, and deploy cloud-native applications into classified, air-gapped, and tactical edge environments.

- **[Chainguard (Chainguard Images & Enforce)](https://chainguard.dev)**  
  Software supply-chain security platform providing minimal, distroless, zero-CVE hardened container images and cryptographic SLSA attestations ideal for air-gapped edge deployments.

- **[Spectro Cloud (Palette Edge)](https://spectrocloud.com)**  
  Enterprise Kubernetes management platform built for disconnected edge fleets offering immutable OS + K8s image building, zero-touch onboarding, and local autonomous lifecycle management.

- **[SUSE Rancher Prime & Edge](https://rancher.com)**  
  Enterprise Kubernetes management suite supporting lightweight edge clusters (K3s/RKE2), SLE Micro immutable OS, and air-gapped Fleet GitOps synchronization.

- **[Red Hat OpenShift & Red Hat Device Edge](https://redhat.com)**  
  Enterprise Kubernetes platform supporting disconnected registry mirroring, single-node OpenShift (SNO), and MicroShift for resource-constrained tactical edge devices.

- **[AWS Snowcone & AWS Snowball Edge](https://amazon.com)**  
  Ruggedized, portable edge computing and data transfer appliances running local EC2 instances, AWS IoT Greengrass, and S3-compatible storage in completely disconnected locations.

- **[Microsoft Azure Stack Edge](https://microsoft.com)**  
  Cloud-managed, ruggedized edge computing appliance with integrated hardware GPU acceleration for running local Kubernetes workloads and AI inference offline.

- **[Scale Computing (SC//Platform)](https://scalecomputing.com)**  
  Self-healing hyperconverged edge computing and virtualization platform engineered for autonomous operation at remote retail, industrial, and tactical sites without local IT staff.

## Open-Source GitHub Projects

- **[Zarf (Defense Unicorns)](https://github.com)**  
  Flagship open-source DevSecOps tool built specifically for air-gapped environments to declaratively package container images, Helm charts, Git repos, and manifests into single portable tarballs for disconnected deployment.

- **[K3s (Rancher / CNCF)](https://github.com)**  
  Lightweight, CNCF-certified Kubernetes distribution packaged as a single <100MB binary with an air-gap image bundle mode, purpose-built for resource-constrained edge and tactical nodes.

- **[Talos Linux](https://github.com)**  
  Modern, immutable, API-driven open-source Linux OS designed specifically for Kubernetes—eliminating SSH, shell access, and configuration drift on remote edge hardware.

- **[Kairos](https://github.com)**  
  CNCF open-source immutable Linux meta-distribution transforming standard Ubuntu, Alpine, Rocky, or Debian images into bootable, P2P-mesh-capable edge Kubernetes nodes.

- **[MicroShift (Red Hat)](https://github.com)**  
  Lightweight open-source Kubernetes distribution optimized for small-form-factor edge devices and field-deployed compute nodes with minimal CPU and memory overhead.

- **[MicroK8s (Canonical)](https://github.com)**  
  Zero-ops, low-footprint open-source Kubernetes distribution featuring single-command offline side-loading and high-availability clustering for edge appliances.

- **[KubeEdge](https://github.com)**  
  CNCF graduated open-source system extending native containerized application orchestration to edge hosts, featuring local autonomy and metadata persistence during cloud disconnects.

- **[OpenYurt](https://github.com)**  
  CNCF open-source edge computing platform originally created at Alibaba that turns standard Kubernetes clusters into edge-capable architectures with autonomous node survival mode.

- **[Akri](https://github.com)**  
  CNCF open-source Kubernetes resource interface that automatically discovers leaf IoT devices, IP cameras, USB sensors, and OPC-UA equipment at the edge and exposes them to pods.

- **[Hauler (Rancher Government Solutions)](https://github.com)**  
  Open-source "Airgap Swiss Army Knife" simplifying the collection, verification, and transport of OCI container images, Helm charts, and static files across disconnected boundaries.

- **[Skopeo](https://github.com)**  
  Essential open-source command-line utility for inspecting, signing, and syncing container images between online registries, local OCI directories, and air-gapped edge registries.

- **[Zot](https://github.com)**  
  Lightweight, vendor-neutral, OCI-native open-source container image registry written in Go with built-in vulnerability scanning and minimal footprint for disconnected edge nodes.

- **[Harvester](https://github.com)**  
  Modern open-source Hyperconverged Infrastructure (HCI) solution built on Kubernetes, KubeVirt, and Longhorn providing unified VM and container orchestration on edge bare metal.

- **[NATS & JetStream](https://github.com)**  
  Ultra-lightweight, high-performance open-source messaging system supporting leaf nodes and store-and-forward JetStream replication across intermittent DDIL edge-to-cloud links.

- **[Eclipse Zenoh](https://github.com)**  
  Zero-overhead open-source pub/sub, storage, and query protocol written in Rust unifying data in motion and data at rest across microcontrollers, edge robots, and cloud clusters.

- **[Syncthing](https://github.com)**  
  Continuous, decentralized, peer-to-peer open-source file synchronization engine capable of syncing mission datasets and artifacts across local LAN/mesh links with zero internet access.

- **[Automerge & Yjs (Local-First CRDT Sync Engines)](https://github.com)**  
  Open-source Conflict-Free Replicated Data Type (CRDT) libraries enabling tactical edge apps to collaborate offline and automatically merge divergent state without conflicts upon reconnection.

- **[Ollama & llama.cpp](https://github.com)**  
  High-efficiency open-source LLM inference engines running quantized foundation models locally on edge CPUs and ruggedized GPUs with zero external API dependencies.

- **[Meshtastic](https://github.com)**  
  Open-source, off-grid LoRa mesh networking firmware providing long-range, low-power encrypted telemetry and GPS data transport in communications-denied terrain.

- **[Flatcar Container Linux](https://github.com)**  
  Community-driven, immutable, minimal Linux OS designed for running containers securely at the edge with atomic A/B partition updates and ignition provisioning.

### Additional Strong Open-Source Options

- **[rqlite](https://github.com)** — Lightweight, distributed relational database built on SQLite and Raft consensus for resilient, zero-ops state storage across small edge clusters.
- **[LiteFS (Fly.io)](https://github.com)** — FUSE-based distributed file system that transparently replicates SQLite databases across edge nodes with point-in-time recovery.
- **[wazuh-agent / Osquery](https://github.com)** — Lightweight open-source endpoint security and SQL telemetry agent capable of auditing disconnected edge nodes offline.
