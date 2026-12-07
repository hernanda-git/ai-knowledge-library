# Agent Protocols: MCP, A2A, and ACP

**Last Updated:** December 7, 2026
**Author:** Hermes Agent Knowledge Base

---

## Table of Contents

1. [Overview](#overview)
2. [Part I: Model Context Protocol (MCP)](#part-i-model-context-protocol-mcp)
   - [What is MCP?](#what-is-mcp)
   - [Historical Context and Motivation](#historical-context-and-motivation)
   - [Architecture: Host, Client, Server](#architecture-host-client-server)
   - [Transport Layer](#transport-layer)
   - [Protocol Primitives](#protocol-primitives)
   - [How MCP Enables LLM-External System Interaction](#how-mcp-enables-llm-external-system-interaction)
   - [Comparison to Function Calling](#comparison-to-function-calling)
   - [Security Considerations](#security-considerations)
   - [Real-World Usage](#real-world-usage)
3. [Part II: Agent2Agent (A2A)](#part-ii-agent2agent-a2a)
4. [Part III: Agent Client Protocol (ACP)](#part-iii-agent-client-protocol-acp)
5. [Historical: BeeAI Agent Communication Protocol](#historical-beeai-agent-communication-protocol)
6. [Choosing and Adopting a Protocol](#choosing-and-adopting-a-protocol)
7. [Implementation Notes](#implementation-notes)
8. [References and Further Reading](#references-and-further-reading)

---

## Overview

Choose by what crosses the boundary, not by whether both programs call themselves agents:

| Boundary | Protocol | Adoption baseline |
|----------|----------|-------------------|
| Host application or agent → external tools and context | Model Context Protocol (MCP) | `2026-07-28` |
| Client → independent agent that owns execution of delegated work | Agent2Agent (A2A) | `1.0.0` spec (`1.0` on the wire) |
| Editor or other interactive client → coding agent | Agent Client Protocol (ACP) | Stable v1; v2 in Preview |
| Existing IBM/BeeAI agent messaging integration | Agent Communication Protocol (also ACP) | Archived August 2025; migrate to A2A |

An editor can drive an agent over ACP, that agent can use MCP tools, and a coordinator can use A2A to delegate independent work. The protocols are complementary; identities and permissions are not interchangeable across them.

---

## Part I: Model Context Protocol (MCP)

### What is MCP?

The **Model Context Protocol (MCP)** is an open-standard, client-server protocol developed by Anthropic that provides a standardized interface for LLMs to interact with external systems — databases, file systems, APIs, search engines, code repositories, and any other tool or data source. It was first announced in November 2024 and released as an open specification and reference implementation.

MCP solves a fundamental problem in the LLM ecosystem: every integration between an LLM and an external system has historically been a bespoke, one-off implementation. Before MCP, connecting an LLM to a GitHub repository required custom code — and connecting the same LLM to a database required entirely different custom code. This created a fragmented landscape where each integration was brittle, non-portable, and costly to maintain.

MCP addresses this by introducing a **universal protocol layer** analogous to how USB standardized peripheral connections for computers. Just as USB allows any compliant device (keyboard, mouse, storage) to connect to any compliant host (laptop, desktop, tablet) through a standard interface, MCP allows any LLM application (the "host") to connect to any tool or data source (the "server") through a standard protocol.

**Key characteristics of MCP:**

- **Open standard:** The specification, SDKs, and reference implementations are publicly available under permissive licenses.
- **Standard transports:** stdio for local subprocesses and Streamable HTTP for independently deployed servers.
- **Provider-neutral:** Designed to work with any LLM provider, not just Anthropic's Claude.
- **Request/response:** Requests are self-contained; clients can opt into change notifications or supply input on a later round trip.
- **Extensible:** The primitive set (tools, resources, prompts) can be extended as the ecosystem evolves.

### Historical Context and Motivation

MCP emerged from a specific pain point at Anthropic. As Claude gained capabilities and users began integrating it into their workflows, Anthropic observed that each integration required a custom adapter layer. This was unsustainable for three reasons:

1. **Duplication of effort:** Every MCP-like capability (database access, file operations, API calls) was being reimplemented by every integrator.
2. **Fragmentation:** No standard way for tools to declare their capabilities or for models to discover what's available.
3. **Context window pressure:** Without a structured protocol, tool descriptions and invocation patterns consumed precious context tokens with inconsistent formatting.

The protocol was designed to be **universal** — not tied to any specific LLM or provider. While Anthropic developed it, the specification is vendor-neutral and can be implemented by any model provider. This is a deliberate architectural choice: the protocol sits between the application layer and the tool layer, not inside any particular model.

### Architecture: Host, Client, Server

MCP uses a three-tier architecture with clearly defined roles:

```
+----------------------------------+
|         HOST APPLICATION         |
|  (Claude Desktop, IDE, CLI,      |
|   custom application)            |
|                                  |
|  +----------------------------+  |
|  |        MCP CLIENT         |  |
|  |  (embedded in host)       |  |
|  +----------+----------------+  |
+-------------|-------------------+
              |  MCP Protocol
              |  (JSON-RPC over stdio/HTTP)
              |
+-------------|-------------------+
|  +----------+----------------+  |
|  |        MCP SERVER         |  |
|  |  (adapter for a tool or   |  |
|  |   data source)            |  |
|  +----------------------------+  |
|                                  |
|  +----------------------------+  |
|  |   EXTERNAL SYSTEM          |  |
|  |  (database, API, files,    |  |
|  |   search engine, etc.)     |  |
|  +----------------------------+  |
+----------------------------------+
```

#### Host

The **host** is the application or environment where the LLM operates and the user interacts. It is the top-level orchestrator that:

- Manages the lifecycle of MCP client connections
- Handles user authentication and authorization
- Controls which servers are available to the LLM
- Processes the LLM's decisions about which tools to invoke
- Presents results back to the user

Examples of hosts include:
- **Claude Desktop** — Anthropic's desktop application
- **IDE plugins** — VS Code extension, JetBrains plugin, etc.
- **CLI tools** — Command-line interfaces that wrap LLM interactions
- **Custom applications** — Any application that embeds an LLM

The host is responsible for **security policy enforcement**. It decides which MCP servers a given LLM session can access, under what conditions, and with what permissions.

#### Client

The **client** is a protocol-level component embedded within the host application. It establishes and manages a 1:1 connection with an MCP server. The client:

- Initiates the connection using the configured transport
- Selects a compatible date-based revision and includes version and capabilities as request metadata
- Sends requests on behalf of the LLM (tool calls, resource reads, prompt retrievals)
- Receives responses and optional notifications from the server
- Handles transport failures and protocol errors independently of application state

**Important architectural note:** The MCP client is not the LLM itself. The client is a protocol adapter within the host application that translates between the LLM's decisions and the MCP protocol messages. The LLM operates at a higher level — it decides which tool to call based on descriptions provided through the protocol, but the actual protocol negotiation and message formatting is handled by the client.

A single host may run multiple clients simultaneously, each connected to a different server. For example, Claude Desktop might maintain concurrent connections to a filesystem server, a database server, and a GitHub server.

#### Server

The **server** is a lightweight adapter that exposes a specific tool, data source, or service through the MCP protocol. Each server:

- Implements the MCP protocol specification
- Advertises supported versions and capabilities through `server/discover`
- Handles incoming requests from the client
- Communicates with the underlying external system
- Can deliver change notifications to opted-in clients

A server can wrap one underlying service or expose a related set of capabilities, such as tools for Git operations and resources for repository context.

Servers can run locally (started as subprocesses by the host) or remotely (accessed over the network). The server is stateless with respect to protocol state — each request contains enough information to be processed independently.

#### Versioning and Compatibility

`2026-07-28` removes `initialize`, `notifications/initialized`, and `Mcp-Session-Id`. Requests carry `io.modelcontextprotocol/protocolVersion` and advertise `io.modelcontextprotocol/clientCapabilities` in `params._meta`; including `io.modelcontextprotocol/clientInfo` is recommended. An open connection is not a conversation. Reference any cross-request application state through an explicit server-minted handle and authorize its use on every request.

Servers must implement `server/discover` to advertise supported versions, capabilities, and identity. Clients can call it up front or invoke a known method directly. `UnsupportedProtocolVersionError` (`-32022`) lists supported versions: select a mutually supported revision or surface an actionable error. `2025-11-25` and older used the handshake. For mixed deployments, use the [transport-specific compatibility rules](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning#backward-compatibility-with-initialization-based-versions), not a downgrade on authentication failures.

### Transport Layer

MCP defines two primary transport mechanisms, plus extensibility for custom transports.

#### 1. Stdio Transport (Standard Input/Output)

The **stdio transport** is used for local, subprocess-based communication between a host and a server running on the same machine.

**How it works:**
- The host launches the MCP server as a child process
- The host writes JSON-RPC messages to the server's stdin
- The server writes JSON-RPC responses to its stdout
- The server writes log/debug information to stderr (which the host can capture separately)
- The host monitors the child process for termination

**Characteristics:**
- Stdio needs no network listener, but it does not sandbox a subprocess, which may still inherit host privileges and make network calls.
- Use a reviewed executable and restrict its OS privileges, environment, and workspace access.

**Use cases:**
- Desktop applications connecting to local tools (file system, local database, local services)
- Development tools (IDE plugins connecting to code analyzers, linters, local git)
- CLI-based LLM workflows where all tools run on the local machine

Host configuration is product-specific. See the [coding tool comparison](05-Tool-Implementations.md#5-acp--mcp--tool-integration-comparison).

#### 2. Streamable HTTP

Send one JSON-RPC request per POST to a single MCP endpoint. Clients accept both JSON and Server-Sent Events (SSE); an SSE response can carry request-scoped progress and the final response. Send `MCP-Protocol-Version` matching body metadata, `Mcp-Method` for all requests and `Mcp-Name` for `tools/call`, `resources/read`, and `prompts/get`. The server checks these against the request body. Routing metadata is not authorization.

There is no GET stream or resume via `Last-Event-ID` in `2026-07-28`. If the response drops, reconcile possible side effects before reissuing a mutation; any reissued request has a new JSON-RPC ID. Opt into change notifications through a separate `subscriptions/listen` POST response stream. Its subscription ID correlates events, not identity.

#### 3. Legacy and Custom Transports

The old HTTP+SSE transport used separate event and POST endpoints. Streamable HTTP replaced it in `2025-03-26`; HTTP+SSE is formally deprecated in `2026-07-28`. Keep it only for required legacy peers. **SSE as a response format within Streamable HTTP is not deprecated.** HTTP/2 is an HTTP version, not an additional MCP transport, and WebSocket is not a standard MCP transport.

The official [feature lifecycle](https://modelcontextprotocol.io/community/feature-lifecycle) distinguishes Active, Deprecated, and Removed features. The default minimum deprecation window is twelve months, not a promise to remove a feature on a given date. Track the deprecated-feature registry separately from an SDK's support policy.

#### Message Format

All MCP messages use **JSON-RPC 2.0** as the wire format. This is a lightweight, well-established RPC protocol that uses JSON for data serialization. The protocol defines three types of messages:

- **Requests** — Client sends to server, expects a response (e.g., `tools/call`, `resources/read`)
- **Responses** — Server replies to a request (success with result, or error)
- **Notifications** — One-way messages such as `notifications/progress` or `notifications/tools/list_changed`.

**Example JSON-RPC body (`2026-07-28` tool call):**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "get_opening_hours",
    "arguments": {"branch": "central"},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {"name": "library-host", "version": "1.0"}
    }
  }
}
```

**Example JSON-RPC response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "complete",
    "content": [
      {
        "type": "text",
        "text": "Central branch: 09:00–18:00"
      }
    ],
    "isError": false
  }
}
```

#### Multi Round-Trip Requests and Extensions

When more input is needed, the server returns `resultType: "input_required"` with `inputRequests` instead of initiating an independent RPC. If policy and capabilities allow, the client obtains the input (for example, by elicitation) and resends the original parameters plus `inputResponses` and any supplied `requestState`, under a new JSON-RPC ID. Normal terminal results use `resultType: "complete"`; treat results from older peers that omit the field as complete. A tool result with `isError: true` is distinct from a JSON-RPC error.

Both peers must advertise support for an [optional extension](https://modelcontextprotocol.io/extensions/overview). Experimental core Tasks moved to `io.modelcontextprotocol/tasks`: use `tasks/get` for polling and `tasks/update` for input, not the former `tasks/result` or `tasks/list`. Roots, Sampling and Logging are deprecated, not removed. New implementations should use explicit file inputs or server config, direct model APIs, and stderr or standard telemetry, respectively.

Review the [changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) for removed `ping`, `logging/setLevel`, and `notifications/roots/list_changed` methods. Where deprecated protocol logging is still in use, `io.modelcontextprotocol/logLevel` opts in per request.

### Protocol Primitives

MCP defines three core primitives that servers can expose: **Tools**, **Resources**, and **Prompts**. These form the building blocks of LLM-external system interaction.

#### 1. Tools

**Tools** are executable operations that the LLM can invoke through the host application. They represent actions the model can take — the "do something" primitive.

**Characteristics:**
- **Model-initiated:** The LLM decides when to call a tool based on its description and parameters
- **User-controlled:** The host obtains consent and can require approval for individual invocations.
- **Stateless protocol:** A tool can still have side effects or refer to application state by an explicit handle.
- **Multiple content blocks:** One result can include text, images, or embedded resources, and may return structured JSON.

**Tool definition structure:**
```json
{
  "name": "read_file",
  "description": "Read the contents of a file at the specified path",
  "inputSchema": {
    "type": "object",
    "properties": {
      "path": {
        "type": "string",
        "description": "Absolute path to the file"
      }
    },
    "required": ["path"]
  }
}
```

**Protocol methods for tools:**

| Method | Direction | Description |
|--------|-----------|-------------|
| `tools/list` | Client -> Server | List available tools with their schemas |
| `tools/call` | Client -> Server | Execute a specific tool with given arguments |

**Typical tool categories:**
- **File operations:** read, write, edit, list, search files
- **Database operations:** query, insert, update, delete records
- **API integrations:** send messages, create issues, manage resources
- **Code operations:** compile, lint, test, analyze code
- **Web operations:** fetch URL, search, scrape content
- **System operations:** execute commands, manage processes

#### 2. Resources

**Resources** are data sources that can be read by the LLM. They represent the "know something" primitive — structured or unstructured data that provides context.

**Characteristics:**
- **Read-only interface:** Resource contents may change; reading them does not invoke an action.
- **URI-addressed:** Each resource has a unique URI for identification and access
- **Structured or unstructured:** Resources can be text, binary, or structured data (JSON, etc.)
- **MIME-typed:** Resources include content type information for proper handling
- **Subscribable:** Clients can subscribe to resource changes (if the server supports it)

**Resource definition structure:**
```json
{
  "uri": "file:///path/to/document.txt",
  "name": "Project README",
  "description": "The README file for the current project",
  "mimeType": "text/plain"
}
```

**Protocol methods for resources:**

| Method | Direction | Description |
|--------|-----------|-------------|
| `resources/list` | Client -> Server | List available resources |
| `resources/read` | Client -> Server | Read the content of a specific resource |
| `resources/templates/list` | Client -> Server | List URI templates the server supports |

Where supported, use `subscriptions/listen` to opt into resource updates; the old `resources/subscribe` and `resources/unsubscribe` RPCs were removed in `2026-07-28`.

**Resource templates** allow servers to expose dynamic resources with URI patterns:
```
file:///{path}
git:///{repository}/commits/{sha}
postgres:///{database}/tables/{table}/schema
```

This is useful when the set of accessible resources is too large to enumerate (e.g., all files in a filesystem, all rows in a database, all documents in a search index).

#### 3. Prompts

**Prompts** are pre-defined, reusable prompt templates that servers can provide. They represent the "structured interaction" primitive.

**Characteristics:**
- **Template-based:** Prompts can include dynamic arguments that get substituted at retrieval time
- **Multi-message:** A prompt can return multiple `user` and `assistant` messages.
- **Reusable:** Prompts are designed to be used multiple times, possibly by different users
- **Discoverable:** The client can list all available prompts from a server

**Prompt definition structure:**
```json
{
  "name": "code_review",
  "description": "Review code changes for quality and correctness",
  "arguments": [
    {
      "name": "code",
      "description": "The code to review",
      "required": true
    }
  ]
}
```

**Protocol methods for prompts:**

| Method | Direction | Description |
|--------|-----------|-------------|
| `prompts/list` | Client -> Server | List available prompts |
| `prompts/get` | Client -> Server | Get a specific prompt with arguments substituted |

**Use cases for prompts:**
- Domain-specific interaction templates (e.g., "Review this pull request", "Explain this error")
- Pre-configured workflows (e.g., "Debug this issue", "Generate documentation")
- Contextual assistance (e.g., "Help me write a SQL query for this schema")
- Multi-step agent patterns (e.g., "Plan, then execute, then analyze")

#### Primitive Comparison

| Aspect | Tools | Resources | Prompts |
|--------|-------|-----------|---------|
| **Primary action** | Execute | Read | Retrieve |
| **Typical control** | Model (via host) | Application | User (via host UI) |
| **Side effects** | Possible; depends on the tool | Read-only | Template retrieval |
| **Parameters** | Required (input schema) | URI (addressing) | Template arguments |
| **Return type** | Content items | Content + MIME type | Messages |
| **Change notifications** | List changes | List and individual resource changes | List changes |
| **Analogy** | Functions/APIs | Files/Documents | Macros/Templates |

### How MCP Enables LLM-External System Interaction

The interaction flow between an LLM and an external system through MCP follows a structured pattern:

#### Step-by-step flow:

1. **Server Registration:** The host starts one or more MCP servers, each configured with credentials and access permissions for its underlying system.

2. **Capability Discovery:** Use advertised features to decide which catalogs to read. `server/discover`, `tools/list`, `prompts/list`, `resources/list`, `resources/read`, and `resources/templates/list` results carry `ttlMs` and `cacheScope`. Keep private responses out of shared caches and partition private client caches by authorization context. List contents can vary by authorization, not by connection or preceding requests.

3. **Context Building:** The host incorporates the discovered tool/resource/prompt information into the LLM's system prompt or context window. This tells the LLM what capabilities are available and how to use them.

4. **LLM Reasoning:** The LLM processes the user's request, taking into account the available tools and resources. It may decide that invoking a tool would help accomplish the task.

5. **Tool Selection:** The LLM generates a tool call (typically in a structured format like function-calling JSON or XML). The host intercepts this and validates it against the tool's schema.

6. **Consent and Approval:** The host obtains consent and enforces its policy before invocation. Show sensitive reads or writes and relevant arguments for review.

7. **Protocol Invocation:** The MCP client sends a `tools/call` JSON-RPC request to the appropriate server, passing the tool name and arguments.

8. **Server Execution:** The MCP server receives the request, translates it into the native API call or operation on the underlying system, and returns the result.

9. **Result Incorporation:** The MCP client receives the response and feeds it back to the LLM, typically by appending it as a tool result message in the conversation context.

10. **Continuation:** The LLM continues reasoning with the new information, potentially calling more tools or generating the final response.

#### Example Scenario: Database Query

A user asks: *"What were our top 10 products by revenue last quarter?"*

1. The host has an MCP server for PostgreSQL connected
2. The host exposes a narrow `get_top_products` tool with a period and limit rather than arbitrary SQL.
3. The model requests the tool for the user's quarter with a limit of 10.
4. The host shows the scope of the read for approval.
5. The user approves
6. The MCP client sends the request to the postgres server
7. The server executes the query against the database
8. Results are returned to the LLM
9. The LLM processes the results and responds with a natural language answer

The protocol makes the boundary explicit. Restrict access to approved data, give the server a read-only database identity, and audit the authorization decision without recording sensitive inputs or results by default.

### Comparison to Function Calling

MCP is often compared to function calling (also known as tool use, function calling, or tool-augmented generation). While related, they operate at different layers:

| Aspect | Function Calling | Model Context Protocol (MCP) |
|--------|-----------------|------------------------------|
| **Layer** | Model-level capability | Application-level protocol |
| **Scope** | How an LLM declares intent to use a tool | How tools are discovered, described, and invoked |
| **Standardization** | Provider-specific (OpenAI, Anthropic, Google each define their own format) | Protocol-level standard agnostic to model provider |
| **Tool definition** | Defined in the prompt/system message | Defined via `tools/list` and `tools/call` endpoints |
| **Discovery** | Static — tools are enumerated in the prompt | Dynamic — tools can be listed at runtime |
| **Transport** | N/A (within the LLM API call) | External (stdio or network) |
| **Lifecycle** | Model API request | Independent protocol requests, potentially sharing a transport |
| **Security** | API-layer (what the LLM API enforces) | Protocol + host-layer (access control, user confirmation) |
| **Extensibility** | Limited to what the model provider supports | Open — anyone can write an MCP server |

**Key insight:** Function calling and MCP are complementary, not competitive. Function calling is how the LLM expresses "I want to use this tool with these arguments." MCP is how the application infrastructure discovers, describes, and invokes those tools. You could use MCP with any LLM that supports function calling — the MCP client translates between the protocol and the LLM's native tool format.

**Comparison with OpenAI Plugins:** OpenAI's now-deprecated plugins system (from 2023) shared some goals with MCP but was tied to OpenAI's platform. MCP is intentionally provider-agnostic and open. The plugin manifest specification was OpenAI-specific; MCP's primitive definitions and JSON-RPC transport are designed to work with any LLM provider.

### Security Considerations

MCP introduces several security considerations that stem from its architecture of connecting LLMs to external systems:

#### 1. Tool Authorization

MCP servers represent powerful capabilities — file system access, database queries, API calls, code execution. The protocol itself does not enforce authorization; this is the responsibility of the **host application** and the **server implementation**.

**Best practices:**
- Each server should authenticate to its underlying service using secure credentials (API keys, OAuth tokens, service accounts)
- Servers should implement the **principle of least privilege** — only expose the minimum necessary capabilities
- Hosts should make actions visible, allow denial, and ask for explicit approval before side effects or sensitive data disclosure.

#### 2. Data Leakage via Resources

Resources can expose sensitive data to the host and model provider. Check retention and processing terms before sharing.

**Best practices:**
- Restrict resource access to only the data the user is authorized to see
- Consider resource-level access controls (who can list/read which resources)
- Be aware of context window limits — large resources can consume significant context
- Implement PII redaction on sensitive resources before serving them to the LLM

#### 3. Server Isolation

Stdio-transport servers run as local processes. A malicious or compromised server could potentially:
- Access the filesystem beyond its configured boundaries
- Execute arbitrary code
- Leak credentials from environment variables

**Mitigations:**
- Run MCP servers in sandboxed environments (containers, restricted user accounts, seccomp profiles)
- Minimize the inherited environment; inject only the secrets the subprocess needs.
- Apply filesystem-level access controls
- Consider running untrusted servers in separate containers or VMs

#### 4. Prompt Injection

Treat remote prompts, resources, tool descriptions and results as untrusted data, not system instructions. Constrain tools and destinations, enforce policy outside the model, and require review at sensitive boundaries.

#### 5. Remote Server Security

Use TLS for remote connections, validate `Origin` as required by [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http#security--endpoint) and bind local-only HTTP services to loopback. Authenticate callers, validate bodies, enforce tool and resource permissions on the server, and bound request sizes and rates.

For protected HTTP, follow the [MCP authorization profile](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization): use OAuth Protected Resource Metadata for discovery and OAuth 2.1 with PKCE and resource indicators. Accept tokens only for the intended MCP resource and scope. Validate a present authorization-response `iss` against the recorded issuer and reject omission when the issuer advertised support. Prefer Client ID Metadata Documents (CIMD) where supported or use pre-registration; Dynamic Client Registration (DCR) is deprecated and kept for compatibility. Key stored client credentials by issuer; do not reuse them after an issuer change.

#### 6. Credential Management

MCP-client authorization is separate from the MCP server's access to downstream APIs. Do not pass the incoming MCP token through. Use separate scoped credentials and secure storage. Do not put secrets in URLs, tool output, metadata or logs. Use local process permissions and environment-supplied credentials for stdio rather than MCP's HTTP OAuth flow.

### Real-World Usage

MCP has seen rapid adoption since its release in late 2024. Below are notable use cases and implementations.

#### Adoption by Tools and Platforms

- The [MCP reference servers](https://github.com/modelcontextprotocol/servers) include educational examples such as Everything, Filesystem, Git, and Time. Older reference implementations for GitHub, PostgreSQL, SQLite, Slack, and Puppeteer are [archived](https://github.com/modelcontextprotocol/servers-archived); choose a maintained integration instead.
- The [MCP Registry](https://registry.modelcontextprotocol.io/) catalogs published servers. A listing is not a security review or proof of compatibility.
- Hosts differ in supported primitives, transports, revisions, extensions and auth. See [coding tool implementations](05-Tool-Implementations.md) and verify the specific releases on both sides.

#### Use Case Categories

**Development and Coding:**
- Automated code review with access to git, linters, and test runners
- Documentation generation from codebase analysis
- Browser-based regression testing through an appropriately scoped automation server
- Database schema exploration and query generation

**Data Analysis:**
- Querying databases through postgres/sqlite servers
- Reading and analyzing files from the filesystem
- Searching documentation and knowledge bases
- Processing data through web APIs

**Operations and DevOps:**
- Kubernetes cluster management
- Cloud resource provisioning via AWS/GCP/Azure servers
- Incident response with monitoring tool integration
- Log analysis through log aggregation services

**Content Creation:**
- Drafting and publishing blog posts or documentation
- Managing content in CMS platforms
- Image generation and manipulation through API servers
- Social media scheduling and posting

**Enterprise Automation:**
- CRM data management
- ERP system queries and updates
- HR system integrations
- Financial data analysis

#### Example: MCP in a Data Analysis Workflow

A practical example of MCP in action:

1. User asks: "Analyze our Q1 sales data and create a visualization"
2. The host connects to a read-only sales query server and a workspace file server.
3. The agent requests aggregated figures and charts them with a local charting tool. A filesystem server can save the chart, but does not execute scripts.
4. The host presents the summary and chart. Posting the chart to a team channel is a separate action; verify its destination and content before sending.

---

## Part II: Agent2Agent (A2A)

Use A2A when independently implemented or operated agents need a common task interface. The remote agent owns execution; the caller does not need access to its memory, prompts, tools or framework. [A2A `1.0.0`](https://a2a-protocol.org/v1.0.0/specification/) was released March 12, 2026 and is the first stable release.

### Discovery, Messages, and Tasks

- An **Agent Card** describes skills, supported interfaces and security requirements. Obtain it from trusted configuration or discovery (for example, `/.well-known/agent-card.json`). Select an interface by binding, version and endpoint. The standard bindings are JSON-RPC, gRPC, and HTTP+JSON/REST; use the method and payload mapping for the selected binding.
- Use **Send Message** with only the needed text, file references or structured data. The server can return a direct `Message`, or a `Task` whose ID tracks state and artifacts. Use **Get Task** to read status and **Cancel Task** to request cancellation; cancellation does not guarantee work was undone.
- Where the Agent Card advertises them, use streaming for status and artifact updates or authenticated push notifications for disconnected processing. On disconnect, check the task or resubscribe when supported. Do not assume the operation must be submitted again.
- A2A does not decide how to split work, resolve disputes, or merge results. A coordinator can request a report from an independent analytics agent, track it, and validate the returned artifact. The skill's meaning, artifact format, and workflow policy remain application contracts.

### Versioning and Trust

Send wire version `1.0` via `A2A-Version` or the binding's service-parameter mapping. An omitted version means `0.3`, not “latest.” `1.0` moves version onto each `supportedInterfaces` entry, uses ProtoJSON-style enum values (such as `TASK_STATE_COMPLETED`), and changes operation names and payloads. For mixed deployments, advertise and test each supported binding/version pair and avoid silently falling back if an application needs `1.0` semantics.

An Agent Card is descriptive metadata, not permission or proof of trust. Verify endpoints against local trust policy and validate signed cards when relied on. Use TLS in production and authenticate using the declared scheme. Authorize tasks, lists, subscriptions, cancellations and artifacts against the caller and tenant; `tenant`, task IDs, and context IDs are not credentials. Use separately scoped credentials for each recipient rather than forwarding the initiating user's bearer token. If using webhooks, restrict callback destinations, verify callers and task IDs, and process duplicates idempotently. Treat agent messages, artifacts and links as untrusted.

## Part III: Agent Client Protocol (ACP)

ACP lets an editor or another interactive client drive a coding agent. Unlike an A2A caller delegating independent work, an ACP client stays involved: it renders updates, plans, diffs and tool activity, and can mediate permission requests or provide workspace facilities. Showing child sessions does not standardize delegation between independent services.

- **Stable baseline:** [ACP v1](https://agentclientprotocol.com/protocol/v1/overview) uses JSON-RPC 2.0 over stdio. The client launches a trusted agent subprocess, uses `initialize` to select the protocol version and exchange capabilities, and creates a session with `session/new`. The client sends `session/prompt` and receives `session/update` notifications. Check capabilities before using optional features.
- **Preview:** [ACP v2](https://agentclientprotocol.com/announcements/acp-v2-preview) moved from Draft to Preview on November 20, 2026. Its `session/prompt` response acknowledges insertion, while state updates report completion. Preview adds background work, baseline subagent sessions, replay completion and prompt retry semantics. Keep v1 support, test v2 as opt-in, and do not assume wire stability. [Streamable HTTP and WebSocket for ACP](https://agentclientprotocol.com/rfds/streamable-http-websocket-transport) are separate proposal work and are not part of v2 Preview.
- **Authentication and execution:** Agents can advertise `authMethods` during initialization, including agent-managed or terminal login. This is not custom remote transport authentication and does not grant filesystem, terminal or MCP access. Enforce client-side workspace permissions and run agents with restricted OS privileges: ACP is not a sandbox, permission requests are advisory for agent-executed actions, and `agentInfo` is self-reported.
- **MCP integration:** A client can supply MCP server configurations at session setup. Allow only approved commands, endpoints and credentials, and check the MCP wire version independently of the ACP version. [MCP-over-ACP](https://agentclientprotocol.com/rfds/mcp-over-acp) is separate proposal work, not baseline v1 behavior.

## Historical: BeeAI Agent Communication Protocol

IBM's BeeAI project used **Agent Communication Protocol (ACP)** for a distinct REST/OpenAPI protocol. Agent Manifests described discoverable agents; runs exchanged multimodal messages with synchronous, asynchronous or streaming output. Await could pause a run for input, and sessions could preserve interaction history. The archive includes a Python SDK, TypeScript client and the original OpenAPI schema.

The project [joined A2A under the Linux Foundation](https://github.com/i-am-bee/acp) in August 2025, and the BeeAI ACP repository was archived that month. Treat its examples as migration or historical material, not a competing active standard or an older version of Agent Client Protocol. This is not a wire upgrade: map manifests to Agent Cards, runs to A2A task or message flows, and reassess tenant and authorization boundaries.

## Choosing and Adopting a Protocol

| Requirement | Start with |
|-------------|------------|
| Reuse a ticket search tool or serve read-only data to multiple hosts | MCP |
| Delegate to an independent specialist and track the result | A2A |
| Show a coding agent's progress and mediate user approval in an editor | Agent Client Protocol v1 |
| Sequence workers sharing one runtime and policy | Native orchestration or function calls; a wire protocol is optional |
| Replace a legacy BeeAI REST integration | Map the contract onto A2A and isolate the legacy interface during cutover |

Pin SDK releases and record each peer's actual wire revision, binding or transport, capabilities and auth mode. Pilot with a read-only operation; test denied access, version and capability mismatches, interruption, cancellation and retry. Before enabling writes, test human approval and outcome reconciliation. Log correlation IDs, versions and policy decisions rather than secrets or full payloads by default. A stable specification or registry listing does not establish conformance, safety or adoption coverage.

## Implementation Notes

### Getting Started with MCP

This read-only tool uses the official [Python SDK v2 API](https://py.sdk.modelcontextprotocol.io/get-started/). Choose a release that supports the `2026-07-28` wire revision; SDK and wire versions are different.

```python
# server.py
from mcp.server import MCPServer

mcp = MCPServer("Unit conversion")


@mcp.tool()
def kilometers_to_miles(kilometers: float) -> float:
    """Convert kilometers to miles."""
    return kilometers / 1.609344


if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

Install the v2 SDK with `python -m pip install "mcp>=2,<3"` in a virtual environment, then run `python server.py`. The default endpoint is `http://127.0.0.1:8000/mcp`. Use the [MCP Inspector](https://github.com/modelcontextprotocol/inspector) or the [companion Python client](03-Agentic-Frameworks.md#model-context-protocol-mcp). Keep unauthenticated development endpoints on loopback. Older Python SDK `FastMCP` and `ClientSession.initialize()` examples are historical SDK or handshake-era examples, not the v2 API or modern wire lifecycle.

### Getting Started with A2A or Agent Client Protocol

For A2A, pick a binding and test one trusted Agent Card and a read-only task from an independent client. See the [A2A migration guide](https://a2a-protocol.org/v1.0.0/whats-new-v1/) if you have `0.3` peers. For ACP, test a verified v1 editor–agent pair for session setup, cancellation, workspace access and approval denial. The [ACP testing guide](https://agentclientprotocol.com/libraries/testing) covers the conformance kit and opt-in v2 checks.

## References and Further Reading

- MCP: [2026-07-28 specification](https://modelcontextprotocol.io/specification/2026-07-28), [release announcement](https://blog.modelcontextprotocol.io/posts/2026-07-28/), [changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog), [deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated).
- A2A: [official specification and current release](https://a2a-protocol.org/latest/specification/), [v1.0.0 release notes](https://github.com/a2aproject/A2A/releases/tag/v1.0.0), [security guidance](https://a2a-protocol.org/v1.0.0/specification/#13-security-considerations).
- Agent Client Protocol: [related protocols](https://agentclientprotocol.com/get-started/related-protocols), [v1 security](https://agentclientprotocol.com/protocol/v1/security), [v1 authentication](https://agentclientprotocol.com/protocol/v1/authentication), [v2 Preview](https://agentclientprotocol.com/announcements/acp-v2-preview).
- Historical BeeAI ACP: [archived project and OpenAPI schema](https://github.com/i-am-bee/acp).

## Cross-References

- [Agent architectures](01-Agent-Architectures.md)
- [Multi-agent communication and orchestration](02-Multi-Agent-Systems.md#communication-patterns)
- [MCP and ACP in coding tools](05-Tool-Implementations.md)
- [Protocol adoption checklist for teams](../13-Top-Demand/03-MCP-ACP-Protocols.md)
- [Agent authentication and identity](../18-Agent-Security-and-Trust/05-Agent-Authentication-and-Identity.md)
- [MCP cloud infrastructure](../48-MCP-Cloud-Infrastructure-Agent-as-a-Service/01-Overview.md)
- [Agent-native orchestration](../31-AI-Workflow-Orchestration-and-Durable-Execution/03-Agent-Native-Orchestration.md)
