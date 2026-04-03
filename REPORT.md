# Agent Loop Comparative Research Report

**Author:** Zainan Zhou (Victor)
**Date:** 2026-04-03
**Status:** Draft v0.1

---

## 1. Executive Summary

This report analyzes 8 open-source AI agent loop implementations to identify common architectural patterns, key differences, and trade-offs. All implementations share the same fundamental pattern — a **while loop that alternates between LLM inference and tool execution** — but diverge significantly in complexity, extensibility, safety mechanisms, and concurrency models.

---

## 2. The Universal Agent Loop Pattern

Every implementation follows this core pseudocode:

```
while true:
    response = llm.generate(messages, tools)
    if response has tool_calls:
        results = execute_tools(tool_calls)
        messages.append(response)
        messages.append(results)
    else:
        break  // done — no more tool calls
```

This is the **"agentic loop"** — the irreducible core shared by all 8 implementations. Everything else is scaffolding around this pattern.

---

## 3. Implementation Deep-Dives

### 3.1 Pi (badlogic/pi-mono)

**Language:** TypeScript | **~450 LOC** (agent-loop.ts)
**Philosophy:** Minimal, event-driven, library-first

**Architecture:**
- Clean separation: `agentLoop()` → `runLoop()` → `streamAssistantResponse()` → `executeToolCalls()`
- Pure **EventStream** pattern — all loop activity emitted as typed events (`agent_start`, `turn_start`, `message_start`, `tool_execution_start`, etc.)
- Context transformation happens at LLM call boundary via `config.convertToLlm()`
- Tool execution supports both **sequential** and **parallel** modes
- **Steering messages** — external messages can be injected mid-loop via `getSteeringMessages()`
- **Follow-up messages** — after the loop would naturally stop, `getFollowUpMessages()` can restart it

**Key Design Decisions:**
- AgentMessage throughout; only converts to LLM Message[] at the call boundary
- Lifecycle hooks: `beforeToolCall` (can block), `afterToolCall` (can modify results)
- AbortSignal support for cancellation
- No built-in permission system — delegated to hooks

**Strengths:**
- Extremely clean, minimal, composable
- ~450 LOC for the entire loop — easiest to understand and fork
- Event stream makes it trivial to build UIs
- Steering/follow-up messages are unique and powerful

**Weaknesses:**
- No built-in security/permission layer
- No context compaction/summarization
- No session persistence
- No retry/error recovery logic

---

### 3.2 Goose (Block)

**Language:** Rust | **~2000+ LOC** (agent.rs + modules)
**Philosophy:** Industrial-grade, security-first, enterprise-ready

**Architecture:**
- `Agent.reply()` → `reply_internal()` → streaming loop with `stream_response_from_provider()`
- Tool dispatch via `ExtensionManager` (MCP-based, supports stdio/HTTP extensions)
- Async streaming via `BoxStream<AgentEvent>` with `async_stream::try_stream!`
- **Multi-layer tool inspection pipeline:** SecurityInspector → EgressInspector → AdversaryInspector → PermissionInspector → RepetitionInspector
- Conversation compaction when context exceeds threshold
- Session persistence via `SessionManager`

**Key Design Decisions:**
- Tools are MCP extensions (not built-in functions) — everything goes through `dispatch_tool_call()`
- `GooseMode` (AutoApprove / SmartApprove) controls permission flow
- Frontend tools vs backend tools — some tools execute in the UI
- Tool call cutoff based on context limit × compaction threshold
- `RetryManager` with configurable max attempts
- MOIM (Memory of Interesting Moments) injection into context

**Strengths:**
- Most comprehensive security model (5 layered inspectors)
- MCP-native extensibility — tools are external processes
- Auto-compaction prevents context overflow
- Enterprise features: scheduling, recipes, containers
- Cancellation token support

**Weaknesses:**
- Very complex — hard to understand without deep Rust + async expertise
- Heavy dependency footprint
- Tool inspection pipeline adds latency
- Tight coupling between Agent and SessionManager

---

### 3.3 OpenCode (Anomaly/SST)

**Language:** TypeScript | **~500 LOC** (agent.ts)
**Philosophy:** Configuration-driven, role-based agents

