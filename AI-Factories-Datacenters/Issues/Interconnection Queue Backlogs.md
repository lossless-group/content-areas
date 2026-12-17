---
title: "Interconnection Queue Backlogs"
slug: "interconnection-queue-backlogs"
aliases:
  - "Interconnection Queue Backlogs"
tags:
  - "AI-Factories-Datacenters"
  - "Issues"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "85dc321a-5624-4f57-8ae2-22c53554fbda"
hex_code: "3wbarb"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/issue.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T02:53:14.272Z"
pairs_with: "Grid Interconnection"
cites:
  - "6q9634"
  - "4ytnni"
  - "2r9631"
  - "1ufdjt"
  - "4bv1ns"
  - "66mtk4"
  - "53dl2i"
  - "2m1sy0"
  - "44cjb2"
---

[[Grid Interconnection]]

# The Problem

*Requests to connect to the U.S. power grid are waiting years for study and construction, which delays both new power supply and the data centers that need it.*

The problem shows up in two separate lines. Generator queues hold proposed power plants and storage awaiting the impact studies that determine what transmission upgrades they need and who pays. [^6q9634] Large-load requests, including those from data centers, go through utility and grid operator processes that lack a standardized regulatory regime, as of October 2025. [^4ytnni] Both are part of [[Grid Interconnection]], but their figures should not be added together or substituted for one another. The best-known national dataset, from Lawrence Berkeley National Laboratory (LBNL), excludes load requests and behind-the-meter projects. [^6q9634] For AI datacenter developers, delays in getting a large enough grid connection often kill projects, according to Camus Energy, a company that works with utilities on grid capacity and flexibility. [^2r9631]

# Who It Constrains and How Much

**Power developers (measured).** At the end of 2025, about 8,200 projects were actively seeking interconnection, representing 1,312 GW of generation and about 749 GW of storage. [^6q9634] For projects built in 2025, in regions with data, the median time from interconnection request to commercial operation was over five years. [^6q9634] Of capacity that requested interconnection from 2000 through 2020, 75% had been withdrawn and 13% was operating by the end of 2025, according to a compilation of LBNL data. [^1ufdjt] A trade newsletter also reports that network upgrades can consume about 30–37% of project budgets. [^4bv1ns]

**Utilities and data center developers (reported requests).** CenterPoint Energy's large-load interconnection requests in Texas rose from 1 GW to 8 GW between late 2023 and late 2024. [^2r9631] ComEd, PPL and Oncor have reported more gigawatts of data center applications than their historical peak demand. [^2r9631] These are applications, not connected or committed load. Camus identifies the main cause of delay as too little transmission and generation capacity to serve these loads around the clock. [^2r9631]

**Demand outlook (forecast).** A 2024 Department of Energy (DOE) report projected that U.S. data center energy use would double or triple by 2028. [^66mtk4]

%% Unsupported: no measured national figure for data center (large-load) queue volume or wait times, and no primary data on the dollar cost of delay to data center developers or communities. %%

# Getting Better or Worse

- **2008 to 2025, waits lengthened.** Time from request to commercial operation grew from under two years in 2008 to nearly five in 2023. [^66mtk4] LBNL's median for projects built in 2025 was over five years. [^6q9634]
- **2025, the generator queue shrank.** Active volume fell 10% as withdrawals were high and new requests relatively fewer. [^6q9634] Solar fell 19%, wind 19% and storage 16%, while natural gas rose 86% to 253 GW. [^6q9634] A smaller queue has not yet shown that waits are getting shorter.
- **October 2025, federal action began on large loads.** The Energy Secretary sent the Federal Energy Regulatory Commission (FERC) a proposed rule to expand its jurisdiction and speed grid access for large industrial customers. [^4ytnni]
- **June 2026, a conditional route opened in one region.** FERC approved the Southwest Power Pool's (SPP) Conditional High Impact Large Load Service, a seven-year provisional option that trades earlier energization for curtailment during grid emergencies. [^4bv1ns]

Sources differ on queue size: LBNL reports over 2,060 GW at the end of 2025, [^53dl2i] while a 2026 newsletter cites about 2,600 GW and attributes it to LBNL. [^4bv1ns]

# Who Is Working On It

- **Study automation:** Pearl Street Technologies, part of Enverus, sells SUGAR software for interconnection studies. [^2m1sy0] The vendor claims up to 200 times less engineering analysis time [^2m1sy0] and says MISO and SPP have deployed it. [^44cjb2]
- **Curtailable service:** SPP's program lets large loads use available transmission while firm service and upgrades are developed. [^4bv1ns]
- **Demand flexibility:** PJM's revised proposal, as of October 2025, emphasized voluntary data center demand response and easier use of on-site backup generators. [^4ytnni]
- **Behind-the-meter power:** On-site generation and [[Energy Storage]] are being promoted as ways to shorten time-to-power. [^4bv1ns]
- **Measurement:** LBNL, working with GridTracker, compiles generator queue data from more than 50 grid operators. [^6q9634]

%% Unsupported: no source names specific on-site power vendors or gives measured results for how much any of these approaches has shortened waits. %%

[^6q9634]: [Queued Up: 2026 Edition, Characteristics of Power Plants Seeking Transmission Interconnection As of the End of 2025 | Energy Markets & Planning](https://emp.lbl.gov/publications/queued-2026-edition-characteristics)
[^4ytnni]: [DOE directs FERC to accelerate interconnection of data centers](https://www.whitecase.com/insight-alert/doe-directs-ferc-accelerate-interconnection-data-centers)
[^2r9631]: [Why Does It Take So Long to Connect a Data Center to the Grid?](https://www.camus.energy/blog/why-does-it-take-so-long-to-connect-a-data-center-to-the-grid)
[^1ufdjt]: [US Grid Interconnection Queue (1995-2025)](https://www.kaggle.com/datasets/kylefengkfeng209/us-grid-interconnection-queue-1995-2025)
[^4bv1ns]: [2,600 GW in Queue: Time-to-Power Is the New Location Advantage - ChargedUp!](https://www.chargeduppro.com/p/2600-gigawatt-interconnection-queue-time-to-power-2026)
[^66mtk4]: [How the Interconnection Queue Backlog Is Slowing Energy Growth - Sustainability Dialogue](https://sustainabilitydialogue.uchicago.edu/news/how-the-interconnection-queue-backlog-is-slowing-energy-growth/)
[^53dl2i]: [Queued Up: Characteristics of Power Plants Seeking Transmission Interconnection | Energy Markets & Planning - Lawrence Berkeley National Laboratory](https://emp.lbl.gov/queues)
[^2m1sy0]: [Pearl Street Technologies: Interconnection Backlog Software](https://pearlstreettechnologies.com/)
[^44cjb2]: [Interconnection Study Automation for Utilities | Enverus SUGAR™](https://www.enverus.com/solutions/connect/)
