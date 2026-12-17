---
title: "Data-Center Engineering, Procurement, and Construction"
slug: "data-center-engineering-procurement-and-construction"
aliases:
  - "Data-Center Engineering, Procurement, and Construction"
  - "Data-Center EPC"
tags:
  - "AI-Factories-Datacenters"
  - "Concepts"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "f74dd42f-4088-4878-b01c-233a947bba04"
hex_code: "erdzpr"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/concept.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T03:42:29.835Z"
pairs_with: "Datacenter Construction Capacity Constraints"
cites:
  - "2wwc8b"
  - "cewutw"
  - "bd5jsb"
  - "40tc0w"
  - "3ofm0d"
  - "3vkxqy"
  - "awu1tl"
  - "1po1n5"
  - "25abmh"
  - "8g7igl"
  - "7h3nef"
---

[[Datacenter Construction Capacity Constraints]]

# Defining and Describing Data-Center Engineering, Procurement, and Construction

*Data-center engineering, procurement, and construction (EPC) is a way of delivering a facility in which design, equipment buying and building are coordinated as one job.*

Also called Data-Center EPC, it covers the path from planning and design through commissioning (testing that the systems work) and turnover. [^2wwc8b] In the integrated form, one accountable team runs all three functions, with the aim of fewer handoffs and a more predictable schedule. [^2wwc8b] It applies to new campuses and to existing sites: [[Fluor]]'s EPC-scope work for TeraWulf in Hawesville, Kentucky, is on a brownfield (previously developed) site with access to up to 480 megawatts (MW) of grid power. [^cewutw] It matters for AI datacenters because grid capacity, long-lead electrical equipment, specialized cooling and permitting can each affect the schedule. [^bd5jsb]

The simplified flow below shows how equipment orders can run ahead of finished design. [^40tc0w] [^bd5jsb]

```mermaid
flowchart LR
    A[Brief and site] --> B[Design basis]
    B --> C[Detailed design]
    B --> D[Long-lead equipment orders]
    C --> E[Permits]
    E --> F[Construction]
    D --> F
    F --> G[Commissioning]
    G --> H[Ready for service]
```

# How It Works

**Engineering** starts from a design basis that fixes capacity, phasing, rack density, cooling and redundancy (backup capacity). Designers then produce civil, structural, architectural and mechanical, electrical and plumbing (MEP) plans, including generator and uninterruptible power supply (UPS) sizing and the cooling plant. [^40tc0w]

**Procurement** covers transformers, switchgear, generators and cooling plant. These are often ordered before design is complete. [^40tc0w]

**Construction** runs from site work, foundations and shell to electrical and mechanical installation, often using prefabricated or modular components. [^40tc0w] **Commissioning** then tests the integrated systems from the utility feed to the rack. [^40tc0w] Finishing construction alone does not make a facility ready for service: it must also be energized and commissioned. [^bd5jsb]

Power is the main limit. The critical path, the chain of tasks that sets the finish date, runs through power more than through the building shell. [^40tc0w] Grid connection waits can exceed four years in some primary markets, according to JLL figures cited by Planera. [^bd5jsb] Cooling and electrical loads are also rising. AFCOM's 2026 report puts average rack density at 27 kilowatts (kW) per rack, up from 16 kW a year earlier. [^bd5jsb]

# Uses in Context

- **Contract scope:** Fluor lists EPC, engineering, procurement and construction management, general contracting and construction management as different scopes on its data-center projects. [^cewutw]
- **Design:** [[Data Center Site Selection]] and a fixed design basis come before detailed engineering. [^40tc0w]
- **Procurement:** Buyers are moving from separate trade purchases toward sourcing by capability, reserving capacity early and controlling major building packages together. [^3ofm0d]
- **Finance:** PwC advises engineering and construction finance chiefs to assess each site's timing risks and infrastructure dependencies, since a large backlog can hide which projects are ready to produce revenue. [^3vkxqy]
- **Policy:** State moratoriums, grid readiness requirements and community support affect whether and where projects proceed. [^3vkxqy]

# Who Is Doing This

These [[Datacenter Builders]] describe their delivery scope in differing terms, not all of them as EPC.

- **Fluor:** Provides data-center engineering and construction, including EPC delivery of three buildings for TeraWulf. [^cewutw]
- **Megawatt:** Offers EPC delivery and design-build liquid cooling, and reports more than 200 MW of liquid cooling delivered. [^2wwc8b]
- **Clayco:** Spans site selection, engineering, equipment procurement, off-site modules, and mechanical and electrical work. [^awu1tl]
- **DPR Construction:** Provides preconstruction, prefabrication and self-performed work (using its own crews) on new builds and retrofits. [^1po1n5]
- **[[Collen Construction]]:** An Irish design-and-build firm with over 450 MW delivered and under construction across Europe, as of a 2025 ranking. [^25abmh]
- **Mercury Engineering:** An Irish firm offering managed design, build and commissioning, including a 19 MW data center in [[Digital Realty]]'s Paris campus. [^25abmh]

# Where It Is Heading

- **September 2026:** Planera reported that US data-center construction starts reached $81.5 billion through June, above the $72.5 billion for all of 2025. [^bd5jsb]
- **October 2026:** Beroe reported that general contractors were buying electrical and mechanical specialists, while specialist firms were expanding into general contracting and turnkey delivery. [^3ofm0d]
- **November 2026:** PwC projected that data-center construction would send US$3.2 trillion to the construction sector through 2050. In its survey, two-thirds of engineering and construction executives cited talent shortages and skills gaps as barriers to growth. [^8g7igl] These pressures relate directly to [[Datacenter Construction Capacity Constraints]].
- **December 2026:** Research and Markets forecast the global data-center construction market growing from $277.54 billion in 2026 to $465.94 billion in 2032. [^7h3nef] Timing remains uncertain for individual projects, which depend on power, interconnection, permits and community support. [^3vkxqy]

[^2wwc8b]: [Data Center EPC Delivery & Construction | Megawatt](https://megawatt.com/epc-delivery/)
[^cewutw]: [Data Centers](https://www.fluor.com/market-reach/industries/technology/data-centers)
[^bd5jsb]: [Data Center Construction Guide: 10 Phases, Timeline for 2026](https://www.planera.io/post/data-center-construction-process)
[^40tc0w]: [Data Center Construction: Phases, Power and Timeline - Build Inc.](https://build.inc/learn/ai-pre-construction/data-centers)
[^3ofm0d]: [Data Center Construction Transforming Procurement Trends](https://www.beroeinc.com/category-focus/how-data-center-construction-is-revolutionizing-the-construction-procurement-landscape/)
[^3vkxqy]: [Data centers and engineering and construction firms](https://www.pwc.com/us/en/industries/industrial-products/engineering-construction/engineering-construction-data-centers.html)
[^awu1tl]: [Data Center Construction Company](https://claycorp.com/work/mission-critical)
[^1po1n5]: [Mission Critical Data Center Construction Companies](https://www.dpr.com/construction/mission-critical)
[^25abmh]: [Top 10: Construction Companies Building Data Centres](https://datacentremagazine.com/top10/top-10-construction-companies-building-data-centres)
[^8g7igl]: [Data centre roll-out to see US$3.2 trillion flow to construction sector](https://www.pwc.com/gx/en/news-room/press-releases/2026/global-engineering-construction-outlook.html)
[^7h3nef]: [Data Center Construction Market Forecast to Grow from $277.54 ...](https://finance.yahoo.com/technology/articles/data-center-construction-market-forecast-144900903.html)