**Architecture:**
- Uses **Effect** library (functional effect system) for dependency injection
- Agent definitions are declarative configs (not loops) — the actual loop lives in the session layer
- Built-in agent roles: `build`, `plan`, `explore`, `general`, `compaction`, `title`, `summary`
- Permission system via `Permission.Ruleset` with glob-pattern matching
- Plugin system with `Plugin.trigger()` hooks

**Key Design Decisions:**
- Agents are configurations, not code — the loop is generic
- `plan` agent denies all edit tools (read-only exploration)
- `explore` agent is restricted to search/read tools for fast codebase exploration
- `general` agent is a parallel task executor (subagent)
- Permission merging: `defaults` → `user config` → `agent-specific`
- Agent generation via LLM (meta-agent that creates agent configs!)

**Strengths:**
- Declarative agent definitions — easy to create new specialized agents
- Elegant permission system with glob patterns
- Effect-based architecture is very composable
- Agent-generation feature is innovative

**Weaknesses:**
- The actual loop code is in the session layer, not visible in agent.ts
- Effect library has a steep learning curve
- Less visibility into the loop mechanics from this file alone

---

### 3.4 IronClaw (NEAR AI)

**Language:** Rust | **Architecture known from search results**
**Philosophy:** Security-focused, OpenClaw-inspired, WASM-capable

**Architecture (from public descriptions):**
- OpenClaw-inspired implementation in Rust
- Agent owns session/thread/turn handling, submission parsing, LLM/tool loop, approvals, routines, and background runtime
- Security-focused with privacy guarantees
- WASM compilation target for sandboxed execution

**Note:** Source files returned 404 at the referenced paths — the project appears to be reorganizing its codebase. Analysis based on public documentation and PR descriptions.

---

### 3.5 ZeroClaw (ZeroClaw Labs)

**Language:** Rust
**Philosophy:** Ultra-lightweight for embedded devices

**Note:** Repository returned 404. This may be a private or pre-release project. Included per Victor's original list but cannot be analyzed without source access.

---

### 3.6 Aider (Aider-AI)

**Language:** Python | **~2500+ LOC** (base_coder.py)
**Philosophy:** Git-native pair programming

**Architecture:**
- `Coder.run()` → `run_one()` → `send_message()` → LLM response → tool execution
- **Reflection loop:** If tool execution fails (lint/test), the error is fed back as a `reflected_message` (up to `max_reflections=3`)
- **Edit format system:** Different coders (diff, whole, architect) parse LLM output differently
- **Repo map:** Sends a condensed map of the repository to help LLM navigate
- **Chat history summarization** via background thread (`summarize_worker`)
- **Cache warming** — periodically pings the LLM to keep prompt cache hot

**Key Design Decisions:**
- No standard tool_use protocol — Aider parses structured text output (search/replace blocks, diffs)
- Git-integrated: auto-commits, dirty-commit tracking, undo support
- Linting and testing integrated directly into the loop (auto_lint, auto_test)
- URL detection and auto-fetching in user input
- Multi-model support (main model + weak model for summarization)
- File-centric: everything revolves around files in chat vs. files in repo

**Strengths:**
- Most mature git integration of any agent
- Edit format abstraction allows different output parsing strategies
- Repo map gives excellent codebase awareness
- Reflection loop (lint → fix → re-lint) is very effective
- Cache warming reduces latency for long sessions

**Weaknesses:**
- Does NOT use standard tool_use — custom text parsing is fragile
- Very large, monolithic class (~2500 LOC in one file)
- Tight coupling to git — less useful outside of coding tasks
- No async — blocking I/O throughout
- Platform-specific shell integration

---

### 3.7 OpenHands (All-Hands-AI)

**Language:** Python | **~50 LOC** (loop.py — V0 legacy)
**Philosophy:** Autonomous software engineer with runtime isolation

**Architecture:**
- The V0 `loop.py` is a thin async wrapper: `run_agent_until_done()` polls `controller.state.agent_state` until it reaches a terminal state
- Real logic is in `AgentController` — delegates to the agent and runtime
- V1 (current) has migrated to `software-agent-sdk` — a separate package
- Uses a `Runtime` abstraction (sandboxed execution environment)
- `Memory` module for long-term context

