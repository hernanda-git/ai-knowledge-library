# MCP, A2A, and ACP: Choosing an Agent Protocol

> **Last Updated:** December 7, 2026  
> **Category:** Top Demand — Integration and Adoption  
> **Technical reference:** [Agent Protocols: MCP, A2A, and ACP](../03-Agents/04-Protocols-MCP-ACP.md)

## Which protocol do you need?

| What crosses the boundary? | Choose | Check before adopting |
|----------------------------|--------|-----------------------|
| Calls to external tools, reads from data sources, or retrieval of prompt templates | **Model Context Protocol (MCP)** | `2026-07-28` wire revision, shared transport and capabilities, scoped access |
| A task delegated to an independent agent that owns execution | **Agent2Agent (A2A)** | Stable `1.0.0` specification (`1.0` on the wire), advertised binding, caller and tenant authorization |
| An interactive coding session driven by an editor or another client | **Agent Client Protocol (ACP)** | Stable v1 over stdio; v2 Preview is opt-in, not the production baseline |
| An existing IBM/BeeAI agent messaging interface | **Historical Agent Communication Protocol**, also called ACP | Archived in August 2025 after joining A2A under the Linux Foundation; migrate deliberately rather than assuming wire compatibility |

Start with the simplest boundary that solves the problem. An agent in the same process as a tool can call it directly; several workers in one workflow can use native orchestration. Adopt a network protocol when you need independent deployments or interoperability. One application can use more than one protocol: an editor drives a coding agent over ACP, the agent fetches documentation through MCP, and an independent report service accepts work over A2A.

## MCP: integrate tools and context

MCP separates the **host** (the user-facing AI application), each **client** that connects to one server, and each **server** that exposes tools, URI-addressed resources, or reusable prompts. Check which primitives the host actually supports. A model's native function-call format expresses intent; the host validates the intent and invokes the MCP server.

The [July 28, 2026 release](https://blog.modelcontextprotocol.io/posts/2026-07-28/) made the protocol stateless: explicit version and capabilities travel with each request, `server/discover` is optional for clients, and application state uses explicit handles rather than `Mcp-Session-Id`. Use **stdio** for reviewed local subprocesses or **Streamable HTTP** for remote integration. Old tutorials that start with `initialize`, use a separate GET/SSE endpoint, or call `resources/subscribe` target earlier behavior. Streamable HTTP can still use SSE for a POST response; opt-in change notifications use `subscriptions/listen`.

For a first integration, expose a narrow read-only operation, such as listing approved knowledge-base articles. Discover it, call it with bounded arguments, and verify that an unauthorized caller cannot read it. See [version and transport changes, current examples, and migration guidance](../03-Agents/04-Protocols-MCP-ACP.md#part-i-model-context-protocol-mcp) and the [official MCP changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog).

## A2A: delegate independent work

An Agent Card advertises skills, interfaces, and auth requirements. Choose the advertised version and binding, then send the smallest useful request to a trusted endpoint. A remote agent can respond with a message or a task; the client can check the task, request cancellation, and retrieve resulting artifacts. Streaming and webhook delivery depend on advertised capabilities. Use an application workflow for fan-out, hierarchical delegation, and aggregation; A2A does not define consensus, voting, or a general broadcast fabric.

For example, a document-processing coordinator requests a summary from a separately operated translation agent. It sends an approved document reference, tracks the returned task, then checks the artifact against the expected schema before sharing it. It does not forward conversation history or credentials by default. See the [A2A implementation and trust guidance](../03-Agents/04-Protocols-MCP-ACP.md#part-ii-agent2agent-a2a), [stable specification](https://a2a-protocol.org/v1.0.0/specification/), and [v1.0.0 release notes](https://github.com/a2aproject/A2A/releases/tag/v1.0.0).

## ACP: connect editors to coding agents

In stable v1, the client launches the agent and exchanges JSON-RPC messages over stdio. The client and agent initialize and agree on a protocol version and capabilities. The client starts a session, sends prompts, renders progress and diffs, and may handle permission requests. ACP v2 moved from Draft to Preview on November 20, 2026; retain v1 interoperability, and do not treat proposed remote transports as stable.

A client can provide MCP servers to a coding agent, but ACP's version and authentication are separate from MCP's. In this guide, **ACP** means Agent Client Protocol unless explicitly qualified as the [historical BeeAI protocol](../03-Agents/04-Protocols-MCP-ACP.md#historical-beeai-agent-communication-protocol). See the [ACP technical overview](../03-Agents/04-Protocols-MCP-ACP.md#part-iii-agent-client-protocol-acp), [official v1 docs](https://agentclientprotocol.com/protocol/v1/overview), [v2 Preview announcement](https://agentclientprotocol.com/announcements/acp-v2-preview), and [coding tool comparison](../03-Agents/05-Tool-Implementations.md).

## Adoption and security checklist

1. **Record compatibility per deployment.** Pin the two implementations, their wire revision, the transport or binding, optional capabilities, and the auth setup. Define which legacy peers must work and what should fail rather than silently downgrade. Vendor and registry listings are not evidence that all features interoperate.
2. **Enforce authorization at the receiving service.** For protected HTTP MCP, apply its OAuth profile and check issuer, audience and scope. Do not reuse an MCP access token downstream. For A2A, check the actual caller and tenant on every task operation; a card, task ID, or signature on a card does not grant access. For ACP, agent sign-in does not grant access to the editor's files or terminals.
3. **Restrict what the agent can run or share.** Use only approved local executables and URLs, apply OS restrictions to subprocesses, and isolate workspace and tenant data. Treat tool descriptions, results, files and agent artifacts as untrusted. Require user approval for sensitive disclosures and side effects.
4. **Test failure paths before rollout.** Test denied authorization, unsupported versions or capabilities, cancellation, and a lost response. Reconcile an operation's outcome before retrying anything with side effects. Keep secrets and raw payloads out of logs by default.
5. **Measure the pilot instead of using generic protocol benchmarks.** Separate discovery, auth, server execution and model time. Compare end-to-end tail latency, task completion rates, and cost on equivalent workloads. Keep proposed features out of rollout criteria unless the chosen implementations support them and are explicitly approved for preview use.

Related: [AI agent development](02-AI-Agent-Development.md), [RAG and retrieval](06-RAG-Retrieval-Systems.md), and [AI automation](09-AI-Automation.md).
