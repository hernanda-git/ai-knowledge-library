# 03 — US AI Regulation: Executive Action, State Laws, and the Sectoral Patchwork

**Legal status checked 7 December 2026.** This is a selected map of federal, state and local measures, not legal advice or a substitute for checking the statute, final rule, effective date and litigation for a particular use.

## 1. Introduction: The American Approach to AI Governance

The United States has not enacted comprehensive federal AI legislation comparable to the EU AI Act. Instead, AI governance in the US proceeds along three parallel tracks: (1) executive branch action leveraging existing statutory authority, (2) state-level legislative activism filling the federal vacuum, and (3) sectoral regulation by federal agencies within their existing mandates.

This approach reflects deliberate policy choices rooted in American political economy: skepticism of centralized bureaucratic control, preference for market-led innovation, separation of powers between federal and state governments, and a regulatory culture that emphasizes ex-post enforcement over ex-ante licensing.

Apply these tracks cumulatively. A consumer platform, federal contractor, employer and frontier developer may have different obligations even when they use the same model.

### 1.1 The Three-Track System

```
Track 1: Executive Branch Action
├── Executive orders (including 14179, 14365 and 14409)
├── OMB memoranda (federal agency use and acquisition)
├── National AI Initiative Act (statutory, 2020)
└── Targeted statutes (e.g. TAKE IT DOWN Act) and agency implementation

Track 2: State Legislation
├── Colorado ADMT Act (SB 26-189) and Chatbot Safety Act (HB 26-1263)
├── California SB 53, privacy ADMT rules, and workplace ADS rules
├── New York State RAISE Act and separate New York City Local Law 144
├── Texas Responsible Artificial Intelligence Governance Act (HB 149)
└── Other state and local rules by use case

Track 3: Sectoral Federal Regulation
├── FTC (consumer protection, competition)
├── DOJ (civil rights, antitrust)
├── FDA (medical AI / SaMD)
├── SEC (algorithmic trading, AI disclosures)
├── FCC (AI in communications, robocalls)
├── EEOC (employment AI, Title VII)
├── CFPB (fintech AI, fair lending)
├── HHS (healthcare AI, HIPAA)
├── DoD/NIST (defense, standards)
├── NHTSA (autonomous vehicles)
├── FAA (aviation AI)
├── FEC (AI in political ads)
└── HUD (housing AI, Fair Housing Act)
```

## 2. Executive Action: Setting Federal AI Policy

### 2.1 Executive Order 14110 (Historical)

