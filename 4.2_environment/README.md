
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
Data centres and digital platforms contribute to environmental impacts through electricity consumption, greenhouse-gas emissions, water consumption and the manufacture of computing equipment.

Microsoft operates large-scale data centres supporting Azure and other cloud services. Its FY2025 figures show a global data-centre water usage effectiveness (WUE) of 0.27 litres per kWh, demonstrating improvements in operational water efficiency. However, increasing demand for cloud computing and AI creates additional pressure on electricity supplies and water resources. Microsoft's most important improvement should be to expand carbon-aware computing and publish more granular regional electricity and water data, enabling customers to make better environmental decisions.

Netflix's 2025 emissions disclosures show that its supply chain and corporate activities contribute substantially more emissions than streaming delivery alone. Its most important improvement should be to increase transparency around the location-based emissions of its cloud and content-delivery infrastructure while continuing to improve video compression and delivery efficiency.

## 2) Case A — Data‑centre operator: Microsoft
### 2.1 What they report (energy, carbon by scope, water)
Microsoft's 2026 Environmental Sustainability Report provides FY2025 information (July 2024–June 2025).

Total greenhouse-gas emissions: Microsoft reported approximately 20.29 million metric tonnes of CO₂e across Scopes 1, 2 and 3 in FY2025, an increase of 25% compared with FY2024. The company attributes the increase mainly to data-centre expansion and changes in renewable-energy procurement. 

Scope 1: Direct emissions from sources such as fuel combustion, generators and company vehicles. Microsoft includes these in its total emissions reporting. 

Scope 2: Indirect emissions from purchased electricity, heating and cooling. Scope 2 represented approximately 13% of total emissions in FY2025, compared with approximately 2% in FY2024. Microsoft's reporting distinguishes market-based and location-based accounting. 

Scope 3: The largest component of Microsoft's emissions. These include supply-chain emissions, purchased goods, construction materials, equipment and other indirect activities. Capital goods alone accounted for approximately 44.57% of Scope 3 emissions in FY2025. 

Renewable and carbon-free electricity: Microsoft aims to match 100% of its electricity consumption, 100% of the time, with zero-carbon energy purchases by 2030. Its strategy increasingly prioritises additional clean-energy generation rather than relying exclusively on renewable-energy certificates.

Water efficiency: Microsoft's global data-centre WUE improved from 0.30 litres/kWh in FY2024 to 0.27 litres/kWh in FY2025. WUE measures the annual water used for cooling and humidification relative to IT electricity consumption. 

Regional water differences: FY2025 WUE was 0.34 L/kWh in the Americas, 0.25 L/kWh in Asia Pacific and 0.03 L/kWh in Europe, Middle East and Africa. This demonstrates why regional water reporting is important rather than relying exclusively on global averages. 

### 2.2 LB vs MB in practice (2–4 sentences)

Location-based (LB) emissions calculate electricity emissions using the average carbon intensity of the physical electricity grid supplying a data centre. Market-based (MB) emissions instead account for electricity purchasing arrangements, including renewable-energy contracts and energy attribute certificates.

LB is particularly important for engineering decisions because it reflects the electricity physically available in a particular region and at a particular time. Engineers can use this information to decide where and when to operate workloads to reduce actual grid-related emissions, rather than relying only on contractual renewable-energy purchases.

Microsoft provides Carbon Optimization in Azure, which allows customers to examine estimated emissions by subscription, resource, resource type and geographical location. It also provides recommendations such as selecting more efficient resources and shutting down underused services.

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Microsoft must balance data-centre locations, electricity availability, water resources and network latency. Locating facilities near customers reduces network delays and can improve service performance, but the nearest region may not have the cleanest electricity grid. Moving non-urgent computing workloads to another region could reduce emissions, provided that data-transfer costs, security requirements and latency remain acceptable.

Cooling also creates environmental trade-offs. Evaporative cooling can reduce electricity requirements but consumes water through evaporation, whereas air-based cooling can reduce direct water consumption but potentially increase electricity demand. Refrigerant-based and liquid-cooling systems offer further design possibilities, although their environmental performance depends on the complete system.

Annual WUE figures do not necessarily reveal the pressure placed on local water supplies during hot weather. Cooling demand can increase during summer heatwaves, creating peak-day water consumption when communities may already be experiencing water shortages. The International Energy Agency identifies water consumption as a significant data-centre concern, including both direct cooling and indirect water use associated with electricity generation. [4]

The UK Parliament's 2026 written evidence on data-centre water impacts also highlights the importance of local water availability, drought resilience and seasonal demand when deciding where facilities should be built.

## 3) Case B — Digital platform: Netflix

### 3.1 What’s public (policies, metrics)

Netflix publishes environmental information through its Environmental, Social and Governance (ESG) reporting. Its 2025 disclosures provide information on direct emissions, purchased electricity and supply-chain impacts.

The following figures refer to calendar year 2025:

