# 05 — AI Antitrust and Competition: Market Concentration, Investigations, and Regulatory Remedies

## 1. Introduction: The Emerging Field of AI Competition Law

Artificial intelligence markets present novel challenges for competition law. The traditional tools of antitrust analysis — market definition, market power assessment, barriers to entry — must adapt to an industry characterized by: winner-take-most dynamics, vertically integrated tech giants, strategic investments that blur the line between partnership and control, a critical input (compute) dominated by a single supplier, and rapid technological change that traditional competition analysis struggles to capture.

The legal examples below distinguish agency studies, closed merger inquiries, enforcement complaints and binding decisions. Public case status checked for selected actions through 7 December 2026. This is not legal advice.

### 1.1 Why AI Markets Are Different

| Traditional Industry | AI Industry |
|---------------------|-------------|
| Tangible goods | Intangible: data, models, compute |
| Defined product markets | Fluid: foundation models serve many markets |
| Observable pricing | Complex: API pricing, credits, bundling |
| Stable market shares | Rapidly evolving capability leadership |
| Clear competitor set | Ambiguous: partners, investors, customers |
| Measurable output | Quality hard to measure (benchmarks, safety) |
| Established entry barriers | Compute + data + talent = unprecedented barriers |

### 1.2 The AI Value Chain

Understanding AI antitrust requires mapping the value chain:

```
Layer 1: Compute/Hardware
├── GPU/Accelerator Design: NVIDIA, AMD, Intel, custom chip providers
├── Cloud Infrastructure: hyperscalers and specialist providers
├── Chip Manufacturing: TSMC, Samsung, SMIC
└── Memory/HBM: SK Hynix, Samsung, Micron

Layer 2: Foundation Models
├── Proprietary Frontier: OpenAI (GPT-4o/o3), Google (Gemini 2.5), Anthropic (Claude 4)
├── Open Weight: Meta (Llama 4), Mistral, DeepSeek, Alibaba (Qwen)
├── Closed Non-Frontier: Cohere, AI21, Writer, others
└── Vertical Models: Bloom (genomics), Med-PaLM (medical), Codex (code)

Layer 3: Infrastructure/Platform
├── Model Hosting: Hugging Face, Replicate, Fireworks, Together AI
├── ML Platforms: LangChain, LlamaIndex, Weights & Biases
├── Training Platforms: MosaicML (Databricks), Anyscale
└── AI App Platforms: Vercel, Streamlit

Layer 4: Applications
├── Enterprise AI: Microsoft Copilot, Salesforce Einstein, ServiceNow
├── Consumer AI: ChatGPT, Gemini, Claude, Perplexity
├── Vertical AI: Harvey (legal), GitHub Copilot (code), Jasper (marketing)
└── Autonomous Systems: Waymo, Tesla FSD, Ghost Autonomy
```

## 2. How to Assess Market Concentration

### 2.1 Foundation Models

