---
title: "Large-Load Grid Reliability"
slug: "large-load-grid-reliability"
aliases:
  - "Large-Load Grid Reliability"
tags:
  - "AI-Factories-Datacenters"
  - "Issues"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "720f6d4e-b3dd-4e63-9c6e-8d0f22f15414"
hex_code: "dcpe1n"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/issue.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:39:28.233Z"
pairs_with: "Demand Response"
cites:
  - "41g6a1"
  - "43d9ul"
  - "4u1oqh"
  - "6ltfft"
  - "3gd6vf"
  - "3l5uge"
  - "3rdkif"
  - "d6fuxg"
  - "5wxozz"
  - "269opd"
  - "36zc6o"
---

[[Grid Demand Response|Demand Response]]

# The Problem

*Large computing loads can drop off the grid or swing their demand within seconds, creating disturbances that grid operators must absorb.* [^41g6a1]

These facilities connect through power electronics and behave differently from the motor-driven loads the grid was planned around. They can ramp within seconds, cut demand or trip offline together during faults, and inject harmonics and oscillations into the system. [^41g6a1] The Energy Systems Integration Group (ESIG) concluded in July 2026 that the sudden loss or rapid variation of a single large facility can affect the system about as much as losing a large generating unit. [^41g6a1] Many sites are sized from 500 MW to 1.5 GW. [^41g6a1]

The risk has appeared in operation. On July 22, 2026, nearly 3.9 GW of data centers in PJM's region unexpectedly switched from utility power to onsite generators after a routine transmission disturbance. [^43d9ul] This problem concerns how a load behaves once connected, separate from the wait for [[Grid Interconnection]].

# Who It Constrains and How Much

**Grid operators.** PJM measured the July 22 event as the largest such load transfer in its history. It affected voltages, frequency, power flows and generator behavior in the Dominion zone and across the Eastern Interconnection, although PJM's control center managed it safely. [^43d9ul] PJM serves about 10 GW of large computational load today and forecasts additions of up to 30 GW by 2030. [^43d9ul]

**Developers and [[Data Center Operators]].** PJM's proposal would make ride-through compliance (staying connected through voltage and frequency disturbances) a condition of interconnection and operation for new computational loads of 50 MW or more. Existing loads would also have to comply. [^43d9ul] Grid entities may ask developers for earlier data on demand, ramping, backup power and disturbance response, with possible effects on project timelines, procurement and contracts. [^4u1oqh]

**Planners.** Utilities receive many more large-load applications than are likely to materialize, which makes forecasting harder. [^6ltfft]

**Communities and other customers.** An advocacy site, citing press reporting, says a minor fault in Virginia in 2024–2025 caused more than 60 facilities to drop 1,500 MW of demand. [^3gd6vf] Regulators are also weighing how to protect reliability without shifting costs to other system users. [^3l5uge]

%% Unsupported: a dollar figure for the cost of ride-through compliance or of disturbance events; primary data on community-level harm %%

# Getting Better or Worse

Rules are advancing, but most of the measures below are not yet shown to be in force.

- **July 2025:** NERC's Large Loads Task Force published a white paper on the characteristics and risks of emerging large loads. [^3rdkif]
- **March 2026:** Texas regulators proposed interconnection standards for loads of 75 MW or more in ERCOT, implementing Senate Bill 6 of June 2025. [^3l5uge]
- **July–November 2026:** After the 3.9 GW transfer, PJM filed ride-through requirements with FERC on November 16, with a proposed effective date of January 16, 2027. PJM says the standards would have reduced the July event's grid impacts if they had been in place and followed. [^43d9ul]
- **October 2026:** NERC's board adopted its first computational load Reliability Standards, which still need FERC approval in the United States. Work continues on performance, studies, event reporting and model quality. [^d6fuxg]

Definitions of "large" still differ. PJM proposes a 50 MW threshold for computational loads. [^43d9ul] NERC's task force defined large loads by their reliability risk instead of a fixed megawatt figure. [^5wxozz]

%% Unsupported: a consistent multi-year series of load-loss events showing whether frequency or severity is rising %%

# Who Is Working On It

- **Mandatory standards:** NERC is developing computational load Reliability Standards in phases. [^d6fuxg] Its separate large load guideline is not mandatory for data centers, though transmission owners may build its recommendations into their requirements. [^4u1oqh]
- **Ride-through rules:** PJM is seeking voltage and frequency requirements for current and future large computational loads. [^43d9ul]
- **Flexible service:** MISO has proposed letting large customers start or expand before all transmission upgrades are finished if they can cut use when reliability requires it, a form of [[Grid Demand Response|Demand Response]]. Its proposal also sets data, real-time visibility and disturbance performance requirements, and is under FERC review. [^269opd]
- **Engineering research:** ESIG's Large Loads Task Force is documenting facility behavior, system impacts and the loads' potential flexibility to reduce risk. [^41g6a1]
- **Modeling services:** Keentel Engineering, a vendor, sells large load modeling, validation and compliance work, arguing that existing load models are inadequate for these facilities. [^36zc6o]

[^41g6a1]: [ESIG Reports Document Large Loads' Behaviors and Capabilities—and What That Means for Grid Reliability as Demand Surges](https://www.esig.energy/esig-reports-document-large-loads-behaviors-and-capabilities-and-what-that-means-for-grid-reliability-as-demand-surges/)
[^43d9ul]: [PJM Proposes New Rules to Protect Grid Reliability as Data Center Demand Grows](https://insidelines.pjm.com/pjm-proposes-new-rules-to-protect-grid-reliability-as-data-center-demand-grows/)
[^4u1oqh]: [What NERC's Emerging Large Load Guidance Means for Data Center Developers and Operators](https://www.morganlewis.com/blogs/datacenterbytes/2026/06/what-nercs-emerging-large-load-guidance-means-for-data-center-developers-and-operators)
[^6ltfft]: [Historical and Modern Large Loads: Characteristics, Context, and Industry Actions to Meet Grid and Customer Needs](https://www.esig.energy/reports-briefs/historical-and-modern-large-loads/)
[^3gd6vf]: [Grid Reliability Threats - Stop Bad Data Centers](https://datacenters.halttheharm.net/impact/grid-reliability-threats/)
[^3l5uge]: [Texas Proposes New Interconnection Standards For Large Electric Loads](https://www.jdsupra.com/legalnews/texas-proposes-new-interconnection-9852443/)
[^3rdkif]: [White Paper Characteristics and Risks of Emerging Large Loads](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/whitepaper-characteristics-and-risks-of-emerging-large-loads.pdf)
[^d6fuxg]: [NERC Advances Grid Reliability with Computational Load Standards and ...](https://www.nerc.com/newsroom/nerc-advances-grid-reliability-with-computational-load-standards-and-standards-process-modernization)
[^5wxozz]: [NERC Large Loads: Grid Reliability Risks Explained](https://keentelengineering.com/nerc-large-loads-grid-reliability)
[^269opd]: [Large Load Integration and Reliability Planning | MISO](https://www.misoenergy.org/planning/large-loads---container-page/large-load-additions/)
[^36zc6o]: [Large Load Modeling: Grid Reliability & Data Centers](https://keentelengineering.com/large-load-modeling-grid-reliability)
