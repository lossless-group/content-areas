---
title: "Data Center Power Distribution and Conversion"
slug: "data-center-power-distribution-and-conversion"
aliases:
  - "Data Center Power Distribution and Conversion"
tags:
  - "AI-Factories-Datacenters"
  - "Concepts"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "e7647bc5-0d07-4fed-9d6c-562e03035c49"
hex_code: "c0gkf3"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/concept.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:37:47.785Z"
pairs_with: "Electrical Equipment Lead Times"
cites:
  - "3zst2p"
  - "a66ujn"
  - "166ipx"
  - "9odloj"
  - "62mjcs"
  - "ac2inn"
  - "bv5z38"
  - "dm8xl8"
  - "4hscos"
  - "3kfvm1"
  - "1nshu2"
  - "c9z1c1"
---

[[Electrical Equipment Lead Times]]

# Defining and Describing Data Center Power Distribution and Conversion

*Data center power distribution and conversion is the chain of equipment that takes electricity from the utility and steps it down and reshapes it until chips can use it.* [^3zst2p] [^a66ujn]

In plain terms, it is everything electrical between the utility feed and the rack, plus the conversion that continues inside the servers. [^3zst2p] [^a66ujn] Distribution moves power through the building. Conversion changes its voltage, or switches it between alternating current (AC), which grids deliver, and direct current (DC), which computing hardware uses. [^a66ujn] It applies from the design of a new facility through procurement and daily operation. [^3zst2p] [^166ipx] It matters for [[AI Factories]] because rack power is climbing from tens of kilowatts toward megawatt-class systems, making power delivery a primary design constraint. [^9odloj]

```mermaid
flowchart LR
    A[Utility feed, AC] --> B[Step-down transformers]
    B --> C[Switchboards]
    C --> D[UPS and batteries]
    D --> E[PDUs]
    E --> F[Server power supplies, AC to DC]
    F --> G[Board-level DC-DC conversion]
```

# How It Works

Most facilities receive bulk three-phase power from the utility at medium voltage, typically 13.2 kV to 115 kV, and higher at some hyperscale campuses. [^62mjcs] Definitions of the incoming range vary: [[Giga Energy]], an equipment maker, puts it at 4 kV to 46 kV depending on the utility. [^3zst2p]

The main components are:

- **Transformers and switchgear:** substation and medium-voltage transformers step voltage down, and switchboards route it. [^3zst2p] [^ac2inn]
- **Uninterruptible power supply (UPS):** conditions power and bridges disruptions, alongside standby generators. [^62mjcs]
- **Power distribution units (PDUs):** control and distribute power to IT equipment, with metering that can warn of overloads. [^166ipx]
- **Power supplies and DC-DC converters:** turn AC into DC inside the hardware and lower it for the electronics. [^a66ujn] [^bv5z38]

In a traditional design, power is converted to DC at the UPS, back to AC for distribution, and to DC again at each power supply. Every conversion loses energy and creates heat. [^a66ujn]

The other limit is current. Raising voltage lowers the current needed for a given power level, which cuts losses and copper. [^9odloj] This matters at AI densities: a first-generation Nvidia NVL72 rack draws 125 kW, and upcoming 144-GPU variants are expected to peak at 660 kW. [^dm8xl8] Heat sets a further bound. Nearly all power delivered to servers becomes heat, so cooling is itself one of the building's largest electrical loads. [^ac2inn]

# Uses in Context

- **Design:** engineers choose distribution voltages, such as 48 V within racks or 400 V and 800 V DC upstream, to reduce losses and raise power density. [^bv5z38] [^9odloj]
- **Procurement:** made-to-order substation transformers commonly take 40 to 100 weeks, according to Giga Energy. [^3zst2p] See [[Electrical Equipment Lead Times]].
- **Operations:** PDU metering at the inlet and branch circuit shows cabinet-level usage and remaining capacity. [^166ipx]
- **Resilience and cost:** [[Battery Energy Storage Systems]] provide backup and shave peak loads, including spikes from AI training. [^4hscos]
- **Finance:** one Research and Markets forecast, published as a paid press release, puts the data center power market at $22.08 billion in 2026 and $38.92 billion in 2032. [^3kfvm1]

