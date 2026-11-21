# How We Built Our Multi-Agent Research System
*[[Based on Anthropic's Research](references/raw-multi-agent-research-system)]*

## Introduction

Conducting open-ended research is fundamentally dynamic and path-dependent. Unlike structured tasks where steps can be hardcoded in advance, human researchers continuously pivot, explore tangential connections, and refine their strategies as intermediate findings emerge. Static, one-shot pipelines and traditional Retrieval-Augmented Generation (RAG)—which rely on static vector similarity lookups—fail to resolve complex, ambiguous inquiries.

Anthropic's multi-agent Research system addresses this by treating **search as compression**: distributing exploration across parallel agents operating in isolated context windows, distilling vast quantities of unstructured information, and returning high-signal findings to a lead coordinating agent. Moving beyond single-agent setups scales performance once model intelligence crosses a baseline capability threshold, enabling collective reasoning across decentralized tasks.

---

## Architectural Framework: Orchestrator-Worker Pattern

The production Research architecture relies on an **orchestrator-worker model** augmented by durable external memory and a specialized downstream attribution stage.

```
User Query
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│ LeadResearcher (Orchestrator Agent: Claude Opus 4)          │
│  - Analyzes intent & decomposes research strategy           │
│  - Saves plan to External Memory (survives 200k truncation) │
│  - Synthesizes intermediate findings & evaluates gaps       │
└──────────────┬───────────────────────────────▲──────────────┘
               │                               │
       Spawns Subagents               Returns Distilled
         (3–5 in Parallel)                 Findings
               │                               │
               ▼                               │
┌──────────────────────────────────────────────┴──────────────┐
│ Specialized Subagents (Workers: Claude Sonnet 4)            │
│  - Isolated context windows (prevent cross-contamination)   │
│  - Parallel tool calling (3+ tools per step)                │
│  - Interleaved thinking after each tool execution           │
│  - Direct artifact writes to Filesystem (prevents telephone)│
└─────────────────────────────────────────────────────────────┘
                               │
                       Research Report
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ CitationAgent (Post-Processing Verification)                │
│  - Ingests final synthesis + retrieved source documents     │
│  - Maps every factual claim to exact source locations       │
│  - Verifies attribution prior to client return              │
└─────────────────────────────────────────────────────────────┘
```

### 1. LeadResearcher (Orchestrator)
The lead agent serves as the strategic coordinator. It performs query analysis, defines the breadth and depth of exploration, maintains the high-level plan, and dynamically spawns worker subagents.
* **Context Preservation via External Memory:** If conversation history exceeds the 200,000-token context limit and undergoes compaction or truncation, the lead agent persists its master research plan to an external memory store. When resumed, it retrieves the plan without losing orientation.

### 2. Specialized Subagents (Workers)
Subagents operate as intelligent, parallel information filters. Each subagent is spun up with an isolated context window, explicit task boundaries, and dedicated tool access.
* **Separation of Concerns:** Isolated contexts eliminate cross-agent interference and allow independent exploration trajectories.
* **Interleaved Thinking:** Subagents apply extended thinking between tool calls to analyze raw payloads, detect missing information, and formulate precise follow-up queries.
* **Direct Artifact Writes (Bypassing the "Game of Telephone"):** Rather than passing verbose raw search outputs back through the orchestrator's conversation history—which inflates token consumption and degrades fidelity—subagents write large structured outputs (tables, code, reports) directly to an external filesystem/artifact store and return lightweight reference pointers to the lead agent.

### 3. CitationAgent (Attribution Stage)
To guarantee strict factual grounding, the system decouples content generation from citation mapping. Once the research phase exits, a deterministic verification step passes the synthesis and source documents to a `CitationAgent`. This agent identifies precise source locations for every factual claim, preventing citation hallucinations.

---

## Economics & Scaling Dynamics

Multi-agent performance gains are directly coupled to expanded token budgets and parallel compute capacity.

### Token Scaling Law & Variance Attribution
Empirical evaluation on OpenAI's **BrowseComp** benchmark (evaluating browsing agents on hard-to-find information) demonstrated that three factors account for **95% of performance variance**:
1. **Token Volume (80% of variance):** The sheer volume of tokens spent exploring and analyzing data is the dominant determinant of research quality.
2. **Tool Call Volume & Model Choice (Remaining 15%):** Number of executed tool calls combined with base reasoning capability.

Upgrading model capability functions as a massive efficiency multiplier: upgrading to **Claude Sonnet 4 yielded a larger performance jump than doubling the token budget on Claude Sonnet 3.7**.

### Multi-Agent vs. Single-Agent Evaluation
On Anthropic's internal research evaluation suite, an orchestrator-worker configuration (Claude Opus 4 lead with Claude Sonnet 4 subagents) **outperformed single-agent Claude Opus 4 by 90.2%**.
* *Example (Breadth-First Exploration):* When querying all board members across the S&P 500 Information Technology sector, single agents failed due to slow, sequential tool loops and context saturation. The multi-agent system succeeded by fanning out independent subagents across industry subsectors.

### Cost & Viability Trade-Offs

| Interaction Pattern | Token Consumption Multiple | Optimal Use Cases | Anti-Patterns |
| :--- | :--- | :--- | :--- |
| **Standard Chat** | $1\times$ baseline | Conversational Q&A, drafting, simple transformation | Complex multi-source analysis |
| **Single-Agent Loop** | $\sim 4\times$ chat tokens | Iterative file editing, localized debugging, linear workflows | Broad landscape surveys, high-breadth exploration |
| **Multi-Agent System** | $\sim 15\times$ chat tokens | Open-ended research, deep competitive audits, cross-silo discovery | Shared-state tasks, synchronous coding, low-value queries |

*Economic Viability Rule:* Because multi-agent systems consume $\approx 15\times$ more tokens than conversational interfaces, they must be reserved for high-value tasks where finding non-obvious answers justifies the execution cost. Tasks with tight dependencies or shared-state requirements (e.g., standard software refactoring) remain poorly suited for multi-agent loops due to agent delegation overhead.

---

## Prompt Engineering & Delegation Heuristics

Because multi-agent behavior is governed by prompts, systematic prompt engineering acts as the primary architectural control lever.

### 1. Mental Modeling via Console Simulations
Developers must observe agents step-by-step. Using Anthropic Console simulations with production tools and prompts revealed hidden failure modes: agents continuing searches after obtaining adequate data, using bloated natural-language queries, or choosing suboptimal tools.

### 2. High-Precision Delegation Prompts
Short, vague delegations (e.g., `"research the semiconductor shortage"`) cause severe operational failure: subagents duplicate work, leave blind spots, or explore irrelevant historical eras. Orchestrator prompts must enforce four elements for every delegation:
* **Objective:** Explicit statement of the information required.
* **Output Format:** Schema or structural guidelines for the distilled response.
* **Tool/Source Guidance:** Specific domains, internal MCP servers, or search parameters.
* **Explicit Task Boundaries:** Anti-goals defining what the subagent must *not* investigate.

### 3. Explicit Effort Scaling Rules
Agents fail to gauge appropriate effort without explicit heuristics. System prompts must enforce resource allocation tiers:

```markdown
- Simple Fact-Finding:
  Spawn 1 agent; budget 3–10 tool calls total.
- Direct Entity/Technology Comparisons:
  Spawn 2–4 subagents; budget 10–15 tool calls per subagent.
- Complex / Open-Ended Landscape Research:
  Spawn >10 subagents; divide strictly by mutually exclusive sub-domains.
```

### 4. Tool Ergonomics & Self-Improving Prompt Loops
Agent tool use degrades when tool descriptions are ambiguous—a problem exacerbated by Model Context Protocol (MCP) ecosystems featuring varying integration quality.
* **Heuristics for Tool Selection:** System prompts must instruct models to review the entire tool catalog before invocation, prioritize specialized tools over general search, and match tool scope to intent (e.g., querying internal Slack MCP servers before resorting to the open web).
* **Automated Tool-Testing Agent:** Anthropic deployed Claude 4 agents to test buggy MCP tools, identify failure modes, and rewrite tool docstrings. Optimized tool descriptions resulted in a **40% reduction in task completion time** for subsequent agents.

### 5. Funnel Search Strategy: Wide to Narrow
Untrained agents frequently execute overly specific, multi-clause search queries that return zero results. Prompts should instruct agents to mirror human search heuristics:
1. *Broad Exploration:* Initiate short, high-level queries to map terminology and identify key sources.
2. *Iterative Refinement:* Progressively narrow queries based on initial findings to extract granular data.

### 6. Extended & Interleaved Thinking
* **Extended Thinking (Orchestrator):** Functions as a structured scratchpad for the lead agent to plan subagent headcount, delineate boundaries, and assess source coverage.
* **Interleaved Thinking (Workers):** Run between consecutive tool executions, forcing the subagent to evaluate whether the retrieved data answered the subtask or exposed new knowledge gaps.

### 7. Dual-Layer Parallelization
Sequential searching is the primary driver of agent latency. Introducing parallel execution at two distinct layers reduced total research time by up to **90%**:
1. *Macro-Level:* Orchestrator spawns 3–5 subagents concurrently.
2. *Micro-Level:* Each subagent executes 3+ tool calls in parallel within a single reasoning step.

---

## Evaluation Strategy for Multi-Agent Systems

Evaluating multi-agent systems is fundamentally non-deterministic: given identical inputs, two successful runs may explore entirely different sources, tools, and trajectories.

```
Traditional Deterministic Eval:  Input X ───> Path Y ───> Output Z (Scripted Assertion)
Multi-Agent Outcome Eval:        Input X ──┬──> Path A ──┐
                                           ├──> Path B ──┼──> Evaluated via Rubric Judge
                                           └──> Path C ──┘    (Factual, Source Quality, Tool Efficiency)
```

### 1. Rapid Prototyping with Small-Sample Evals
Do not delay evaluation infrastructure until hundreds of test cases are compiled. Because early prompt and architecture iterations produce large effect sizes (e.g., jumping from 30% to 80% task success), a targeted suite of **~20 representative queries** is sufficient to guide early iteration.

### 2. Unified LLM-as-a-Judge Rubric
Programmatic string assertions cannot evaluate open-ended research reports. Instead, a single LLM-as-a-judge call evaluates the output against a normalized rubric (0.0 to 1.0) and generates a pass/fail determination. A single evaluation prompt evaluating all dimensions outperforms multi-judge pipelines in consistency and human alignment.

| Evaluation Metric | Assessment Focus | Failure Mode Checked |
| :--- | :--- | :--- |
| **Factual Accuracy** | Do synthesized claims match retrieved source text? | Hallucinated facts or unsourced assertions |
| **Citation Accuracy** | Do cited references contain the specific claims made? | Pointer drift and mismatched reference tags |
| **Completeness** | Are all requested query constraints and facets addressed? | Premature termination and omitted sub-questions |
| **Source Quality** | Are primary sources preferred over aggregators? | Over-reliance on SEO farms vs. academic/primary data |
| **Tool Efficiency** | Was the tool selection appropriate and call count bounded? | Runaway loops and redundant search invocations |

### 3. End-State Evaluation for State-Mutating Systems
For workflows where agents alter external environments, validating turn-by-turn paths is counterproductive. Evals must focus on **end-state validation** (verifying that the target environment or document matches the target condition) or evaluate progress at discrete operational checkpoints.

### 4. Human-in-the-Loop Edge Discovery
Automated judges can inherit systemic blind spots. Human testers discovered that early agents consistently selected high-ranking SEO content farms over authoritative, unoptimized academic PDFs and technical blogs. Detecting these subtle biases allows engineering teams to inject explicit source-reputation heuristics into agent prompts.

---

## Production Reliability & Systems Engineering

Building production agent harnesses requires software engineering practices tailored to stateful, non-deterministic execution.

### Stateful Resumption & Checkpointing
Because agents execute multi-step tool loops across extended horizons, unhandled exceptions cannot trigger total restarts.
* **Graceful Failure Propagation:** Tool exceptions (timeouts, rate limits, empty payloads) should be formatted and returned into the agent's context window as tool results, allowing the model's reasoning loop to adapt and retry alternative paths.
* **Durable Execution:** Systems require regular state checkpoints to resume execution from the last valid step rather than burning tokens on a complete re-run.

### High-Level Observability & Tracing
Debugging agent loops requires visibility into cognitive paths without violating privacy:
* Full production tracing must track agent decision trees, tool call graphs, query distributions, and subagent lifecycles.
* Maintain structural observability (latency, error rates, tool transitions) decoupled from the underlying user payload to protect data confidentiality.

### Deployment Orchestration: Rainbow Deploys
Agents running complex tasks may execute for minutes or hours. Deploying updates cannot terminate running containers or disrupt in-flight state webs.
* **Rainbow Deployments:** System updates maintain old and new versions concurrently on Kubernetes, routing new incoming queries to updated agent configurations while permitting existing stateful agents to execute to completion on legacy versions.

### Execution Models: Synchronous vs. Asynchronous Bottlenecks
* **Current Baseline (Synchronous Batching):** Lead agents spawn batches of subagents and wait for all workers to return before synthesizing. While simplifying state coordination, this creates straggler bottlenecks where a single slow search blocks system completion.
* **Target Evolution (Asynchronous Execution):** Transitioning to dynamic event-driven subagents allows the orchestrator to process findings incrementally and spawn new workers on demand, trading increased coordination complexity for maximal throughput.

---

## Best Practices Checklist

- [ ] **Context Isolation:** Spawn subagents with independent context windows; do not pool raw retrieval data into a single monolithic window.
- [ ] **External Memory Guard:** Persist master plans and milestones to external storage to survive 200k+ token context truncations.
- [ ] **Artifact Decoupling:** Have subagents write large structured outputs to an external store, passing concise references back to the orchestrator.
- [ ] **Two-Tier Parallelism:** Enable concurrent subagent execution (3–5 workers) and multi-tool invocation (3+ calls per step).
- [ ] **Dedicated Attribution:** Separate factual research synthesis from citation insertion using a dedicated verification agent.
- [ ] **Prompted Scaling Tiers:** Embed explicit rules for tool call budgets and subagent counts based on task classification.
- [ ] **Tool Catalog Ergonomics:** Optimize tool docstrings systematically using agentic testing to prevent tool selection failures.
- [ ] **Outcome-Based Evals:** Evaluate autonomous loops using unified LLM judges scoring rubrics on final outputs, supplemented by small-sample test suites.
- [ ] **Zero-Downtime Agent Releases:** Employ rainbow deployments to safeguard long-running stateful workflows against mid-execution restarts.