Choose a market definition and measure that fit the legal question. Proprietary API revenue, direct consumer subscriptions, open-weight downloads and self-hosted usage are not interchangeable market-share measures. The [DOJ/FTC 2023 Merger Guidelines](https://www.justice.gov/atr/2023-merger-guidelines) describe the HHI and the agencies' concentration presumptions in merger review. An HHI needs defensible shares for the relevant market and cannot establish misconduct on its own.

### 2.2 Accelerator Markets

Training and inference workloads may have different alternatives. Evaluate chip availability, required software changes, interchangeability of on-premises and hosted hardware, supply constraints, and the time cost of switching. A headline share for all GPUs does not establish market power in a defensible product market.

### 2.3 Cloud and Talent

Distinguish infrastructure, managed model services, proprietary distribution and customer access to compute. Scrutinise cloud spending commitments where they may affect portability or competition. For talent, distinguish recruiting from contractual restrictions or transactions that may affect competition.
- Acquisition-for-hire ("acqui-hire") common: Companies acquired primarily for AI talent
- The [FTC Noncompete Rule](https://www.ftc.gov/legal-library/browse/rules/noncompete-rule) is not in effect or enforceable. Check applicable state rules and case-specific competition law.

## 3. Strategic Investments: The Control Question

The most contentious antitrust issue in AI is the web of strategic investments by big tech in AI startups.

### 3.1 Microsoft-OpenAI

The [UK CMA inquiry](https://www.gov.uk/cma-cases/microsoft-slash-openai-partnership-merger-inquiry) opened in December 2023. The CMA concluded in March 2025 that the partnership, in its then-current form, did not qualify for investigation under UK merger provisions. Assess later transactions or contract changes on their facts rather than treating the decision as blanket approval.

### 3.2 Amazon–Anthropic

The [UK CMA inquiry](https://www.gov.uk/cma-cases/amazon-slash-anthropic-partnership-merger-inquiry) closed after the CMA decided on 27 September 2024 that the partnership did not qualify for investigation under UK merger provisions. The decision is not an infringement finding. Cloud spend commitments, preferential distribution and access to sensitive information remain questions to investigate in reviewing agreements, not evidence in themselves of unlawful foreclosure.

### 3.3 Alphabet–Anthropic

The [CMA's published decision](https://assets.publishing.service.gov.uk/media/676959bae6ff7c8a1fde9d33/Full_text_decision__.pdf) likewise found that this partnership did not qualify for UK merger investigation in November 2024. Test governance rights and control against the jurisdiction's specific test.

### 3.4 FTC Market Study on Cloud–AI Partnerships

The [January 2025 FTC Section 6(b) staff report](https://www.ftc.gov/news-events/news/press-releases/2025/01/ftc-issues-staff-report-ai-partnerships-investments-study) covered all three partnerships. It identifies possible concerns around provider switching costs, access to inputs and exchange of sensitive information. It does not adjudicate liability or establish a coordinated open CMA–FTC enforcement case.

## 4. NVIDIA GPU Market Dominance

### 4.1 Market Position

NVIDIA controls the market for AI training accelerators with specific features that create lock-in and barriers to entry:

**Technology lock-in:**
- **CUDA ecosystem**: 5M+ developers, 4M+ CUDA-accelerated applications
- **cuDNN, TensorRT, NeMo**: NVIDIA software stack optimized for AI, not easily ported to competitors
- **NVIDIA AI Enterprise**: Enterprise support and security for CUDA
- **DGX systems**: Integrated hardware-software AI infrastructure

**Supply allocation:**
- NVIDIA controls GPU allocation through direct sales and partner channels
- Select customers (big tech) receive priority allocation
- Startups and researchers face long wait times or cannot access GPUs at scale
- Allocation may favor customers that do not compete with NVIDIA's AI software or hardware roadmap

### 4.2 Regulatory Questions

In reviewing accelerator markets, distinguish supplier allocation terms, software portability, interoperability and tying theories from a formal case announcement or finding. Whether conduct is actionable depends on market definition, competitive effects and applicable law, not simply a supplier's prominence.

### 4.3 Bundling and Tying Analysis

NVIDIA's CUDA-GPU bundling raises classic antitrust tying concerns:

- **Tying product**: AI training GPU (H100, B200) — dominant market position
- **Tied product**: CUDA software platform and associated tools
- **Theory**: Customers cannot use NVIDIA GPUs effectively without CUDA, even though competitors (OpenCL, SYCL, oneAPI) could provide alternatives with sufficient investment
- **Market power**: Assess market definition, shares over time, switching evidence and entry barriers. A single unsourced share estimate does not establish legal market power.
- **Competitive effect**: Examine whether customers have practical alternatives and whether the arrangement excludes competing products or raises rivals' costs.

**Potential defense**: NVIDIA argues CUDA-GPU is a single integrated product, not separate products. Apple-style argument: performance optimization requires deep hardware-software integration.

## 5. Barriers to Entry in AI

Understanding barriers to entry is crucial for antitrust analysis. In AI markets, barriers are uniquely high:

### 5.1 Compute Cost

| Model Category | Training Compute (FLOPs) | Estimated Cost |
|----------------|------------------------|----------------|
| Small (7B params) | ~10^21-10^22 | $100K-500K |
| Medium (70B) | ~10^23-10^24 | $2M-10M |
| Large (405B) | ~10^24-10^25 | $20M-100M |
| Frontier (next-gen) | ~10^25-10^26 | $100M-1B+ |
| Super Frontier (2026+) | >10^26 | $1B-10B |

**Capital requirements**: Training frontier models requires capital that exceeds most startup funding rounds. Only companies with $10B+ market cap or substantial VC backing can compete.

### 5.2 Data Access

- **Scale**: Frontier models need trillions of tokens of training data
- **Quality**: High-quality, diverse, filtered datasets are critical
- **Proprietary data**: Companies with access to unique datasets (user behavior, enterprise data, scientific data) have competitive advantages
- **Copyright uncertainty**: Legal challenges to training data use create uncertainty for training data acquisition

### 5.3 Talent

- <100 researchers worldwide with experience training large-scale frontier models
- Top researchers compensated at executive levels ($5M-$20M+ total comp)
- Talent acquisition costs are a barrier to entry for startups

### 5.4 Distribution/Moat

- **Incumbent advantage**: Established AI products (ChatGPT, Gemini, Claude) have user base, brand, and feedback data
- **API dependencies**: Companies building on top of OpenAI/Google/Anthropic APIs face switching costs and vendor lock-in
- **Enterprise relationships**: Existing relationships with IT departments, procurement teams, and security review processes favor incumbents

## 6. Competition Law Theories Applied to AI

### 6.1 Monopolization (Section 2 Sherman Act / Article 102 TFEU)

**Relevant markets** (disputed in ongoing cases):
- **Market for AI training chips** (NVIDIA dominance)
- **Market for foundation model APIs** (OpenAI/Google/Anthropic)
- **Market for cloud AI services** (AWS/Azure/GCP)
- **Market for AI training compute (cloud)** (AWS/Azure/GCP)
- **Market for AI researchers** (big tech concentration)

**Conduct theories:**
1. **Exclusive dealing**: Cloud providers requiring model developers to use exclusively their cloud; NVIDIA requiring CUDA exclusivity
2. **Tying/bundling**: NVIDIA CUDA-GPU bundle; cloud AI services bundled with other cloud products
3. **Predatory pricing**: AI API pricing below cost to exclude competitors (subsidized by cloud revenue)
4. **Refusal to deal**: NVIDIA refusing to supply GPUs to competitors' AI developers
5. **Acquisition of nascent competitors**: Big tech acquiring AI startups before they become competitors

### 6.2 Merger Control

**Key questions:**
- Do strategic investments in AI startups constitute "acquisition of control" triggering merger notification?
- What is the proper counterfactual in AI markets? (Would the startup have remained an independent competitor?)
- How to assess vertical effects in AI? (Cloud provider + AI model developer = vertical integration?)

### 6.3 Digital Markets Regulation

**EU Digital Markets Act (DMA)** :
- Designated gatekeepers (Microsoft, Google, Amazon, Apple, Meta, ByteDance)
- AI services may be considered "core platform services" covered by DMA obligations
- Interoperability requirements could apply to AI platform services
- Self-preferencing rules apply within the DMA's scope; inspect the specific gatekeeper and designated core platform service before applying them to a model or cloud offering.
- Data access provisions: Gatekeepers must share data with business users

**UK Digital Markets, Competition and Consumers Act (2024):**
- Enhanced antitrust enforcement for digital markets
- CMA can designate firms with "Strategic Market Status" (SMS) in digital activities
- Designation enables tailored conduct requirements and pro-competitive interventions (PCIs)
- AI likely to be within scope

### 6.4 Abuse of Economic Dependence

**Emerging theory**: AI startups may be economically dependent on big tech (for compute, distribution, funding). Exploitation of this dependence (unfair contract terms, excessive pricing, discriminatory access) may constitute abuse even without market dominance.

## 7. Case Status: Reading the Public Record

Distinguish the closed CMA jurisdictional decisions and FTC study in [section 3](#3-strategic-investments-the-control-question) from enforcement litigation. For example, the search monopolisation case *United States v. Google LLC*, No. 1:20-cv-03010, has a [2026 DOJ remedies implementation filing](https://www.justice.gov/atr/media/1474341/dl) addressing syndicated search results in generative products. A party's status filing reports implementation and positions; it is not a new decision or expansion of the judgment.

## 8. AI and Collusion: Algorithmic Coordination

### 8.1 Algorithmic Pricing

AI systems that recommend or set prices can facilitate coordination:

- **Hub-and-spoke conspiracy**: AI price-setting software as the "hub" coordinating competing firms' pricing
- **Algorithmic tacit collusion**: Reinforcement learning models that learn to collude without explicit communication
- **Information exchange through AI**: AI systems monitoring and reacting to competitor pricing in real time

**Example:** The DOJ sued RealPage in 2024 over alleged anticompetitive use of rental pricing algorithms and [announced a proposed settlement in November 2025](https://www.justice.gov/opa/pr/justice-department-requires-realpage-end-sharing-competitively-sensitive-information-and). For current obligations, check the court docket and distinguish allegations, proposed remedies and final orders.

### 8.2 AI in Bid-Rigging

- AI systems in procurement auctions learning to allocate markets (bid rotation)
- Automated bidding systems on platforms (AdWords, e-commerce) that learn to coordinate
- Challenges of proving mens rea (intent) when AI independently learns collusive strategies

## 9. Remedies and Proposed Interventions

Economic literature and regulatory practice suggest several classes of remedies for AI market concentration:

### 9.1 Structural Remedies

1. **Divestiture of AI investments**: Order companies to divest stakes in AI startups (e.g., Amazon from Anthropic, Microsoft from OpenAI)
2. **Spin-off requirements**: Separating cloud AI services from model development (functional separation like UK banking ring-fencing)
3. **GPU capacity divestiture**: Requiring NVIDIA to sell GPU foundry capacity or make capacity available to competitors (structural remedy akin to essential facilities)

### 9.2 Behavioral/Conduct Remedies

1. **Open access requirements**: AI model providers must offer API access on non-discriminatory terms to all cloud providers (preventing vertical foreclosure)
2. **Interoperability mandates**: Cloud AI services must interoperate; model portability requirements
3. **Data portability and access**: Users must be able to transfer their AI training data and fine-tuned models between providers
4. **Compute access mandates**: GPU providers must allocate supply on fair, reasonable, non-discriminatory (FRAND) terms
5. **Transparency requirements**: Disclosure of GPU allocation methodology, AI system capabilities, and investment terms
6. **Chinese wall requirements**: Separating AI investment teams from cloud business teams within big tech
7. **Standard essential AI patents** (FRAND licensing): If AI model architecture becomes essential, FRAND licensing required

### 9.3 Compute Access as a Remedy

A novel approach gaining traction: requiring dominant firms to provide compute access to competitors:

- **GPU-as-essential-facility**: If GPU access is indispensable for AI competition and not duplicable, NVIDIA may have duty to deal
- **Compute sharing pool**: Dominant cloud providers contribute compute capacity to shared pool accessible to AI startups
- **Government-subsidized compute**: NAIRR (US), CalCompute (California), EuroHPC (EU) — public compute for AI research and competition

### 9.4 Regulatory Remedies Under Consideration

| Remedy | Target | Proponents | Status |
|--------|--------|------------|--------|
| Cloud AI functional separation | AWS, Azure, GCP | UK CMA, EU DG COMP | Under study |
| GPU FRAND licensing | NVIDIA | DOJ, French Autorité | Investigation stage |
| Model weight sharing mandates | Frontier model developers | Academic, civil society | Controversial, early stage |
| API non-discrimination | OpenAI, Google, Anthropic | UK CMA | Proposed in Amazon-Anthropic inquiry |
| Data sharing for training | Big tech | EU DMA | DMA provisions applicable |
| Open-weight requirements for publicly funded models | Government grantees | NSF, DARPA | Already policy in some US grants |

## 10. The Regulatory Debate: Intervention vs. Restraint

### 10.1 Arguments for Intervention

1. **Market failure**: AI has winner-take-most dynamics that will lead to monopoly without intervention
2. **Innovation harm**: Concentration reduces innovation by suppressing alternative approaches (open models, decentralized AI, specialized AI)
3. **Safety concentration**: Single points of failure if all AI capability resides in few firms
4. **Democracy concerns**: AI power concentrating in few corporations with private governance
5. **Race to the bottom**: Without antitrust enforcement, competitive pressure may compromise AI safety

### 10.2 Arguments Against Intervention

1. **Dynamic efficiency**: AI is still young; intervention may freeze market structure before optimal equilibrium emerges
2. **Innovation benefits of concentration**: Large investments needed for frontier progress may require concentration
3. **Jurisdictional mismatch**: National antitrust enforcement can't regulate a global market; firms will relocate
4. **Risk of regulatory capture**: Antitrust intervention may protect incumbents from innovative entrants
5. **Difficulty defining markets**: AI capabilities evolve too quickly for traditional market definition

### 10.3 The Emerging Consensus

Most competition authorities are converging on a **"monitor and intervene selectively"** approach:
- Investigate, don't block, strategic investments (unless control clearly transferred)
- Focus on conduct remedies (non-discrimination, transparency) over structural remedies
- Prioritize compute access and interoperability remedies
- Coordinate internationally to avoid gaps and inconsistent remedies
- Use digital market regulation (DMA, DMCC Act) as supplement to traditional antitrust

## 11. International Coordination

AI antitrust enforcement is increasingly coordinated across jurisdictions:

**Coordination mechanisms:**
- **ICN (International Competition Network)**: AI working group (established 2024)
- **EU-US Joint Technology Competition Policy Dialogue**: Regular meetings on AI competition
- **CMA-FTC-DG COMP trilateral**: Case-specific cooperation on Microsoft-OpenAI and Amazon-Anthropic
- **OECD Competition Committee**: AI competition policy papers and roundtables
- **BRICS Competition Authorities**: Coordination on AI market concentration

**Challenges:**
- Differing legal standards (US: consumer welfare standard; EU: fairness/competitive process standard)
- Data sharing restrictions between jurisdictions
- Different remedial approaches (US favors remedies that don't disrupt markets; EU more interventionist)
- Chinese approach (state-directed AI competition policy) not aligned with Western antitrust frameworks

## 12. Competition Watchlist

- Review contract changes affecting access to inputs, data exchange, exclusivity, distribution and interoperability.
- Use fresh evidence when defining product and geographic markets; do not collapse cloud infrastructure, accelerator hardware and model API access into one market.
- Track proceedings by regulator, case number, legal basis and status. Record a proposed remedy separately from a binding order, and a jurisdictional closure separately from a decision on the merits.

---

**Document metadata**: Created June 2026. Part of the AI Regulation & Antitrust knowledge base. For sectoral regulation context, see Document 06. For export controls context, see Document 07.