# Who Is Doing This

- [[Schneider Electric]], [[Eaton]] and [[ABB Group]] supply data center power and infrastructure equipment, as do Vertiv and Siemens. [^1nshu2]
- [[Giga Energy]] makes transformers and says its vertical integration can halve lead times in many cases. [^3zst2p]
- Delta Electronics, Raritan and Rittal sell PDUs. [^166ipx]
- Microchip sells silicon carbide devices and controllers for the chain from the medium-voltage grid interface to the rack. [^9odloj] EPC offers gallium nitride transistors and reference designs for 48 V conversion. [^bv5z38]
- The Open Compute Project hosts the Diablo 400 specification, co-authored by Google, Meta and Microsoft, which moves power conversion and energy storage into a separate rack with ±400 V DC output. [^dm8xl8]
- Teledyne LeCroy sells oscilloscopes, probes and software for testing power conversion equipment. [^4hscos]

# Where It Is Heading

- **Early 2026:** [[Bloom Energy]], which sells into this market, reported that next-generation electrical architectures were moving from roadmaps to near-term designs. Its survey-based report expects about one in five data center campuses to exceed one gigawatt by 2030. [^c9z1c1]
- **June 2026:** DC distribution, with AC converted at the facility's edge, was gaining traction among operators and hardware vendors. [^a66ujn]
- **December 2026:** standards, protection methods and operating practices for 800 V DC were still catching up. "800 V DC" can mean a 0–800 V or a ±400 V arrangement, applied at rack, row or facility level. [^dm8xl8]
- **Next:** suppliers are developing solid-state transformers, which convert medium-voltage AC directly to high-voltage DC, and 100 kW power shelves intended to enable 1 MW racks. [^9odloj] [^4hscos] The sources here do not establish when either will be widely deployed.

[^3zst2p]: [Understanding data center power distribution: Key elements and ...](https://www.gigaenergy.com/blog/data-center-power-distribution)
[^a66ujn]: [The benefits of using direct current power for data centers](https://www.techtarget.com/news/The-benefits-of-using-direct-current-power-for-data-centers/857064/)
[^166ipx]: [Top 10: Power Distribution Unit Companies](https://datacentremagazine.com/top10/top-10-power-distribution-unit-companies)
[^9odloj]: [Data Center Power Distribution](https://www.microchip.com/en-us/solutions/data-centers-and-computing/data-center-solutions/power-distribution)
[^62mjcs]: [Data Center Power Fundamentals - Enercon](https://www.enercon.com/data-center-power-fundamentals/)
[^ac2inn]: [How Data Centers Work: Power, Cooling & Uptime](https://keentelengineering.com/how-data-centers-work)
[^bv5z38]: [GaN-based DC/DC Conversion for Data Center Applications | EPC](https://epc-co.com/epc/markets/data-center/dc-dc-converters)
[^dm8xl8]: [An introduction to 800VDC in the data center - DCD](https://www.datacenterdynamics.com/en/analysis/800vdc-power-data-center/)
[^4hscos]: [Data Center Power Conversion and Distribution](https://www.teledynelecroy.com/power/data-center)
[^3kfvm1]: [Data Center Power Market Forecast to Grow from $22.08 Billion (2026) to $38.92 Billion by 2032, Profiling ABB, Eaton, Schneider Electric, Vertiv & 20 Other Key Players](https://finance.yahoo.com/technology/articles/data-center-power-market-forecast-140100481.html)
[^1nshu2]: [Top 10 Data Center Equipment Suppliers in the United States (2026)](https://usdatacenterprojects.com/blog/top-10-data-center-equipment-suppliers-united-states)
[^c9z1c1]: [Bloom Energy 2026 Data Center Power Report](https://www.bloomenergy.com/wp-content/uploads/2026-power-report.pdf)