Scope 1: Netflix reported 38,379 metric tonnes of CO₂e in direct emissions, including emissions associated with its own operations. 

Scope 2 (market-based): Netflix reported 160 metric tonnes of CO₂e. This reflects its electricity purchasing arrangements and renewable-energy accounting. 

Scope 2 (location-based): Netflix reported 41,284 metric tonnes of CO₂e. This is important because it reflects the average emissions intensity of the electricity grids supplying its operations. 

Scope 3 (market-based): Netflix reported 1,053,697 metric tonnes of CO₂e, making indirect value-chain emissions its largest reported emissions category. 

Renewable electricity: Netflix reported matching 100% of its purchased grid electricity with renewable electricity in 2025. Its purchased grid electricity total was 168,425 MWh. 

Climate strategy: Netflix works towards reducing emissions across its operations and value chain and uses verified carbon credits to address remaining emissions. Its reporting also includes initiatives to reduce energy consumption in production and operations. 

An important distinction is that Netflix's market-based Scope 2 emissions are much lower than its location-based figure. This demonstrates why renewable electricity purchasing claims should not be treated as evidence that the physical electricity supply has zero emissions.

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)

Netflix's main digital activities include video encoding, cloud computing, content storage, content distribution and video streaming. These activities require computing resources and electricity, although their environmental impacts differ.

Netflix uses Amazon Web Services (AWS) for cloud storage and computing and operates its Open Connect content-delivery programme. Open Connect places servers closer to internet service providers and viewers, reducing the need to transfer video content over long distances. Netflix also uses video encoding and compression to reduce file sizes while maintaining viewing quality. [7]

One realistic carbon-reduction opportunity is to schedule non-urgent background computing tasks, such as analytics, content processing and certain encoding activities, during periods when electricity grids have lower carbon intensity. This could reduce location-based emissions without changing the viewing experience because customers would still access already prepared content when they want it.

However, Netflix should not delay live streaming or essential content delivery simply to achieve lower electricity emissions. The priority should be to make flexible background workloads carbon-aware while preserving the reliability and quality of its streaming services.

### 3.3 Water awareness (3–5 sentences)
Netflix does not publish a detailed standalone water usage effectiveness (WUE) figure for its streaming infrastructure. This is partly because it relies on third-party cloud providers and internet service providers rather than owning all the data centres involved in delivering its service.

Netflix reports using AWS for cloud storage and computing. It also distributes content through Open Connect servers hosted at more than 6,000 locations across over 175 countries. [7] These arrangements mean that water consumption is distributed across different operators and geographical locations.

Water impacts can vary significantly depending on the cooling technology and local climate. Data centres using evaporative cooling may consume more water during hot weather, potentially increasing pressure on already stressed water supplies.

Netflix should therefore request more detailed water-impact information from its infrastructure partners, including regional WUE, annual water consumption, cooling technology and peak-day consumption. This would help identify water-related risks throughout its digital infrastructure.

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: 
Microsoft should expand its regional carbon and water transparency by publishing monthly location-based electricity emissions alongside regional WUE and peak-day water consumption. It should also expand carbon-aware scheduling for flexible Azure workloads, moving suitable computing activities towards periods and regions with lower grid carbon intensity. This is feasible using existing cloud-management tools and would help reduce actual electricity-related emissions without compromising essential services. Microsoft should prioritise facilities in water-stressed regions for investment in recycled-water systems and low-water cooling technologies.
- **For the platform**: 
Netflix should introduce carbon-aware scheduling for non-urgent computing activities, particularly video encoding, analytics and background data processing. These workloads could run when electricity grids have lower carbon intensity, without delaying content availability or affecting streaming quality. Netflix should also work with AWS and its Open Connect partners to publish more detailed regional electricity and water information. This would improve transparency and help Netflix identify environmental impacts that are not currently visible in its corporate emissions figures.
## References (numbered list with links)
1. Microsoft (2026). Environmental Sustainability Report 2026. FY2025 emissions, Scope 3 breakdown and carbon-free electricity strategy.
Microsoft Environmental Sustainability Report 

2. Microsoft Datacenters. Measuring Energy and Water Efficiency. FY2024 and FY2025 PUE and WUE figures.
Data-centre sustainability and efficiency 

3. Microsoft Learn. Carbon Optimization in Azure. Regional emissions reporting and carbon-reduction recommendations.
Azure Carbon Optimization 

4. International Energy Agency (2026). World Energy Outlook 2026. Data-centre electricity and water consumption, cooling and water-resource pressures.
IEA World Energy Outlook 

5. UK Parliament (2026). Written Evidence DCU0042. Data-centre water consumption, cooling systems, drought resilience and siting considerations.

6. Netflix 2025 Environmental and Social Information 

7. Netflix (2025). 2024 Environmental, Social & Governance Report. AWS cloud services, Open Connect, video encoding and streaming infrastructure.
Netflix 2024 ESG Report (PDF) 
## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
