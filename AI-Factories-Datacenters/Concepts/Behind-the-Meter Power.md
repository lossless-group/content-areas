---
title: "Behind-the-Meter Power"
slug: "behind-the-meter-power"
aliases:
  - "Behind-the-Meter Power"
tags:
  - "AI-Factories-Datacenters"
  - "Concepts"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "22b478bc-0f71-4dfd-9a01-c5f4ca3b74d9"
hex_code: "63b61n"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/concept.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:37:07.221Z"
pairs_with: "Power Scarcity for AI Load"
cites:
  - "5j19sb"
  - "24n12d"
  - "d6b20a"
  - "a2chlp"
  - "73v2h4"
  - "avzz9l"
  - "9axsu4"
  - "9sgkfy"
  - "2d8of8"
---

[[Power Scarcity for AI Load]]

# Defining and Describing Behind-the-Meter Power

*Behind-the-meter (BTM) power is electricity produced on the customer's side of the utility meter and used there without first passing through that meter.* [^5j19sb] [^24n12d]

In general energy use, the term covers rooftop solar, batteries and other customer-side resources at homes and businesses. [^5j19sb] [^24n12d] For AI datacenters, it usually means a power plant on or next to the site, owned or contracted by the operator, that feeds the computing load directly. [^d6b20a] It has drawn interest because of [[Power Scarcity for AI Load]]: getting a new datacenter connected to the grid can take five years or more in constrained markets. [^d6b20a] A BTM site may keep a grid connection for backup or shortfalls (often called co-located), or have none at all (fully islanded). [^a2chlp]

```mermaid
flowchart LR
    G1[Utility grid] -->|through utility meter| D1[Front of the meter datacenter]
    P2[On-site generation] --> D2[Co-located datacenter]
    G2[Utility grid] -.->|backup or shortfall| D2
    P3[On-site generation] --> D3[Fully islanded datacenter]
```

# How It Works

A datacenter BTM system starts with an energy source on the site. Power from a gas turbine or engine goes to the facility load without touching the utility grid in the islanded form. [^d6b20a] Developers are using mobile gas generators on semitrucks, aeroderivative turbines (designs derived from aircraft and warship engines), reciprocating engines and refurbished industrial turbines. [^73v2h4] Solar arrays, [[Battery Energy Storage Systems]] and energy management software are another set of components, used to supply and optimize power on-site. [^avzz9l]

Several limits shape the design:

- **Time:** Enverus Intelligence Research found that the time from entering an interconnection queue to commercial operation averaged more than 2,100 days for projects with a first power year in 2025, up roughly 60% since 2017. [^d6b20a] See [[Interconnection Queue Backlogs]].
- **Equipment:** Heavy-duty combined-cycle gas turbines, the most efficient option for baseload power, have long lead times and are largely unavailable. [^73v2h4]
- **Fuel:** Gas-fired sites depend on pipeline access, firm transport capacity and reliable upstream supply, and are exposed to regional price differences (basis). [^d6b20a]
- **Cost and labor:** On-site generation is capital intensive, and someone has to fuel, maintain and run the fleet. [^d6b20a]

# Uses in Context

- **Design:** The term separates co-located sites, which keep a grid link, from fully islanded sites. [^a2chlp]
- **Site selection:** For gas-powered projects, fuel supply now ranks alongside land cost and fiber connectivity in [[Data Center Site Selection]]. [^d6b20a]
- **Procurement:** Buyers can contract with independent power producers, rental fleet owners, oil and gas operators or utility affiliates. [^9axsu4]
- **Policy:** BTM power sold directly to the end user that never leaves the property generally falls outside Federal Energy Regulatory Commission (FERC) jurisdiction. [^a2chlp]
- **Finance:** Cleanview estimates AI datacenters can generate $10–12 million in revenue per megawatt per year, which explains why developers accept less efficient equipment to start sooner. [^73v2h4]
- **Utility bills and storage:** Outside the datacenter market, the term describes customer-side systems such as solar and batteries used to lower energy bills. [^5j19sb] [^24n12d]

# Who Is Doing This

- **[[Enphase Energy]]:** In April 2026, unveiled a solid-state transformer platform aimed at AI datacenters, including BTM energy storage designs. [^9sgkfy]
- **Williams:** Develops and operates BTM power systems for large customers such as datacenters. [^2d8of8]
- **Caterpillar:** Held the highest share among equipment makers, 33%, in the BTM datacenter projects Cleanview tracks. [^73v2h4]
- **DEPCOM Power:** Part of Koch Engineered Solutions, it delivers BTM solar and battery projects for datacenters, manufacturers and other high-load users. [^avzz9l]
- **Corley Energy:** Operates as a dedicated BTM independent power producer in the Permian Basin. [^9axsu4]
- **Meta, Microsoft, Amazon and Oracle:** Cleanview identified BTM projects from all four, pursued directly or through partners. [^73v2h4]

# Where It Is Heading

- **2025 onward:** Cleanview counted 59 datacenters with about 90 GW of announced capacity planning BTM power. About 82 GW of that had been announced since the start of 2025. [^73v2h4]
- **April 2026:** Enphase's platform announcement showed a supplier of distributed energy equipment targeting AI datacenters. [^9sgkfy]
- **May 2026:** Enverus reported that BTM gas projects were moving from announcement to groundbreaking, with avoidable mistakes in site and fuel planning already appearing. [^d6b20a]

How much announced capacity will be built is uncertain. The Bipartisan Policy Center counts 101 GW of announced BTM gas capacity for large loads, against 2 GW operating. [^a2chlp] Most projects say they intend to connect to the grid later. Whether and when they do will affect who pays to maintain the grid and what host communities absorb. [^a2chlp]

[^5j19sb]: [What does behind the meter (BTM) mean?](https://www.enelnorthamerica.com/insights/blogs/what-does-btm-behind-the-meter-mean)
[^24n12d]: [Behind-The-Meter: What You Need to Know](https://www.energysage.com/electricity/behind-the-meter-overview/)
[^d6b20a]: [Natural Gas Behind-the-Meter Power for Data Centers](https://www.enverus.com/blog/why-data-centers-are-looking-to-natural-gas-for-behind-the-meter-power/)
[^a2chlp]: [Why Data Centers are Going Behind the Meter](https://bipartisanpolicy.org/explainer/why-data-centers-are-going-behind-the-meter/)
[^73v2h4]: [Bypassing the Grid: How Data Center Developers Are Building Their Own Power Plants](https://cleanview.co/reports/behind-the-meter-data-centers)
[^avzz9l]: [Behind-the-Meter](https://www.depcompower.com/markets/behind-the-meter)
[^9axsu4]: [Who provides behind-the-meter power for AI data centers?](https://www.corleyenergy.com/btm-providers.html)
[^9sgkfy]: [Global Top 25 Companies Advancing Behind-the-Meter Battery Energy Storage Solutions](https://www.transpireinsight.com/blogdetails/global-top-25-behind-the-meter-energy-storage-companies)
[^2d8of8]: [Powering data centers: behind-the-meter power, explained](https://www.williams.com/2026/03/17/powering-data-centers-behind-the-meter-power-explained/)