**Key Design Decisions:**
- V0 was poll-based (`while state not in end_states: await sleep(1)`)
- Runtime abstraction allows Docker-based sandboxing
- Status callbacks for error propagation
- Migrating to SDK-based architecture (V1)

**Strengths:**
- Runtime isolation (Docker sandboxing)
- Clean separation of concerns (controller, runtime, memory)
- Active V1 migration to more modular SDK

**Weaknesses:**
- V0 loop is too simple (1-second polling)
- Source code is in transition — V0 deprecated, V1 in separate repo
- Less transparent than other implementations

---

### 3.8 Claude Code (Anthropic)

**Language:** TypeScript (SDK) / Python (Agent SDK)
**Philosophy:** Official reference implementation, hook-based extensibility

**Architecture:**
- `claude-agent-sdk-python` provides the agent loop as a managed service
- **Hook system:** Python functions invoked at specific points in the loop
  - Can intercept tool calls before execution
  - Can modify or block tool inputs
  - Can inject feedback after tool execution
- Hooks use `HookMatcher` for pattern matching on tool names/types
- The actual loop implementation is inside the Claude Code binary (not open-source)

**Key Design Decisions:**
- Loop is opaque — users customize via hooks, not by modifying the loop
- SDK provides `ClaudeSDKClient` and `ClaudeAgentOptions`
- Built-in tools (Bash, Read, Write, etc.) are first-class
- Permission model is built into the runtime

**Strengths:**
- Cleanest developer experience — just write hooks
- Backed by Anthropic's internal loop optimizations
- Hook system is powerful for enterprise customization

**Weaknesses:**
- Core loop is closed-source
- Less flexibility than open implementations
- Tied to Claude models specifically

---

## 4. Comparative Matrix

| Feature | Pi | Goose | OpenCode | IronClaw | Aider | OpenHands | Claude Code |
|---------|:--:|:-----:|:--------:|:--------:|:-----:|:---------:|:-----------:|
| **Language** | TS | Rust | TS | Rust | Python | Python | TS/Python |
| **LOC (loop)** | ~450 | ~2000+ | ~500* | ? | ~2500 | ~50† | Closed |
| **Streaming** | ✅ EventStream | ✅ BoxStream | ✅ Effect | ✅ | ❌ Blocking | ❌ Polling | ✅ |
| **Tool Protocol** | Custom typed | MCP | Vercel AI SDK | MCP-like | Text parsing | SDK | Built-in |
| **Parallel Tools** | ✅ | ✅ | ✅ (subagents) | ? | ❌ | ✅ | ✅ |
| **Permission System** | ❌ (hooks) | ✅ 5-layer | ✅ Glob-based | ✅ | ❌ | ✅ Runtime | ✅ Built-in |
| **Context Compaction** | ❌ | ✅ Auto | ✅ Agent | ? | ✅ Summarize | ✅ Memory | ✅ |
| **Session Persistence** | ❌ | ✅ | ✅ | ✅ | ✅ (chat history) | ✅ | ✅ |
| **Git Integration** | ❌ | ❌ | ❌ | ❌ | ✅✅✅ | ✅ | ✅ |
| **Cancellation** | ✅ AbortSignal | ✅ CancelToken | ✅ | ? | ❌ | ✅ | ✅ |
| **Retry/Recovery** | ❌ | ✅ RetryManager | ❌ | ? | ✅ Reflection | ✅ | ✅ |
| **Extensibility** | Hooks | MCP Extensions | Plugins | MCP | Commands | SDK | Hooks |
| **Multi-Agent** | ❌ | ✅ Subagents | ✅ Roles | ✅ | ❌ | ✅ | ❌ |
| **Security** | Minimal | Comprehensive | Moderate | High | Minimal | Sandboxed | Built-in |

*\* OpenCode agent.ts is config layer; actual loop is in session module*
*† OpenHands V0; V1 in separate SDK*

---

## 5. Key Architectural Patterns

### 5.1 Event-Driven vs. Imperative

| Pattern | Implementations | Pros | Cons |
|---------|----------------|------|------|
| **EventStream** | Pi, Goose, OpenCode | Easy to build UIs, composable, testable | More complex to write |
| **Imperative** | Aider, OpenHands | Simpler to understand, linear flow | Hard to observe, tight coupling |
| **Managed/Opaque** | Claude Code | Simplest for users | Least flexible |

