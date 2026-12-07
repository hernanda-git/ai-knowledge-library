# AI Model Providers and Free Tiers

> **Reviewed 2026-12-07.** Use this guide to distinguish app access, free API quotas, and credits. Check the linked official pages and your account before relying on an offer. For named model releases and status, see the [December 2026 Frontier Model Snapshot](./11-Frontier-Model-Snapshot-2026-12.md).

## Table of Contents

1. [What counts as free](#what-counts-as-free)
2. [Provider access and pricing](#provider-access-and-pricing)
3. [Open-weight models and local inference](#open-weight-models-and-local-inference)
4. [Checking an offer](#checking-an-offer)
5. [API compatibility and migration](#api-compatibility-and-migration)
6. [Budgeting for production](#budgeting-for-production)
7. [Retries, fallback, and monitoring](#retries-fallback-and-monitoring)

---

## What counts as free

- **Free app or browser playground:** Useful for interactive evaluation, not an entitlement to call an API from your application.
- **Free API quota:** A recurring or rate-limited allocation for eligible models, projects, or accounts. It may exclude tools, caching, batch jobs, or advanced service tiers.
- **Trial or subscription credit:** A balance with eligibility and expiration rules. A trial is not a recurring quota, and an allowance included in a paid subscription is not a free developer tier.
- **Downloadable weights:** You avoid paying a hosted API for that deployment, but still pay for compute and operation. Verify the exact weight license before commercial use, hosting, or redistribution.

---

## Provider access and pricing

### First-party models

| Provider | Access distinction | Official sources |
|---|---|---|
| **OpenAI** | ChatGPT Free and the OpenAI API are separate. Do not assume a signup grant. Eligible paid ChatGPT Pro and Business customers can claim a separate API credit benefit for a linked API organization. Check the receiving organization’s balance and limits. | [ChatGPT Free FAQ](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq) · [Separate billing](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform) · [Credit eligibility](https://help.openai.com/en/articles/20001626-api-credits-benefit-for-eligible-chatgpt-subscriptions) · [API pricing](https://developers.openai.com/api/docs/pricing) |
| **Anthropic** | Claude chat and Claude Console use different allowances. API usage normally draws on prepaid credits or is invoiced under a contract. Paid Max, Ultra, and Team plans include monthly API credits that must be claimed for a linked Console organization. Do not assume a signup bonus or a fixed free chat message count. | [App limits](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [API billing and credit terms](https://support.claude.com/en/articles/8977456-how-do-i-pay-for-my-claude-api-usage) · [API pricing](https://platform.claude.com/docs/en/about-claude/pricing) |
| **Google Gemini** | Free Developer API access varies by model and feature. For example, Google lists free Standard input and output for Gemini 4 Hydrogen, but not free Search grounding for it, and no free tier for Gemini 4 Carbon. Limits apply to projects, not keys. The Gemini app has separate limits. Check data-use terms before sending confidential information. | [API pricing by model and feature](https://ai.google.dev/gemini-api/docs/pricing) · [Rate limits](https://ai.google.dev/gemini-api/docs/rate-limits) · [Developer API terms](https://ai.google.dev/gemini-api/docs/terms) · [Gemini app limits](https://support.google.com/gemini/answer/16275805) |
| **DeepSeek** | Hosted API usage is metered: check model and tool pricing. App access and downloadable checkpoints do not confer hosted API credits. | [Models and API pricing](https://api-docs.deepseek.com/quick_start/pricing/) · [Release notes](https://api-docs.deepseek.com/updates/) |
| **Mistral AI** | Current subscription docs say Free mode includes Vibe usage only. A Studio login is not an API allowance; check your organization’s plan for API access, included usage, and prepaid overage settings. | [Subscription and included usage](https://docs.mistral.ai/admin/billing-usage/subscriptions) · [API key requirements](https://docs.mistral.ai/getting-started/quickstarts/studio/activate-and-generate-api-key) · [Pricing](https://mistral.ai/pricing/) |
| **xAI / Grok** | Consumer chat access is separate from API access. Check API pricing, credits, and available models for the account you will deploy with. | [Grok API quickstart](https://docs.x.ai/developers/quickstart) · [API pricing](https://docs.x.ai/developers/pricing) |
| **Cohere** | Free evaluation keys are limited and distinct from paid production keys. Check model-specific limits before choosing a key. | [Keys and rate limits](https://docs.cohere.com/docs/rate-limits) |
| **Perplexity** | Consumer access is not an API allowance. The APIs meter usage differently by endpoint, including token and request charges. | [API pricing](https://docs.perplexity.ai/docs/getting-started/pricing) · [API payment and billing](https://www.perplexity.ai/help-center/en/articles/10354847-api-payment-and-billing) |
| **AI21 Labs** | Its account docs describe a time-limited introductory credit, not a recurring API quota. Check the account balance and plan before use. | [Account and credit terms](https://docs.ai21.com/docs/managing-your-account) · [Pricing](https://docs.ai21.com/docs/usage-cost) |

### Hosted inference, gateways, and notebooks

| Provider | Access distinction | Official sources |
|---|---|---|
| **GroqCloud** | Free plan limits vary by model; use the organization’s active limits rather than a single RPM figure. | [Rate limits](https://console.groq.com/docs/rate-limits) · [Billing](https://console.groq.com/docs/billing-faqs) |
| **OpenRouter** | The free plan covers listed free models, not the entire catalog. Free variants have their own limits and availability. Paid routes draw on a balance; verify routing and pricing before enabling fallback. | [Plans](https://openrouter.ai/pricing) · [API credit and rate limits](https://openrouter.ai/docs/api_reference/limits) · [Model catalog](https://openrouter.ai/models) |
| **Together AI** | Its billing docs explicitly say there is no free trial and document a minimum first credit purchase for standard access. Do not budget for signup credits. | [Credits and access requirements](https://docs.together.ai/docs/billing-credits-payments) · [Pricing](https://www.together.ai/pricing) |
| **Replicate** | Selected models may be tried without buying credit; this is not a daily free prediction budget for arbitrary models. Other runs follow the listed per-model billing. | [Try for Free collection](https://replicate.com/collections/try-for-free) · [Pricing](https://replicate.com/pricing) |
| **Hugging Face** | A Hub account does not include unrestricted inference. Current docs list no included monthly Inference Providers credits for Free accounts. Eligible paid plans have compute credits; dedicated Inference Endpoints have their own pricing. Hub downloads, Spaces, and hosted inference are separate products. | [Inference Providers billing](https://huggingface.co/docs/inference-providers/pricing) · [Dedicated Endpoints pricing](https://huggingface.co/docs/inference-endpoints/pricing) |
| **GitHub Models** | Included usage is meant for prototyping, with limits by account and model. Paid usage is a separate opt-in. | [Prototyping and limits](https://docs.github.com/en/github-models/prototyping-with-ai-models) · [Billing](https://docs.github.com/en/billing/managing-billing-for-your-products/about-billing-for-github-models) |
| **Cloudflare Workers AI** | Free allocation is measured in neurons, not a fixed number of requests. Check model rates and how the account is billed beyond the included allocation. | [Pricing and allocation](https://developers.cloudflare.com/workers-ai/platform/pricing/) |
| **Fireworks AI** | Starter credit is a one-time balance, not a recurring quota. Check the billing page for eligibility, remaining credit, and charges after depletion. | [Credit terms](https://docs.fireworks.ai/faq/billing-pricing-usage/billing/billing-management) · [Pricing](https://fireworks.ai/pricing) |
| **Cerebras** | Free-tier model availability and limits are separate from paid access. Check which models are available in your organization and how your account is limited. | [Plans](https://www.cerebras.ai/pricing) · [Rate limits](https://inference-docs.cerebras.ai/support/rate-limits) |
| **SambaNova** | Its plan labeled Free directs users to add a payment method and purchase credits to run requests. Do not treat the label as an inference quota. | [Plan and billing](https://cloud.sambanova.ai/plans) · [Pricing](https://cloud.sambanova.ai/plans/pricing) |
| **NVIDIA NIM** | NVIDIA Build lists hosted endpoints for prototyping, subject to rate limits. Production or partner deployment is a separate decision. | [Build access and quota help](https://build.nvidia.com/settings/credits) · [NIM offerings](https://docs.nvidia.com/nim/large-language-models/latest/about-nim-llm/nim-offerings.html) |
| **NVIDIA DGX Cloud Lepton** | A deployed endpoint is a running compute resource. Check the platform and provider terms rather than assuming a signup grant. | [Lepton endpoints](https://docs.nvidia.com/dgx-cloud/lepton/get-started/endpoint/index.html) |
| **Google Colab** | Free notebooks are useful for experiments, not a serving tier. Hardware type, availability, and session limits can change. | [Colab FAQ](https://research.google.com/colaboratory/faq.html) |

---

## Open-weight models and local inference

Start with the [snapshot’s downloadable models and exact license links](./11-Frontier-Model-Snapshot-2026-12.md#downloadable-weights-and-licenses). Downloadable weights are not the same thing as open-source software or a no-cost hosted API. For instance, a Mistral Research License checkpoint and an Apache 2.0 checkpoint cannot be substituted on licensing grounds just because both can be downloaded.

- For a workstation, choose a supported checkpoint or quantization for [Ollama](https://ollama.com/), [llama.cpp](https://github.com/ggml-org/llama.cpp), or an appropriate native runner. Confirm support for the model’s architecture, file format, and required modalities.
- For accelerator-backed serving, check model support in [vLLM](https://docs.vllm.ai/) or your serving runtime. Estimate memory for all resident weights, context state and runtime overhead at your target concurrency; active parameters alone do not tell you how much memory you need. See [Quantization](./04-Quantization.md) for format and precision trade-offs.
- Treat model weights, training data, companion software, and hosted-service terms as separate artifacts. Record revisions and verify downstream rights before distributing a fine-tune or serving a third party.

---

## Checking an offer

1. **Name the surface.** Pick the consumer app, first-party API, third-party gateway, notebook, or self-hosted runtime. Sign into the account or organization that will actually use it.
2. **Check the exact model and features.** Copy the model ID from that surface’s live catalog. Verify region, lifecycle, input and output modalities, context length, and whether each needed tool or mode is included.
3. **Read the active limits and billing settings.** Check requests per minute, input tokens per minute, daily volume, concurrency, or other units as applicable. Determine what happens when a limit or credit balance is reached, when credits expire, and whether overage, auto-reload, or paid fallback is enabled.
4. **Check data terms.** Do not send sensitive or regulated data to a free endpoint until data use, retention, region, and subprocessors meet your requirements.
5. **Measure with permitted test data.** Verify representative requests fit the feature set and budget. Record the date, account tier, model ID, and observed usage in your deployment notes. Repeat before launch or a model migration.

---

## API compatibility and migration

An OpenAI-compatible **Chat Completions** endpoint is not necessarily compatible with the **Responses** API, function calling, structured outputs, streaming events, or retry rules. Use the provider’s current integration docs, for example [Google’s OpenAI compatibility guide](https://ai.google.dev/gemini-api/docs/openai), [Groq’s compatibility guide](https://console.groq.com/docs/openai), or [Anthropic’s native Messages API reference](https://platform.claude.com/docs/en/api/messages/create).

- Configure base URL, credentials, model ID, and endpoint protocol as a single deployment target. Use the documented model ID for that target; do not carry a first-party ID unchanged to a gateway.
- Separate provider-specific request options from your application message format. Test representative text and multimodal inputs, streaming completion and errors, schemas, and tools before moving traffic.
- Keep reasoning state and conversation tokens scoped to the originating endpoint. When switching models or providers, rebuild from messages the target supports; do not replay provider-specific reasoning blocks or continuation tokens.
- Prefer a pinned revision where available. If you depend on an alias, monitor lifecycle notices and compare model behavior on version changes.

---

## Budgeting for production

Estimate from a sample that reflects input size, output length, thinking settings, tool use, and traffic peaks. Multiply each *billed* usage category by its rate, then add fixed platform and hosted compute costs. Common categories include uncached and cached input, billable output or reasoning, cache storage, tool calls, and media. Do not count reasoning tokens twice where they are already billed as output.

Test a typical and a high-load scenario. Include repeated calls and fallback in your cost per successful task; request counts alone cannot price an application. Compare those costs with self-hosting at expected utilization, including idle time, hardware, operations, and license obligations.

Use free allocations for evaluation when they fit your data policy and workload. Move customer-facing traffic to an arrangement with adequate throughput, operating terms, and an explicit budget. Set a hard stop where supported; an alert is not a cap. Do not silently send traffic to a chargeable or unapproved provider when free access is exhausted.

---

## Retries, fallback, and monitoring

| Condition | Response |
|---|---|
| Temporary throttling or transient service error | Respect `Retry-After` when provided. Use bounded backoff with jitter, a request deadline, and a retry budget that accounts for any SDK retries. |
| Daily quota, credit, or budget exhausted | Queue until reset, stop, or use a pre-approved paid route within budget. Repeated retries do not create capacity. |
| Bad credentials, unsupported parameters, or deprecated model | Fix configuration or migrate the model. Do not retry the same invalid request. |
| Policy refusal or filtering | Surface the refusal according to product policy. Do not route around provider safeguards. |
| Timeout or interrupted stream | A provider may have completed work even after the caller stopped waiting. Do not replay side-effecting actions without deduplication. Fail over before streaming user-visible output, or surface the interruption and require an explicit new attempt. |

Track usage and spend per provider and model: billed units, cost per successful task, retries, quota errors, fallback counts, and tail latency. Reconcile estimates with provider billing exports and keep fallback routes subject to the same data-handling, evaluation, and budget checks as the primary route.

See [Model Routing and Smart Selection](./10-AI-Model-Routing-and-Smart-Selection.md) for routing patterns and [Model Families](./02-Model-Families.md) for historical model architecture.
