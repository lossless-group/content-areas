---
title: "Rack Density Outrunning Air Cooling"
slug: "rack-density-outrunning-air-cooling"
aliases:
  - "Rack Density Outrunning Air Cooling"
tags:
  - "AI-Factories-Datacenters"
  - "Issues"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "474338c7-03cd-47ad-9db8-610dfab5991f"
hex_code: "96516t"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/issue.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T02:50:57.401Z"
pairs_with: "Direct-to-Chip Liquid Cooling"
cites:
  - "31ovns"
  - "1qsvgu"
  - "8ps2pi"
  - "6g7bp3"
  - "3o3clg"
  - "b4rbsd"
  - "2pwdlc"
---

[[Direct-to-Chip Liquid Cooling]]

# The Problem

*AI racks now draw more power, and so give off more heat, than air cooling alone can remove, while many data halls were built around air. [^31ovns] [^1qsvgu]*

The pressure is sharpest in [[AI Factories]] and other GPU halls: NVIDIA GB300 NVL72 racks are rated for up to 140 kW each, a load that engineering firm FEA says air alone cannot handle. [^31ovns] Air remains the incumbent architecture in the vast majority of data halls, and the airflow, fan power and floor space it needs rise steeply as racks get denser. [^1qsvgu] The usual answer for AI racks is [[Direct-to-Chip Liquid Cooling]], which runs coolant through cold plates on processors, [^31ovns] [^1qsvgu] but adding it means fitting a liquid loop into a building, sometimes one that has to keep operating. [^31ovns] The constraint therefore concerns existing facilities as much as cooling hardware: owners are asking where the pipe goes, how much redundancy the liquid path needs and whether their building can take it at all. [^31ovns]

# Who It Constrains and How Much

**[[Data Center Operators]].** AFCOM's State of the Data Center survey put average rack density at 27 kW in 2026, up from 16 kW in 2025. [^8ps2pi] Estimates of where air stops working differ:

| Source | Stated air-cooling range or limit |
|---|---|
| Gain America, an engineering staffing provider | Roughly 20 kW per rack [^1qsvgu] |
| FEA, an engineering firm | Efficient at 10–20 kW with good containment and controls; rear-door heat exchangers extend it [^31ovns] |
| Jabil, a manufacturer | Roughly 30–40 kW per rack [^6g7bp3] |

**Owners of existing buildings.** Gain America cites industry estimates that only about 1% of existing data centers can support NVIDIA's densest racks. It does not name the estimator, so treat the figure as indicative. [^1qsvgu]

**Operating budgets.** CoreSite, a data center provider, puts cooling at about 40% of a data center's energy consumption. This is a figure for cooling overall, not the added cost of high-density racks. [^3o3clg]

**AI compute users.** When cooling falls short, thermal throttling protects hardware at the cost of response times and throughput. [^6g7bp3]

Liquid does not remove the need for air. Direct-to-chip systems capture 70–90% of rack heat, leaving the rest to air. [^1qsvgu] FEA's designs also air-cool the surrounding network and storage racks, typically 20–40 kW each. [^31ovns]

%% Unsupported: primary data from regulators, grid operators, national labs or company filings; any measure of retrofit cost, delay or stranded capacity; effects on utilities, regulators or communities. %%

# Getting Better or Worse

The heat load is rising, and liquid cooling adoption is rising with it.

- **2021–2026 (survey data):** AFCOM's average rack density went from 7 kW in 2021 to 12 kW in 2024, 16 kW in 2025 and 27 kW in 2026. [^8ps2pi]
- **2023–2026 (design practice):** FEA wrote in 2023 that AI and high-performance computing were pushing racks toward 75–100 kW. By October 2026 it was designing for racks rated up to 140 kW. [^31ovns]
- **2025–2026 (adoption):** Liquid cooling adoption in the AFCOM survey rose from 19% to 36%. [^8ps2pi]
- **2026–2027 (forecasts):** Jabil's July 2026 outlook projected NVIDIA's Vera Rubin NVL72 at more than 230 kW in 2026 and expected Rubin Ultra to exceed 600 kW in 2027. [^6g7bp3] These are projections, not measured loads.

The averages and the flagship rack ratings describe different things. A 27 kW survey average sits far below a 140 kW GB300 rack, so the severity of the constraint depends heavily on what a given hall is deploying. [^8ps2pi] [^31ovns]

# Who Is Working On It

- **Direct-to-chip design:** FEA reports that most of the AI capacity it is designing uses this method, with coolant distribution units separating server coolant from building water. [^31ovns]
- **Rear-door heat exchangers:** Vertiv, a cooling vendor, says its approach supplements air, with active units rated up to 50 kW nominal and tested beyond 70 kW. [^b4rbsd]
- **Immersion:** Submerging servers in dielectric fluid captures close to 100% of heat, but changes servicing and requires fluid-rated components. [^1qsvgu]
- **Cabinet-level airflow:** Chatsworth, a cabinet supplier, advises fixing containment, blocked airflow and cable clutter, and monitoring heat at the rack, alongside any liquid cooling. [^2pwdlc]

[^31ovns]: [Beyond 100 kW: What Liquid Cooling Takes in a Real Facility | FEA Insights](https://www.feace.com/insights-liquid-cooling.html)
[^1qsvgu]: [AI Data Center Cooling Compared: Air, Liquid, Immersion (2026)](https://gainam.com/insights/ai-data-center-cooling-comparison)
[^8ps2pi]: [Data Center Trends to Watch in 2027 | AI, Power and Cooling](https://datacenterworld.com/article/2026-data-center-trends-ai-cooling-power-insights/)
[^6g7bp3]: [Scaling Up: Liquid Cooling for Higher Density Racks](https://jabil.com/blog/liquid-cooling-higher-density-racks.html)
[^3o3clg]: [Liquid Cooling Steps Up for High-Density Racks and AI Workloads](https://www.coresite.com/blog/liquid-cooling-steps-up-for-high-density-racks-and-ai-workloads)
[^b4rbsd]: [High-density cooling: A guide to advanced thermal solutions for AI and ML workloads in data centers](https://www.vertiv.com/en-emea/insights/articles/educational-articles/high--density-cooling-a-guide-to-advanced-thermal-solutions-for-ai-and-ml-workloads-in-data-centers/)
[^2pwdlc]: [How to Cool High-Density AI Racks](https://www.chatsworth.com/en-us/resources/blogs/2026/how-do-you-cool-high-density-ai-racks/)
