---
title: "Water Use in Data Center Cooling"
slug: "water-use-in-data-center-cooling"
aliases:
  - "Water Use in Data Center Cooling"
tags:
  - "AI-Factories-Datacenters"
  - "Issues"
date_created: "2026-12-09"
date_modified: "2026-12-09"
site_uuid: "59535c9c-bb2c-4890-97f4-bf07235ee335"
hex_code: "dckycw"
publish: false
status: "Draft"
provenance: "Inspired"
outline: "outlines/issue.md"
grown_by: "grower@sonnet"
grown_at: "2026-12-09T02:51:59.218Z"
pairs_with: "Water Usage Effectiveness"
cites:
  - "66eq34"
  - "bmq0yu"
  - "6096s0"
  - "avdh7u"
  - "9boo6c"
  - "3ylr95"
  - "3othfz"
  - "m4p7p6"
  - "cuja7c"
  - "ao3p4w"
---

[[Water Usage Effectiveness]]

# The Problem

*Data centers that shed heat by evaporating water add a continuous demand on local supplies, and the places that host them have to accommodate it.* [^66eq34]

The issue is most direct in evaporative cooling, which uses less energy than waterless alternatives but loses water to the atmosphere instead of returning it to local streams. [^bmq0yu] [^66eq34] Most U.S. data center cooling water is potable and comes primarily from municipal utilities, which puts facilities on the same systems as other local users. [^6096s0] AI-focused facilities are raising water consumption along with electricity use, [^avdh7u] and concern about water has fueled community protests from Arizona to the Netherlands. [^9boo6c] The choice of cooling design is a long-term one, because it shapes a building's water and energy consumption for years. [^bmq0yu] The related efficiency metric is [[Water Usage Effectiveness]].

%% Unsupported: no source defines Water Usage Effectiveness or reports values for it. %%

# Who It Constrains and How Much

**National volume.** Lawrence Berkeley National Laboratory estimates that U.S. data centers directly consumed about 66 billion liters (roughly 17 billion gallons) of water in 2023. [^6096s0] A different estimate cited by EESI puts the figure at 163.7 billion gallons a year as of 2021. [^avdh7u] The gap is large, and the excerpts available here do not reconcile the two methods, so they should not be read as a trend.

**Communities and utilities.** A large facility can consume up to 5 million gallons a day, comparable to a town of 10,000 to 50,000 people. [^avdh7u] A medium-sized one can use up to about 110 million gallons a year for cooling. [^avdh7u] These are upper bounds, not typical values.

**Developers and operators.** Local concern can change a design. [[Equinix]] switched a planned facility from evaporative to air cooling where the public was worried about water stress, accepting higher energy use, even though its analysis found the metro well prepared for drought. [^bmq0yu]

**Where the limit is disputed.** North Carolina State University hydrologist Matthias Sprenger warns that constant evaporative loss can disrupt a watershed's water balance. [^66eq34] Arizona State University researcher Sarah Porter says data center water use is not currently a problem in central Arizona. [^3ylr95] Experts there argue that generating the electricity data centers consume uses much more water than cooling them. [^3ylr95]

%% Unsupported: no source quantifies permitting delays, project cancellations, costs or capacity lost because of water, and none gives regulator or utility limits on data center water use beyond a general description of Arizona. %%

# Getting Better or Worse

- **2014 to 2023, worse in total volume:** Berkeley Lab's estimate of direct U.S. consumption rose from 21.2 billion to 66 billion liters, about a threefold increase. [^6096s0]
- **2020 onward, design shifting at some developers:** [[Vantage Data Centers]] says it began moving new developments away from water-intensive cooling in 2020, toward air-cooled and closed-loop systems. [^3othfz]
- **2023 to 2028, indirect pressure forecast to grow:** Data centers used 4.4% of U.S. electricity in 2023, and Berkeley Lab forecasts 6.7% to 12.0% by 2028. [^6096s0] This is an electricity forecast, not a water forecast, but power generation carries its own water use. [^6096s0]
- **2026, local effects still contested:** Communities across the U.S. are pushing back on new construction partly over water, [^66eq34] while the Arizona researchers see data center use as in line with other urban uses such as food processing and golf courses. [^3ylr95] Impacts vary with climate, water availability, cooling technology and energy source. [^66eq34]

# Who Is Working On It

- **Site-specific cooling choice:** Equinix says it uses air cooling in water-stressed areas and geothermal methods where possible. [^bmq0yu]
- **Closed-loop and dry heat rejection:** Vantage expects its 902 MW Lighthouse campus in Port Washington, Wisconsin, still under development, to peak at about 22,000 gallons of water a day. This is a company projection, not measured use. [^3othfz]
- **Replenishment and disclosure:** Microsoft has committed to replenishing more water than it consumes locally and publishes FY25 water data for key datacenter locations. [^m4p7p6]
- **[[Direct-to-Chip Liquid Cooling]] and immersion:** These can reduce water and energy use. [^avdh7u] [[LiquidStack]] supplies both types. [^cuja7c]
- **In-chip cooling:** [[Corintis]] is developing microfluidic cooling. In trials with Microsoft, the approach removed heat up to three times more effectively than existing solutions, which is a heat-transfer result rather than a measured water saving. [^ao3p4w]

[^66eq34]: [America's Data Center Boom Puts New Pressure on Local Water Resources](https://cnr.ncsu.edu/news/2026/09/data-center-boom-water-resources/)
[^bmq0yu]: [How Data Centers Use Water, and How We're Working to Use Water Responsibly](https://blog.equinix.com/blog/2024/09/19/how-data-centers-use-water-and-how-were-working-to-use-water-responsibly/)
[^6096s0]: [Data Centers and Water Fact Sheet](https://www.eli.org/sites/default/files/files-pdf/Data%20Centers%20and%20Water%20Fact%20Sheet%20ELI%20January%202026%20(1).pdf)
[^avdh7u]: [Data Centers and Water Consumption | Article | EESI](https://www.eesi.org/articles/view/data-centers-and-water-consumption)
[^9boo6c]: [Myths vs. Reality: Data Centers And Water Usage](https://www.fwpcoa.org/content.aspx?page_id=5&club_id=859275&item_id=130961)
[^3ylr95]: [Experts say powering data centers uses more water than cooling them](https://www.npr.org/2026/11/20/nx-s1-6045780/experts-say-powering-data-centers-uses-more-water-than-cooling-them)
[^3othfz]: [Why We're Focused on Restoring More Water than We Use](https://blog.vantage-dc.com/2026/12/07/why-were-focused-on-restoring-more-water-than-we-use/)
[^m4p7p6]: [Understanding water use at Microsoft datacenters](https://local.microsoft.com/blog/understanding-water-use-at-microsoft-datacenters/)
[^cuja7c]: [Top 10: Liquid Cooling Companies](https://datacentremagazine.com/top10/top-10-liquid-cooling-companies)
[^ao3p4w]: [Five Startups Reducing Data Center Water Consumption](https://netzeroinsights.com/resources/startups-reducing-data-center-water-consumption/)
