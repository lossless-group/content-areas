---
title: "Power Usage Effectiveness"
slug: "power-usage-effectiveness"
aliases:
  - "Power Usage Effectiveness"
tags:
  - "AI-Factories-Datacenters"
  - "Concepts"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "2d513c63-7a3e-42f1-8b61-b4a811730cfc"
hex_code: "30bna7"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/concept.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:39:59.521Z"
cites:
  - "51dhgo"
  - "6dswql"
  - "nhg1ks"
  - "8bc6dj"
  - "b299h1"
  - "89ybs1"
  - "3pi63v"
  - "islc7e"
  - "4prp9b"
  - "8vuiq9"
---

# Defining and Describing Power Usage Effectiveness

*Power Usage Effectiveness (PUE) shows how much energy a data center draws for each unit that reaches its computing equipment.* [^51dhgo]

PUE is total facility energy divided by IT equipment energy. [^51dhgo] [^6dswql] A score of 1.0 is the ideal, meaning all energy goes to IT equipment, and higher numbers mean more is spent on overhead such as cooling, power distribution and lighting. [^nhg1ks] [^8bc6dj] At 2.0, each watt of IT power is matched by another watt of overhead. [^nhg1ks] Operators apply it to a data center facility to track efficiency over time and to measure the effect of changes. [^b299h1] The metric matters for AI because data centers built for AI are one of the drivers of record U.S. electricity demand. [^89ybs1]

```mermaid
flowchart LR
    A[Total facility energy] --> B[IT equipment: compute, storage, networking]
    A --> C[Overhead: cooling, power delivery losses, lighting]
    B --> D[PUE = total facility energy / IT equipment energy]
    A --> D
```

# How It Works

The calculation needs two measurements over the same facility:

- **Total facility energy** covers all loads, including IT equipment, cooling, power delivery components and lighting. It is typically measured at or near the utility meter. [^6dswql] [^3pi63v]
- **IT equipment energy** is what feeds compute, storage and networking gear, plus control equipment such as workstations and monitors. [^6dswql] It is typically measured from power distribution units (PDUs). [^3pi63v]

In an example from [[Digital Realty]], a site that uses 50,000 kWh in total and 40,000 kWh on IT equipment has a PUE of 1.25. [^3pi63v] The inverse measure, data center infrastructure efficiency (DCiE), would be 80%. [^3pi63v]

For a benchmark, respondents to the [[Uptime Institute]]'s 2025 Global Data Center Survey had an average PUE of 1.54. [^nhg1ks]

Operators can lower the ratio with free-air cooling or [[Liquid Cooling Systems]], more efficient UPS systems and PDUs, and hot and cold aisle layouts. [^8bc6dj]

Several limits affect what the number means:

- **Climate:** PUE does not account for the climate where a data center is built. [^51dhgo]
- **Boundaries:** Teams differ in which subsystems they count, and shared or mixed-use equipment can be hard to measure separately. [^6dswql]
- **Scope:** PUE does not address hardware efficiency, energy productivity or environmental performance. [^islc7e] Water consumption is tracked separately through [[Water Usage Effectiveness]]. [^8bc6dj]

# Uses in Context

- **Operations:** Teams monitor PUE in real time with data center infrastructure management (DCIM) software to find waste, such as underused cooling systems. [^4prp9b]
- **Retrofits:** A drop in PUE after a cooling upgrade or aisle containment project is used as evidence that the change worked. [^4prp9b]
- **Design:** Building architects, along with operators and facility technicians, use it to judge how energy efficient data center buildings are. [^51dhgo]
- **Cost control:** Tracking the ratio helps operators keep energy consumption and costs down. [^b299h1]
- **Sales:** Efficient providers use low scores to attract environmentally minded clients. [^4prp9b]
- **Policy:** PUE reporting is a regulatory requirement in some places, including the European Union. [^4prp9b]

# Who Is Doing This

- **Uptime Institute:** Surveys data center operators and reports average PUE. [^nhg1ks]
- **Digital Realty:** Publishes guidance on calculating PUE and using it to benchmark energy use over time. [^3pi63v]
- **The Green Grid:** The industry group whose members created PUE in 2007. [^8vuiq9]
- **ISO/IEC:** Published PUE as a global standard, ISO/IEC 30134-2:2016. [^51dhgo]
- **Google:** Measures PUE continuously across its data center fleet and publishes quarterly, trailing twelve-month and campus-level figures. [^nhg1ks]
- **Vertiv:** Publishes guidance on measurement points and the difficulty of comparing PUE between facilities. [^6dswql]

# Where It Is Heading

- **2025:** Google reported a fleet-wide average PUE of 1.09, which it calculated as 83% less overhead energy than the Uptime survey average of 1.54. [^nhg1ks]
- **Q1 2026:** Google's quarterly fleet PUE was 1.08, with a trailing twelve-month figure of 1.09. [^nhg1ks]
- **September 2026:** The U.S. Energy Information Administration projected record U.S. power consumption in 2026 and 2027, driven partly by AI data centers. [^89ybs1] This raises the stakes for facility efficiency, but PUE alone will not show how much useful computing that power produces. [^islc7e] [^8bc6dj]

It is uncertain whether broader metrics will gain ground alongside PUE. Researchers argued in 2016 that the industry should adopt and systematically report more comprehensive ones. [^islc7e]

%% Unsupported: no source gives a forecast for PUE levels, upcoming changes to the standard or scheduled regulatory changes. %%

[^51dhgo]: [Power usage effectiveness](https://en.wikipedia.org/wiki/Power_usage_effectiveness)
[^6dswql]: [What Is PUE (Power Usage Effectiveness) and What Does It Measure?](https://www.vertiv.com/en-us/about/news-and-events/articles/educational-articles/what-is-pue-power-usage-effectiveness-and-what-does-it-measure/)
[^nhg1ks]: [Power usage effectiveness](https://datacenters.google/efficiency/)
[^8bc6dj]: [What is Power Usage Effectiveness (PUE) and How Is It Measured?](https://www.lunavi.com/blog/what-is-power-usage-effectiveness-pue-and-how-is-it-measured)
[^b299h1]: [What is PUE (power usage effectiveness)?](https://www.techtarget.com/news/What-is-PUE-power-usage-effectiveness/857810/)
[^89ybs1]: [US power use to beat record highs in 2026 and 2027 as AI use surges, EIA ...](https://www.reuters.com/business/energy/us-power-use-beat-record-highs-2026-2027-ai-use-surges-eia-says-2026-09-09/)
[^3pi63v]: [What is Power Usage Effectiveness (PUE)?](https://www.digitalrealty.com/resources/blog/what-is-power-usage-effectiveness)
[^islc7e]: [Power usage effectiveness in data centers: overloaded and underachieving](https://www.sciencedirect.com/science/article/abs/pii/S1040619016300446)
[^4prp9b]: [What is power usage effectiveness (PUE) in data centers? Overview, limitations, and solutions - Infineon Developer Community](https://community.infineon.com/t5/Blogs/What-is-power-usage-effectiveness-PUE-in-data-centers-Overview-limitations-and/ba-p/1203256)
[^8vuiq9]: [What Is Power Usage Effectiveness And How To Calculate It](https://powerlabstech.com/resources/blog/posts/what-is-power-usage-effectiveness-and-how-to-calculate-it)
