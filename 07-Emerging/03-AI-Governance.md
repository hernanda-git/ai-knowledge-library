# AI Governance, Regulation, and Policy

**Selected legal status reviewed 7 December 2026.** This guide is for governance and evidence planning, not legal advice. Confirm the current text, commencement, regulator and your organisation's role before making release or procurement decisions.

## Table of Contents
1. [Introduction](#1-introduction)
2. [EU AI Act](#2-eu-ai-act)
3. [US AI Policy](#3-us-ai-policy)
4. [China AI Regulation](#4-china-ai-regulation)
4a. [Asia-Pacific AI Governance](#4a-asia-pacific-ai-governance)
5. [International Frameworks](#5-international-frameworks)
6. [Industry Self-Regulation](#6-industry-self-regulation)
7. [Corporate Governance](#7-corporate-governance)
8. [Compliance Implementation](#8-compliance-implementation)
9. [Emerging Governance Technology](#9-emerging-governance-technology)
10. [Enforcement Actions Across Jurisdictions](#10-enforcement-actions)
11. [Emerging Issues](#11-emerging-issues)
12. [Cross-References](#12-cross-references)
---

## 1. Introduction
AI governance encompasses the laws, regulations, standards, and best practices that govern AI development and deployment. As AI systems become more powerful and pervasive, governance frameworks are rapidly evolving to address risks around safety, bias, privacy, accountability, and societal impact.

### Key Tensions
- **Innovation vs Safety:** How fast can we safely progress?
- **Centralized vs Decentralized:** Government oversight vs industry self-regulation
- **National vs International:** Fragmented vs harmonized approaches
- **Open vs Closed:** Open-source vs proprietary AI governance

### Global Landscape Overview
AI governance combines horizontal and sectoral laws, executive and agency actions, treaty commitments, standards and company practices. Do not treat these as interchangeable: they reach different actors, have different legal effects, and can apply on different dates to the same system.

---

## 2. EU AI Act
### 2.1 Scope, Roles and Risk

[Regulation (EU) 2024/1689 as amended](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng) can apply to providers placing systems or GPAI models on the EU market regardless of location, EU deployers, and providers or deployers outside the EU whose **AI system outputs are used in the EU**. It also covers certain importers, distributors, manufacturers and representatives. Article 2 sets exclusions and limits; Article 25 can shift provider duties after certain changes. Log the applicable role for each model and use.

- Screen **Article 5** for prohibited practices, including the specific conditions and exceptions rather than relying on category labels.
- Assess **Article 6(2)/Annex III** for listed intended uses such as certain recruitment or creditworthiness decisions. Separately assess **Article 6(1)/Annex I** for regulated products or safety components subject to relevant third-party conformity assessment; check Section A versus Section B.
- Screen **Article 50** independently: a provider may owe direct-interaction notices or machine-readable marking and detectability for synthetic content; a deployer may owe notices to persons exposed to emotion recognition or biometric categorisation, and disclosures for deepfakes or AI-generated public-interest text. Keep evidence of accessible first-interaction or first-exposure disclosures. Check the exact exceptions, including human review or editorial control **and** editorial responsibility for public-interest text.

### 2.2 GPAI Models

Chapter V regulates model providers, not just applications that use their models. Article 53 addresses technical and downstream documentation, an EU copyright policy and a public training-content summary; qualifying non-systemic open-source models are exempt only from specified documentation and downstream information duties under Article 53(2). Article 51 presumes systemic risk when cumulative training compute **exceeds 10²⁵ FLOPs**; the Commission can also designate models on capability criteria. Articles 52 and 55 cover notification and additional evaluations, monitoring, mitigation, incident reporting and cybersecurity. Systemic-risk GPAI is not an Annex III classification.

### 2.3 Enacted Application Dates

The [Digital Omnibus, Regulation (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng), entered into force **27 July 2026**. Use Articles 111 and 113 and the [European Commission's amended timeline](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act), not the proposal or pre-amendment dates.

| Date | What applies |
|------|--------------|
| **2 February 2025** | Original Article 5 prohibitions and AI literacy; amended Article 4 requires providers and deployers to take measures supporting AI literacy, not guarantee a particular level. |
| **2 August 2025** | GPAI model obligations begin applying for newly marketed models. |
| **2 August 2026** | General application, Article 50 transparency and Article 101 GPAI fine powers. |
| **2 December 2026** | Deadline only for **Article 50(2)** marking/detection of qualifying systems **placed on the market before 2 August 2026**. This is not a grace period for other transparency duties. Separately, the Omnibus's prohibitions concerning non-consensual intimate material and child sexual abuse material apply. |
| **2 August 2027** | Compliance deadline for GPAI models placed on the market **before 2 August 2025** and for Member States' national AI regulatory sandboxes to be operational. |
| **2 December 2027** | Chapter III Sections 1–3 (except Article 6(5)) for **Annex III** high-risk intended uses. |
| **2 August 2028** | Those sections for **Annex I** high-risk regulated products, subject to Article 2(2) and sectoral rules. |

### 2.4 Authorities and Compliance Support

The AI Office handles GPAI models and specified AI systems under Article 75; [national market surveillance authorities](https://digital-strategy.ec.europa.eu/en/policies/market-surveillance-authorities-under-ai-act) oversee most systems within their remit. Codes of practice are voluntary ways to demonstrate compliance; the [Article 50 guidance and code](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act) and [GPAI code](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai) cover different duties. Check the [EU deep dive](../21-AI-Regulation-Antitrust/02-EU-AI-Act-Deep-Dive.md) for legacy transitions, conformity routes, exceptions and detailed evidence.

---

## 3. US AI Policy
### 3.1 Federal Statutes, Executive Direction and Proposals

- **Historical:** EO 14110 was [revoked in January 2025](https://www.federalregister.gov/executive-order/14148). [EO 14179](https://www.federalregister.gov/executive-order/14179) directed a review of prior AI policies. OMB M-25-21 and M-25-22 address agency use and acquisition, not obligations on every private deployer.
- **Executive direction:** [EO 14365](https://www.federalregister.gov/executive-order/14365) directs challenges to certain state laws and other related steps; it is not a blanket preemption law. [EO 14409](https://www.federalregister.gov/executive-order/14409) directs a voluntary framework for certain frontier-model collaboration and expressly does not authorise mandatory preclearance under §3. [EO 14434](https://www.whitehouse.gov/presidential-actions/2026/09/inaugurating-the-era-of-super-intelligence/) directs federal executive terminology changes and calls for proposed legislation; it does not rewrite statutory definitions.
- **Enacted:** The [TAKE IT DOWN Act](https://www.govinfo.gov/app/details/PLAW-119publ12) imposes targeted removal obligations on covered platforms. The [FTC began platform enforcement](https://www.ftc.gov/business-guidance/resources/complying-take-it-down-act) in May 2026.
- **Not enacted as a general framework:** The White House's [March 2026 national AI legislative recommendations](https://www.whitehouse.gov/releases/2026/03/president-donald-j-trump-unveils-national-ai-legislative-framework/) are a proposal. [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) is a voluntary risk management framework, not a substitute for an applicable legal requirement.

### 3.2 State and Local Rules

| Jurisdiction | Selected enacted requirements |
|--------------|-------------------------------|
| **Colorado** | [SB 26-189](https://leg.colorado.gov/bills/SB26-189) replaces SB 24-205 with duties for covered ADMT developers and deployers from **1 January 2027**. [HB 26-1263](https://leg.colorado.gov/bills/HB26-1263) applies to covered conversational AI from the same date. |
| **California** | [SB 53](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB53) covers frontier developer transparency and safety, unlike vetoed SB 1047. Separate [privacy ADMT duties](https://cppa.ca.gov/announcements/2025/20250923.html) for covered significant decisions begin **1 January 2027**, and [SB 947](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB947) workplace duties are operative **1 July 2027**. |
| **New York State / New York City** | State [RAISE Act as amended](https://www.nysenate.gov/legislation/bills/2025/S8828) applies to covered frontier developers from **1 January 2027**. City [Local Law 144](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page) already requires audits, publication and notice for covered employment tools. |
| **Texas** | [HB 149](https://capitol.texas.gov/billlookup/BillSummary.aspx?Bill=HB149&LegSess=89R), effective **1 January 2026**, adds defined prohibitions and certain government and health care disclosures. |
| **Illinois** | [Public Act 103-0804](https://www.ilga.gov/legislation/PublicActs/View/103-0804) amended the Human Rights Act from **1 January 2026** for specified employment uses. Check distinct video interview notice and consent requirements where applicable. |

### 3.3 Agency Enforcement

Existing consumer protection, civil rights, financial, health and product safety rules can apply independently. The [US landscape](../21-AI-Regulation-Antitrust/03-US-AI-Regulation-Landscape.md) describes selected regulators, obligations and evidence.

---

## 4. China AI Regulation
### 4.1 Binding Service Rules

| Instrument | In force | Scope or role to check |
|------------|----------|------------------------|
| [Algorithmic Recommendation Provisions](https://www.cac.gov.cn/2022-01/04/c_1642894606364259.htm) | **1 March 2022** | Covered internet information services; notices and user controls; filing/security assessment for public opinion attributes or social mobilisation capacity. |
| [Deep Synthesis Provisions](https://www.cac.gov.cn/2022-12/11/c_1672221949354811.htm) | **10 January 2023** | Duties vary for service providers, technical supporters and app-distribution platforms. |
| [Generative AI Interim Measures](https://www.cac.gov.cn/2023-07/13/c_1690898327029107.htm) | **15 August 2023** | Provision to the public in mainland China, including covered API services; Article 17 assessment and filing apply when its trigger is met. |
| [AI-Generated and Synthetic Content Labelling Measures](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) | **1 September 2025** | Applicable explicit labels and implicit file metadata; separate duties for content distribution and app-distribution platforms. |
| [Interim Measures on Human-Like AI Interactive Services](https://www.gov.cn/gongbao/2026/issue_12806/202606/content_7072472.html) | **15 July 2026** | Public services involving sustained emotional interaction; includes AI notices, minors' protections, assessment and filing. Ordinary assistants without sustained emotional interaction do not trigger these particular measures. |

### 4.2 Filing, Data Transfers and Policy

The CAC [opened a unified filing portal on 9 November 2026](https://www.cac.gov.cn/2026-11/09/c_1795978604463007.htm). Its [20 November notice](https://www.cac.gov.cn/2026-11/20/c_1796918603542950.htm) distinguishes service filing from local registration of applications directly using already-filed models. Filing, security assessment and licensing are not interchangeable, and data protection laws do not mandate localisation in every case. The [China chapter](../21-AI-Regulation-Antitrust/04-China-AI-Governance.md) explains the roles, transfer routes and current proposals. Do not treat discussions of comprehensive AI legislation as an enacted law or a compliance deadline.

---

## 4a. Asia-Pacific AI Governance

Beyond China, economies across the Asia-Pacific region are developing distinctive AI governance approaches that balance innovation, safety, and national interests. These frameworks will collectively shape the AI regulatory landscape for over half the world's population.

### 4a.1 Japan: Innovation-First, Risk-Informed

Japan's AI governance approach emphasizes harnessing AI for economic revitalization ("Society 5.0") while developing light-touch safety guardrails. Japan co-chaired the Hiroshima AI Process during its 2023 G7 presidency and has been a leading voice in international AI governance.

| Element | Details |
|---------|---------|
| **Primary framework** | AI Strategy Council guidelines (2023, updated 2025) |
| **Regulatory style** | Non-binding guidelines + industry co-regulation |
| **Key legislation** | [AI promotion law](https://www8.cao.go.jp/cstp/ai/ai_act/ai_act.html), fully in force from 1 September 2025; establishes a promotion and strategy framework, not the EU assessment regime |
| **AI Safety Institute** | AI Safety Institute of Japan (AISI Japan) — established 2024, part of International AISI Network |
| **Focus areas** | Generative AI content labeling, IP/copyright for training data, labor market adaptation |
| **Notable stance** | Pro-innovation copyright: training on copyrighted works permitted unless "unreasonably prejudicial" |
| **International leadership** | G7 Hiroshima AI Process, International Network of AISIs, OECD AI expert group |

**Japan's copyright position is distinctive:** Unlike the EU (which requires opt-out for text/data mining) and the US (fair use doctrine), Japan explicitly permits AI training on copyrighted works under Article 30-4 of its Copyright Law, provided the use does not "unreasonably prejudice" the copyright holder. This has made Japan an attractive jurisdiction for AI training data collection and has informed the broader G7 debate on AI and copyright.

### 4a.2 South Korea: Ambitious Infrastructure + Proactive Regulation

South Korea is pursuing one of the world's most ambitious national AI strategies, positioning itself as a leader in AI semiconductor manufacturing and AI-powered public services.

| Element | Details |
|---------|---------|
| **Primary framework** | Digital Bill of Rights (2023) and AI Basic Act |
| **Regulatory style** | Industry promotion and obligations for covered providers, including qualifying high-impact or generative uses |
| **Key legislation** | [AI Basic Act](https://www.msit.go.kr/eng/bbs/view.do?bbsSeqNo=42&mId=4&mPid=2&nttSeqNo=1214&sCode=eng), in force 22 January 2026; verify the ministry's announced grace period and implementation rules separately |
| **AI Safety Institute** | AI Safety Institute Korea (AISIK) — launched 2024 |
| **Infrastructure investments** | $7B+ in AI semiconductor cluster (Yongin), 10,000+ GPU national AI computing center |
| **Focus areas** | AI chips (memory + logic), AI-powered public services, digital rights |
| **Enforcement** | Personal Information Protection Commission (PIPC) — active enforcement against AI data privacy violations |

South Korea combines AI industry promotion with transparency and safety provisions. Use the statute and implementing rules for applicable provider roles and duties rather than importing EU conformity requirements.

### 4a.3 Singapore: Sectoral, Pro-Business, International Bridge

Singapore has positioned itself as a global hub for responsible AI through a pragmatic, sectoral approach that emphasizes voluntary standards, business support, and international interoperability.

| Element | Details |
|---------|---------|
| **Primary framework** | National AI Strategy 2.0 (2023) + Model AI Governance Framework (2nd ed, 2024) |
| **Regulatory style** | Sectoral, principles-based, voluntary → mandatory (evolving) |
| **Key legislation** | Amended PDPA (2025) includes AI-specific data provisions; sector-specific AI rules for finance (MAS), healthcare (MOH) |
| **AI Governance body** | Digital Trust Centre (DTC) + Info-comm Media Development Authority (IMDA) |
| **Verification** | AI Verify — world's first AI governance testing framework and toolkit (open-source, 2024) |
| **Sandbox** | AI Verify Foundation sandbox for pre-deployment testing |
| **International role** | ASEAN AI governance leadership, OECD AI Group observer, US-Singapore AI partnership |

**AI Verify** (developed by IMDA and the AI Verify Foundation) is Singapore's flagship governance tool — an open-source testing framework that validates AI systems against a set of governance principles (transparency, explainability, robustness, accountability). It is designed as a **voluntary assessment** rather than mandatory certification, reflecting Singapore's pro-business approach. Companies that pass AI Verify receive a mark of responsible AI practice.

### 4a.4 India: Digital Public Infrastructure + AI Sovereignty

India's AI governance approach is shaped by its scale (1.4B+ population, deep digital penetration via Aadhaar/UPI), its focus on AI for social good, and strong emphasis on digital sovereignty and data localization.

| Element | Details |
|---------|---------|
| **Primary framework** | INDIAai (National AI Portal) + Responsible AI reports (2024–2025) |
| **Regulatory style** | Light-touch, innovation-enabling, with emerging guardrails |
| **Key legislation** | Digital Personal Data Protection Act (DPDPA, 2023) — informs AI data governance; AI-specific regulation at consultation stage |
| **AI governance body** | IndiaAI mission (Ministry of Electronics & IT) — launched 2024 with $1.2B budget |
| **Key initiatives** | National AI compute infrastructure (10,000+ GPU cluster), AI datasets platform, AI-skilling programs |
| **Focus areas** | AI in agriculture, healthcare, education, language translation (BharatGPT), public service delivery |
| **International stance** | Advocates for Global South AI access, opposes regulatory frameworks that entrench developed-nation advantages |

India's position in international AI governance debates is distinctive: it has argued that **EU-style comprehensive AI regulation would be premature and potentially harmful** for developing economies, and that the priority should be expanding AI access and capability rather than restricting it. India has proposed a **Global Digital Compact** framework for AI that specifically addresses Global South concerns about compute access, data sovereignty, and capacity building.

### 4a.5 Other Significant Asia-Pacific Jurisdictions

| Country / Region | Approach | Key Development | Distinguishing Feature |
|------------------|----------|-----------------|----------------------|
| **Australia** | Moderate, sectoral | AI Ethics Framework (2024); mandatory guardrails for high-risk govt AI (2025) | CSIRO-led AI Risk Framework; mandatory for government AI procurement |
| **Taiwan** | Innovation-friendly, security-conscious | Generative AI Guidelines (2024); Human Rights AI Basic Law (draft) | Strong focus on AI-generated disinformation from state actors |
| **Hong Kong** | Laissez-faire with emerging guidance | Ethical AI Framework (2024, OGCIO) | Minimal AI-specific regulation; general data protection (PDPO) applies |
| **Vietnam** | State-guided digital transformation | National AI Strategy (2023); data law amendments | AI considered critical for manufacturing competitiveness |
| **Indonesia** | Digital sovereignty focus | National AI Strategy (2023); Personal Data Protection Law (PDP Law, 2024) | Emphasis on local AI capacity and data localization |
| **ASEAN (Regional)** | Consensus-based, non-binding | ASEAN AI Governance and Ethics Guide (2024) | First regional AI framework for Southeast Asia; principles-based |

### 4a.6 Asia-Pacific Regulatory Divergence: Key Dimensions

| Dimension | Japan | South Korea | Singapore | India | China |
|-----------|:-----:|:----------:|:---------:|:-----:|:-----:|
| **Regulatory density** | Low | Medium-High | Low-Medium | Low | High |
| **Enforcement rigor** | Low-Medium | Medium-High | Medium | Low-Medium | High |
| **Legal comparison** | Check the AI promotion law and sectoral rules | Check the AI Basic Act and implementing rules | Distinguish binding data law and voluntary guidance | Check data law and sector-specific requirements | Check service-specific measures and data export rules |

**Implication for global governance:** The Asia-Pacific regulatory landscape is far from unified. This diversity creates both challenges (compliance complexity for global AI companies) and opportunities (regulatory sandbox arbitrage, multi-jurisdictional learning). The region's weight in global AI production (South Korea: chips, Taiwan: semiconductors, Japan: robotics, Singapore: AI services, India: AI talent) means its regulatory choices will significantly influence global AI governance norms.

---

## 5. International Frameworks
| Initiative | Scope | Key Output |
|------------|-------|------------|
| **Bletchley Declaration** (Nov 2023) | Political declaration by summit participants | International cooperation on frontier AI safety |
| **Hiroshima AI Process** (G7, 2023–2025) | G7 nations + outreach | Guiding principles + Code of Conduct for advanced AI |
| **OECD AI Principles** | 38+ countries | Interoperable policy standards |
| **UNESCO AI Ethics** | 193 member states | Global ethics framework |
| [Council of Europe AI Framework Convention](https://rm.coe.int/1680afae3c) | Parties subject to entry-into-force rules | Treaty opened for signature 5 September 2024; signature does not itself place obligations in force |

### 5.1 Bletchley Declaration – Follow-Through
The [Bletchley Declaration](https://www.gov.uk/government/publications/ai-safety-summit-2023-the-bletchley-declaration/the-bletchley-declaration-by-countries-attending-the-ai-safety-summit-1-2-november-2023) is a November 2023 political statement by summit participants including China, the EU and the United States. Participation in follow-on summits does not itself add signatories to the original declaration.

- **AI Safety Institutes (AISIs):** The UK, US, Japan, Singapore, and Canada have established dedicated AISIs. The **International Network of AI Safety Institutes** (coordinated from Seoul, May 2024) facilitates joint testing and information sharing.
- **Seoul Summit (May 2024):** Produced the **Seoul Declaration** — commitments to publish safety frameworks, establish red-teaming protocols, and define capability thresholds for frontier models.
- **Bletchley+ Process:** Ongoing expert working groups on:
  - **Frontier AI evaluations** (standardized benchmarks for hazardous capabilities)
  - **Biological capability assessments** (AI-enabled biosecurity risks)
  - **Cyber offense/defense evaluation** (AI in cybersecurity)
  - **Sovereign AI oversight** (national approaches to regulating frontier models)
- **Paris AI Action Summit (February 2025):** Shifted the discussion toward action, inclusion and sustainability; summit declarations are not binding statutes.

### 5.2 Hiroshima AI Process – Follow-Through
Launched under Japan's G7 presidency (2023) and continued through Italy's presidency (2024), the Hiroshima AI Process has produced:

| Output | Description | Status |
|--------|-------------|--------|
| **International Guiding Principles for Advanced AI** | 11 principles: safety, transparency, accountability, human oversight, bias mitigation | Endorsed G7 leaders Oct 2023 |
| **Hiroshima Code of Conduct** | Voluntary standards for frontier AI developers (model cards, red-teaming, incident reporting, watermarking) | Updated Apr 2025 |
| **Hiroshima AI Process Friends Group** | Expanded outreach to non-G7 countries (India, Kenya, South Korea, Australia, Singapore) | Active since 2024 |
| **Joint G7 Action Plan on AI Governance** | Mapping of regulatory approaches, interoperability standards, and joint procurement | Interim report Dec 2025 |
| **Hiroshima AI Report** | Annual assessment of AI governance progress across G7 members | First edition Jan 2026 |

The Hiroshima AI Process is notable for balancing **innovation promotion** with **risk mitigation**, and for establishing a model of **multi-stakeholder participation** (industry, civil society, academia) in governance design. Its Code of Conduct is the closest international analogue to the EU AI Act's GPAI obligations.

### 5.3 Other Multilateral Developments
- **UN High-Level Advisory Body on AI (HLAB):** Released "Governing AI for Humanity" report (Sep 2024), proposing a UN AI governance body and a global AI fund.
- **G20 AI Principles (2025):** India's presidency advanced principles for AI in the Global South, emphasizing digital public infrastructure and equitable access.
- **Global Partnership on AI (GPAI):** Now 29 member countries, focusing on responsible AI development, data governance, and AI for social good.

---

## 6. Industry Self-Regulation
| Company | Policy | Key Elements |
|---------|--------|--------------|
| **OpenAI** | Preparedness Framework | Capability thresholds, safety board |
| **Anthropic** | Responsible Scaling Policy | ASL levels, trigger capabilities |
| **Google DeepMind** | Frontier Safety Framework | Capability red lines, containment |
| **Meta** | Responsible AI | Open release with mitigation |
| **Microsoft** | Responsible AI Standard | Human-centered design, fairness, accountability |
| **xAI** | AI Safety Pledge (2025) | Third-party audits, pre-release evaluation sharing |
| **Mistral AI** | GPAI Compliance Playbook | EU AI Act alignment, transparency reporting |

### 6.1 Frontier Model Commitments
At the 2024 Seoul Summit, 16 leading AI companies signed the **Frontier AI Safety Commitments**, agreeing to:
1. Publish safety frameworks before model release
2. Conduct red-teaming and independent evaluations
3. Implement capability thresholds triggering additional safeguards
4. Enable third-party access for pre-deployment testing
5. Report incidents and near-misses to relevant authorities

Signatories include OpenAI, Anthropic, Google DeepMind, Meta, Microsoft, Amazon, Inflection AI, xAI, and Cohere. Compliance is monitored through the **International Network of AI Safety Institutes**.

### 6.2 Voluntary Standards & Industry Coalitions
| Initiative | Focus | Participants |
|------------|-------|--------------|
| **Frontier Model Forum** | Best practices sharing, research funding | Google, OpenAI, Microsoft, Anthropic |
| **Coalition for Secure AI (CoSAI)** | AI-specific cybersecurity standards | OASIS, AWS, Google, NVIDIA, IBM |
| **Partnership on AI** | Multi-stakeholder research | Industry, civil society, academic |
| **MLCommons AI Safety Working Group** | Safety benchmark development | Cross-industry, 50+ organizations |
| **Bletchley AI Safety Commitments** | Frontier model pre-deployment testing | 16 leading labs |

---

## 7. Corporate Governance
### 7.1 AI Governance Functions
- **Board of Directors:** AI oversight, risk appetite
- **AI Ethics Committee:** Policy review, incident response
- **Chief AI Ethics Officer:** Strategy, compliance
- **ML/AI Guild:** Cross-functional, capability building
- **Audit Function:** Independent review of AI systems

### 7.2 AI Risk Management
NIST AI RMF Functions:
1. **GOVERN:** Culture, training, risk appetite
2. **MAP:** Context, risk identification
3. **MEASURE:** Testing, metrics
4. **MANAGE:** Treatment, response

### 7.3 AI Governance Documentation
Organizations developing or deploying AI should maintain a **governance artifact stack** that maps to regulatory obligations:

| Document | Purpose | Applicable Regulation |
|----------|---------|-----------------------|
| **Risk and impact assessments** | Record risk triage, legal triggers and decisions | EU AI Act Articles 9 and 27 have different actors and triggers; data protection assessments are separate |
| **Fairness or audit evidence** | Record evaluation methods, outcomes and corrective actions | NYC Local Law 144 has a covered bias audit requirement; other jurisdictions impose different duties |
| **Model documentation** | Provide capabilities, limitations and testing details to the right audience | GPAI Article 53 has distinct regulator, downstream and public artifacts; NIST AI RMF is voluntary |
| **System Card** | End-to-end system description including training data, architecture, deployment context | EU AI Act Annex IV |
| **Incident Response Plan** | Procedures for reporting and mitigating AI safety incidents | GPAI systemic risk requirements |
| **Data Governance Statement** | Training data provenance, consent, and copyright compliance | EU AI Act, GDPR, copyright directives |

---

## 8. Compliance Implementation

### 8.1 Compliance Triage: Separate the Legal Questions

For each release, record both the **model** and the **system** that uses it. For example, a company offering an AI recruitment service can be a system provider, its employer customer a deployer, and both distinct from the foundation model provider. Start with the employer's use and location; a model's systemic-risk status does not classify a recruitment system, and a recruitment system's high-risk status does not decide whether Article 50 applies.

### 8.2 Evidence Checklist

| Gate | Questions to resolve | Evidence to retain |
|------|----------------------|--------------------|
| **Inventory** | What version, intended use, market, affected people and operator roles are involved? | Inventory entry, data-flow map, vendor documentation, agreements and original EU market or deployment dates where relevant. |
| **Legal screening** | Which enactments, rules and jurisdiction-specific definitions apply? Any prohibition, exception, transition or other law? | Dated source and article, decision with rationale, applicability date, compliance owner and reviewer. Escalate unresolved prohibited-practice or classification issues before release. |
| **EU system controls** | Which Annex I/III route and which Article 50 paragraphs apply? Who owns conformity, notices, marking and post-market duties? | Risk file, conformity/registration evidence where required, oversight instructions and test results; notice and disclosure samples, detection/export tests, editorial record and a separate incident playbook. |
| **EU model controls** | Does Chapter V apply? Is the model systemic-risk or covered by a limited open-source exception? | Licence, design and compute evidence, Annex XI/XII records as applicable, copyright policy, public training summary, and any notification, evaluation or mitigation records. |
| **US rules** | Is this a covered frontier developer, employer, platform, sector participant or federal contractor? | Jurisdiction and statutory role, notices or audit materials, request handling records, applicable contract clauses, incident clocks and regulator contacts. |
| **China service rules** | Is the service offered to the mainland public? Which recommendation, synthesis, generative or human-like interaction instruments apply? | Filing/registration or assessment decision and evidence, required identifiers, overt and implicit label checks, complaint process and a documented data transfer route. |
| **Approval and change control** | Who signed off? What changes trigger another assessment? | Approval and evidence links; recheck on market, model, purpose, operator or legal changes. Preserve training records and an escalation route. |

Guidance, voluntary codes and standards can help produce evidence; a template, compliance tool or automated classification result does not determine legal status. Use the [EU](../21-AI-Regulation-Antitrust/02-EU-AI-Act-Deep-Dive.md), [US](../21-AI-Regulation-Antitrust/03-US-AI-Regulation-Landscape.md), and [China](../21-AI-Regulation-Antitrust/04-China-AI-Governance.md) chapters for jurisdiction-specific checklists.

---

## 9. Emerging Governance Technology

### 9.1 AI Audit & Evaluation Tools
| Tool / Platform | Purpose | Maintainer |
|-----------------|---------|------------|
| **Inspect** | Framework for AI safety evaluations (scoring, benchmarks, sandboxing) | UK AISI |
| **Garak** | Automated red-teaming & vulnerability scanning | NVIDIA / community |
| **lm-evaluation-harness** | Standardized model capability and bias benchmarks | EleutherAI |
| **Honeycomb** | Interpretability and mechanistic analysis | Anthropic |
| **AI Audit Toolkit (AAT)** | Algorithmic auditing for fairness, accountability, transparency | Partnership on AI / Omidyar Network |
| **Eval Safety** | Safety-focused evaluation suite (harmlessness, bias, jailbreaks) | MLCommons AI Safety |
| **Fairlearn** | Fairness assessment and mitigation for ML models | Microsoft Research |
| **AI Incident Database (AIID)** | Structured repository of AI incidents for trend analysis | Partnership on AI |

### 9.2 Model Registries & Transparency Repositories
**Model registries** are centralized databases where AI developers publish governance-relevant information about their systems. They are a key emerging infrastructure for AI accountability:

| Registry | Scope | Content | Status |
|----------|-------|---------|--------|
| **EU AI Act database** | Systems covered by Article 49 | Registration information; visibility and route depend on statutory category | Not a blanket register of all GPAI models |
| **Hugging Face model repository** | Voluntary, community-driven | Model cards and related metadata | Voluntary |
| **China CAC unified filing system** | Covered generative AI, algorithm, deep synthesis and blockchain filings; see instrument-specific triggers | Filing information and identifiers | [New system since November 2026](https://www.cac.gov.cn/2026-11/09/c_1795978604463007.htm) |

### 9.3 Emerging Technical Standards
| Standard | Focus | Body | Status |
|----------|-------|------|--------|
| **ISO/IEC 42001** | AI Management System | ISO/IEC JTC 1/SC 42 | Published Dec 2023 |
| **ISO/IEC 23894** | AI Risk Management Guidance | ISO/IEC JTC 1/SC 42 | Published Feb 2024 |
| **ISO/IEC 42005** | AI Impact Assessment | ISO/IEC JTC 1/SC 42 | Draft (2025) |
| **NIST AI 600-1** | Generative AI Profile for the AI RMF | NIST | [Published July 2024](https://doi.org/10.6028/NIST.AI.600-1) |
| **IEEE 7000 Series** | Ethically Aligned Design Standards | IEEE | Multiple published |
| **CEN/CENELEC AI Standards** | Harmonized EU standards for AI Act compliance | CEN/CENELEC JTC 21 | In progress (2024–2026) |
| **C2PA (Content Credentials)** | Provenance and authenticity for AI-generated content | C2PA Coalition | v2.1 (2025) |

### 9.4 AI Governance Platforms
Enterprise governance platforms that operationalize AI compliance at scale:

| Platform | Capabilities | Deployment |
|----------|--------------|------------|
| **Credo AI** | Risk assessment, policy mapping, monitoring dashboards | SaaS / On-prem |
| **Monitaur** | Impact assessments, model inventory, documentation | SaaS |
| **Fairly AI** | Automated bias testing, fairness metrics, reporting | API / SaaS |
| **Protect AI** | ML supply chain security, model scanning, vulnerability DB | SaaS / Open-source |
| **Weights & Biases (W&B)** | Experiment tracking, model registry, artifact lineage | SaaS |

---

## 10. Enforcement Actions Across Jurisdictions

### 10.1 Selected Published Actions and Their Legal Basis

| Jurisdiction | Example | Why distinguish it? |
|--------------|---------|---------------------|
| **France** | [CNIL's Clearview AI decision](https://www.cnil.fr/en/facial-recognition-20-million-euros-penalty-clearview-ai) (2022) | A GDPR enforcement action, not an AI Act penalty. |
| **United States** | [FTC action against Rite Aid](https://www.ftc.gov/news-events/news/press-releases/2023/12/rite-aid-banned-using-ai-facial-recognition-after-ftc-says-retailer-deployed-technology-without) (2023) | Facial recognition safeguards addressed under existing consumer protection authority, not a federal high-risk AI law. |
| **China** | [CAC content labelling notice](https://www.cac.gov.cn/2026-04/28/c_1779119736411711.htm) (April 2026) | A published labelling enforcement action; it does not establish a universal penalty or adjudicate all generative services. |

### 10.2 Monitoring Enforcement

Track whether a source records a complaint, investigation, settlement, guidance, judgment or statutory commencement. Record the basis, regulator, date and remedy rather than presuming that all AI-related enforcement is under AI-specific law. Check which parties and provisions any court order actually reaches.

---

## 11. Emerging Issues
- **Open-weight models:** How to regulate models released without usage restrictions; tension between open science and safety
- **Compute governance:** Tracking large training runs (compute thresholds); proposed compute registries and licensing for >10²⁶ FLOPs
- **AI-generated content:** Labeling requirements (C2PA, SynthID, DALL·E watermarking); detection vs. provenance approaches
- **Vote manipulation:** AI in political campaigns, synthetic media disclosure, deepfake election interference
- **AI whistleblowing:** Legal protection for AI safety disclosures (e.g., EU Whistleblower Directive, proposed US AI Whistleblower Act)
- **Compute allocation:** Equitable access to AI compute globally; sovereignty concerns over chip supply chains
- **Right to opt-out:** Individual rights to reject automated decision-making (expanding GDPR Art. 22)
- **AI liability:** Distinguish the [revised EU Product Liability Directive](https://eur-lex.europa.eu/eli/dir/2024/2853/oj/eng) and national implementation from the [withdrawn AI Liability Directive proposal](https://www.europarl.europa.eu/legislative-train/theme-a-europe-fit-for-the-digital-age/file-ai-liability-directive).
- **Labor displacement:** Regulatory frameworks for AI-driven job automation, universal basic income pilots, reskilling mandates
- **Sovereign AI:** Nations building independent AI capacity to reduce dependency on US/Chinese infrastructure; implications for governance interoperability
## 11a. AI Governance for Startups and SMBs

Enterprise-grade AI governance frameworks (EU AI Act compliance, NIST AI RMF, ISO 42001) are essential for large organizations, but they can be overwhelming and cost-prohibitive for startups and small-to-medium businesses. This section provides a practical, risk-based approach to AI governance that scales with organizational size and resources.

### 11a.1 The Startup Governance Minimum

Not every AI startup needs a full compliance department. The minimum viable governance stack depends on risk level:

| Risk Level | Examples | Minimum Viable Governance | Estimated Cost (annual) |
|:-----------|:---------|:------------------------|:-----------------------:|
| **Low** | Spam filter, product recommender, content summariser | Basic documentation, privacy and acceptable-use review | Scope-dependent |
| **Medium** | Customer support chatbot, code completion tool | Add relevant transparency, output suitability, evaluation and response procedures | Scope-dependent |
| **High** | Medical diagnosis support, credit scoring, hiring platform | Classify precise product and intended purpose; plan risk, oversight, evaluation and applicable assessment | Scope-dependent |
| **Critical** | Certain autonomous or biometric systems | Escalate for legal, safety and sectoral review before release; check prohibitions first | Scope-dependent |

### 11a.2 Cost-Effective Compliance Strategy

```
Priority 1: Documentation (lowest cost, highest impact)

+-- Model Cards — 1-page summaries of each AI system (capabilities, limitations, training data)
+-- Data Provenance — Where training data came from, consent status, licensing
+-- Acceptable Use Policy — What users may and may not do with your AI
+-- Incident Response Plan — What to do when something goes wrong

Priority 2: Technical Controls (moderate cost, enables trust)

+-- Input/Output Guardrails — Block harmful inputs and outputs
+-- Basic Bias Testing — Measure performance across demographic groups
+-- Usage Monitoring — Track how your AI is being used, detect anomalies
+-- Opt-Out Mechanism — Allow users to refuse AI processing

Priority 3: External Validation (higher cost, builds credibility)

+-- Third-Party Audit — Independent review of governance documentation and controls
+-- Penetration Testing — Red-teaming for security and safety
+-- Certification — ISO 42001 (AI management), SOC 2 Type II
```

### 11a.3 Governance Artifact Templates for Startups

Instead of building compliance documentation from scratch, startups can use existing templates adapted for small teams:

| Artifact | Template Source | Time to Complete | Key Sections for Startups |
|:---------|:---------------|:----------------:|:--------------------------|
| **Model Card** | Hugging Face Model Card template | 2–4 hours | Intended use, limitations, evaluation results, ethical considerations |
| **Dataset Card** | Hugging Face Dataset Card template | 1–2 hours per dataset | Data sources, preprocessing, biases, consent status |
| **AI Risk Assessment** | NIST AI RMF Quick Start (startup edition) | 4–8 hours | Use case context, risk identification, mitigation measures |
| **Incident Response Plan** | OWASP AI Incident Response template | 2–4 hours | Escalation path, containment steps, communication plan |
| **Bias Test Report** | AI Fairness 360 (IBM) template | 4–16 hours | Metrics used, results by group, remediation actions |

### 11a.4 When to Invest More in Governance

| Trigger Point | Recommended Action | Estimated Cost |
|:--------------|:-------------------|:--------------:|
| **You raise your first institutional round (Series A)** | Hire part-time AI ethics consultant; complete model cards for all systems | $10K–$30K one-time |
| **You process EU personal data** | Assess GDPR roles and processing; check DPIA and representative duties where triggered rather than assuming they apply | Scope-dependent |
| **Your AI is used in a regulated sector** (healthcare, finance, hiring) | Check the exact role, use and assessment requirements with appropriate expertise | Scope-dependent |
| **You provide a GPAI model placed on the EU market** | Check Chapter V and systemic-risk triggers; using another provider's model does not automatically make you its provider | Scope-dependent |
| **You receive a regulatory inquiry** | Legal response; documentation review; external counsel | $20K–$100K per inquiry |
| **Your AI causes harm** (or is alleged to) | Incident response; PR + legal + technical fixes; regulatory engagement | $100K–$1M+ |

### 11a.5 Open-Source and Low-Cost Governance Tools

| Tool | Purpose | Cost | Maintainer |
|:-----|:--------|:----:|:-----------|
| **AI Fairness 360 (AIF360)** | Bias detection and mitigation | Free | IBM Research |
| **AI Explainability 360 (AIX360)** | Model interpretability tools | Free | IBM Research |
| **Adversarial Robustness 360 (ART)** | Security testing for ML models | Free | IBM Research |
| **AI Incident Database (AIID)** | Learn from real-world AI failures | Free | Partnership on AI |
| **AI Verify** (Singapore) | AI governance testing toolkit | Free | IMDA Singapore |
| **Garak** | Automated red-teaming for LLMs | Free | NVIDIA / community |
| **NeMo Guardrails** | Input/output guardrails for LLMs | Free | NVIDIA |
| **Lakera Guard** | Prompt injection detection | Freemium | Lakera AI |
| **Guardrails AI** | Output validation and risk management | Open-core | Guardrails AI |

### 11a.6 Key Principles for Startup AI Governance

1. **Document first, automate later.** A simple README per model is better than nothing. You can automate compliance checks once you know what you need to check.
2. **Prioritize based on actual risk, not regulatory fear.** Most startups building low-risk AI systems do not need ISO 42001 certification. Focus on the controls that prevent real harm.
3. **Build governance into the product, not as an add-on.** The easiest way to ensure compliance is to design it into your architecture from day one — opt-out mechanisms, data provenance tracking, guardrails.
4. **Use open-source tools before buying enterprise solutions.** The open-source governance ecosystem is maturing rapidly. Startups can achieve 80% of compliance needs with free tools.
5. **Invest proportionally to your funding stage and risk profile.** A bootstrapped startup making a spam filter does not need the same governance as a venture-backed company deploying AI in healthcare.
6. **Plan for the next stage, don't over-engineer for it.** Document what you know today. When you raise funding, enter a new market, or hit a risk trigger, invest at that point. Premature governance is wasted effort.

**See also:** [Enterprise AI deployment](../05-Enterprise/01-Enterprise-AI-Deployment.md), [AI safety](02-AI-Safety.md) and the [glossary](../08-Reference/01-Glossary.md).

---

## 12. Cross-References
| Reference | Description |
|-----------|-------------|
| [AI safety](02-AI-Safety.md) | Safety frameworks and evaluations |
| [Enterprise AI deployment](../05-Enterprise/01-Enterprise-AI-Deployment.md) | Enterprise compliance implementation |
| [AI roadmap](../08-Reference/02-AI-Roadmap.md) | Future trends |
| [Glossary](../08-Reference/01-Glossary.md) | Governance terminology |
| [AI ethics](../55-AI-Ethics-and-Responsible-AI/01-Overview.md) | Ethical frameworks and principles |
| [Regulation and antitrust overview](../21-AI-Regulation-Antitrust/01-Overview.md) | Jurisdictional scope, key dates and detailed guides |

---
**See also:**
- [China AI governance](../21-AI-Regulation-Antitrust/04-China-AI-Governance.md)
- [AI Agent Financial Governance and Cost Control](../41-AI-Cost-Optimization-and-Enterprise-ROI/59-AI-Agent-Financial-Governance-and-Cost-Control/01-Overview.md)
- [AI Code Governance, Trust, and Quality Assurance](../33-AI-Native-Software-Development/06-AI-Code-Governance-Trust-and-Quality.md)
