---
title: "Data Center Site Selection"
slug: "data-center-site-selection"
aliases:
  - "Data Center Site Selection"
tags:
  - "AI-Factories-Datacenters"
  - "Concepts"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "7ea4f847-1c6a-47b9-986d-02291c6b7635"
hex_code: "dm5c0z"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/concept.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:37:44.251Z"
pairs_with: "Permitting and Community Opposition"
cites:
  - "b59ze1"
  - "84m9ju"
  - "d5l2oe"
  - "6uwq2q"
  - "8822kl"
  - "7pxwtw"
  - "6zxy0g"
  - "dnvtf9"
---

# Defining and Describing Data Center Site Selection

*Data center site selection is the work of finding land, and proving it can be powered, permitted and built on the schedule a project needs.* [^b59ze1]

Put simply, it asks whether a piece of land can carry a given electrical load, by a given date, at a cost the project can bear. [^b59ze1] It applies before a developer commits land, capital or a tenant date, and its main purpose is to avoid committing them to a site that cannot be powered or permitted in time. [^b59ze1] It matters for AI datacenters because they may require upwards of 200 megawatts (MW), compared with the more than 100 MW that hyperscale cloud facilities typically consume. [^84m9ju] Skipping early-stage assessment can lead to costly delays and wasted resources. [^84m9ju]

The process narrows from a project brief to sites ready for diligence and design. [^b59ze1]

```mermaid
flowchart LR
    A[Project brief] --> B[Wide screen]
    B --> C[Short list]
    C --> D[Validated sites]
    D --> E[Diligence and design]
```

# How It Works

The first filter is deliverable power at a named point of [[Grid Interconnection]], with a date. [^b59ze1] Candidate sites then pass through further checks: [^b59ze1]

- **Power:** deliverable megawatts, queue position, required upgrades and energization date, evidenced by documents such as a utility will-serve letter or interconnection study.
- **Land and zoning:** parcel size and control, permitted use, wetlands and flood constraints.
- **Fiber and latency:** diverse routes, carrier access and delay to key markets.
- **Water and climate:** water supply, discharge limits and ambient conditions for cooling.
- **Community and permitting risk:** whether a by-right path exists and whether a moratorium is possible.

Cost, incentives, labor and hazards also enter the ranking. [^b59ze1] The outputs are a ranked short list, a sourced validation file for each site and a reserve site. [^b59ze1]

Scale sets the difficulty: some clients are seeking up to 600 MW for a deployment. [^84m9ju] Sites need access to a scalable grid or on-site generation, and options include microgrids, [[Battery Energy Storage Systems]], small modular nuclear reactors, fuel cells and natural gas plants. [^84m9ju]

Noise is a physical limit too. A 100 MW data center produces a constant hum at 80 decibels, which can draw objections from residents and create permitting trouble. [^d5l2oe]

# Uses in Context

- **Design:** water availability and climate are assessed against the planned cooling approach, which ties siting to [[Water Use in Data Center Cooling]]. [^b59ze1]
- **Operations and IT planning:** organizations choosing a facility start by defining their services, cabinet counts and network equipment, including room to grow. [^6uwq2q]
- **Procurement:** transformer procurement for uninterruptible power supplies has stretched to six months or longer, one of the [[Electrical Equipment Lead Times]] complicating development decisions. [^8822kl]
- **Policy:** many regions offer sales, property and energy tax abatements to attract data centers. [^7pxwtw]
- **Community engagement:** operators are advised to learn the interests of elected officials, regulators and community groups, a core concern of [[Permitting and Community Relations]]. [^7pxwtw]
- **Finance:** site selection aims to reduce the risk of putting capital into land that cannot be energized or entitled on time. [^b59ze1]

%% Unsupported: the requested pairing "Permitting and Community Opposition" is not in the list of existing entries, so it was not linked; "Permitting and Community Relations" was linked as the closest existing entry. %%

# Who Is Doing This

- **[[STACK Infrastructure]]:** a data center provider that co-produced a 2020 report series with Data Center Frontier on site selection and local stakeholders. [^7pxwtw]
- **Build:** a development firm that takes data center projects from site selection to shovel-ready. [^b59ze1]
- **Ramboll:** a consultancy that publishes guidance on technical, environmental and social site criteria and has a global data center practice for environment and health. [^84m9ju]
- **BDO:** publishes a site selection guide covering infrastructure assessment, financial optimization and community considerations. [^8822kl]
- **Yes Energy:** sells a dataset that tracks upcoming changes to US generation, transmission and demand for prospecting new sites. [^d5l2oe]
- **Loudoun County, Virginia:** a local government that branded a corridor of facilities "Data Center Alley." [^7pxwtw]

# Where It Is Heading

- **December 2025:** Ramboll noted that latency is less critical for AI data centers, allowing more location flexibility. [^84m9ju] This is not a settled view: BDO's undated guide says proximity to end users is taking precedence over traditional siting factors. [^8822kl]
- **January 2026:** A JLL outlook highlighted "speed-to-power" strategies for faster energy access and a shift toward AI inference workloads. [^6zxy0g]
- **2026:** S&P Global's 451 Research expected constraints to affect where and how fast data centers are built, with some proposed facilities delayed or never built. [^dnvtf9] It also said how much AI infrastructure will be needed, and where, remains hard to know. [^dnvtf9]
- **December 2026:** Build's guidance, updated this month, holds that power decides most sites. [^b59ze1]

[^b59ze1]: [Data Center Site Selection: Criteria, Process, Who to Hire - Build Inc.](https://build.inc/learn/ai-site-selection/data-centers)
[^84m9ju]: [Data center site selection: criteria for successful development](https://www.ramboll.com/en-us/insights/resilient-societies-and-liveability/data-center-site-selection-criteria)
[^d5l2oe]: [Three Things to Know Before Locating Your Next Data Center](https://www.yesenergy.com/blog/three-things-to-know-data-center-location)
[^6uwq2q]: [Effective data center site selection: 10 key considerations](https://www.flexential.com/resources/blog/essential-considerations-effective-data-center-site-selection)
[^8822kl]: [BDO's Strategic Guide to Data Center Site Selection](https://www.bdo.com/insights/industries/technology/strategic-guide-to-data-center-site-selection)
[^7pxwtw]: [Data Center Site Selection: Know Your Local Stakeholders](https://www.datacenterfrontier.com/site-selection/article/11428625/data-center-site-selection-know-your-local-stakeholders)
[^6zxy0g]: [2026 global data center outlook - DCD](https://www.datacenterdynamics.com/en/whitepapers/2026-global-data-center-outlook/)
[^dnvtf9]: [2026 Trends in Data Center Services & Infrastructure](https://www.spglobal.com/content/dam/spglobal/energy/en/documents/news-research/special-reports/E-0326-2026-Trends-Report-Preview-Data-Center-Services-Infrastructure.pdf)
