---
title: "Direct-to-Chip Liquid Cooling"
slug: "direct-to-chip-liquid-cooling"
aliases:
  - "Direct-to-Chip Liquid Cooling"
tags:
  - "AI-Factories-Datacenters"
  - "Concepts"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "e219bd55-8e28-4b62-b70c-85e8115d937d"
hex_code: "1q1nr0"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/concept.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T02:51:02.867Z"
pairs_with: "Rack Density Outrunning Air Cooling"
cites:
  - "2440gv"
  - "3m2k3m"
  - "8ghm36"
  - "b2i03p"
  - "9hm2y1"
  - "d9taie"
  - "6r0581"
  - "atn12y"
---

[[Rack Density Outrunning Air Cooling]]

# Defining and Describing Direct-to-Chip Liquid Cooling

*Direct-to-chip liquid cooling removes heat by running coolant through cold plates mounted on a server's hottest chips. [^2440gv]*

In plain terms, a metal plate with internal channels sits on a processor, liquid flows through it, picks up the heat and carries it away to be released elsewhere before returning to the chip. [^3m2k3m] It is one form of liquid cooling, also called cold plate cooling, and is used for high-performance computing in datacenters, where it targets parts such as CPUs and GPUs. [^8ghm36] Unlike immersion cooling, it does not submerge the whole server in fluid, so it avoids the specialized tanks and fully submerged server designs that immersion requires. [^2440gv] It matters for [[AI Factories]] because rack power has climbed sharply: an NVIDIA GB200 NVL72 rack draws roughly 120 to 132 kW, against about 8 kW for a typical enterprise rack, which is more heat than air can carry away. [^b2i03p] This is the pressure described in [[Rack Density Outrunning Air Cooling]].

```mermaid
flowchart LR
    A[CPU or GPU] -->|heat| B[Cold plate]
    B -->|warm coolant| C[Coolant distribution unit or heat exchanger]
    C -->|cooled coolant, pumped| B
    C -->|heat| D[Facility water or air]
```

# How It Works

The main components form a loop: [^8ghm36]

- **Cold plates** attach to heat-generating components and contain channels for coolant. [^8ghm36]
- **Coolant** is typically water or a water-glycol mixture, [^2440gv] though some descriptions specify a non-conductive dielectric fluid. [^8ghm36]
- **Pumps** keep the coolant circulating. [^3m2k3m]
- **A coolant distribution unit (CDU) or heat exchanger** moves heat out of the loop. Liquid-to-air CDUs use fans, while liquid-to-liquid CDUs use facility water. [^8ghm36]
- **Manifolds and quick disconnects** are further parts of the chain at rack level. [^b2i03p]

In single-phase systems the coolant stays liquid. In two-phase systems it vaporizes and condenses again, which absorbs more heat but adds complexity. [^8ghm36]

The key physical limit is that cold plates cover only some components. 2CRSi, a server vendor, puts heat capture at 70 to 80% of server heat, leaving 20 to 30% from parts such as memory, storage and networking to supplementary air cooling. [^2440gv] Capture depends on design: Supermicro announced systems in December 2025 that it says capture 98% of system heat. [^9hm2y1]

The economic limits are higher upfront cost, facility integration and retrofit complexity. Operators also have to manage fluid compatibility, leak risk, maintenance and staff training. [^d9taie]

# Uses in Context

- **Design:** Engineers use the term when planning high-density racks. 2CRSi reports a CoolIT Systems example at Germany's GWDG research facility, where rack density rose from 23.5 kW to 96 kW. [^2440gv]
- **Efficiency reporting:** 2CRSi, citing the [[Uptime Institute]] (2024), gives a power usage effectiveness (PUE) of 1.05 to 1.10 for direct liquid cooling, compared with 1.4 to 1.8 for typical air-cooled facilities. [^2440gv]
- **Operations:** It brings leak management, fluid compatibility and new maintenance processes into the work of running a site. [^d9taie]
- **Procurement:** Buyers can source by layer, including system integration, CDUs, manifolds and cold plates, each with different leading suppliers. [^b2i03p]
- **Colocation:** Providers of [[Colocation Services]] are investing in liquid-ready capacity for cloud and enterprise customers. [^d9taie]
- **Finance:** Market analysts link demand to lower total cost of ownership through better PUE, less fan power and denser use of floor space. [^d9taie]

# Who Is Doing This

- **[[Schneider Electric]]** took control of Motivair, a liquid cooling supplier, in early 2025. [^b2i03p]
- **[[Trane Technologies]]** completed its acquisition of [[LiquidStack]], a supplier of cooling systems and CDUs, in March 2026. [^b2i03p]
- **[[Submer Group]]**, known mainly for immersion cooling, has a growing direct-to-chip presence through hybrid approaches. [^6r0581]
- **Supermicro** supplies liquid-cooled racks with cold plates for CPUs, GPUs and memory modules. [^6r0581]
- **CoolIT Systems**, a systems and CDU provider, is now owned by Ecolab. [^b2i03p]
- **ZutaCore and Accelsius** specialize in two-phase direct-to-chip cooling. [^b2i03p]

# Where It Is Heading

- **2025 to July 2026:** Industrial companies bought into the sector. After Schneider Electric's Motivair move and Trane's LiquidStack purchase, Ecolab closed its roughly $4.75 billion acquisition of CoolIT on July 2, 2026. [^b2i03p]
- **December 2025:** Supermicro expanded its liquid-cooled NVIDIA Blackwell lineup with 4U and 2-OU systems. [^9hm2y1]
- **October 2026:** Research and Markets forecast an 18.3% compound annual growth rate for datacenter liquid cooling from 2026 to 2034, while flagging possible supply constraints in components such as cold plates, CDUs and manifolds. [^d9taie]
- **Outlook:** Market size is uncertain, and published forecasts cover different periods. MarketsandMarkets projects total datacenter liquid cooling growing from $2.84 billion in 2025 to $21.14 billion by 2032, [^b2i03p] while a figure attributed to Introl runs from $5.52 billion in 2025 to $15.75 billion by 2030. [^2440gv] A separate projection puts the direct-to-chip segment at $7.9 billion by 2033. [^atn12y]

[^2440gv]: [What Is Direct Liquid Cooling System? - 2CRSi](https://2crsi.com/direct-liquid-cooling)
[^3m2k3m]: [What Is Direct-to-Chip Liquid Cooling?](https://www.supermicro.com/en/glossary/direct-to-chip-liquid-cooling)
[^8ghm36]: [Direct-to-Chip Cooling](https://www.trane.com/commercial/north-america/us/en/about-us/newsroom/glossary/direct-to-chip-cooling.html)
[^b2i03p]: [Top Data Center Liquid Cooling Companies (2026 Guide)](https://www.apaltek.com/data-center-liquid-cooling-companies/)
[^9hm2y1]: [10 Data Center Cooling Companies to Invest In](https://finance.yahoo.com/news/10-data-center-cooling-companies-074357872.html)
[^d9taie]: [Data Center Liquid Cooling Market Size, Share, Growth Trends, and ...](https://uk.finance.yahoo.com/news/data-center-liquid-cooling-market-083200194.html)
[^6r0581]: [Top 10: Direct to Chip Cooling Companies](https://datacentremagazine.com/top10/top-10-direct-to-chip-cooling-companies-22-04-2026)
[^atn12y]: [Direct-to-chip liquid cooling market to reach $7.9bn by 2033](https://dcnnmagazine.com/infrastructure/liquid-cooling/direct-to-chip-liquid-cooling-market-to-reach-7-9bn-by-2033/)