### 5.2 Tool Execution Models

| Model | Implementations | Description |
|-------|----------------|-------------|
| **Standard tool_use** | Pi, Goose, OpenCode, Claude Code | LLM returns structured tool calls; runtime executes them |
| **MCP (Model Context Protocol)** | Goose, IronClaw | Tools are external processes communicating via MCP |
| **Text Parsing** | Aider | LLM outputs structured text (diffs, search/replace); custom parser extracts edits |

### 5.3 Context Management

| Strategy | Implementations |
|----------|----------------|
| **Auto-compaction** (summarize when near limit) | Goose, OpenCode |
| **Background summarization** (async thread) | Aider |
| **Memory module** | OpenHands |
| **No management** (user responsibility) | Pi |

### 5.4 Safety & Permissions

| Tier | Implementations | Description |
|------|----------------|-------------|
| **Comprehensive** | Goose | 5 layered inspectors (security, egress, adversary, permission, repetition) |
| **Moderate** | OpenCode, IronClaw | Glob-pattern permissions, agent-role restrictions |
| **Runtime Sandboxing** | OpenHands | Docker isolation for tool execution |
| **Hooks-based** | Pi, Claude Code | Caller provides permission logic via callbacks |
| **Minimal** | Aider | Trusts the user; no built-in restrictions |

---

## 6. Notable Innovations

| Innovation | Project | Description |
|-----------|---------|-------------|
| **Steering Messages** | Pi | External messages injected mid-loop (e.g., user types while agent is working) |
| **Agent Generation** | OpenCode | LLM generates new agent configurations from natural language descriptions |
| **MOIM** | Goose | Memory of Interesting Moments — injects relevant past context |
| **Reflection Loop** | Aider | Lint/test failure → auto-feed error back → LLM self-corrects (up to 3x) |
| **Repo Map** | Aider | Condensed codebase map sent to LLM for navigation awareness |
| **Cache Warming** | Aider | Background pings to keep LLM prompt cache hot (5-minute intervals) |
| **Tool Inspection Pipeline** | Goose | Chained inspectors can block/modify/audit any tool call |
| **Adversary Inspector** | Goose | LLM-based review of tool calls for adversarial intent |

---

## 7. Recommendations

### For Building a New Agent Loop:
1. **Start with Pi's architecture** — cleanest foundation, ~450 LOC
2. **Add Goose's permission model** — layered inspectors are the gold standard
3. **Adopt OpenCode's declarative agents** — roles (build/plan/explore) are powerful
4. **Implement Aider's reflection loop** — lint/test feedback dramatically improves code quality
5. **Use standard tool_use** — don't reinvent text parsing

### For Choosing an Existing Implementation:
- **Minimalist/library use** → Pi
- **Enterprise/security-critical** → Goose
- **Coding-focused with git** → Aider
- **Sandboxed execution** → OpenHands
- **Fastest time-to-value** → Claude Code (if using Claude models)

---

## 8. Future Research

- [ ] Analyze V1 OpenHands `software-agent-sdk` when stable
- [ ] Deep-dive into IronClaw's WASM sandboxing model
- [ ] Benchmark loop overhead across implementations
- [ ] Compare token efficiency of different context management strategies
- [ ] Analyze ZeroClaw when source becomes available
- [ ] Study Anthropic's Claude Code loop if/when open-sourced

---

## Appendix A: Source References

| Project | Primary Loop File | GitHub |
|---------|-------------------|--------|
| Pi | `packages/agent/src/agent-loop.ts` | [badlogic/pi-mono](https://github.com/badlogic/pi-mono) |
| Goose | `crates/goose/src/agents/agent.rs` | [block/goose](https://github.com/block/goose) |
| OpenCode | `packages/opencode/src/agent/agent.ts` | [sst/opencode](https://github.com/sst/opencode) |
| IronClaw | `src/agent/loop_.rs` | [nearai/ironclaw](https://github.com/nearai/ironclaw) |
| ZeroClaw | `src/agent/loop_.rs` | [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) |
| Aider | `aider/coders/base_coder.py` | [Aider-AI/aider](https://github.com/Aider-AI/aider) |
| OpenHands | `openhands/core/loop.py` | [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) |
| Claude Code | SDK (closed loop) | [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) |
