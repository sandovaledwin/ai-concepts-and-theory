# LLM Cost Optimization: 5 Levers That Cut API Spend 70-85%
*[[Based on Morph's Guide](references/raw-llm-cost-optimization)]*

## Introduction

LLM API pricing follows a straightforward billing model:
$$\text{Cost} = (\text{Input Tokens} \times \text{Input Price}) + (\text{Output Tokens} \times \text{Output Price})$$

However, autonomous AI agents cause API expenses to compound quadratically rather than scale linearly. Unlike single-turn completions, an agent executes dozens to hundreds of tool calls per task, re-transmitting its entire accumulated conversational history and system prompt on every turn. 

For instance, in a 30-turn session, 100 wasted tokens introduced in Turn 1 are billed 30 times (3,000 redundant tokens). A 2,000-token system prompt sent across a 200-call session consumes 400,000 input tokens solely on static instructions. A single unoptimized coding agent session on Claude Opus 4.6 ($5/M input, $25/M output) averaging 20k tokens per call easily exceeds $20–$30 per task. Across a team running 50 sessions daily, baseline API spend quickly reaches $10,000+ per month.

Drastic cost reduction does not require degrading model capability. By stacking five independent, complementary optimization levers—**Model Routing**, **Context Compaction**, **Prompt Optimization**, **Prompt Caching**, and **Batching**—teams can achieve **70–85% (and up to 90%+) compound cost savings** while preserving output quality.

---

## Main Points

### 1. Dynamic Model Routing (40–70% Savings)

A primary driver of unnecessary spend is routing every request to a frontier model by default. In coding agents, 60–80% of operations are routine (e.g., formatting JSON, variable renaming, simple edits, boilerplate test scaffolding). These tasks execute with identical quality on budget models like Claude Haiku 4.5 ($1.00/M input) as on Claude Opus 4.6 ($5.00/M input).

```
                      ┌─────────────────────────┐
                      │    Incoming Prompt      │
                      └────────────┬────────────┘
                                   │
                      ┌────────────▼────────────┐
                      │   Model Router (<430ms) │
                      │      ($0.001/call)      │
                      └────────────┬────────────┘
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         │ (Easy: 60-70%)          │ (Medium: 20%)           │ (Hard: 10%)
┌────────▼────────┐       ┌────────▼────────┐       ┌────────▼────────┐
│ Claude Haiku    │       │ Claude Sonnet   │       │ Claude Opus     │
│ ($1.00/M Input) │       │ ($3.00/M Input) │       │ ($5.00/M Input) │
└─────────────────┘       └─────────────────┘       └─────────────────┘
```

* **Classification Mechanism:** A dedicated router (e.g., Morph Router, trained on coding prompts) analyzes prompt difficulty and ambiguity before dispatching the request. Classifying a turn costs ~$0.001 with ~430ms latency overhead.
* **Difficulty & Ambiguity Routing Grid:**
  * **Easy** (formatting, boilerplate, simple lookups): Routed to Haiku ($1/M input).
  * **Medium** (feature implementation, multi-file edits): Routed to Sonnet ($3/M input).
  * **Hard** (system architecture, complex debugging, cross-module refactors): Routed to Opus ($5/M input).
  * **Needs Info / Clarifications**: Routed to Sonnet or Haiku to query the user before engaging expensive reasoning models.
* **Multi-Agent Role Routing:** Assign frontier models to strategic planner roles while delegating execution and tool-calling loops to budget models. In benchmarks across 40 real application builds (14M tokens), running executor agents on Haiku 4.5 instead of Opus 4.8 cut costs by 57% with zero impact on task completion quality.

### 2. Context Compaction via Verbatim Deletion (50–70% Token Volume Reduction)

Agent context accumulates rapidly as tool outputs, compiler logs, and intermediate reasoning traces expand history to 150k–300k+ tokens. Re-sending unpruned context compounds costs on every single turn.

| Dimension | Traditional Summarization | Verbatim Context Compaction |
| :--- | :--- | :--- |
| **Method** | LLM paraphrasing & prose generation | Algorithmic deletion of low-signal tokens |
| **Integrity** | Prone to semantic loss and drift | Character-for-character exact preservation |
| **Hallucination Rate** | >0% (invented details, corrupted numbers) | **0.0%** (zero rewriting) |
| **Critical Tokens** | Generalizes paths (e.g., "a config file") | Preserves exact paths, error codes, and signatures |
| **Performance** | High latency, recursive model calls | High throughput (~33,000 tokens/sec, <3s latency) |

* **Proactive vs. Reactive Compaction:** Most harnesses defer compaction until hitting context window limits (auto-compact cliffs). By that time, dozens of turns have already paid full price for bloated history. Compacting context proactively before *every* API call keeps tokens minimal throughout the lifecycle, magnifying savings across every downstream turn.

### 3. Prompt Optimization for Cost (10–20% Additional Savings)

Because system prompts are prepended to every call, instruction bloat acts as an ongoing operational tax:
$$\text{Recurring Instruction Overhead} = \text{Prompt Length (Tokens)} \times \text{Turns per Session}$$

* **Trim System Prompts to Essentials:** Eliminate negative constraints, redundant personality directives, and rules the model naturally follows by default. Trimming a 2,100-token prompt down to a lean 400-token prompt eliminates 340,000 input tokens across a 200-call session—saving $1.02/session on Sonnet and $1.70/session on Opus.
* **Conditional Few-Shot Injection:** Few-shot examples multiply token usage across all turns. Maintain a zero-shot baseline and dynamically inject targeted examples only when handling complex edge cases or unfamiliar schemas.
* **Enforce Structured Output Formats:** Output tokens cost 3–5× more than input tokens ($25/M vs. $5/M on Opus). Forcing structured outputs (e.g., compact JSON containing `{ file, line, old, new }`) eliminates conversational pleasantries and boilerplate explanations, cutting output tokens by 30–50%.

### 4. Prefix Caching (60–90% Discount on Static Content)

Prompt caching persists pre-computed Key-Value (KV) activations across requests that share identical initial token sequences, bypassing re-computation and unlocking steep discounts.

* **Anthropic Explicit Caching:**
  * Uses explicit cache breakpoints (`cache_control: {"type": "ephemeral"}`) on static system instructions and documentation.
  * **Economics:** The initial call incurs a 1.25× write surcharge; subsequent cache hits receive a **90% discount (0.1× base price)**.
  * *Example:* A 2,000-token system prompt run 200 times on Opus drops from $2.00 to $0.21 (an 89.5% savings on the prefix).
* **OpenAI Implicit Caching:**
  * Automatically detects shared prefixes $\ge 1,024$ tokens (on GPT-5.6+) without write surcharges, billing cache reads at 0.1× input price.
  * Employs a 30-minute rolling TTL; cache affinity can be guided using `prompt_cache_key`.
* **Architectural Trade-Off (Routing vs. Caching):**
  * KV caches are partitioned per model. An aggressive model router that switches between Haiku, Sonnet, and Opus turn-by-turn invalidates model-specific KV caches, sacrificing cache hit rates. High-performance systems balance routing tiers against cache persistence.
* **Application-Level Exact Caching:** Deterministic tasks (e.g., static code analysis, classification, extraction) should be cached in Redis via prompt hashing to eliminate LLM invocation entirely.

### 5. Asynchronous Batch APIs (50% Flat Discount)

Both Anthropic and OpenAI offer dedicated batch processing endpoints that grant a flat 50% discount on both input and output tokens in exchange for a 24-hour turnaround SLA (most jobs complete within 1–4 hours).

* **Eligible Workloads:** Evaluation benchmark suites, synthetic test generation, offline database backfills, nightly regression runs, and large-scale code migration pipelines.
* **Multiplicative Compounding with Caching:**
  Batching stacks with prompt caching. When batch requests share cached prefixes on Anthropic:
  $$\text{Effective Rate} = 0.50 \text{ (Batch)} \times 0.10 \text{ (Cache Read)} = 0.05 \implies \mathbf{95\% \text{ Discount}}$$
  Input cost on Sonnet 4.6 plummets from $3.00/M to $0.15/M.

---

## Stacking the Five Levers: Economic Walkthrough

The compounding power of these techniques is evident when modeled on a typical 200-call agent session (averaging 20k input tokens and 500 output tokens per call):

| Optimization Stage | Per-Session Cost | Turn-Level Savings | Cumulative Savings |
| :--- | :--- | :--- | :--- |
| **0. Baseline (Unoptimized)**<br>All Opus 4.6 ($5/M input, $25/M output), no compaction/caching. | **$22.50** | — | **0%** |
| **1. Model Routing**<br>70% Haiku ($1/M), 20% Sonnet ($3/M), 10% Opus ($5/M). | **$7.00 – $9.00** | 60–69% | **60–69%** |
| **2. + Context Compaction**<br>Verbatim pruning cuts average context from 20k to 8k–10k tokens. | **$3.50 – $5.00** | 45–50% | **78–84%** |
| **3. + Prompt Caching**<br>90% read discount applied to 2k–10k static system/reference prefix. | **$2.50 – $4.00** | 20–30% | **82–89%** |
| **4. + Prompt Optimization & Batching**<br>Lean instructions, structured JSON, and offline batching. | **$2.00 – $3.50** | 15–20% | **84–91%** |

```
$25.00 ──┐ $22.50
         │ (Baseline)
$20.00 ──┤
         │
$15.00 ──┤
         │
$10.00 ──┤
         │       $8.00
$5.00  ──┤       (Routing)       $4.25
         │                   (Compaction)    $3.25
$0.00  ──┴──────────────────────────────── (Caching)   $2.75 (All 5)
```

---

## Conclusion & Implementation Roadmap

To capture maximum savings with minimal engineering friction, deploy the levers in order of operational return on investment:

1. **Phase 1: Model Routing (Day 1 — Highest ROI):** Drop in a router proxy. Routing delivers immediate 40–70% savings without modifying prompt structures, context history, or client logic.
2. **Phase 2: Verbatim Context Compaction (Week 1):** Integrate proactive compaction before LLM calls in multi-turn agents. Preserves 100% factual fidelity (0% hallucination) while halving recurring token payloads.
3. **Phase 3: Prompt Caching (Week 2):** Structure prompts to ensure static content forms an unbroken leading prefix; add provider-specific cache directives (`cache_control`).
4. **Phase 4: Prompt & Output Trimming (Ongoing):** Audit system prompts for instruction redundancy and migrate free-form text generation to structured schema responses.
5. **Phase 5: Offline Batching (Architecture-Dependent):** Decouple latency-tolerant evaluation, backfill, and testing workloads to batch queues for an immediate 50–95% cost reduction.
