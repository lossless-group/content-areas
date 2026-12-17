---
title: "Electrical Equipment Lead Times"
slug: "electrical-equipment-lead-times"
aliases:
  - "Electrical Equipment Lead Times"
tags:
  - "AI-Factories-Datacenters"
  - "Issues"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "91054fa4-70a0-42c3-90cb-18117b837d69"
hex_code: "cx4ufj"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/issue.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:38:29.720Z"
pairs_with: "Data Center Power Distribution and Conversion"
cites:
  - "788ssz"
  - "10zi1n"
  - "7os2gf"
  - "903pdy"
  - "23uv05"
  - "4mx0c3"
  - "5w6el4"
  - "l6ufm6"
  - "7or56e"
---

[[Data Center Power Distribution and Conversion]]

# The Problem

*Large transformers, switchgear and generators can take one to several years to arrive, so equipment delivery can decide when a finished datacenter is energized.* [^788ssz]

The constraint sits along the electrical path from the utility substation to the server rack, covered in [[Data Center Power Distribution and Conversion]]. [^10zi1n] A dedicated campus substation needs large power transformers and high-voltage breakers, and those transformers are the longest-lead equipment on the site. [^10zi1n] Purchase orders are now often signed before the general contractor is selected. [^10zi1n] One trade publication projects that datacenters will drive about 68% of U.S. load growth through 2030. [^7os2gf]

Equipment is not the only gate. JLL reports waits of more than four years for [[Grid Interconnection]] in primary datacenter markets, and that approval can take longer than any piece of equipment. [^10zi1n] IndustrialSage argues that equipment availability has replaced capital and permitting as the primary limit on U.S. industrial project timelines, a claim about industry broadly rather than datacenters alone. [^903pdy]

# Who It Constrains and How Much

Datacenter developers face the schedule risk: a building can be mechanically complete but unable to take power if it misses a transformer or switchgear slot. [^788ssz] Utilities and energy developers are also exposed to transformer waits. [^903pdy]

| Equipment | Reported lead time | Source of estimate |
| --- | --- | --- |
| Power transformers | 128 weeks average | Wood Mackenzie survey, Q2 2025 [^903pdy] |
| Generator step-up transformers | 144 weeks average | Wood Mackenzie survey, Q2 2025 [^903pdy] |
| Large power transformers | 36 months commonly quoted, up to 60 | U.S. Department of Energy, July 2024 [^903pdy] |
| Medium-voltage switchgear | 38 to 63 weeks | Cushman & Wakefield, 2026 [^10zi1n] |
| Pad-mounted transformers | 68 to 113 weeks | Cushman & Wakefield, 2026 [^10zi1n] |
| Generators | 60 to 100 weeks | Cushman & Wakefield, 2026 [^10zi1n] |

Estimates differ by source and equipment class. For 15kV medium-voltage switchgear, Terrapin Construction Group's data from manufacturer slot reservations shows 52 to 80 weeks, against about 24 before the pandemic. [^7os2gf] Another 2026 guide gives 28 to 48 weeks for medium voltage and cites a JLL average of about 43. [^23uv05] Terrapin puts pad-mounted units of up to 5 MVA at 40 to 65 weeks, well below Cushman's range. [^7os2gf]

Cost has risen too: power transformer prices are up 77% since 2019. [^903pdy] Roughly 80% of large power transformers used in the U.S. are imported, and Cleveland-Cliffs is the only domestic producer of the grain-oriented electrical steel they require. [^903pdy]

%% Unsupported: Wood Mackenzie, DOE, Cushman & Wakefield, JLL and Terrapin figures are available only as reported by secondary publications, not from the primary documents. No figure for the cost of delay or the datacenter capacity delayed. %%

# Getting Better or Worse

- **Against 2019 and before:** Waits and demand are much higher. Large diesel generators (above 3,000 kW) run 90 to 110 weeks against a baseline of about 20. [^7os2gf] Demand for generator step-up transformers has grown 274% since 2019, outpacing manufacturing capacity. [^903pdy]
- **2024 to 2026, transformers:** The North American Electric Reliability Corporation reported lead times above 120 weeks in 2024, and Wood Mackenzie averaged 128 in Q2 2025. [^903pdy] A market-research firm puts 2026 power and substation transformers above 160 weeks. [^788ssz] These are different measurements, not one consistent series.
- **2023 to 2026, low-voltage switchgear:** One Phoenix manufacturer quoted 90 weeks, plus 12 for drawings, in September 2023. [^4mx0c3] Published 2026 figures are about 54 weeks [^788ssz] or a range of 26 to 58. [^23uv05] This suggests some easing, though the samples are not comparable.
- **Late 2026, new capacity:** Siemens announced at least $185 million for a Georgia plant making low-voltage power distribution components, with construction set to begin in November 2026 and about three years to full buildout. [^7os2gf]

# Who Is Working On It

- **Manufacturing capacity:** Siemens' planned 550,000 square foot plant in Jackson County, Georgia is expected to add more than 1,400 jobs. [^7os2gf]
- **Early procurement:** Developers are reserving factory slots, standardizing equipment and ordering before buildings are fully designed. [^788ssz]
- **Multi-manufacturer sourcing:** Access Electric Supply advises checking lead times for the exact configuration, comparing manufacturers and finding where specifications can flex. [^5w6el4]
- **Quick-ship programs:** Access Electric Supply claims it delivers complex distribution equipment in 10 to 25 weeks, against the 30 weeks to over a year it says others may quote. [^l6ufm6] This is a vendor claim.
- **Contractor-led planning:** Electrical contractor Feyen Zylstra recommends early contractor involvement to identify lead times and secure equipment. [^7or56e]

%% Unsupported: No source describes lead-time measures by library organizations such as ABB Group, Eaton or Schneider Electric, or any government or utility program aimed at the shortage. %%

[^788ssz]: [AI Data Center Power Infrastructure: Equipment Lead Times](https://www.datamintelligence.com/blogs/ai-data-center-power-infrastructure-equipment-lead-times)
[^10zi1n]: [Data Center Electrical Equipment Lead Times: The Long Wait](https://buildermuse.com/commercial/how-a-data-center-gets-its-power-gear-lead-times/)
[^7os2gf]: [Switchgear Lead Times: The Data Center's Real Constraint](https://www.industrialsage.com/switchgear-lead-times-2026/)
[^903pdy]: [Power Transformer Lead Times Reach 128 Weeks as U.S. Grid Equipment Shortage Persists](https://www.industrialsage.com/power-transformer-lead-times-us-grid-shortage/)
[^23uv05]: [Data Center Switchgear Cost & Lead Times in 2026](https://datacenterscope.com/power/data-center-switchgear-cost/)
[^4mx0c3]: [Links in the Electrical Supply Chain: Heavy supply lags still affecting ...](https://www.ecmag.com/magazine/articles/article-detail/links-in-the-electrical-supply-chain-heavy-supply-lags-still-affecting-contractors)
[^5w6el4]: [Why Do Electrical Equipment Lead Times Vary So Much By Manufacturer – in 1 minute](https://www.accesselectricsupply.com/why-do-electrical-equipment-lead-times-very-so-much-by-manufacturer/)
[^l6ufm6]: [Quick Ship Products](https://www.accesselectricsupply.com/quick-ship-products/)
[^7or56e]: [Equipment Lead Times](https://www.feyenzylstra.com/equipment-lead-times/)
