---
title: "Power Scarcity for AI Load"
slug: "power-scarcity-for-ai-load"
aliases:
  - "Power Scarcity for AI Load"
tags:
  - "AI-Factories-Datacenters"
  - "Issues"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "3990d50d-bfad-43f2-b561-d7c63e2fb761"
hex_code: "8mtal3"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/issue.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:41:04.240Z"
pairs_with: "Behind-the-Meter Power"
cites:
  - "67oous"
  - "1yubto"
  - "1fxn3u"
  - "bwwql4"
  - "9di6za"
  - "6e74cl"
  - "3b0c0q"
  - "8l27lm"
  - "5hrr4a"
  - "1bsya7"
---

[[Behind-the-Meter Power]]

# The Problem

*AI datacenters are seeking more electricity, sooner, than parts of the grid can currently supply.* [^67oous] [^1yubto]

The constraint reaches the developers and [[Data Center Operators]] behind [[AI Factories]], for whom a mid-2026 industry report still ranked power as the top challenge. [^1fxn3u] Single sites are now utility-scale: Meta's data center under construction near El Paso is designed to draw nearly 1 gigawatt (GW). [^bwwql4] J.P. Morgan Private Bank called the grid the major bottleneck in the AI economy in July 2026. [^67oous] The strain covers long-term planning and [[Grid Interconnection]], short-term operations and electricity markets, and real-time grid stability. [^9di6za]

# Who It Constrains and How Much

**Measured or reported outcomes**

- **Grid operators:** PJM Interconnection, the largest U.S. grid operator, fell about 6.6 GW short of its reliability requirement in its latest capacity auction as of November 2026, and the auction cleared at the price cap. [^1yubto]
- **National demand:** Data centers used roughly 4% of U.S. electricity in 2024. [^bwwql4]

**Forecasts**

- **Supply gap:** McKinsey estimates the U.S. will need 30 GW to 55 GW of additional capacity by 2030 as data center demand grows and aging plants retire. [^1yubto]
- **AI operators:** A Gartner forecast, as headlined by CDO Magazine, holds that power shortages will restrict 40% of AI data centers by 2027. [^6e74cl]
- **Utilities and other users:** Utilities may need tens of billions of dollars in new generation and grid upgrades, while AI demand competes with industry, homes and transportation. [^bwwql4]

**Less authoritative estimates**

- **Developers:** An April 2026 post on an AI company's blog puts [[Grid Interconnection]] queues for new capacity in PJM, ERCOT and Virginia at 4 to 7 years. [^3b0c0q] It also describes Northern Virginia as limited by power rather than land. [^3b0c0q]

Communities are also a party to the problem, with local opposition blocking some projects. [^1fxn3u]

%% Unsupported: primary documents from regulators, grid operators or national labs. The PJM auction result comes through an opinion article, and the queue durations through a company blog. %%

# Getting Better or Worse

The evidence here points to a tighter constraint, with no source reporting that it has eased.

- **2022 to 2025:** Statista's chart of cumulative global AI data center power capacity spans 0.11 GW to 21.95 GW over this period. [^8l27lm]
- **March 2024:** A coal-industry group's news roundup cited reporting that Georgia's projection of new industrial electricity use for the coming decade had risen to 17 times its recent level. [^5hrr4a]
- **2024 to 2025 forecasts disagree:** Boston Consulting Group's figure, reported in 2024, was up to 390 terawatt-hours for U.S. data centers by 2030, about 7.5% of projected demand. [^5hrr4a] A December 2025 Forbes contributor article gave 9% to 12% for 2030. [^bwwql4] The April 2026 blog post projected 9% to 10% as early as 2028. [^3b0c0q]
- **2026:** Onsite generation became the primary strategy for grid-constrained developers, according to a sponsored Latitude Media report. [^1fxn3u]

Forecasts can be wrong, and requested load can be speculative or duplicated. [^1yubto]

# Who Is Working On It

- **Onsite generation:** Several hyperscalers are building natural gas turbines alongside data centers. [^3b0c0q] See [[Behind-the-Meter Power]].
- **Long-term power contracts:** Microsoft, Google and Amazon have signed power purchase agreements covering nuclear, gas, wind and solar. [^3b0c0q]
- **Flexible load:** Duke University's Nicholas Institute estimates the grid could absorb 76 GW of new load if that load accepted curtailment averaging 0.25% of annual consumption. [^1yubto] This is a modeled potential related to [[Grid Demand Response|Demand Response]], not capacity already delivered.
- **Small modular reactors:** Terrestrial Energy, a reactor developer with a commercial stake, argues that no single generation option is fast, firm and large enough to close the gap alone. [^1yubto]
- **Grid research:** Texas A&M's Consortium on AI and Large Flexible Load supported a review of solutions on the grid, data center and end-user sides. [^9di6za]
- **Grid monitoring:** MICATU, a sensor vendor, says its optical sensors can help utilities manage fluctuating data center demand. [^1bsya7]

[^67oous]: [Here's how scarce electricity could hamper the AI investing boom](https://privatebank.jpmorgan.com/nam/en/insights/markets-and-investing/heres-how-scarce-electricity-could-hamper-the-ai-investing-boom)
[^1yubto]: [The grid will fall short of AI's power needs. These 6 resources can close the gap.](https://www.utilitydive.com/news/the-grid-will-fall-short-of-ais-power-needs-6-resources-close-the-gap/874125/)
[^1fxn3u]: [2026 Data Center Power Report: Mid-Year Pulse](https://www.latitudemedia.com/resources/2026-data-center-power-report-mid-year-pulse/)
[^bwwql4]: [As AI Booms, Data Centers May Create Electricity Scarcity Among Users](https://www.forbes.com/sites/kensilverstein/2025/12/15/as-ai-booms-data-centers-may-create-electricity-scarcity-among-users/)
[^9di6za]: [Electricity Demand and Grid Impacts of AI Data Centers: Challenges and Prospects](https://arxiv.org/html/2509.07218v3)
[^6e74cl]: [Power Shortages to Restrict 40% of AI Data Centers By 2027 — Gartner Report](https://www.cdomagazine.tech/aiml/power-shortages-to-restrict-40-of-ai-data-centers-by-2027-gartner-report)
[^3b0c0q]: [The AI Data Center Power Crunch: What the Electricity Bottleneck Means for Model Pricing in 2026](https://www.aimagicx.com/blog/ai-datacenter-power-crunch-model-pricing-2026)
[^8l27lm]: [Global AI data center power capacity from 2022 to 2025, by quarter](https://www.statista.com/statistics/1664107/global-ai-data-center-power-capacity/?srsltid=AY6E963iElRu9qcIOIu0RHmkKf5J5bM0tjoO3JEr2NHIlIgPycdqMHvI)
[^5hrr4a]: [News Outlets Sounding Alarm on America's Growing Need for Electricity](https://americaspower.org/news-sounding-alarm/)
[^1bsya7]: [The Power Struggle: AI, Data Centers, and the Electric Grid](https://www.micatu.com/blog/ai-datacenter-power-struggle)
