# 02 — EU AI Act: Complete Technical & Regulatory Deep Dive

**Legal status checked 7 December 2026.** Educational guidance, not legal advice. Use the [original Official Journal text](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng) and the enacted [Digital Omnibus on AI, Regulation (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng) for legal decisions. The [27 July 2026 EUR-Lex consolidation](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng) is a convenient reference, not an authentic legal act. The [Commission implementation timeline](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act) and [FAQ](https://digital-strategy.ec.europa.eu/en/faqs/navigating-ai-act) explain the phases.

## 1. Introduction: The World's First Comprehensive AI Regulation

The EU Artificial Intelligence Act (Regulation 2024/1689 of the European Parliament and of the Council) was adopted on June 13, 2024, and entered into force on August 1, 2024. It represents the culmination of over four years of legislative work, building on the European Commission's April 2021 proposal and the remarkable acceleration prompted by ChatGPT's launch in November 2022.

The Act regulates the EU market and certain uses of AI systems and general-purpose AI models. The Digital Omnibus entered into force on 27 July 2026 and changed, among other things, the high-risk timetable, AI literacy duties, certain prohibited practices, and enforcement. The original proposal's standards-dependent implementation dates are not the enacted timetable.

### 1.1 Legal Basis and Framework

The AI Act is a regulation — not a directive — meaning it is directly applicable and binding in all 27 EU member states without national transposition. It sits within the EU's broader digital strategy alongside:

- **General Data Protection Regulation (GDPR)** (Regulation 2016/679): Data protection and privacy
- **Digital Services Act (DSA)** (Regulation 2022/2065): Platform content moderation
- **Digital Markets Act (DMA)** (Regulation 2022/1925): Competition in digital markets
- **Data Act** (Regulation 2023/2854): Data access and sharing
- [Revised Product Liability Directive (EU) 2024/2853](https://eur-lex.europa.eu/eli/dir/2024/2853/oj/eng): Treats software, including AI systems, as products, with defined exclusions; check Member State implementation and the 9 December 2026 transition.
- The separate [AI Liability Directive proposal](https://www.europarl.europa.eu/legislative-train/theme-a-europe-fit-for-the-digital-age/file-ai-liability-directive) was withdrawn and is not law.

The AI Act does not replace these instruments but operates alongside them. Compliance with the AI Act does not imply compliance with GDPR or other EU laws.

### 1.2 Extraterritorial Scope — The Brussels Effect

Article 2 of the AI Act defines its scope broadly:

1. **Providers** placing AI systems on the Union market or putting them into service in the Union, or placing GPAI models on the Union market, regardless of where they are located
2. **Deployers** established or located in the Union that use AI systems under their authority
3. **Providers and deployers outside the Union** where the AI system's output is used in the Union
4. **Importers and distributors** of AI systems
5. **Product manufacturers** placing on the market or putting into service AI systems together with their products under their own names or trademarks
6. **Authorised representatives** of providers not established in the Union
7. **Affected persons** located in the Union

Map the role for each product, model, version and use. A distributor, importer, deployer or other third party can assume high-risk provider duties under Article 25, for example when it substantially modifies a high-risk system or changes the intended purpose of a system so that it becomes high-risk.

### 1.3 Exemptions

Check the specific conditions in Article 2; an exemption for one activity is not an exemption from adjacent law:
- Systems placed on the market, put into service or used **exclusively** for military, defence or national security, subject to Article 2(3).
- Systems or models specifically developed and put into service solely for scientific research and development; pre-market research, testing and development are separately excluded, but not real-world testing.
- Natural persons' **deployer obligations** for purely personal, non-professional use.
- Systems released under a free and open-source licence, except when placed on the market or put into service as high-risk or within Article 5 or 50. GPAI model exemptions are separate (Articles 53(2) and 54(6)).
- Qualifying third-country public authorities and international organisations in law-enforcement or judicial cooperation with adequate rights safeguards.

## 2. The Risk-Based Classification System

The commonly used risk labels are a reading aid, not mutually exclusive statutory bins. Screen Article 5 first, assess both Article 6 routes for a system, then independently screen Article 50 transparency and Chapter V GPAI model obligations. An application can have both high-risk and transparency duties.

### 2.1 Unacceptable Risk (Prohibited Practices) — Article 5

**Applies from 2 February 2025** for the original prohibitions; **2 December 2026** for the new Article 5(1)(ba), (bb), (1a) and (1b) provisions on non-consensual intimate material and child sexual abuse material. Read the separate provider and deployer triggers and statutory exceptions.

Examples of the original prohibitions (check the conditions in Article 5):

1. **Manipulation**: Subliminal techniques or purposefully manipulative or deceptive techniques materially distorting behaviour in a manner that causes or is reasonably likely to cause significant harm.
2. **Vulnerability exploitation**: Exploiting vulnerabilities due to age, disability or a specific social or economic situation to materially distort behaviour in a way that causes or is reasonably likely to cause significant harm.
3. **Social scoring**: Evaluating or classifying persons over time based on social behaviour or personal characteristics, where this leads to specified detrimental treatment unrelated to the original context, or unjustified or disproportionate to the behaviour.
4. **Predictive policing (individualized)**: Risk assessment of natural persons to predict offending based solely on profiling or personality traits; check the exception for support of a human assessment based on objective, verifiable facts directly linked to a criminal activity.
5. **Untargeted facial image scraping**: Creating or expanding facial recognition databases via untargeted scraping from the internet or CCTV footage.
6. **Emotion recognition in workplaces and education**: AI systems inferring emotions in workplace or educational settings (except for medical or safety reasons)
7. **Biometric categorization (sensitive characteristics)** : Categorizing individuals based on biometric data to deduce race, political opinions, trade union membership, religious/philosophical beliefs, or sexual orientation
8. **Real-time remote biometric identification (RBI) by law enforcement**: Real-time facial recognition in publicly accessible spaces for law enforcement — **severely restricted** with narrow exceptions:
   - Search for victims of kidnapping, trafficking, or sexual exploitation
   - Prevention of specific, substantial, and imminent terrorist threat
   - Localization/identification of suspects of specified serious criminal offences listed in Annex II, subject to the statutory conditions
   - Check necessity, proportionality, national legal authorisation, prior judicial or independent administrative authorisation (subject to the urgency rule), and notification

### 2.2 High-Risk AI Systems — Chapter III

Article 6 provides two distinct routes:

1. **Article 6(1) and Annex I — regulated products.** The system is a safety component of an Annex I product or is itself such a product **and** the product must undergo third-party conformity assessment under the listed legislation; check the amended conditions in Article 6(1a)–(1c). Non-safety functions are not automatically safety components. Section A generally works alongside the Act; for Section B products only the provisions specified in Article 2(2) apply directly, with most safety requirements handled through sectoral law. The Omnibus moved the Machinery Regulation to Section B.
2. **Article 6(2) and Annex III — listed intended uses.** Article 6(3) provides a limited derogation where the system does not pose a significant risk and qualifies under a listed condition (for example a narrow procedural task). Profiling natural persons remains high-risk. A provider relying on the derogation must document the assessment before market placement or putting into service and register under Article 49(2).

#### Annex III Examples by Category

Consult the [full Annex III list](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3) rather than classifying by sector name:

1. **Biometrics:** Certain remote identification (not mere verification), biometric categorisation and emotion recognition systems, where otherwise permitted.
2. **Critical infrastructure:** Safety components for management or operation of critical digital infrastructure, road traffic, or supply of water, gas, heating or electricity.
3. **Education and vocational training:** Certain access, admission or assignment decisions; evaluation of learning outcomes; level assessment; or monitoring prohibited conduct during tests.
4. **Employment and worker management:** Certain recruitment, selection, work-related decisions, task allocation, monitoring and evaluation uses.
5. **Essential services and benefits:** Certain public benefits decisions, natural-person creditworthiness (except fraud detection), risk assessment and pricing for life or health insurance, emergency dispatch and patient triage.
6. **Law enforcement:** Certain victim-risk assessments, polygraphs, evidence reliability, offending or reoffending risk and profiling in investigations, where legally permitted.
7. **Migration, asylum and border control:** Certain polygraph, risk assessment, application evaluation and identification uses by or for public authorities, where permitted. Verification of travel documents is excluded under point 7(d).
8. **Justice and democratic processes:** Certain assistance to judicial or analogous dispute resolution authorities; influencing election, referendum or voting behaviour, excluding internal campaign tools whose output is not directly shown to people.

#### Obligations for High-Risk Systems:

**For high-risk system providers:**

1. **Risk management system** (Article 9): Continuous, iterative process throughout AI system lifecycle. Identify known and foreseeable risks, estimate probability and severity, implement risk management measures, test with appropriate datasets
2. **Data governance** (Article 10): For systems using data to train models, document provenance, suitability, representativeness, errors, gaps and bias controls for training, validation and testing datasets. Special-category data processing for bias detection and correction is exceptional and subject to Article 4a safeguards.
3. **Technical documentation** (Article 11): Comprehensive documentation including development methodology, design specifications, training datasets, evaluation results, accuracy metrics, intended purpose, and risk assessment
4. **Record-keeping and logging** (Article 12): Enable automatic logging appropriate to the intended purpose, risk, post-market monitoring and oversight. Article 12(3) specifies additional log fields for Annex III point 1(a) remote biometric identification.
5. **Transparency and provision of information to deployers** (Article 13): Clear, appropriate information about system capabilities, limitations, accuracy, risks, and intended purpose
6. **Human oversight** (Article 14): Appropriate human-machine interface enabling deployers to oversee system operation. Measures include: understanding system capabilities, monitoring for anomalies, deciding not to use system, overriding/intervening
7. **Accuracy, robustness, and cybersecurity** (Article 15): Stated accuracy levels must be achievable. Resilient against errors, faults, and inconsistencies. Robust to adversarial manipulation. Cybersecurity protection against third-party exploitation

**For deployers (users):**

1. Implement technical and organizational measures to use system per provider instructions
2. Monitor operation for risks
3. Retain automatically generated logs under their control as required by Article 26(6).
4. Inform workers' representatives and affected workers in advance when deploying a high-risk system at work (Article 26(7)).
5. Conduct Data Protection Impact Assessment (DPIA) if required by GDPR
6. Facilitate human oversight
7. Complete a fundamental rights impact assessment where Article 27 applies, and check affected-person notices and explanation rights under Articles 26(11) and 86.

**Conformity assessment:** Follow the Article 43 route for the specific system; see [section 4](#4-conformity-assessment-procedures). Notified-body involvement is not universal.

### 2.3 AI System Transparency — Chapter IV, Article 50

| Provision | Who does what? |
|---|---|
| Article 50(1) | The **provider** designs for notice of direct interaction with AI unless obvious in context or another statutory exception applies. |
| Article 50(2) | The **provider** of a system generating synthetic audio, image, video or text ensures machine-readable marking and detectability, within technical feasibility and the statutory exceptions (including standard editing or no substantial alteration of inputs or their semantics). |
| Article 50(3) | The **deployer** informs persons exposed to permitted emotion recognition or biometric categorisation; applicable data-protection rules still apply. |
| Article 50(4) | The **deployer** discloses image, audio or video deepfakes, with adapted disclosure for evidently artistic or analogous works. Disclose AI-generated or manipulated text published to inform the public on matters of public interest unless an exception applies, including substantive human review or editorial control **and** a person or organisation holding editorial responsibility. |
| Article 50(5)–(6) | Provide applicable information clearly and accessibly by first interaction or exposure. These duties can coexist with high-risk duties and other EU or national transparency rules. |

Article 50 has applied since **2 August 2026**. Only the **Article 50(2)** marking and detection obligation for providers of covered systems **placed on the market before 2 August 2026** received a transition, to **2 December 2026** (Article 111(4)). This was not a grace period for interaction notices or deployer disclosures. The [Commission Article 50 FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act) explains the distinction and links the guidance. The [transparency Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content) is voluntary; it is separate from the GPAI Code of Practice.

### 2.4 Other AI Systems

Where no prohibition, high-risk or transparency rule is triggered, still consider horizontal AI Act duties such as AI literacy, as well as privacy, product safety, employment and consumer law as applicable.

## 3. General Purpose AI (GPAI) — A Late-Stage Addition

Chapter V (Articles 51–56) regulates GPAI models placed on the Union market. This is separate from classifying an AI system built on the model.

### 3.1 GPAI Definition

Article 3(63) defines a GPAI model by significant generality, competence across a wide range of distinct tasks and ability to be integrated into varied downstream systems or applications. It excludes models used for research, development or prototyping before market placement. There is no statutory billion-parameter threshold. For practical indicators and downstream modifications, consult the [Commission GPAI guidelines](https://digital-strategy.ec.europa.eu/en/policies/guidelines-gpai-providers).

### 3.2 Two-Tier Obligations for GPAI

**Baseline GPAI model provider obligations (Article 53):**

1. Maintain Annex XI technical documentation and provide it to the AI Office and national competent authorities on request.
2. Maintain and share Annex XII information with downstream AI system providers so they can understand capabilities and limitations and meet their own obligations.
3. Maintain an EU copyright and related rights compliance policy, including identifying and respecting text-and-data-mining rights reservations.
4. Publish a sufficiently detailed summary of **all training content**, not just copyrighted works, using the [AI Office template](https://digital-strategy.ec.europa.eu/en/library/explanatory-notice-and-template-public-summary-training-content-general-purpose-ai-models).

**GPAI with systemic risk (additional obligations):**

Under Article 51, systemic risk is presumed above **10²⁵ FLOPs of cumulative training compute**; the Commission can also designate a model using Annex XIII criteria. This is neither a GPAI definition nor a high-risk system threshold. Article 52 requires notification without delay and within two weeks once the applicable condition is met or known to be forthcoming; a provider can submit substantiated arguments against the presumption.

Article 55 adds state-of-the-art model evaluation and documented adversarial testing, assessment and mitigation of Union-level systemic risks, tracking and reporting serious incidents and possible corrective measures without undue delay, and adequate cybersecurity for the model and its physical infrastructure. The [GPAI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai) is a voluntary way to demonstrate compliance, not an additional duty. Non-signatories must demonstrate adequate alternative means where they do not rely on suitable harmonised standards.

### 3.3 Open-Source GPAI

The Article 53(2) exemption applies only to points (a) and (b) for qualifying free and open-source models with public weights, architecture and usage information. The copyright policy and public training-content summary still apply. Open weights alone do not meet the exemption; systemic-risk models do not qualify. Separately check Article 54 for the EU authorised-representative duty and its limited exemption.

## 4. Conformity Assessment Procedures

### 4.1 Internal Control (Most Annex III Systems)

For Annex III points 2–8, Article 43(2) specifies the internal-control procedure in Annex VI. Prepare the following where applicable:
1. Establish and implement risk management system
2. Ensure data governance compliance
3. Prepare technical documentation
4. Design for automatic logging
5. Ensure transparency and information provision
6. Design for human oversight
7. Implement accuracy, robustness, cybersecurity measures
8. Draw up EU declaration of conformity
9. Affix CE marking
10. Register as applicable under Article 49, including the exceptions and non-public or national routes.

### 4.2 Other Conformity Routes

For Annex III point 1 biometrics, check Article 43(1): where applicable harmonised standards or common specifications are used, the provider can choose the applicable internal-control or Annex VII route; other specified circumstances require the Annex VII route. Annex I Section A products follow the relevant sectoral procedure under Article 43(3), also where they fall within Annex III. Section B follows Article 2(2) and the applicable product legislation. Check the AI Office route in Article 75 for systems under its exclusive supervision.

### 4.3 Role of Harmonized Standards

The Commission has issued standardization request to CEN/CENELEC (JTC 21) to develop harmonized standards. Conformity with harmonized standards provides presumption of conformity with AI Act requirements. Standards cover:
- Risk management system
- Data quality and data governance
- Transparency and information provision
- Human oversight
- Accuracy, robustness, cybersecurity
- Conformity assessment procedures

Confirm the exact reference, publication and coverage in the Official Journal before relying on a presumption of conformity. Draft standards are not cited harmonised standards. Track [Commission standardisation updates](https://digital-strategy.ec.europa.eu/en/policies/ai-act-standardisation) separately from the enacted application dates.

## 5. Governance and Enforcement Architecture

### 5.1 European AI Office

The Commission oversees GPAI models through the AI Office (Article 88). Amended Article 75 also gives the AI Office exclusive competence for certain systems based on GPAI models developed by the same provider or undertaking (with specified sectoral exceptions), and systems that constitute or are integrated into a designated very large online platform or search engine. This extends to deployers only where they are the provider or part of its undertaking; check Article 74(9) for EU institutions under the EDPS.

### 5.2 European Artificial Intelligence Board (EAIB)

Composition: one representative per Member State; the European Data Protection Supervisor is an observer and the AI Office attends without voting. The Board elects its chair from among its representatives.
Functions:
- Advises Commission and member states
- Issues opinions and recommendations
- Contributes to uniform application
- Maintains market surveillance coordination

### 5.3 Scientific Panel of Independent Experts

Independent experts advising AI Office and national authorities on:
- Systemic risk designation
- Evaluation methodologies
- Safety assessment
- Emerging risks

### 5.4 National Competent Authorities

Each Member State designates at least one notifying authority and at least one market surveillance authority. Consult the [Commission's national authority directory](https://digital-strategy.ec.europa.eu/en/policies/market-surveillance-authorities-under-ai-act) and relevant sectoral rules to find the authority for the use case.

### 5.5 Penalties

| Violation | Maximum Fine |
|-----------|-------------|
| Prohibited practices | €35M or 7% of global annual turnover |
| Specified operator obligations, including Article 50 | €15M or 3% of global annual turnover |
| Incorrect, incomplete or misleading information in response to a request | €7.5M or 1% of global annual turnover |
| GPAI provider non-compliance under Article 101 | €15M or 3% of global annual turnover |

These are ceilings, not predictions. Under Article 99, the lower of the amount or percentage applies to SMEs, including startups, and to small mid-cap enterprises for Article 99(4) and (5) only. Check the distinct Commission powers and fine rules in Articles 75, 75d and 101 as applicable.

## 6. Implementation Timeline

| Date | Milestone under the amended Act |
|------|---------------------------------|
| 1 August 2024 | Original Act entered into force. |
| 2 February 2025 | Chapters I and II began to apply, including the original prohibitions and AI literacy. Amended Article 4 requires measures to support staff and other relevant personnel's AI literacy; it does not require guaranteeing a particular individual level. |
| 2 August 2025 | Chapter V GPAI duties began applying to models newly placed on the market; governance, notifying-authority and notified-body provisions, confidentiality and most penalty provisions also apply (Article 113(b)). |
| 27 July 2026 | Digital Omnibus entered into force; Articles 102–110 apply. |
| 2 August 2026 | General application date; Article 50 transparency applies. Article 101 GPAI fine powers apply, distinct from the GPAI duties' 2025 start date. |
| 2 December 2026 | Deadline for Article 50(2) marking and detection only for providers of covered systems placed on the market before 2 August 2026. Separately, the new Article 5 prohibitions on non-consensual intimate material and child sexual abuse material apply. |
| 2 August 2027 | Providers of GPAI models placed on the market **before 2 August 2025** must comply (Article 111(3)); at least one operational national AI regulatory sandbox per Member State (Article 57(1)). |
| 2 December 2027 | Chapter III Sections 1–3 (except Article 6(5)) apply to Article 6(2) / Annex III high-risk intended uses. |
| 2 August 2028 | Chapter III Sections 1–3 (except Article 6(5)) apply to Article 6(1) / Annex I high-risk products, subject to Article 2(2) and sectoral law. |
| 2 August 2030 | Compliance deadline for providers and deployers of high-risk systems intended for use by public authorities under Article 111(2). |
| 31 December 2030 | Deadline for specified legacy components of large-scale IT systems listed in Annex X, placed on the market or put into service before 2 August 2027 (Article 111(1)). |

For other high-risk systems placed on the market or put into service before the **applicable Chapter III date**, Article 111(2) generally applies the Act only where there are significant design changes from that date, without prejudice to Article 5 and the public-authority deadline. Do not treat the Annex X transition as a general legacy deadline. Before setting delivery dates, check Articles 111 and 113 and the applicable sectoral regime; the [Bundesnetzagentur guide](https://www.bundesnetzagentur.de/EN/Areas/Digitalisation/AI/01_Objectives/artikel.html) is a secondary implementation aid.

## 7. Interplay with GDPR

The AI Act and GDPR are complementary but create complex interactions:

| Area | Interaction |
|------|-------------|
| **Data processing for bias detection** | Article 4a provides an exceptional, strict-necessity route with safeguards for providers and deployers of AI systems or models. Check the applicable data-protection instrument and lawful basis. |
| **Data Protection Impact Assessment** | Apply GDPR Article 35 where processing is likely to result in high risk to individuals' rights and freedoms; coordinate with any AI Act Article 27 assessment. |
| **Right to explanation** | Check Article 86 AI Act for qualifying decisions based on Annex III high-risk output, and separately GDPR Article 22 and related information rights for relevant automated decisions. |
| **Cross-border data processing** | GDPR governs data flows; AI Act governs AI system deployment |
| **Enforcement coordination** | National data protection authorities (DPAs) will also enforce AI Act in many member states |
| **Consent** | GDPR consent standards apply when AI systems process personal data; AI Act's risk obligations are additional |
| **Privacy by design** | AI Act Article 15 (accuracy, robustness, cybersecurity) complements GDPR Article 25 (data protection by design/default) |

Do not treat Article 4a as permission to collect sensitive data routinely. Document strict necessity, why other data would not suffice, access controls, deletion and the remaining privacy obligations.

## 8. EU AI Act Compliance Checklist

Use this checklist as a release and audit record. For each requirement, record the source and version, applicability rationale, due date, owner, evidence location, reviewer and recheck trigger.

### 8.1 Scope, Classification and Due Dates

- [ ] Inventory the model and system separately; capture intended purpose, affected groups, geography, output use, operator roles, first market placement or putting into service, and material changes.
- [ ] Record the Article 2 scope and any exclusion with supporting evidence; screen Article 5 and stop or escalate any potentially prohibited release or use.
- [ ] Check both Annex I and Annex III. For Annex I, record the product law, safety function, third-party assessment trigger and Section A or B route. For Annex III, identify the exact use-case point, document any Article 6(3) reasoning and retain the Article 49(2) registration record where required.
- [ ] Separately record Article 50 paragraph(s) and Chapter V applicability; store the release-date evidence for any Article 111 transition.
- [ ] For GPAI, record compute and capability evidence, any Commission designation, and the Article 52 notification decision. Record representative mandates where applicable.

### 8.2 Risk Management System (Article 9)

- [ ] Establish documented risk management system
- [ ] Risk management is continuous, iterative, throughout AI lifecycle
- [ ] Identify known and foreseeable risks under intended use and reasonably foreseeable misuse
- [ ] Estimate and evaluate risks (probability × severity)
- [ ] Implement risk management measures (test with pre-defined datasets)
- [ ] Residual risk evaluation acceptable
- [ ] Documentation maintained throughout system's lifetime
- [ ] Regular review and update of risk assessment

### 8.3 Data Governance (Article 10)

- [ ] Training, validation, and testing datasets examined for relevance
- [ ] Datasets are representative for intended purpose
- [ ] Datasets are free from biases where possible (bias detection and mitigation)
- [ ] If relying on Article 4a for special-category data, retain the necessity analysis, safeguards and retention/deletion evidence.
- [ ] Data governance and management practices in place
- [ ] Data collection methods documented
- [ ] Data labeling protocols documented
- [ ] Data provenance, purpose, and suitability documented

### 8.4 Technical Documentation (Article 11)

- [ ] General description of AI system (intended purpose, development methodology, architecture)
- [ ] Detailed description of system elements:
  - [ ] Development methodology, design choices
  - [ ] System architecture and data flow
  - [ ] Training datasets (sources, size, preprocessing)
  - [ ] Evaluation methodology and metrics
  - [ ] Accuracy, robustness, cybersecurity measures
  - [ ] Human oversight measures
  - [ ] Risk assessment documentation
  - [ ] Conformity assessment planning
- [ ] Version history and change log

### 8.5 Record-Keeping and Logging (Article 12)

- [ ] Automatic logging of events during system operation
- [ ] Test that the logs support risk detection, post-market monitoring and deployer monitoring where relevant, with Article 12(3) fields where applicable.
- [ ] Retain logs under the provider's or deployer's control for the applicable period (normally at least six months for high-risk systems under Articles 19 and 26, unless other applicable law provides otherwise); verify authorised access and minimise personal data.

### 8.6 Transparency and Information (Article 13)

- [ ] Provider information (name, contact details) on system
- [ ] System characteristics, limitations, capabilities documented
- [ ] Intended purpose documented
- [ ] Level of accuracy, robustness, performance documented
- [ ] Foreseeable risks documented
- [ ] Instructions for use provided
- [ ] Maintenance and care instructions provided
- [ ] Information provided in clear, intelligible language

### 8.7 Human Oversight (Article 14)

- [ ] Human oversight measures identified and implemented
- [ ] Oversight measures enable deployer to:
  - [ ] Understand system capabilities and limitations
  - [ ] Monitor for anomalies, dysfunctions, unexpected performance
  - [ ] Remain aware of automation bias
  - [ ] Correctly interpret system output
  - [ ] Decide not to use system in any situation
  - [ ] Intervene or stop system operation
- [ ] Human-machine interface designed appropriately
- [ ] Oversight measures proportionate to risk

### 8.8 Accuracy, Robustness, Cybersecurity (Article 15)

- [ ] Accuracy levels stated and achievable
- [ ] Accuracy metrics appropriate for intended purpose
- [ ] System robust to errors, faults, inconsistencies
- [ ] Resilience to adversarial inputs
- [ ] Cybersecurity measures against third-party exploitation
- [ ] Reproducibility of results (where applicable)
- [ ] System performs consistently under normal and abnormal conditions

### 8.9 Conformity Assessment

- [ ] Record the Article 43 or sectoral conformity pathway and notified-body or AI Office involvement where applicable.
- [ ] Retain the EU declaration of conformity, CE marking evidence and the registration receipt where required.
- [ ] Keep the applicable quality management and technical documentation under version control; set a substantial-modification reassessment trigger.
- [ ] Technical documentation maintained for regulator inspection

### 8.10 Post-Market Monitoring

- [ ] Post-market monitoring system established
- [ ] Maintain Article 73 serious incident criteria, applicable deadlines and authority contacts for high-risk systems, separately from GPAI model reporting under Article 55.
- [ ] Corrective action plan for non-conforming systems
- [ ] Periodic review of risk assessment
- [ ] Cooperation with competent authorities on incident investigations
- [ ] Ongoing update of technical documentation

### 8.11 GPAI-Specific (If Applicable)

- [ ] Maintain Article 53 documentation, downstream disclosures and copyright policy, and publish the template-based training-content summary; record any specific exemption.
- [ ] For systemic risk, retain designation or notification records, the evaluation and mitigation evidence, the serious incident reporting record and cybersecurity evidence.
- [ ] Document the compliance route used: approved voluntary code, applicable harmonised standard or adequate alternative means.

### 8.12 Deployer Obligations (If Applicable)

- [ ] Use system in accordance with provider instructions
- [ ] Monitor operation for risks (human oversight)
- [ ] Inform workers' representatives and affected workers where Article 26(7) applies; record relevant affected-person notices and any Article 27 assessment.
- [ ] Conduct DPIA if required by GDPR Article 35
- [ ] Keep automated logs
- [ ] Cooperate with market surveillance authorities
- [ ] Implement human oversight measures

### 8.13 Article 50 and AI Literacy Evidence

- [ ] Keep accessible first-interaction notice screenshots, audio samples or transcripts and any reasoned exception.
- [ ] Test machine-readable marks and detectability on each in-scope output format and export path; store results, limitations and the deployed version.
- [ ] Keep first-exposure disclosure samples for relevant deepfakes, public-interest text, biometric categorisation and emotion recognition; record editorial review and legal responsibility where the text exception is used. Machine-readable marking alone does not meet applicable human-facing disclosure duties.
- [ ] Record role-specific AI literacy measures, who they cover and when they are reviewed. Targets and training records are evidence of measures, not proof that every individual attained a statutory level.

## 9. Practical Challenges and Open Questions (2026)

1. **Standards and specifications**: Track Official Journal references and Commission guidance; distinguish cited standards from drafts and map each to the requirement it covers.
2. **GPAI scope**: Record how downstream modification and intended model capabilities affect the provider role; revisit on material change.
3. **Open-source exemptions**: Record licence and publication evidence and separately check whether the model has systemic risk.
4. **Systemic-risk threshold**: Monitor delegated acts and designation decisions; do not assume model parameter count or marketing category determines status.
5. **Conformity assessment**: Confirm the applicable assessment body, its designated scope and any sector-specific transitional or equivalent protections.
6. **International coherence**: How will EU enforcement interact with US, UK, China regulation? Mutual recognition? Enforcement coordination?
7. **SME burden**: Startups and SMEs face disproportionate compliance costs. The AI Act includes innovation-facilitating provisions (regulatory sandboxes), but practical impact unclear
8. **Extraterritorial enforcement**: Can the EU effectively enforce against US and Chinese companies without international cooperation?

## 10. Implementation Watchlist

- Track final guidance, delegated and implementing acts, and cited standards separately from the binding dates in [section 6](#6-implementation-timeline). Article 2(13) provides for delegated acts specifying any permitted limitation of Annex I Section A obligations; equivalence is not a blanket exemption.
- Verify the competent authority and reporting route for each market and operator. Separate AI Act actions from enforcement under GDPR, the DSA, competition law or existing product law.
- Keep a dated legal register and reopen it when intended purpose, release market, model provenance, operator role or sectoral coverage changes.

---

**Document metadata**: Created June 2026. For complementary information, see the [overview](01-Overview.md), [US regulation](03-US-AI-Regulation-Landscape.md) and [China governance](04-China-AI-Governance.md).
