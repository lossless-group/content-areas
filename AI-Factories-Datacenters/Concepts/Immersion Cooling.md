---
title: "Immersion Cooling"
slug: "immersion-cooling"
aliases:
  - "Immersion Cooling"
tags:
  - "AI-Factories-Datacenters"
  - "Concepts"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "3cff54c4-57de-4a3a-9b96-e6a1615265d6"
hex_code: "2ksq82"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/concept.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:39:13.029Z"
cites:
  - "btyiif"
  - "9uv0t1"
  - "93dh7l"
  - "5k64tz"
  - "izkeag"
  - "dslv3u"
  - "47ypd8"
  - "39i5kl"
  - "8inezn"
---

# Defining and Describing Immersion Cooling

*Immersion cooling removes heat by submerging servers or their components in a liquid that conducts heat but not electricity.* [^btyiif] [^9uv0t1]

The liquid touches the hot parts directly, absorbs their heat and passes it to a heat exchanger. [^93dh7l] [^5k64tz] It is one of several [[Liquid Cooling Systems]], alongside [[Direct-to-Chip Liquid Cooling]] and rear-door rack cooling. [^izkeag] It applies mainly to high-density computing, including AI, high-performance computing and cryptocurrency mining. [^9uv0t1] [^dslv3u]

It matters for [[AI Factories]] because rack power is rising. One 2026 market brief puts an NVIDIA GB200 NVL72 rack at roughly 120 to 132 kW, against about 8 kW for an average enterprise rack. The same brief says direct-to-chip, not immersion, is now standard for rack-scale AI. [^47ypd8]

```mermaid
flowchart LR
    A[Servers in dielectric fluid] --> B{Does the fluid boil?}
    B -->|No: single-phase| C[Pump warm liquid to heat exchanger]
    B -->|Yes: two-phase| D[Vapor rises to condenser]
    C --> E[Cooled liquid returns]
    D --> E
    E --> A
```

# How It Works

Servers sit in a tank or enclosure filled with dielectric (electrically non-conductive) fluid. [^39i5kl] [^93dh7l] Common fluid families are synthetic hydrocarbons, natural and synthetic esters, polyalphaolefins and fluorochemicals. [^93dh7l] Fans must be removed from the servers and power supplies before submersion. [^dslv3u]

There are two designs:

- **Single-phase:** the fluid stays liquid. A coolant distribution unit (CDU) pumps warm fluid out of the tank, and a heat exchanger moves the heat to facility water or outside air. [^39i5kl]
- **Two-phase:** a fluid with a low boiling point, typically a fluorocarbon, boils on the hot components. The vapor rises to a condenser, turns back into liquid and returns to the bath. [^93dh7l] [^39i5kl] This transfers heat more effectively than single-phase. [^93dh7l]

This differs from water-block cooling, where water stays in a sealed loop, isolated from the electronics, and picks up heat indirectly. [^btyiif]

The main efficiency measure cited is [[Power Usage Effectiveness]] (PUE), total facility energy divided by IT energy. Asperitas, an immersion cooling company, says immersion can bring PUE below 1.1, compared with a global average it puts at 1.55. It also says removing fans saves over 10% of IT power. [^5k64tz] These are vendor figures.

The physical constraint is the fluid: it contacts live electronics, so its electrical conductivity must be low enough not to disrupt them. [^btyiif]

# Uses in Context

- **Facility design:** operators weigh immersion as a way to pack more compute into less space and reduce reliance on air conditioning. [^5k64tz] [^izkeag]
- **Heat reuse:** because the liquid can capture the IT equipment's heat, immersion paired with warm water cooling is presented as ready for heat reuse. [^5k64tz]
- **Procurement:** buyers choose between single-phase and two-phase systems and need to check compatibility with existing infrastructure and room to scale. [^9uv0t1]
- **Edge and modular deployment:** Japanese telecom provider KDDI used single-phase immersion with GIGABYTE servers to build small, container-type edge data centers. [^39i5kl]
- **Market analysis:** Mordor Intelligence segments the data center market by phase type, fluid, application, data center type and geography. [^8inezn]

# Who Is Doing This

- [[Eaton]] supplies immersion cooling components for data centers. [^9uv0t1]
- [[Submer Group]] develops immersion cooling and its own SmartCoolant, a synthetic dielectric fluid it describes as biodegradable and non-hazardous. [^btyiif]
- [[LiquidStack]] is named by Mordor Intelligence as a major player in data center immersion cooling, alongside DCX, Submer and Green Revolution Cooling (GRC). [^8inezn]
- GIGABYTE sells immersion-ready servers, single-phase tanks and coolants, and also offers two-phase solutions. Its servers are compatible with systems from Asperitas, GRC and Submer. [^39i5kl]
- Vertiv also appears on Mordor Intelligence's list of major players. [^8inezn]

# Where It Is Heading

- **January 2026:** NVIDIA chief executive Jensen Huang said the Vera Rubin rack is 100% liquid-cooled using 45°C water, and that at that temperature a data center does not need a chiller. LiquidStack chief executive Joe Capes said chillers could still play a role. [^47ypd8] The announcement concerns liquid cooling and does not establish demand for immersion specifically.
- **2026:** Mordor Intelligence puts the data center immersion cooling market at USD 0.50 billion, at manufacturer selling prices, with 0.63 GW of thermal capacity delivered. [^8inezn]
- **2027 to 2032:** Mordor forecasts revenue rising from USD 1.72 billion to USD 5.76 billion. The forecast depends on planned data centers opening and on immersion winning equipment orders within them, and AI platform specifications affect how much it wins. [^8inezn] The steep jump expected in 2027 should be treated as an estimate, not booked demand.

[^btyiif]: [What Is Immersion Cooling?](https://submer.com/blog/what-is-immersion-cooling/)
[^9uv0t1]: [Immersion cooling data center](https://www.eaton.com/us/en-us/markets/data-centers/data-center-cooling/liquid-cooling/immersion-cooling-data-center.html)
[^93dh7l]: [Immersion cooling](https://en.wikipedia.org/wiki/Immersion_cooling)
[^5k64tz]: [What is Immersion Cooling? A Complete Guide](https://www.asperitas.com/what-is-immersion-cooling)
[^izkeag]: [What Is Immersion Cooling for Data Centers? - How It Works](https://www.parkplacetechnologies.com/blog/what-is-immersion-cooling-data-centers/)
[^dslv3u]: [What Is Immersion Cooling?](https://www.supermicro.com/en/glossary/immersion-cooling)
[^47ypd8]: [Liquid and Immersion Cooling Outlook 2026-2034: Key Signals](https://www.meticulousresearch.com/blog/394/liquid-and-immersion-cooling-outlook-2026-2034-key-signals-technology-shifts)
[^39i5kl]: [What Is Immersion Cooling and How Does It Work? - GIGABYTE Global](https://www.gigabyte.com/glossary/immersion-cooling)
[^8inezn]: [Data Center Immersion Cooling Market Size, Growth & Competition 2027 – 2032](https://www.mordorintelligence.com/industry-reports/immersion-cooling-market-in-data-centers)
