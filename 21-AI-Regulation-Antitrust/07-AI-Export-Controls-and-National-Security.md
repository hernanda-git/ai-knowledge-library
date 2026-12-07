# 07 — AI Export Controls and National Security

**Selected legal status checked 7 December 2026.** This is not legal advice. Check the applicable version of the [Export Administration Regulations](https://www.ecfr.gov/current/title-15/subtitle-B/chapter-VII/subchapter-C), including transaction-specific restrictions and any licence conditions.

## 1. Introduction: AI as a National Security Asset

Artificial intelligence has emerged as the defining dual-use technology of the 21st century, with implications for national security that rival — and arguably exceed — those of nuclear technology, cryptography, and aerospace. Unlike prior dual-use technologies, AI is uniquely scalable, rapidly improvable, and deeply embedded across civilian, commercial, and military domains. This convergence has triggered an unprecedented wave of export controls, investment screening mechanisms, and technology protection regimes.

### 1.1 The Strategic Importance of AI Capabilities

| Dimension | Civilian Impact | Military Impact |
|-----------|----------------|-----------------|
| Compute | Cloud services, scientific computing | Weapons systems, simulation, C2 |
| Algorithms | LLMs, recommendation systems | Autonomous targeting, signals analysis |
| Data | Enterprise analytics, personalization | Intelligence fusion, reconnaissance |
| Talent | Research breakthroughs, startups | Defense labs, classified projects |

### 1.2 The Three Layers of AI National Security Control

1. **Hardware controls**: Semiconductor fabrication equipment, advanced chips, GPUs, networking hardware
2. **Software and technology controls**: Check specific classifications, end-use or party restrictions and transfer rules rather than assuming software or model weights are uniformly controlled.
3. **Knowledge controls**: Research publication restrictions, talent mobility limits, technical data transfers

### 1.3 Key Actors and Institutions

| Actor | Role | Key Instruments |
|-------|------|-----------------|
| BIS (Bureau of Industry and Security) | US export control enforcement | EAR, Entity List, FDPR |
| CFIUS (Committee on Foreign Investment in the US) | Foreign investment review | Section 721 Defense Production Act |
| DoD (Department of Defense) | National security classification | Security classification guidance |
| DOC (Department of Commerce) | Dual-use export licensing | Commerce Control List (CCL) |
| Wassenaar Arrangement | Multilateral export coordination | Munitions List + Dual-Use List |

### 1.4 The Geopolitical Context: US-China Technology Competition

The fundamental driver of AI export controls is the strategic competition between the United States and the People's Republic of China. The US views AI as a domain where it currently holds a technological edge, and export controls are the primary mechanism to preserve that advantage. China views AI as essential to its military modernization (as articulated in its "military-civil fusion" strategy) and economic ambitions.

| Year | US Action | Chinese Response |
|------|-----------|------------------|
| 2022 | First BIS semiconductor rules (Oct 7) | Accelerated domestic chip development |
| 2023 | Expanded BIS rules (Oct 17) | Export controls on critical minerals |
| 2024 | BIS refined advanced computing controls | Domestic supply-chain investment |
| 2025 | BIS announced non-enforcement and plans to rescind the January AI Diffusion Rule | Domestic accelerator development |
| 2026 | BIS changed advanced chip licence review policy and published the Remote Access Rule | Review each transaction under applicable domestic and foreign rules |

---

## 2. The Bureau of Industry and Security (BIS) Regulatory Framework

### 2.1 BIS Structure and Authority

The Bureau of Industry and Security, part of the US Department of Commerce, administers the Export Administration Regulations (EAR). Under the International Emergency Economic Powers Act (IEEPA), the President has delegated broad authority to BIS to control exports of dual-use items — goods, software, and technology that have both civilian and military applications.

**Key statutory authorities:**
- Export Control Reform Act of 2018 (ECRA) — permanent authorization
- IEEPA — emergency authority (used for rapid rulemakings)
- Arms Export Control Act — governs defense articles (via DDTC)
- Trading with the Enemy Act — limited application

### 2.2 The Commerce Control List (CCL) and AI-Related Categories

The CCL categorizes controlled items by Export Control Classification Number (ECCN). AI-related controls span multiple categories:

| ECCN | Description | Control Parameters |
|------|-------------|-------------------|
| 3A090 | Specified advanced computing integrated circuits and related items | Apply the current Commerce Control List text and notes |
| 4A090 | Specified computers, assemblies and components incorporating advanced computing integrated circuits | Check the exact subparagraph and associated controls |
| Related software and technology | Can fall within entries such as 4D090 and 4E001 | Determine classification on the facts; do not use parameter count or model training FLOPs as a general classification rule |

### 2.3 Entity List and Unverified List

BIS maintains several lists of restricted parties:

**Entity List:**
- Chinese AI chip companies (Huawei, SMIC, YMTC)
- AI research institutes linked to military-civil fusion
- Companies supporting surveillance/repression technologies
- Quantum computing entities

**Unverified List:**
- Entities where BIS cannot verify end-use compliance
- Lower restriction level than Entity List
- Triggers additional licensing requirements

**Military End-User (MEU) List:**
- Chinese and Russian military entities
- Expansive definition covering logistics, medical, and procurement units

### 2.4 Foreign Direct Product Rule (FDPR)

The FDPR is arguably BIS's most powerful tool. It extends US jurisdiction to foreign-produced items that are:
1. Direct products of US-origin technology/software, OR
2. Produced by plants that are direct products of US-origin technology/software

**Application to AI:**
- Foreign-made chips using US EDA software fall under EAR
- Foreign AI chips incorporating US-designed architecture
- Foreign AI training clusters built with US equipment

**Entity List FDPR (2024 expansion):**
- Applies FDPR to all transactions involving Entity List parties
- Covers foreign-produced chips, servers, and AI accelerators
- Strictest application focused on Chinese semiconductor entities

---

## 3. Semiconductor Export Controls: The Chip Wars

### 3.1 Historical Rules (2022–2024)

BIS established advanced computing and semiconductor manufacturing controls in October 2022 and revised them in October 2023 and 2024. Earlier thresholds and SKU lists are not a current authorisation check. Use the applicable Commerce Control List entry, destination and end-use/end-user provisions and review any subsequent revisions.

### 3.2 China Licence Review Policy (January 2026)

BIS [announced a January 2026 revision](https://www.bis.gov/press-release/department-commerce-revises-license-review-policy-semiconductors-exported-china) allowing case-by-case review for certain exports of advanced computing chips to China and Macau subject to specified requirements. A licensing review policy is not a general authorisation or removal of licence requirements. See [section 5](#5-cloud-computing-and-ai-infrastructure-controls) for the separate remote access changes.

### 3.3 Semiconductor Fabrication Equipment Controls

Controls extend beyond chips themselves to the equipment used to manufacture them:

**Controlled equipment categories:**
- Lithography systems (especially EUV and DUV immersion)
- Etch and deposition tools
- Metrology and inspection equipment
- Chemical mechanical planarization (CMP) tools
- Wafer testing and packaging equipment

**Key companies affected:**
- ASML (Netherlands) — EUV lithography, high-end DUV lithography
- Tokyo Electron (Japan) — etch, deposition, cleaning
- Applied Materials (US) — deposition, etch, CMP
- Lam Research (US) — etch, deposition
- KLA (US) — metrology, inspection

**Multilateral coordination:**
- Netherlands: ASML export licenses required for advanced DUV systems
- Japan: Tokyo Electron and Nikon export controls aligned with US
- South Korea: Samsung and SK Hynix face restrictions on Chinese fabs
- Non-cooperating jurisdictions become transshipment hubs

---

## 4. AI Model Weights: Historical Diffusion Rule

The January 2025 AI Diffusion Rule specified model-weight controls as well as a global advanced computing framework. BIS [announced it would not enforce the rule in May 2025](https://www.bis.gov/press-release/department-commerce-announces-rescission-biden-era-artificial-intelligence-diffusion-rule-strengthens). The [November 2026 Remote Access interim final rule](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm) formally removed the Diffusion Rule's model-weight controls, including ECCN 4E091, and its associated tiers and other provisions.

Do not use the old rule's model compute threshold as a current export licence test. Its rescission does not erase separate restrictions on covered chips, software, technology, destinations, end uses, or restricted parties, or obligations outside the EAR. Document classification and obtain review before releasing controlled technology.

---

## 5. Cloud Computing and AI Infrastructure Controls

### 5.1 November 2026 Interim Final Rule

[Addressing Remote Access to Advanced Semiconductors](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm) took effect **19 November 2026**, with comments due **19 January 2027**. It amends destination-based licensing and adds targeted, knowledge-based end-use controls for certain advanced computing items used in data centres that provide significant remote compute access to or for covered entities (15 CFR §§ 742.6, 744.23 and 744.24). It also changes due diligence expectations for specified parties. It is not a general model-training or cloud reporting requirement.

### 5.2 Separate the Rule, Transition and Guidance

The [BIS 1 December 2026 FAQ](https://www.bis.gov/media/documents/faq-12.1.2026.pdf) explains that certain covered remote access existing as of 19 November has a limited authorisation window ending **17 February 2027**; the window does not authorise newly commencing covered access. A separate savings clause addresses eligible physical shipments already en route, not remote access.

For compliance, record the equipment classification and legal authority, service and customer/ownership information, end use, relevant jurisdictions, when access began, and any authorisation or regulator correspondence. Escalate uncertainty before proceeding and recheck when ownership, destination, end use or service changes.

---

## 6. The Wassenaar Arrangement and Multilateral Export Controls

### 6.1 Wassenaar Overview

The Wassenaar Arrangement on Export Controls for Conventional Arms and Dual-Use Goods and Technologies is a 42-member multilateral export control regime. Established in 1996, it succeeded the Cold War-era COCOM (Coordinating Committee for Multilateral Export Controls).

**Membership (key players):**
- All EU member states
- United States, United Kingdom, Canada, Australia, New Zealand (Five Eyes)
- Japan, South Korea, Singapore
- Russia (suspended), Ukraine
- Argentina, Brazil, Mexico, South Africa, Turkey

**Notable non-members:**
- China
- India
- Israel (observer status)
- Saudi Arabia, UAE, Qatar

### 6.2 AI-Relevant Wassenaar Controls

**Dual-Use List Category 4 (Computers):**
- "Neural network computers" and "neural network modules"
- Digital computers rated for fault tolerance (for space/nuclear)
- Computers with ECCN 4A003 and 4A004 characteristics

**Dual-Use List Category 5 (Telecommunications and Information Security):**
- Cryptography controls relevant to AI model protection
- Network infrastructure components

**Munitions List:**
- Items specifically designed for military AI applications
- Autonomous weapons system components
- Electronic warfare AI subsystems

### 6.3 Limitations of Wassenaar

**Consensus-based decision-making:**
- All controls require unanimous consensus
- China's absence limits effectiveness
- Members can and do interpret controls differently

**Enforcement variability:**
- Some members have robust enforcement (US, UK, Netherlands)
- Others have limited enforcement capacity
- Re-export controls depend on transshipment country cooperation

**Technology lag:**
- Wassenaar lists are updated every 1-3 years
- AI technology evolves much faster
- Controls often outdated by the time they are adopted

### 6.4 Beyond Wassenaar: Minilateral Approaches

Given Wassenaar's limitations, several minilateral arrangements have emerged:

**Five Eyes AI Export Control Working Group:**
- Australia, Canada, New Zealand, UK, US
- Shared threat assessments and enforcement intelligence
- Harmonized licensing approaches

**US-Japan-Netherlands Semiconductor Agreement:**
- Coordinated lithography controls (ASML)
- Shared semiconductor supply chain intelligence
- Joint enforcement actions

**Chip 4 Alliance (US-Japan-South Korea-Taiwan):**
- Semiconductor supply chain resilience
- Technology protection standards
- Investment screening coordination

---

## 7. CFIUS and Foreign Investment Screening

### 7.1 CFIUS Overview

The Committee on Foreign Investment in the United States (CFIUS) reviews foreign acquisitions of US businesses that could affect national security. AI-related investments have become a primary focus.

**CFIUS membership:**
- Treasury (chair)
- Justice, Homeland Security, Commerce, Defense, State, Energy
- Office of the US Trade Representative
- Office of Science and Technology Policy

### 7.2 AI-Related CFIUS Jurisdiction

Use [31 CFR Part 800](https://www.ecfr.gov/current/title-31/subtitle-B/chapter-VIII/part-800) for covered transactions, including certain non-controlling investments in US businesses involving critical technology, infrastructure or sensitive personal data. Mandatory declarations turn on specific statutory and regulatory conditions, including relevant critical-technology export authorisation tests or a substantial foreign-government interest under § 800.401. AI involvement by itself does not trigger a filing, and a foreign transaction is not automatically covered.

### 7.3 Outbound Investment Controls

Treasury's [Outbound Investment Security Program](https://home.treasury.gov/policy-issues/international/outbound-investment-program/) has applied since **2 January 2025** under 31 CFR Part 850. Determine if a covered transaction is prohibited, notifiable or excepted based on the investor, covered foreign person and activity. This is separate from inbound CFIUS screening and from export licensing.

The Comprehensive Outbound Investment National Security (COINS) Act was enacted as part of the FY 2026 NDAA. Treasury's [October 2026 proposed implementing rule](https://home.treasury.gov/news/press-releases/sb0667) does not replace existing Part 850 requirements before a final implementing rule takes effect. Keep a record of the requirements in force at the transaction date and check for final implementation before closing.

---

## 8. Geopolitics of AI: The Great Power Competition

### 8.1 The Bifurcated AI Ecosystem

Export controls have created two largely separate AI ecosystems:

| Dimension | US-Aligned Block | China-Aligned Block |
|-----------|-----------------|---------------------|
| Hardware | NVIDIA, AMD, Intel | Huawei Ascend, Cambricon |
| Cloud | AWS, Azure, GCP, Oracle | Alibaba Cloud, Baidu AI Cloud |
| Foundation Models | OpenAI, Anthropic, Google, Meta | Baidu (ERNIE), Alibaba (Qwen), ByteDance |
| Talent | US/European universities | Domestic universities + returnees |
| Standards | OECD, ISO, NIST | Chinese national standards |
| Data | Diverse, regulated | State-controlled, centralized |

### 8.2 The "Small AI" vs. "Big AI" Dynamic

**Small AI** — models and systems that can operate within controlled environments:
- Open-source models running on consumer hardware
- Specialized domain models requiring limited compute
- On-device inference for privacy-preserving applications
- Quantized/distilled models

**Big AI** — frontier systems requiring massive compute:
- Requires advanced GPU clusters (H100/B200+)
- Demands high-bandwidth interconnects
- Needs significant power and cooling infrastructure
- Concentrated in US-aligned block

### 8.3 The Race for Sovereign AI Capabilities

Many nations are pursuing sovereign AI capabilities:

| Country | Strategy | Status (2026) |
|---------|----------|---------------|
| India | BharatGPT, domestic GPU clusters, AI mission | Emerging |
| Saudi Arabia | KAUST compute, Vision 2030 AI pillar | Growing |
| UAE | Falcon models, MBZUAI, Technology Innovation Institute | Significant |
| Singapore | National AI compute, talent hub | Strong |
| France | Mistral, Jean Zay supercomputer, Gaia-X | Strong |
| Japan | Fugaku extension, strategic AI plan | Developing |
| South Korea | Exa-scale computing, national AI research lab | Developing |
| Brazil | National AI strategy, Portuguese-language models | Emerging |

### 8.4 Technology Transfer and Espionage

**State-sponsored technology acquisition:**
- Directed investment in AI startups
- Academic research partnerships
- Talent recruitment programs (Thousand Talents Plan successor)
- Reverse engineering of controlled chips
- Joint venture arrangements

**Counter-espionage measures:**
- Enhanced visa screening for AI researchers
- University disclosure requirements for foreign funding
- FBI counterintelligence briefings for AI startups
- Trade secret protection enhancements
- Increased classification of AI research at national labs

### 8.5 The Semiconductor Supply Chain

**Concentration risks:**
- 90% of advanced logic chips fabricated in Taiwan (TSMC)
- 80% of advanced packaging in Taiwan
- 70% of EUV lithography from Netherlands (ASML)
- 90% of high-bandwidth memory from South Korea (Samsung, SK Hynix)
- 85% of EDA tools from US companies (Synopsys, Cadence, Siemens EDA)

**Strategic vulnerabilities:**
- Taiwan strait contingency planning (worst-case semiconductor disruption)
- TSMC Arizona, Kumamoto, and Dresden fabs as geographic diversification
- Japan's Rapidus initiative for advanced logic fabrication
- US CHIPS Act domestic fab construction
- European Chips Act capacity building

---

## 9. Talent and Knowledge Controls

### 9.1 US Persons Restrictions

BIS rules prohibit "US persons" (citizens, permanent residents, green card holders, US entities) from supporting certain activities involving Chinese semiconductor fabrication:

**Prohibited activities without license:**
- Installing, maintaining, repairing controlled equipment at Chinese fabs
- Providing technical guidance on advanced process nodes
- Training Chinese engineers on controlled technology
- Developing customized semiconductor designs for Chinese entities

**Impact on industry:**
- US engineers reassigned from Chinese operations
- EDA tool support restricted for Chinese accounts
- Foundry services limited without extensive licensing
- Professional networking constrained

### 9.2 Research Publication and Collaboration

**National Security Presidential Memorandum (NSPM-33):**
- Disclosure requirements for foreign government-sponsored talent programs
- Research security training requirements
- Export control compliance in academic settings
- Restrictions on certain international collaborations

**Journal and conference controls:**
- Some AI conferences require disclosure of affiliations
- Dual-use research of concern (DURC) review for papers
- Pre-publication national security review for sensitive topics
- Virtual participation restrictions for sanctioned entities

### 9.3 Academic Talent Pipeline

**The talent competition:**
- Chinese nationals representing ~60% of international AI PhDs in US
- 25-30% of top-tier AI conference papers authored by Chinese researchers
- US-returning PhD graduates declining (from ~85% to ~65% over 5 years)
- Increased domestic retention in China

**Policy responses:**
- Visa processing times extended for AI-related fields
- Enhanced background checks for sensitive domain researchers
- STEM OPT program modifications
- "Reverse brain drain" countermeasures

---

## 10. Legal and Compliance Challenges

### 10.1 Compliance Burdens

**For US companies:**
- Determining whether a new market is restricted
- Classifying products under ECCN codes
- Screening end users and end uses
- Maintaining technology control plans
- Record-keeping requirements (5 years)

**For non-US companies:**
- Understanding extraterritorial application of US law
- Managing re-export risks from US-origin components
- Navigating conflicting requirements (US vs. country of operation)
- FCPA and sanctions implications of circumvention

### 10.2 Due Diligence Requirements

**Customer screening:**
- BIS Entity List, Denied Persons List, Unverified List
- OFAC sanctions lists (SDN List)
- Consolidated Screening List (CSL) maintained by US government
- State Department AECA debarred parties

**Internal compliance programs:**
- Written export management system (EMS)
- Employee training programs
- Technology control plans for physical and digital assets
- Regular internal audits
- Designated export control officer

### 10.3 Enforcement and Penalties

**Types of violations:**
- Unlicensed export of controlled items
- Re-export of US-origin items without authorization
- Dealing with sanctioned entities
- False statements on license applications
- Circumvention through third-country transshipment

**Penalty ranges:**
- Civil penalties: Up to $368,136 per violation (adjusted for inflation)
- Criminal penalties: Up to $1,000,000 and 20 years imprisonment per violation
- Denial of export privileges: Suspension or revocation
- Debarment from government contracts
- Seizure of exported items

**Case records:** Use [BIS published enforcement actions](https://www.bis.gov/enforcement) and the actual order or judgment for the parties, legal basis, disposition and amounts. An enforcement announcement is not a general penalty schedule.

### 10.4 Managing Compliance Across Jurisdictions

**Conflict of laws challenges:**
- EU blocking statute prohibits compliance with some US extraterritorial sanctions
- Chinese Anti-Foreign Sanctions Law prohibits compliance with foreign sanctions
- Companies faced with impossible compliance matrices

**Safe harbor strategies:**
- Jurisdictional carve-outs in corporate structure
- China-only subsidiaries with limited IP access
- Technology walling-off between operating units
- Diversified supply chains

---

## 11. Future Trajectory: 2026-2030

### 11.1 Likely Control Expansions

**1. Compute-level tracking:**
- Universal compute registry for frontier training runs
- Hardware-level serialization of AI accelerators
- Blockchain-based chain of custody for model training

**2. Inference controls:**
- Geofencing of high-capability inference endpoints
- Tiered access based on jurisdiction and use case
- API-level restrictions for frontier models

**3. Biotechnology AI convergence:**
- DNA synthesis screening for AI-designed biological sequences
- Controls on AI models with advanced bio-design capabilities
- Dual-use research review expansion

**4. Expanded multilateral coordination:**
- Wassenaar modernization and acceleration
- New technology-specific control regimes
- Intelligence-sharing for enforcement

### 11.2 Compliance and Enforcement

Maintain documented due diligence for supply chains and service customers, communicate restrictions to relevant staff and partners, and investigate and escalate discrepancies. Use current regulator notices and license conditions to update controls.

### 11.3 Impact on Global AI Development

**Projected outcomes:**
- Continued but slowed Chinese AI advancement (3-5 year gap)
- Emergence of a robust non-Chinese, non-US AI ecosystem (EU, India, Middle East)
- Increased dual-use risk as AI diffuses across adversarial states
- Long-term erosion of US technological leadership if controls stifle domestic innovation
- Greater emphasis on AI safety and governance as capabilities proliferate

### 11.4 The Strategic Stability Question

Analogies to nuclear non-proliferation are increasingly drawn:
- **Like nuclear weapons**: AI at frontier capabilities poses existential-scale risks
- **Unlike nuclear weapons**: AI capabilities are software-based, widely distributed, and rapidly improvable
- **Challenge**: Export controls may delay but cannot prevent proliferation
- **Goal**: Buy time for governance frameworks to mature and for defensive technologies to advance

---

## 12. Conclusion

Advanced computing, investment screening and technology-transfer rules can overlap. Check which authority applies to the actual transaction. The rescinded Diffusion Rule's weight controls are not a current compliance requirement.

The effectiveness of these controls depends on:
1. **Multilateral cooperation**: Unilateral controls are leaky; coordinated enforcement is essential
2. **Domestic innovation policy**: Export controls must be paired with robust domestic R&D investment
3. **Enforcement capacity**: New technologies for supply chain tracing and model provenance tracking
4. **Adaptive governance**: Control parameters must evolve as fast as the technology they regulate
5. **Strategic clarity**: Clear articulation of which capabilities are truly national security-critical

The trajectory of AI export controls will be one of the defining features of global technology governance through the end of this decade, with profound implications for the pace, direction, and distribution of AI capabilities worldwide.

---

## References and Further Reading

- BIS Export Administration Regulations (15 CFR 730-774)
- CFIUS Regulations (31 CFR 800-802)
- Wassenaar Arrangement Dual-Use List (2025 edition)
- National Security Commission on AI (NSCAI) Final Report
- CSIS: "The Geopolitics of AI Chip Supply Chains"
- CRS Report: "US Semiconductor Export Controls on China"
- OECD: "Export Controls and Artificial Intelligence"
- RAND: "Strategic Competition in AI Semiconductor Supply Chains"
- CNAS: "The FDPR and AI Technology Protection"
- Georgetown Journal of International Law: "Model Weights as Munitions"

---
**See also:**
- [Production Deployment and Security for Browser Automation Agents](../26-Browser-Based-AI/46-Agentic-Browser-Automation-Computer-Use/05-Production-Deployment-and-Security.md)
- [Agent Security and Trust](../18-Agent-Security-and-Trust/01-Overview.md)
