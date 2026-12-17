---
title: "Grid Interconnection"
slug: "grid-interconnection"
aliases:
  - "Grid Interconnection"
tags:
  - "AI-Factories-Datacenters"
  - "Concepts"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "235e7b21-d76c-4a7e-98a8-c4496ecd4e84"
hex_code: "ig5zk2"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/concept.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T02:50:57.505Z"
pairs_with: "Interconnection Queue Backlogs"
cites:
  - "6ho3hz"
  - "37opzs"
  - "1o62u8"
  - "2r9631"
  - "4i5moa"
  - "4ljsmk"
  - "79o1w5"
  - "1n9egp"
---

[[Interconnection Queue Backlogs]]

# Defining and Describing Grid Interconnection

*Grid interconnection is the process, and the physical link, that lets a new power plant, battery or large customer such as a datacenter connect to the electric grid.*

For a datacenter, it means getting the utility to study the requested load, agree on any upgrades, build them and energize the site. [^6ho3hz] For a generator or storage project, it is the set of rules the project must follow to connect and deliver energy. [^37opzs] The term also has a wider engineering meaning: tying local grids together at a synchronized frequency so they can exchange power (see [[Grid Synchronization]]). [^1o62u8] This entry focuses on connecting individual projects. It matters for [[AI Factories]] because securing reliable power can be the hardest part of choosing a datacenter site, and connection delays often kill projects. [^2r9631]

```mermaid
flowchart LR
    A[Load request] --> B[Impact study]
    B --> C[Facilities study, if upgrades are needed]
    B --> D[Interconnection agreement]
    C --> D
    D --> E[Construction and energization]
```

The diagram shows a typical datacenter path. [^6ho3hz]

# How It Works

A datacenter's request goes through these steps: [^6ho3hz]

- **Impact study:** the utility tests how the facility affects the grid under worst-case conditions, combining peak system demand, major equipment outages and the facility at full load.
- **Facilities study:** if upgrades are required, this sets out what must be built and what it will cost.
- **Interconnection agreement:** the parties negotiate terms once studies are complete and costs are assigned.
- **Construction and energization:** infrastructure is built and inspected, then power is switched on.

Generator projects follow a similar path, usually with feasibility, system impact and facilities studies. They apply with a deposit, eventually show they are likely to secure the land, and often must fund grid upgrades. A study may be redone if a project higher in the queue drops out. [^37opzs]

The main physical limit is that the power system lacks enough spare transmission and generation to serve dozens of gigawatts of new, high-utilization demand all the time. [^2r9631] Planning, permitting and building grid infrastructure can take 5 to 15 years, compared with 1 to 3 years for datacenters. [^4i5moa]

Timelines vary by region and project type. American Clean Power puts generator interconnection at up to four years. [^37opzs] Verse, which promotes battery storage as a faster route, puts datacenter grid connection at five to seven years in most US markets. [^6ho3hz] Long waiting lines are covered in [[Interconnection Queue Backlogs]].

# Uses in Context

- **Site selection:** a parcel with suitable land, permits, fiber and water can still fail if it cannot get a large enough grid connection. [^2r9631]
- **Facility design:** operators can use behind-the-meter [[Battery Energy Storage Systems]] to change what the grid sees when it evaluates a facility. [^6ho3hz]
- **Project finance:** for new energy projects, uncertainty over interconnection cost and schedule makes financing and permitting harder. [^4ljsmk]
- **Regulatory policy:** the Federal Energy Regulatory Commission (FERC) has linked interconnection delays and cost increases to grid reliability. [^4ljsmk]
- **Power system engineering:** "an interconnection" in North America can also mean a whole synchronous grid, running at a nominal 60 Hz. [^79o1w5]

# Who Is Doing This

- **FERC:** issued Order No. 2023 in July 2023 to reform the generator interconnection process. [^4ljsmk]
- **Utilities:** ComEd, PPL and Oncor have reported more gigawatts of datacenter applications than their historical peak demand. [^2r9631]
- **Camus Energy:** works with utilities to analyze local grid capacity and integrate flexible generation and demand. [^2r9631]
- **Verse:** promotes behind-the-meter battery storage as a way to reach interconnection faster. [^6ho3hz]
- **GridTracker:** through Interconnection.fyi, tracks interconnection queue requests across US and North American grid operators and utilities. [^1n9egp]
- **Advanced Energy United:** publishes a guide to how projects move through the interconnection queue, or fail to. [^4ljsmk]

# Where It Is Heading

- **Late 2023 to late 2024:** large-load interconnection requests at CenterPoint Energy in Texas rose 700%, from 1 GW to 8 GW. [^2r9631]
- **2026:** the International Energy Agency (IEA) reported record grid connection queues, with more than 2,500 GW of renewable, large-load and storage projects stalled worldwide. Regulators and system operators are adopting reforms and technologies to connect more capacity sooner. [^4i5moa]
- **Through 2030:** the IEA estimates that annual grid investment, now USD 400 billion, needs to rise about 50% to meet electricity demand. Whether investment and grid supply chains will scale up enough remains an open question. [^4i5moa]

[^6ho3hz]: [The Data Center Power Queue Crisis: Why Getting Grid Connection Takes Years and What's Actually Changing - Verse, Inc](https://verse.inc/blog/the-data-center-power-queue-crisis)
[^37opzs]: [Interconnection 101 – Fact Sheet](https://cleanpower.org/resources/interconnection/)
[^1o62u8]: [Explainer: What Are Grid Interconnections And What ...](https://cleanenergyforum.yale.edu/2022/03/09/explainer-what-are-grid-interconnections-and-what-complicates-them)
[^2r9631]: [Why Does It Take So Long to Connect a Data Center to the Grid?](https://www.camus.energy/blog/why-does-it-take-so-long-to-connect-a-data-center-to-the-grid)
[^4i5moa]: [Grids - Electricity 2026](https://www.iea.org/reports/electricity-2026/grids)
[^4ljsmk]: [The Interconnection Process Explained](https://advancedenergyunited.org/blog/interconnection_explainer/)
[^79o1w5]: [Wide area synchronous grid](https://en.wikipedia.org/wiki/Wide_area_synchronous_grid)
[^1n9egp]: [U.S. Data Center Records — Track Proposed, Under Construction, and Operational Facilities](https://www.interconnection.fyi/data-center)
