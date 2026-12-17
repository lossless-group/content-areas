---
title: "Datacenter Construction Capacity Constraints"
slug: "datacenter-construction-capacity-constraints"
aliases:
  - "Datacenter Construction Capacity Constraints"
tags:
  - "AI-Factories-Datacenters"
  - "Issues"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "350c2a87-04c1-43c9-a624-2fddccdb21f7"
hex_code: "3t2a2g"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/issue.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:38:21.777Z"
pairs_with: "Data-Center EPC"
cites:
  - "anrejf"
  - "9126gf"
  - "btox6e"
  - "b9d617"
  - "1jdhvn"
  - "a13qer"
  - "ajgo80"
  - "bx40xf"
  - "3qiyso"
---

[[Data-Center Engineering, Procurement, and Construction|Data-Center EPC]]

# The Problem

*AI datacenter demand is pressing against the limits of the contractors, specialist trades and equipment needed to build it, which puts delivery schedules and costs at risk.* [^anrejf] [^9126gf]

Turner & Townsend's 2026 survey of 112 construction markets in 44 countries found that more than 70% of them reported datacenter contractor capacity as tightening or overstretched. [^anrejf] The pressure reaches [[Datacenter Builders]] and [[Data-Center Engineering, Procurement, and Construction|Data-Center EPC]] delivery, especially in mechanical, electrical and plumbing (MEP) work. [^anrejf]

Space is scarce while buyers wait. JLL put North American vacancy at 1% in August 2026 and reported that most tenants securing space were contracting for 2028 deliveries. [^btox6e]

Construction capacity is only one limit on delivery. JLL figures cited by Construction Owners put the average U.S. wait for grid power at four years, against a typical 18 to 24 months to build and commission a facility. [^b9d617] See [[Interconnection Queue Backlogs]]. A late project therefore can't be assumed to be late for lack of builders.

# Who It Constrains and How Much

**Developers and owners** face schedule slips and higher costs:

- More than half of datacenter projects in 2025 ran at least three months late, according to a statistics roundup by construction software vendor OpenSpace. The figure covers delays in general, not only those caused by contractor capacity. [^1jdhvn]
- Cushman & Wakefield's 2026 cost guide puts the most modern greenfield facilities at $17.6 million per megawatt (MW), up 21% since its Q4 2024 edition. [^1jdhvn]

**Contractors** are short of specific people. Nearly 90% of Turner & Townsend respondents cited shortages in MEP trades. [^anrejf] The firm names senior electrical leads, HVAC specialists in newer cooling technologies, and commissioning agents and engineers as the hardest roles to fill. [^anrejf]

**Operators** report hiring gaps too: in a 2024 survey cited by [[Procore Technologies]], more than half of datacenter providers could not fill open positions. [^a13qer]

**Tenants** have to commit early. The Conference Board reported in May 2026 that about 75% of planned and under-construction capacity was preleased, against a historical norm of about 45%. [^ajgo80]

**As a forecast,** Goldman Sachs expects only 50% to 60% of planned datacenter capacity to come online in the next two years, amid delays and cancellations. [^9126gf] The causes of project trouble include equipment and labor shortages as well as local opposition. [^9126gf]

%% Unsupported: primary data from regulators, grid operators or company filings on delays or lost capacity attributable specifically to construction capacity. %%

# Getting Better or Worse

The evidence points to continued strain, but the sources give no consistent multi-year measure of contractor capacity.

- **2025:** U.S. private datacenter construction spending rose 32%, from $31.1 billion to $41.1 billion, according to The Conference Board. [^ajgo80]
- **July 2026:** Turner & Townsend's findings made datacenters the most capacity-constrained construction sector globally, with AI growth and labor shortages driving the strain. [^anrejf]
- **August 2026:** Preliminary U.S. Census Bureau data showed spending at an annual rate of $84.95 billion, up 73.2% from $49.05 billion a year earlier. [^1jdhvn] That year-earlier rate is well above The Conference Board's 2025 total, and the two sources do not reconcile the gap. [^ajgo80] [^1jdhvn]
- **Mid-2025 to August 2026:** Pipeline counts differ widely. One mid-2025 figure put North American capacity under construction at 7.8 gigawatts (GW), while JLL reported more than 66 GW in August 2026. [^bx40xf] [^btox6e] OpenSpace cites 7,481 MW for primary markets alone. [^1jdhvn] These should not be read as one growth series.

# Who Is Working On It

- **Prefabrication and [[Modular Data Centers]]:** Procore describes factory-built electrical, cooling and data hall components as a way to reduce the need for skilled workers on site. [^a13qer]
- **Offsite labor savings:** The CEO of Pado AI, a datacenter orchestration company, claims that prefabricated electrical skids, cooling modules and power rooms cut onsite labor demand by 20% to 40%. [^anrejf]
- **Coordination and training:** Owners and contractors are adding offsite manufacturing, better building information modeling coordination and datacenter-specific apprenticeships. [^anrejf]
- **Design-build delivery:** Contractor Gray offers in-house teams aligned early in a project, which it says helps keep complex datacenter work on schedule. [^3qiyso]
- **The adjacent power limit:** Operators are pursuing [[Behind-the-Meter Power]] and powered-land sites, while the U.S. government is taking steps to speed permitting and make federal land available. [^bx40xf]

%% Unsupported: independent measurements of how much modular construction, apprenticeships or design-build shorten datacenter schedules. %%

[^anrejf]: [AI Data Center Boom Strains Global Construction Capacity](https://www.datacenterknowledge.com/data-center-construction/ai-data-center-boom-strains-global-construction-capacity)
[^9126gf]: [The data center boom continues apace, but projects face mounting obstacles](https://www.utilitydive.com/news/the-data-center-boom-continues-apace-but-projects-face-mounting-obstacles/830496/)
[^btox6e]: [North America Data Center Report Midyear 2026](https://www.jll.com/en-us/insights/market-dynamics/north-america-data-centers)
[^b9d617]: [How Long It Takes to Power a Data Center in 2026: U.S. Market-by-Market Guide](https://www.constructionowners.com/insights/how-long-it-actually-takes-to-power-a-data-center-in-2026-a-u-s-market-by-market-reality-check)
[^1jdhvn]: [Data center construction statistics: The numbers behind the 2026 buildout](https://www.openspace.ai/blog/data-center-statistics/)
[^a13qer]: [How Modular Construction Can Help Overcome Data Center Labor Shortages](https://www.procore.com/library/modular-construction-data-center-labor)
[^ajgo80]: [Data Center Buildout Puts Pressure on Power Infrastructure, Input Costs](https://www.conference-board.org/publications/Data-Center-Buildout-Puts-Pressure-on-Power-Infrastructure-Input-Costs)
[^bx40xf]: [Navigating Contractual Considerations in the AI Data Center Construction Boom](https://www.troutman.com/insights/navigating-contractual-considerations-in-the-ai-data-center-construction-boom/)
[^3qiyso]: [Data Center Construction Company | Gray](https://www.gray.com/markets/data-centers/)