The October 2023 order set Biden administration priorities for AI safety, testing, civil rights and federal agency use. It was revoked by [EO 14148](https://www.federalregister.gov/executive-order/14148) on 20 January 2025. Do not treat its reporting provisions or superseded M-24-10 as current obligations. Individual statutes, rules or programs must be checked on their own authority.

### 2.2 Current Executive and Agency Actions

| Instrument | Status and effect |
|------------|-------------------|
| [EO 14179](https://www.federalregister.gov/executive-order/14179) (23 January 2025) | Executive direction to review prior policies and develop an AI action plan. |
| [OMB M-25-21](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf) and [M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-22-Driving-Efficient-Acquisition-of-Artificial-Intelligence-in-Government.pdf) (April 2025) | Federal agency governance, minimum risk management for high-impact agency AI, and AI acquisition; not blanket obligations on all vendors. Check the actual procurement or contract clauses. |
| [EO 14365](https://www.federalregister.gov/executive-order/14365) (11 December 2025) | Directs challenges to certain state laws, agency review and preparation of a proposed federal framework. It does not itself repeal state statutes or establish a private-sector compliance safe harbour. |
| [EO 14409](https://www.federalregister.gov/executive-order/14409) (2 June 2026) | Directs federal defensive security work and design of a voluntary frontier-model collaboration framework; expressly does not authorise mandatory federal licensing or preclearance under §3. |
| [EO 14434](https://www.whitehouse.gov/presidential-actions/2026/09/inaugurating-the-era-of-super-intelligence/) (29 September 2026) | Directs the executive branch to use “Super Intelligence” terminology where legally permitted and request proposed legislative language; it does not amend existing statutory definitions. |
| [DOJ corporate compliance guidance](https://www.justice.gov/opa/pr/department-justice-super-intelligence-task-force-issues-guidance-corporate-compliance) (3 December 2026) | Describes how prosecutors evaluate corporate compliance programs at companies that develop, deploy or use what DOJ calls super intelligence. It is prosecutorial guidance, not a new statute, licensing obligation or safe harbour. |

### 2.3 Targeted Federal Law: TAKE IT DOWN Act

[Public Law 119-12](https://www.govinfo.gov/app/details/PLAW-119publ12) was signed on 19 May 2025. It addresses certain nonconsensual intimate visual depictions, including qualifying digital forgeries. From **19 May 2026**, covered platforms must operate a notice-and-removal process and remove covered content within 48 hours of a valid request, with reasonable efforts to identify and remove known identical copies. The [FTC enforces the platform obligations](https://www.ftc.gov/business-guidance/resources/complying-take-it-down-act); this is not a general AI labelling law.

## 3. State-Level AI Legislation: The Federalism Patchwork

With federal comprehensive legislation stalled, states have become the primary laboratories of AI regulation.

### 3.1 Colorado: Consequential Decisions and Chatbot Safety

**[SB 26-189](https://leg.colorado.gov/bills/SB26-189)** was signed in May 2026. It repeals and reenacts the provisions adopted in 2024 as SB 24-205, with the replacement law taking effect **1 January 2027**. Do not use the original deadlines or impact-assessment checklist as the current framework.

- **Coverage:** ADMT that processes personal data and materially influences a consequential decision in defined areas such as employment, education, housing, lending, insurance, health care, or government services and benefits. Check exclusions and the specific use.
- **Developer:** Supply technical documentation to deployers on intended uses, training data categories, limitations, appropriate use and human review; notify them of material updates.
- **Deployer:** Provide clear notice at the point of interaction, and a plain-language description of the ADMT's role within 30 days of a covered adverse outcome. Support access to and correction of factual personal data and meaningful human review and reconsideration following covered adverse decisions.
- **Both roles:** Keep records needed to show compliance for at least three years. The attorney general enforces the law, which does not create a new private right of action.

**[HB 26-1263](https://leg.colorado.gov/bills/HB26-1263)**, signed 1 July 2026 and effective **1 January 2027**, separately covers certain conversational AI services. Assess operator duties for AI disclosure, age estimation and safeguards for minors, crisis response, and annual reporting. The [Colorado Attorney General's rulemaking page](https://coag.gov/ai/) records adoption of implementing rules on 19 November 2026 and describes the remaining publication step. Verify the official published version and its effective date before relying on those details.

### 3.2 California: Frontier Models, Privacy and Employment

- **Frontier models:** [SB 1047](https://leginfo.legislature.ca.gov/faces/billStatusClient.xhtml?bill_id=202320240SB1047) was vetoed in 2024. [SB 53, the Transparency in Frontier Artificial Intelligence Act](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB53), was signed 29 September 2025 and took effect **1 January 2026**. Its definition uses more than 10²⁶ integer or floating-point operations for a frontier model, including specified later training or modifications. The large-developer category also requires more than $500 million in prior-year collective annual gross revenue with affiliates.
- **Separate duties under SB 53:** Covered frontier developers publish release transparency reports and report defined critical safety incidents. The standard incident clock is 15 days after discovery to the Office of Emergency Services; imminent risk of death or serious injury triggers a 24-hour report to the appropriate authority. Large frontier developers also implement and publish a frontier AI framework, provide additional disclosure and report summaries of internal-use catastrophic risk assessments. The law provides whistleblower protections. A model card can carry required disclosures, but is not itself sufficient.
- **Privacy:** [CPPA final CCPA regulations](https://cppa.ca.gov/announcements/2025/20250923.html) took effect **1 January 2026**, with compliance for covered businesses using ADMT for significant decisions starting **1 January 2027**. Risk assessment and cybersecurity audit schedules are separate.
- **Employment:** California's [civil rights automated-decision-system regulations](https://calcivilrights.ca.gov/civilrightscouncil/rulemaking-actions/) apply from **1 October 2025**. Enacted [SB 947](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB947) becomes operative **1 July 2027**: it restricts employers' use of automated decision systems and requires human corroboration, post-use notice and access to a description of the employee's own data in qualifying disciplinary or termination decisions. It is separate from both state privacy rules and frontier-model law.

### 3.3 New York State and New York City

- **New York State RAISE Act:** The 2025 law was replaced by the [chapter amendment S8828](https://www.nysenate.gov/legislation/bills/2025/S8828), signed 27 March 2026, with the revised regime effective **1 January 2027**. Use the amended frontier-developer definitions, disclosure and critical safety incident provisions; do not rely on the original bill text or treat it as a workplace audit law.
- **New York City Local Law 144:** The [city's AEDT rule](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page) limits use by covered employers and employment agencies unless the tool has a bias audit within the prior year, required information is made public, and required notices are given in advance. City enforcement began 5 July 2023. This is not a statewide audit rule.

### 3.4 Texas: Responsible Artificial Intelligence Governance Act

[HB 149](https://capitol.texas.gov/tlodocs/89R/billtext/html/HB00149F.htm) took effect **1 January 2026**. It includes specific government and health care provider disclosures and targeted prohibitions with distinct scope and intent requirements. The attorney general enforces the law; it also establishes a regulatory sandbox. It is not a general licence or premarket testing law for high-risk infrastructure.

### 3.5 Illinois: Employment AI

[Public Act 103-0804](https://www.ilga.gov/legislation/PublicActs/View/103-0804) amended the Illinois Human Rights Act effective **1 January 2026**. It addresses discriminatory use of AI for specified employment purposes, use of ZIP codes as proxies for protected classes, and notice. Review separate video-interview duties under the Artificial Intelligence Video Interview Act when using that format.

### 3.6 State Preemption and Litigation

EO 14365 directs the federal executive to examine and challenge some laws, but enforceability depends on the specific state provision, existing federal law and any applicable judgment or injunction. In April 2026 the [DOJ announced intervention](https://www.justice.gov/opa/pr/justice-department-intervenes-xai-lawsuit-challenging-colorados-algorithmic-discrimination) in the challenge to Colorado's original law. Do not infer a decision about SB 26-189 from that announcement. Record any controlling court order and check whom it binds.

## 4. Federal Agency Sectoral Regulation

### 4.1 Federal Trade Commission (FTC)

The FTC is the most active federal enforcer on AI, using Section 5 (unfair/deceptive practices) authority:

Examples of enforcement under existing law include the FTC's [DoNotPay final order](https://www.ftc.gov/news-events/news/press-releases/2025/02/ftc-finalizes-order-donotpay-over-deceptive-ai-lawyer-claims) over unsupported claims and the [Rite Aid facial recognition case](https://www.ftc.gov/news-events/news/press-releases/2023/12/rite-aid-banned-using-ai-facial-recognition-after-ftc-says-retailer-deployed-technology-without) over inadequate safeguards. Separately, the final government and business impersonation rule is not the same as a proposal to expand that rule to impersonation of individuals.

**FTC Competition Authority:**
- Section 5 (unfair methods of competition) used for AI market investigations
- Antitrust enforcement in AI markets (see Document 05)

### 4.2 National Institute of Standards and Technology (NIST)

NIST is the primary federal standards body for AI trustworthiness:

[AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework) is voluntary guidance organised into Govern, Map, Measure and Manage. Its [Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1) adapts that structure to generative systems. A contract or regulation may reference NIST material; the framework alone is not a binding general standard.

NIST's [Center for Advancing Innovation and Standards for Super Intelligence (CAISSI)](https://www.nist.gov/caissi) works with industry on voluntary standards, agreements and evaluations. Earlier materials refer to the AI Safety Institute or the Center for AI Standards and Innovation. Do not confuse a NIST evaluation or voluntary agreement with a regulatory approval.

### 4.3 Equal Employment Opportunity Commission (EEOC)

AI in employment decisions is a major enforcement priority:

**EEOC AI Guidance:**
- "The Americans with Disabilities Act and the Use of Software, Algorithms, and Artificial Intelligence to Assess Job Applicants and Employees" (May 2022)
- "The Use of Artificial Intelligence in Employment Selection" (May 2023)
- Technical assistance on algorithmic fairness under Title VII (ongoing)

Employers should review how Title VII, the ADA and other employment laws apply to the particular decision and tool, including disparate impact and reasonable accommodation. A vendor audit does not transfer the employer's responsibility. As a historical example, the EEOC [settled an age-discrimination suit against iTutorGroup](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit) in 2023 involving automated applicant screening.

### 4.4 Food and Drug Administration (FDA)

Regulation of AI in medical devices and healthcare:

Check whether the specific software function constitutes a device and then the appropriate classification and submission route (such as 510(k), De Novo or PMA). The FDA's [January 2026 Clinical Decision Support Software guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software) addresses the statutory exclusion for certain decision support functions. Its [August 2025 guidance on Predetermined Change Control Plans](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence) explains how specified modifications may be covered by an authorised plan; it is not unlimited permission to update regulated models. Document any separate clinical, cybersecurity, quality and post-market obligations. See the [sector chapter](06-AI-Regulation-by-Sector.md#2-healthcare-ai-regulation) for more context.

### 4.5 Securities and Exchange Commission (SEC)

AI in financial markets and corporate disclosures:

**SEC AI Regulation:**
- The SEC [withdrew its 2023 predictive data analytics proposal](https://www.federalregister.gov/documents/2025/06/17/2025-11110/withdrawal-of-proposed-regulatory-actions) in June 2025; there is no final rule from that proposal.
- Existing securities duties such as applicable fiduciary, best-interest, disclosure and market-access requirements still apply. Identify the duty by activity and regulated entity.

**SEC Enforcement:**
- Enforcement actions against AI-washing (fake AI claims in securities filings) — multiple settled cases (2024-2026)
- Investigation into AI-driven trading malfunctions (flash crashes, algo failures)
- Disclosure enforcement: Public companies must disclose material AI risks (per existing disclosure obligations)
- Examination priority: AI use in compliance and oversight functions

### 4.6 Consumer Financial Protection Bureau (CFPB)

AI in lending, credit, and financial services:

For creditors, [ECOA and Regulation B's adverse action notice rules](https://www.consumerfinance.gov/rules-policy/regulations/1002/9/) remain the starting point, including specific reasons or the prescribed route to request them. The CFPB [withdrew outstanding guidance including prior adverse-action circulars](https://www.govinfo.gov/content/pkg/FR-2025-05-12/html/2025-08286.htm) in May 2025. Withdrawal of guidance does not repeal the underlying statute or regulation. Separately assess FCRA duties where consumer reports are involved.

**Key enforcement areas:**
- AI-based credit discrimination (alleged race discrimination in AI credit scoring)
- Black-box AI underwriting models (unable to provide adverse action reasons)
- AI chatbot failures in consumer financial services
- AI tenant screening and housing discrimination
- AI rent-setting algorithms (alleged price fixing)

### 4.7 Department of Defense (DoD)

AI in defense and national security:

**DoD AI Strategy and Policy:**
- **DoD Data, Analytics, and AI Adoption Strategy** (2023, revision): Accelerated AI adoption, responsible AI principles
- **JAIC** (Joint Artificial Intelligence Center) → **CDAO** (Chief Digital and AI Office)
- **Responsible AI (RAI) Toolkit and Guidelines**: DoD AI ethical framework (based on 2020 AI Ethical Principles)
- **Autonomous Weapons Systems Policy**: DoD Directive 3000.09 (2012, updated 2023): Human oversight of lethal autonomous weapons
- **AI Safety**: DoD AI incident reporting system

**Key programs:**
- Project Maven (computer vision for ISR)
- Air Combat Evolution (ACE) — AI-piloted F-16
- Project Convergence (joint force AI command and control)
- CDAO algorithmic warfare competitions

**Congressional oversight:**
- National Defense Authorization Act (NDAA) AI provisions annually
- House Armed Services Committee AI Panel
- Section 227 requirements: AI safety, human control, and bias testing for DoD AI
- Tracking AI in lethal autonomous weapons (LAWS)

### 4.8 National Highway Traffic Safety Administration (NHTSA)

Autonomous vehicle regulation:

**NHTSA AV Framework:**
- **Standing General Order (2021, updated)**: Reporting requirements for AV crashes
- **AVCC (Automated Vehicles Comprehensive Plan)** : Safety framework for AVs
- **FMVSS (Federal Motor Vehicle Safety Standards)**: Rulemaking on AV compliance (April 2025 NPRM)
- **ADS (Automated Driving Systems) safety framework**: Voluntary safety self-assessments
- **Enforcement**: Defect investigations, recall authority for AV software

**Key issues (2026):**
- Level 4 AV deployment (Waymo, Cruise, Zoox, Amazon Zoox) in limited geographies
- NHTSA investigations into AV crashes (software failures, unexpected behavior)
- Preemption of state AV laws for federally-regulated vehicles
- Cybersecurity standards for AV AI systems
- AI-enabled driver monitoring systems (regulation/reliability)

## 5. Federal Comprehensive AI Legislation: Prospects

### 5.1 Proposals Are Not Operative Requirements

The White House released [national AI legislative recommendations](https://www.whitehouse.gov/releases/2026/03/president-donald-j-trump-unveils-national-ai-legislative-framework/) on 20 March 2026, including a proposed federal framework with preemption. Treat these recommendations as a policy proposal, not an enacted federal standard. For any introduced bill, verify its session, current action, enacted text (if any) and commencement before adding controls to a compliance register.

## 6. Comparative Analysis: US vs. EU vs. China

| Dimension | US Approach | EU Approach | China Approach |
|-----------|-------------|-------------|----------------|
| **Philosophy** | Innovation-first, ex-post enforcement | Precautionary principle, ex-ante compliance | State control, social stability |
| **Scope** | Federal sectoral and targeted laws plus state/local laws | Horizontal AI Act alongside other law | Service-specific measures and cross-cutting data laws |
| **Classification** | Depends on statute, regulator and use | Article 5, two Article 6 routes, Article 50, and separate GPAI model duties | Depends on the service, role and statutory trigger |
| **Territorial scope** | Instrument-specific | EU market/use and specified use of AI system outputs in the EU | Public-facing service and other instrument-specific tests |
| **Standards** | NIST AI RMF voluntary unless otherwise made applicable | Cited harmonised standards can confer a presumption of conformity to the extent covered | Check each standard for mandatory or recommended status |
| **Enforcement** | Federal, state and local authorities; private remedies vary | AI Office/Commission and national authorities by remit | CAC and other authorities by remit |

## 7. US AI Regulation Compliance Matrix

For organizations operating in the US, the following matrix maps regulatory obligations across common AI use cases:

| AI Use Case | Primary Federal Regulator | State Requirements | Key Obligations |
|-------------|--------------------------|-------------------|-----------------|
| Hiring AI | EEOC, DOJ | E.g. NYC Local Law 144; California and Illinois employment rules; covered Colorado ADMT from 2027 | Check notice, discrimination, reasonable accommodation and audit requirements independently |
| Medical AI (SaMD) | FDA | Check professional practice, privacy and sectoral disclosure rules; no blanket preemption assumption | Device-specific premarket and post-market requirements where applicable |
| Credit AI (lending) | CFPB, OCC, Fed | Check relevant state lending, discrimination and ADMT rules | ECOA/Reg. B, applicable FCRA and model validation duties |
| Insurance AI | By line and entity | State insurance departments, enacted laws and adopted guidance | Check fairness testing, rate filing and discrimination rules by state |
| Generative AI and platforms | FTC and other agencies by statute | E.g. California frontier disclosures, Colorado covered chatbot duties | Separate platform removal, developer reporting and consumer protection obligations |
| Education AI | Education Department, DOJ | Check state/student privacy and covered consequential decision rules | Privacy, accessibility and nondiscrimination where applicable |
| Autonomous Vehicles | NHTSA | Varies by state | Crash reporting, safety assessment, FMVSS |
| Gov't benefits AI | Agency-specific | Various state | Fairness, civil rights, procedural due process |
| Algorithmic trading | SEC, CFTC | Check applicable state law and any actual preemption | Risk controls, best execution and conflicts disclosure where applicable |
| Law enforcement AI | DOJ | Various | Due process, Brady compliance, bias testing |

## 8. NIST AI RMF Implementation Guide

### 8.1 GOVERN Function

- **1.1**: Embed responsible AI into organizational policies
- **1.2**: Establish AI risk management roles (AI governance committee, C-suite accountability)
- **1.3**: Workforce diversity for AI risk assessment
- **1.4**: Document AI system boundaries, data flows, stakeholders
- **1.5**: Establish AI transparency policies
- **1.6**: Create mechanisms for AI risk reporting and escalation

### 8.2 MAP Function

- **2.1**: Develop context (intended use, deployment domain, users)
- **2.2**: Determine AI system capabilities and limitations
- **2.3**: Identify relevant laws, regulations, and standards
- **2.4**: Map system boundaries (inputs, outputs, environment)
- **2.5**: Engage stakeholders (affected communities, civil society)

### 8.3 MEASURE Function

- **3.1**: Identify relevant risk metrics (accuracy, fairness, robustness, transparency)
- **3.2**: Conduct bias testing (demographic parity, equal opportunity, predictive parity)
- **3.3**: Evaluate system performance under stress (adversarial inputs, distribution shift)
- **3.4**: Document risk measurement results
- **3.5**: Assess potential for negative individual and societal impacts

### 8.4 MANAGE Function

- **4.1**: Prioritize risks based on likelihood and impact
- **4.2**: Develop risk response plan (avoid, mitigate, transfer, accept)
- **4.3**: Implement risk mitigation measures
- **4.4**: Monitor risk continuously
- **4.5**: Maintain incident response plan
- **4.6**: Document risk management decisions

## 9. Preparing for US AI Regulation: Practical Steps

### 9.1 Federal Agency Procurement

- [ ] Identify the acquiring agency, applicable OMB memoranda and solicitation or contract clauses. Record evidence for testing, monitoring, data and IP rights, vendor portability and reporting as required by the acquisition.
- [ ] Do not substitute agency governance roles or revoked EO 14110 reporting for contractual obligations.

### 9.2 Colorado ADMT and Chatbot Safety (1 January 2027)

- [ ] Inventory ADMT involving personal data; document whether it materially influences a covered consequential decision and who is the developer or deployer.
- [ ] Save developer documentation and material-update records; capture point-of-interaction notices and adverse outcome disclosures; test personal data correction and meaningful human review. Maintain three years of required records.
- [ ] Assess conversational AI under the separate chatbot law. Keep evidence of applicable disclosure, age-related protections, crisis response and reporting. Check officially published implementing rules.

### 9.3 California Frontier Models and New York RAISE

- [ ] Apply each jurisdiction's definitions independently and document model compute, developer role, affiliates and financial threshold when relevant.
- [ ] Keep release reports, safety frameworks, updates and assessments by model version. Record incident discovery and response times, statutory reporting thresholds and recipients separately for each state.
- [ ] Check whether consumer-facing, worker-facing or privacy-related rules apply separately.

### 9.4 EEOC Compliance (Ongoing)

- [ ] Audit all AI used for employment decisions (hiring, promotion, termination, compensation)
- [ ] Conduct adverse impact analysis (4/5ths rule for disparate impact)
- [ ] Document alternative selection procedures evaluated
- [ ] Ensure ADA reasonable accommodation process for AI assessments
- [ ] Train HR on AI fairness obligations
- [ ] Review third-party AI vendor compliance with Title VII

## 10. The Road Ahead: US AI Regulation 2027-2029

Key developments to monitor:
- **2026 midterm elections**: Shift in congressional control could change federal AI legislative prospects
- **Major AI incident**: A significant AI-caused harm (financial crash, safety failure, discrimination scandal) could catalyze federal legislation
- **State regulatory maturation**: Colorado and California enforcement actions will set precedents adopted by other states
- **Federal preemption litigation**: Challenges to state AI laws on preemption grounds will shape the regulatory landscape
- **International influence**: EU enforcement actions and UK regulatory developments will inform US approaches through regulatory dialogue
- **AI model capability jumps**: New capabilities (general-purpose robotics, AI-driven science, autonomous agents) will test current legal frameworks

---

**Document metadata**: Created June 2026. Part of the AI Regulation & Antitrust knowledge base. For sector-specific agency regulation, see Document 06 (AI Regulation by Sector). For antitrust, see Document 05.
