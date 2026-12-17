---
title: "AI Cluster Networking"
slug: "ai-cluster-networking"
aliases:
  - "AI Cluster Networking"
tags:
  - "AI-Factories-Datacenters"
  - "Concepts"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "33504fc0-76f6-4a0a-87d3-426733e15fb5"
hex_code: "3ieqgq"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/concept.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:37:07.545Z"
cites:
  - "ersxho"
  - "8nu13m"
  - "9j3ovg"
  - "6xrfj9"
  - "def4wx"
  - "mfn7e8"
  - "6vbgfv"
  - "csqdbg"
  - "859lnf"
  - "dlzpzu"
---

# Defining and Describing AI Cluster Networking

*AI cluster networking is the fabric that lets many accelerators in separate servers work on one AI job.* [^ersxho] [^8nu13m]

In plain terms, it is the high-speed network that moves data between graphics processing units (GPUs) and custom AI accelerators (XPUs) so they can share the work. [^8nu13m] It is often called the "back-end" network, as distinct from the "front-end" network that connects users, storage and general-purpose servers. [^8nu13m] The requirements are especially demanding during model training, which calls for high scalability, high performance and low latency. [^ersxho] It matters to [[AI Factories]] because GPUs must work in clusters to be efficient, and a slow network can hold back that efficiency while the cost of the cluster keeps rising with its size. [^ersxho] Broadcom divides the back end further into scale-up and scale-out networks, each with its own role. [^8nu13m]

```mermaid
flowchart TD
    U[Users, storage, general-purpose servers] --- F[Front-end network]
    F --- A[AI cluster: GPUs and XPUs]
    A --- B[Back-end network]
    B --- SU[Scale-up]
    B --- SO[Scale-out]
```

# How It Works

In a common layout, GPUs in a rack connect to a top-of-rack switch, and those switches connect upward to spine switches. [^9j3ovg] NVIDIA promotes a variant called rail-optimized leaf-and-spine, which changes the cabling and logical layout to build resilience into the fabric. [^6xrfj9]

The main components are:

- **Accelerators and network interface cards (NICs).** Arista, for example, designs its Ethernet features to deliver packets reliably to NICs that support RoCE, a transport used over Ethernet. [^def4wx]
- **Switches.** Arista's 7800R4 spine delivers up to 460 terabits per second (Tbps), with 576 ports of 800 gigabits per second (800G) in one device. [^def4wx]
- **Fabric technology.** The two main choices are InfiniBand, a proprietary low-latency technology sourced mainly from Nvidia, and Ethernet, the open alternative. [^ersxho]
- **Traffic control and monitoring.** AI fabrics need lossless transport, adaptive routing around congestion and telemetry at microsecond granularity. [^mfn7e8]

The central limit is that the accelerators depend on one another. A single slow GPU link or network failure can cut cluster performance by up to 40%. [^mfn7e8] Traffic is also heavy and sustained, unlike the low-average, bursty load on traditional networks. [^8nu13m] At the facility level, power, cooling and space increasingly cap how large a cluster can grow in one building. [^6vbgfv]

%% Unsupported: the saved sources name scale-up and scale-out networks but the text defining each is cut off %%

# Uses in Context

- **Design:** The InfiniBand or Ethernet decision shapes resilience and room to grow. NVIDIA's reference architecture uses InfiniBand for GPU-to-GPU traffic and Ethernet for other traffic, including storage. [^6xrfj9]
- **Operations:** The measure to track is end-to-end job completion time, more than the uptime of any single switch or link. [^6xrfj9]
- **Staffing:** Far more network professionals can build and run Ethernet than InfiniBand, and more management tools are available for it. [^ersxho]
- **Procurement:** Buyers weigh lossless transport, congestion handling, telemetry and ease of management at scales of 100,000 or more accelerators, in addition to raw speed. [^mfn7e8]
- **Testing:** In a 2025 survey of 103 respondents, 95% called real-world workload emulation critical, though most lacked tools to replicate production-level AI workloads. [^csqdbg]
- **Finance:** Cisco reported more than $2 billion in AI infrastructure orders from webscale customers in fiscal 2025, double its $1 billion target. [^mfn7e8]

# Who Is Doing This

- **[[SemiAnalysis]]** publishes an AI Networking Model. [^859lnf]
- **Nvidia** is the main source of InfiniBand technology [^ersxho] and also offers an Ethernet platform, Spectrum-X. [^mfn7e8]
- **Arista Networks** sells Etherlink, a portfolio of standards-based Ethernet systems for AI, including 800G and 1600G platforms. [^def4wx]
- **Cisco** sells Ethernet networking for AI [^dlzpzu], including its Silicon One switching and routing chips. [^mfn7e8]
- **Broadcom** backs Ethernet as the dominant AI fabric, citing advances such as Fabric-Scheduled Ethernet and global load balancing. [^8nu13m]
- **HPE** offers AI data center networking under the HPE Juniper Networking name. [^ersxho]

# Where It Is Heading

- **March to April 2025:** In the Heavy Reading and Keysight survey, 55% of respondents were using 400G and 22% were trialing 1.6T. [^csqdbg]
- **June 2025:** The Ultra Ethernet Consortium finalized its 1.0 specification, part of Ethernet's gains against InfiniBand. [^mfn7e8]
- **October 2025:** Cisco announced the 8223, a 51.2 Tbps router for distributed AI. [^mfn7e8]
- **November 2026:** "Scale Across" was reported as an emerging way to link AI clusters across multiple data centers. [^6vbgfv]

Several sources expect Ethernet to lead. HPE expects it to become the dominant technology [^ersxho], and AHEAD says it is likely to carry most new AI cluster deployments within two years. [^6xrfj9] These are forecasts, some from parties that sell or deploy networks. AHEAD also notes that InfiniBand remains cost-competitive and needs far less tuning than Ethernet to reach comparable performance. [^6xrfj9]

[^ersxho]: [What is AI Data Center Networking | Glossary](https://www.hpe.com/us/en/what-is/ai-data-center-networking.html)
[^8nu13m]: [Networking for AI Clusters | AI Infrastructure | Switches](https://www.broadcom.com/topics/what-is-networking-for-ai)
[^9j3ovg]: [5 Things You Should Know About AI Networking](https://datacentre.solutions/blogs/5665-5-things-you-should-know-about-ai-networking)
[^6xrfj9]: [How the Network is Evolving to Support New AI Clusters - AHEAD](https://www.ahead.com/resources/how-the-network-is-evolving-to-support-new-ai-clusters/)
[^def4wx]: [AI Networking Center | Artificial Intelligence AI technology](https://www.arista.com/en/solutions/ai-networking)
[^mfn7e8]: [Buyer's guide to AI networking technology](https://www.networkworld.com/article/4087534/buyers-guide-to-ai-networking-technology.html)
[^6vbgfv]: [AI Clusters Are Moving Beyond a Single Data Center](https://www.computeforecast.com/news/ai-clusters-scale-across-networking-data-centers/)
[^csqdbg]: [Beyond the Bottleneck: AI Cluster Networking Report 2026](https://www.keysight.com/content/dam/keysight/en/doc/gate/ebooks/Beyond-the-Bottleneck-AI-Cluster-Networking-Report-2026.pdf)
[^859lnf]: [AI Networking Model](https://semianalysis.com/ai-networking-model/)
[^dlzpzu]: [AI Networking in Data Centers](https://www.cisco.com/site/us/en/solutions/artificial-intelligence/ai-networking-in-data-center/index.html)
