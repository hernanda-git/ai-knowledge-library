# 04 | December 2026 AI Knowledge Refresh

> Review date: **2026-12-07**. Start here for substantive updates to the mid-2026 library. The [complete document index](../INDEX.md) is exhaustive for repository topics; this guide is selective and does not re-date older chapters.

## What changed

| Area | What to re-check | Where to read |
|---|---|---|
| Model selection and access | Separate product names, API model IDs, cloud deployment status, and weight licenses. A free chat product is not a free API plan. | [Frontier model snapshot](../02-LLMs/11-Frontier-Model-Snapshot-2026-12.md) · [Provider access and pricing](../02-LLMs/06-AI-Model-Providers-Free-Tiers.md) |
| Agent interoperability | Pick the protocol for the boundary: MCP for tools and context, A2A for agent delegation, Agent Client Protocol for editor-to-agent sessions. Do not treat the two uses of “ACP” as interchangeable. | [Agent protocols](../03-Agents/04-Protocols-MCP-ACP.md) · [Portable skills](03-Agent-Configs-SOUL-SKILL.md#portable-agent-skills) |
| Agent evaluation | Compare the same suite, split, harness, tools, and budget. SWE-bench Pro V2 and METR Time Horizon 2 are not interchangeable with earlier versions. | [Evaluation and LLM testing](../69-AI-Evaluation-and-LLM-Testing/01-Overview.md#december-2026-comparing-agent-results) · [SWE-bench Pro V2](https://labs.scale.com/blog/swe-bench-pro-v2) · [METR November update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) |
| Retrieval | Track missing evidence, unsupported claims, and serving costs separately. A benchmark's offline throughput is not its interactive latency. | [RAG evaluation](../04-RAG/01-RAG-Architectures.md#december-2026-multi-hop-evaluation) · [MLPerf End-to-End RAG](https://mlcommons.org/2026/08/endtoend-inference/) · [RAGCap-Bench](https://aclanthology.org/2026.aacl-long.245/) |
| Observability | OpenTelemetry published standalone GenAI conventions; check versioned metrics and whether SDKs emit old, new, or both formats. | [GenAI tracing migration](../20-Agent-Infrastructure-and-Observability/03-Agent-Tracing-and-Observability.md#december-2026-genai-semantic-convention-migration) · [OpenTelemetry release](https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0) |
| Inference serving | KV transfer can improve decode isolation but add latency to the first token. Compare goodput against a collocated baseline with representative traffic. | [Serving decisions](../63-GPU-Kernel-and-Inference-Performance-Engineering/01-Overview.md#when-to-split-inference-stages) · [vLLM guide](https://vllm.ai/blog/2026-09-29-disaggregated-serving-guide) |
| Multimodal interaction | Real-time audio and live translation need end-to-end evaluation, not just text accuracy. Measure turn latency, interruption recovery, performance by language and accent, and recovery from connection loss. | [Real-time audio](../50-Multimodal-AI/01-Overview.md#december-2026-real-time-audio) · [Voice API migrations](../19-Voice-AI-and-Agents/01-Overview.md#december-2026-hosted-audio-migration) · [Gemini 4 Audio model card](https://deepmind.google/models/model-cards/gemini-4-audio/) |
| Governance and provenance | Check enacted law by role and intended use, not a single launch date or a vendor assurance. A signed media credential verifies a provenance assertion, not the truth of the content. | [EU AI Act](../21-AI-Regulation-Antitrust/02-EU-AI-Act-Deep-Dive.md) · [Provenance](../55-AI-Ethics-and-Responsible-AI/43-AI-Data-Provenance-and-Content-Authenticity/01-Overview.md) · [C2PA 2.5](https://spec.c2pa.org/specifications/specifications/2.5/specs/C2PA_Specification.html) |
| AI skills demand | Job postings, hires, and deployed tools measure different things. Compare like-for-like data by region, role, and seniority. | [Skills demand evidence](../13-Top-Demand/01-Current-Trends.md) · [Lightcast](https://lightcast.io/resources/blog/tracking-ai-workforce-trends-october-2026-update) · [Indeed Hiring Lab](https://hiringlab.indeed.com/2026/11/12/2026-q3-us-tech-labor-market-update/) |

### Migration deadlines to check

[OpenAI's deprecation schedule](https://developers.openai.com/api/docs/deprecations) lists the Assistants API as shut down on August 26 and the Evals API, reusable prompt objects, and Agent Builder on November 30, 2026. It also schedules the original GPT-5, GPT-5 mini/nano/pro and o3/o3-pro API IDs for December 11, and new self-serve fine-tuning jobs for December 15. Existing fine-tuned models follow their base model's retirement date. Check the exact ID and live schedule rather than treating all GPT-5 variants or all fine-tuning access as affected.

For a multi-provider model interface, [Open Responses](https://www.openresponses.org/specification) defines shared request/response items and streaming events. It is not a guarantee that every endpoint supports the same tools, modalities, retention, or optional WebSocket transport. Verify the subset you use on each endpoint and exercise terminal success, failure, and incomplete responses before swapping providers.

## Applying the refresh to a live system

1. **Inventory what is deployed.** Record the resolved model/checkpoint, API and region, protocol revision, agent or prompt version, retrieval index revision, tool permissions, and retention policy. Pin immutable versions where available and record when an alias was resolved.
2. **Test the intended behavior.** Replay held-out cases with equivalent inputs, permissions, and budgets. Include missing or stale source data, tool timeouts, denied operations, retries, and handoff. Evaluate task completion, groundedness, latency, and cost; block unauthorized side effects independently of the quality score.
3. **Release reversibly.** Compare a limited rollout with the incumbent, monitor by use case and failure class, and record who can roll back the model, prompt, retrieval index, or tool revision. Treat undocumented provider behavior as unverified until confirmed in the target account and region.
4. **Keep the evidence.** Keep the dated source, exact version, evaluation setup, known limits, and decision with the affected chapter. Distinguish primary measurements from vendor claims, previews from general availability, and proposals from law in force.

## Coverage boundary

The [June 2026 research survey](../07-Emerging/17-Research-Frontiers-2026/01-Overview.md) remains useful for background. This refresh does not validate every legacy benchmark, example, forecast, clinical claim, or external URL. For time-sensitive material outside the reviewed areas, check the date and original source before using it for a current decision. Report a specific error or missing topic through the [contribution guide](../CONTRIBUTING.md#reporting-a-gap).

**See also:** [complete document index](../INDEX.md), [structure catalog](../CATALOG.md), [research survey methodology](../07-Emerging/17-Research-Frontiers-2026/01-Overview.md#paper-selection-methodology).
