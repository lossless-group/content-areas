---
title: "Water Usage Effectiveness"
slug: "water-usage-effectiveness"
aliases:
  - "Water Usage Effectiveness"
tags:
  - "AI-Factories-Datacenters"
  - "Concepts"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "580466ea-e284-471d-bd9d-a7c981d6bd48"
hex_code: "9jc92k"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/concept.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T02:52:24.777Z"
pairs_with: "Water Use in Data Center Cooling"
cites:
  - "k8e7el"
  - "ckjh4h"
  - "7gbmm1"
  - "5mk3sl"
  - "2imdcx"
  - "dtzuo6"
  - "3nzd18"
  - "5tn969"
  - "auffbh"
---

[[Water Use in Data Center Cooling]]

# Defining and Describing Water Usage Effectiveness

*Water Usage Effectiveness (WUE) is the amount of water a datacenter uses for each unit of energy its IT equipment consumes.* [^k8e7el]

WUE is expressed in liters per kilowatt-hour (L/kWh), and a lower value means less water used for the same IT energy. [^ckjh4h] The Green Grid, an industry consortium, created the metric in 2011. [^7gbmm1] It applies to the design, siting and operation of datacenters. [^5mk3sl] It is one way to compare the cooling choices covered in [[Water Use in Data Center Cooling]], since evaporative systems consume more water than closed-loop designs. [^ckjh4h] The question matters for [[AI Factories]] because AI training and inference generate significantly more heat than traditional enterprise applications, and many facilities rely on water-intensive methods to remove it. [^2imdcx]

# How It Works

The calculation has two parts, usually measured over a year: [^ckjh4h]

**WUE = annual water use (liters) ÷ annual IT equipment energy (kWh)** [^dtzuo6]

- **Water:** on site, this is mainly evaporation from cooling towers or evaporative systems, plus smaller volumes for humidity control and water treatment. [^3nzd18]
- **IT energy:** the same denominator used by Power Usage Effectiveness (PUE), which divides total facility energy by IT energy. [^3nzd18]

Reported values run from 0 L/kWh with air cooling to as high as 2.5 L/kWh with evaporative cooling. [^7gbmm1] [[Equinix]] reported a global WUE of 0.91 L/kWh for 2025, and 1.41 L/kWh at its sites using evaporative cooling. [^7gbmm1]

The main constraint is a trade between water and electricity. Evaporative cooling uses less energy but significantly more water, while air cooling uses no water but significantly more energy. [^k8e7el] The right balance depends on climate, electricity supply and local water availability. [^3nzd18] Much of it is fixed at the design stage: Equinix notes there are few opportunities to improve WUE once a facility is operating. [^k8e7el]

The site figure leaves things out. It overlooks water embedded in power generation and does not distinguish drinking water from reclaimed water. [^k8e7el] The Green Grid's white paper also addresses a second measure, WUEsource, alongside WUE. [^5mk3sl]

# Uses in Context

- **Design:** operators weigh WUE when choosing between air and evaporative cooling to suit local conditions, for example using air cooling in water-stressed areas. [^k8e7el]
- **Site selection and permitting:** water scrutiny has led to planning rejections and project cancellations, pushing operators to consider water at the earliest stage of choosing a site. [^5tn969]
- **Operations:** WUE helps evaluate cooling system performance and benchmark facilities against sustainability goals. [^ckjh4h]
- **Procurement:** customers comparing datacenters should read WUE and PUE together with the underlying cooling design. [^3nzd18]
- **Reporting and investment:** the metric supports environmental disclosure, [^ckjh4h] and is gaining attention from regulators and investors. [^dtzuo6]

# Who Is Doing This

- **The Green Grid:** defined WUE as a companion to PUE and carbon usage effectiveness (CUE). [^5mk3sl]
- **ISO/IEC:** published ISO/IEC 30134-9:2022, which gives measurement context, WUE categories and derivative metrics. [^7gbmm1]
- **Equinix:** a datacenter operator that reports WUE across its sites. [^7gbmm1]
- **[[Stream Data Centers]]:** says its design standards use closed-loop cooling that needs little to no water for IT cooling in normal operations. [^ckjh4h]
- **EUDCA:** has published a white paper on WUE. [^5tn969]
- **Facebook:** an early publisher, reporting 0.22 L/kWh at its Prineville, Oregon datacenter for the second quarter of 2012. [^7gbmm1]

# Where It Is Heading

- **2025:** a study found water consumption per computing workload can differ by more than 10,000 times. It argued that conventional WUE does not account for workload differences and so may give an incomplete comparison. [^7gbmm1]
- **November 2025:** the World Economic Forum cited estimates that AI adoption could add 4.2 to 6.6 billion cubic meters of water withdrawal by 2027, counting both onsite cooling and offsite power generation. [^auffbh] This is broader than what site WUE measures, which is water consumed on site. [^3nzd18]
- **April 2026:** HCLTech described WUE as an emerging key metric alongside PUE. It cited a Morgan Stanley analysis that AI-optimized datacenters could drive annual water consumption above 1,000 billion liters by 2028, a projection rather than a measurement. [^2imdcx]
- **October 2026:** cooling publisher CoolSpace reported that regulators in the EU, Singapore and several US states now require WUE disclosure. [^dtzuo6] The report does not name the individual rules or states, so check the requirements for each jurisdiction. [^dtzuo6]

[^k8e7el]: [What Is Water Usage Effectiveness (WUE) in Data Centers?](https://blog.equinix.com/blog/2024/11/13/what-is-water-usage-effectiveness-wue-in-data-centers/)
[^ckjh4h]: [Water Usage Effectiveness (WUE)](https://www.streamdatacenters.com/resource-library/glossary/water-usage-effectiveness-wue/)
[^7gbmm1]: [Water usage effectiveness](https://en.wikipedia.org/wiki/Water_usage_effectiveness)
[^5mk3sl]: [WATER USAGE EFFECTIVENESS (WUE™): A GREEN GRID DATA CENTER SUSTAINABILITY METRIC](https://www.thegreengrid.org/system/files/store/WUE_v1.pdf)
[^2imdcx]: [Understanding Water Use in Data Centers](https://www.hcltech.com/de-de/blogs/understanding-water-use-data-centers)
[^dtzuo6]: [Water Usage Effectiveness (WUE) for Data Centers - CoolSpace](https://m.coolspacehk.com/blog/Water-Usage-Effectiveness-WUE-Explained_b38363)
[^3nzd18]: [Water Usage Effectiveness and AI Water Use](https://www.digitaledgedc.com/resources/sustainability/water-usage-effectiveness-and-ai-water-use/)
[^5tn969]: [White Paper - Water Usage Effectiveness (WUE)](https://www.eudca.org/white-paper-water-usage-effectiveness-wue)
[^auffbh]: [What new water circularity can look like for data centres](https://www.weforum.org/stories/circular-economy/data-centres-and-water-circularity)
