# 7 Agent Orchestration Patterns Backed by Research
*[[Based on CS Dojo](references/raw-7-agent-orchestration-patterns-backed-by-research)]*

## The Core Challenge: The Coordination Tax

A prevalent failure mode in agentic engineering is "orchestration by vibe"—intuitively assembling multi-agent hierarchies with elaborate manager-worker personas, team leads, and chatty inter-agent communication channels without empirical justification.

When facing complex tasks, the default instinct is often to add more agents. However, research and production experience demonstrate that scaling agent headcount frequently degrades performance due to the **coordination tax**:
* **Communication Overhead:** Similar to Brooks's Law in human software engineering (*adding manpower to a late software project makes it later*), inter-agent communication consumes substantial token budgets while introducing latency and potential points of failure.
* **Context Rot & Compounding Errors:** Cascading natural language exchanges between agents act like a game of telephone. Misinterpretations at intermediate layers compound exponentially, leading to task drift.
* **The Coupling Trap:** Decomposing sequential, tightly coupled workflows across multiple agents backfires. If Step B strictly depends on the precise state left by Step A, distributing them across separate agents introduces synchronization bottlenecks, conflicting assumptions, and state desynchronization.

To build reliable multi-agent systems, developers must abandon intuitive role-playing hierarchies in favor of research-backed architectural patterns tailored to specific coordination dynamics.

---

## The 7 Research-Backed Orchestration Patterns

```
                                ┌────────────────────────┐
                                │   Task Requirement     │
                                └───────────┬────────────┘
                                            │
        ┌───────────────────┬───────────────┼───────────────┬───────────────────┐
        ▼                   ▼               ▼               ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────┴───────┐   ┌───────────────┐   ┌───────────────┐
│ Subjective /  │   │  Independent  │   │ Deterministic │   │ High-Risk /   │   │  Multi-Hop    │
│ Architecture  │   │   Subsystems  │   │ Search Space  │   │ Complex Code  │   │  Delegation   │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        ▼                   ▼                   ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   Pattern 4   │   │   Pattern 2   │   │   Pattern 3   │   │ Pattern 1 & 5 │   │   Pattern 6   │
│   Council of  │   │  Work Lanes   │   │   Best of N   │   │   Builder +   │   │   Verbatim    │
│    Models     │   │ (Parallelized)│   │  (Speculative)│   │ Verifier / Rev│   │  Delegation   │
└───────────────┘   └───────────────┘   └───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │                   │                   │
        └───────────────────┴───────────────┬───┴───────────────────┴───────────────────┘
                                            ▼
                                ┌───────────────────────┐
                                │       Pattern 7       │
                                │   Composite Pipeline  │
                                └───────────────────────┘
```

---

### 1. Builder and Verifier (Separation of Generation and Verification)

Asking a single agent to generate an artifact and then verify its correctness leads to **confirmation bias** and **context contamination**. An agent that makes a flawed assumption during generation will consistently rationalize that same error during evaluation.

```
┌─────────────────────────────────┐
│     Main / Orchestrator Thread  │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│      Builder Agent              │ ──► Generates Code / Artifact
└────────────────┬────────────────┘
                 │ (Hands artifact to fresh context)
                 ▼
┌─────────────────────────────────┐
│      Verifier Agent             │ ──► Tests / Audits against criteria
│      (Fresh Context Window)     │
└────────────────┬────────────────┘
                 │
                 ├─────────────────────────┐
                 │ [Pass]                  │ [Fail: Issues identified]
                 ▼                         ▼
         [Promote Artifact]        [Feedback Loop to Builder]
```

- **Core Mechanics:**
  - The **Builder** executes generation within its working context.
  - The orchestrator spins up an independent **Verifier** endowed with a clean, isolated context window containing only the verification criteria, specifications, and the resulting artifact.
  - The Verifier runs automated checks, inspects diffs, or performs adversarial critique without the Builder's internal reasoning baggage.
- **Why It Works:** Clean context isolation eliminates confirmation bias, mirroring human peer review.

---

### 2. Work Lanes (Parallel Modular Decomposition)

Adding multiple agents to a single shared workspace or tightly coupled task produces severe race conditions and merge conflicts. However, when work can be cleanly partitioned along clear domain boundaries, parallel execution accelerates throughput without coordination drag.

```
                      ┌────────────────────────┐
                      │   Orchestrator Thread  │
                      └───────────┬────────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          │ (Decompose Task)      │                       │
          ▼                       ▼                       ▼
┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐
│   Lane A: Frontend│   │   Lane B: Backend │   │  Lane C: Docs/CI  │
│  (Isolated Scope) │   │  (Isolated Scope) │   │  (Isolated Scope) │
└─────────┬─────────┘   └─────────┬─────────┘   └─────────┬─────────┘
          │                       │                       │
          └───────────────────────┼───────────────────────┘
                                  │ (Merge & Reconcile)
                                  ▼
                      ┌────────────────────────┐
                      │    Final Synthesis     │
                      └────────────────────────┘
```

- **Core Mechanics:**
  - Tasks are split into mutually exclusive, horizontally independent lanes (e.g., `frontend/`, `backend/`, `docs/`).
  - Each agent is confined to its dedicated sub-directory or package with isolated tool bindings.
  - The lead orchestrator merges the independent outputs and handles integration reconciliation.
- **Actionable Heuristic & Negative Constraint:**
  - **The "Building a House" Rule:** Never apply work lanes to sequential, vertically dependent architectures (e.g., attempting to build the roof while another agent defines the foundation). If Task B requires knowledge of Task A's interfaces, enforce strict serial execution.

---

### 3. Best of N (Speculative Parallel Trajectory Search)

Software engineering tasks frequently suffer from localized dead ends: an agent commits to a suboptimal design or dead-end debugging trajectory and burns tokens fruitlessly attempting to patch broken code.

```
                             ┌────────────────────────┐
                             │   Orchestrator Thread  │
                             └───────────┬────────────┘
                                         │
                 ┌───────────────────────┼───────────────────────┐
                 │ (Spawn Parallel)      │                       │
                 ▼                       ▼                       ▼
       ┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐
       │   Git Worktree 1  │   │   Git Worktree 2  │   │   Git Worktree 3  │
       │     (Worker 1)    │   │     (Worker 2)    │   │     (Worker 3)    │
       └─────────┬─────────┘   └─────────┬─────────┘   └─────────┬─────────┘
                 │                       │                       │
                 ▼                       ▼                       ▼
       ┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐
       │ Deterministic Eval│   │ Deterministic Eval│   │ Deterministic Eval│
       │ (Tests / Lint / CI│   │ (Tests / Lint / CI│   │ (Tests / Lint / CI│
       └─────────┬─────────┘   └─────────┬─────────┘   └─────────┬─────────┘
                 │ [Failed]              │ [Passed: 100%]        │ [Failed]
                 ▼                       ▼                       ▼
             [Discard]              ┌─────────┐              [Discard]
                                    │ WINNER  │
                                    └─────────┘
```

- **Core Mechanics:**
  - Instead of standard serial "try, fail, revert, try again" loops, the orchestrator dispatches $N$ parallel workers into isolated environments (e.g., isolated Git worktrees).
  - Each worker independently attempts to solve the problem using diverse prompting trajectories or non-zero temperatures.
  - Solutions are evaluated against deterministic test suites, unit tests, or compiler checks. The first or highest-scoring solution that passes all tests is committed; all other workspaces are pruned.
- **Prerequisite:**
  - This pattern requires an objective, deterministic evaluation oracle (e.g., unit test suite, chess engine, compiler). Without an automated harness, identifying the superior trajectory requires expensive human or LLM-as-a-judge deliberation.

---

### 4. Council of Models (Heterogeneous Blind Deliberation & Voting)

When solving ambiguous, subjective, or high-level architectural problems (e.g., database schema design, system architecture, API ergonomics, or visual design), deterministic test suites do not exist. Homogeneous models from the same provider often share identical systemic blind spots and training biases.

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Proposal Phase (Diverse Model Families)                  │
│    - Model A (Claude Opus): Proposes Architecture Alpha     │
│    - Model B (Gemini Ultra/Argon): Proposes Beta            │
│    - Model C (GPT-4o/Neo): Proposes Gamma                   │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. Blind Peer Review & Voting (Anonymized)                  │
│    - Authorship stripped: Alpha, Beta, Gamma                │
│    - Models critique tradeoffs and rank proposals           │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. Multi-Round Synthesis                                    │
│    - Incorporate winning elements into composite design     │
└─────────────────────────────────────────────────────────────┘
```

- **Core Mechanics:**
  - **Multi-Family Ensembling:** Solicit independent proposals from frontier models belonging to different model families (e.g., Anthropic, Google, OpenAI).
  - **Anonymized Blind Peer Review:** Proposals are stripped of model attribution and submitted to each participating model for evaluation and ranking. Removing provider branding prevents sycophancy and self-preference bias.
  - **Iterative Synthesis:** The orchestrator synthesizes the top-voted traits across proposals into an optimized master architecture over 1–2 iterative rounds.

---

### 5. Team of Reviewers (Faceted Specialization)

Broad code review prompts (e.g., *"Review this PR for all potential issues"*) yield shallow, generic audits. AI models, like human developers, suffer from cognitive dilution when tasked with auditing multiple orthogonal dimensions simultaneously.

```
                             ┌────────────────────────┐
                             │ Completed Code / PR    │
                             └───────────┬────────────┘
                                         │
                 ┌───────────────────────┼───────────────────────┐
                 │                       │                       │
                 ▼                       ▼                       ▼
       ┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐
       │ Reviewer 1:       │   │ Reviewer 2:       │   │ Reviewer 3:       │
       │ Security & Auth   │   │ Edge Cases & Bugs │   │ Simplicity / Arch │
       └─────────┬─────────┘   └─────────┬─────────┘   └─────────┬─────────┘
                 │                       │                       │
                 └───────────────────────┼───────────────────────┘
                                         │
                                         ▼
                             ┌────────────────────────┐
                             │ Synthesis Coordinator  │
                             │ (Deduplicate & Action) │
                             └────────────────────────┘
```

- **Empirical Research Foundation:**
  - Grounded in empirical software engineering research (originating in classic 1995 software inspection studies and confirmed in modern LLM evaluations): human and synthetic inspectors discover significantly more critical bugs when each reviewer is assigned an exclusive, specialized perspective rather than a generic inspection mandate.
- **Core Mechanics:**
  - Deploy a panel of specialized reviewer sub-agents, each constrained to a single audit facet:
    1. **Security & Vulnerability:** Injections, privilege escalation, secret leakage.
    2. **Edge Cases & Invariants:** Boundary values, nil pointers, concurrency races.
    3. **Code Simplicity & Maintainability:** Dead code, cyclomatic complexity, antipatterns.
    4. **UX / API Consistency:** Surface ergonomics, contract compliance.
  - Outputs are collected as structured defect manifests and fed back to the builder for targeted remediation.

---

### 6. Verbatim Delegation (Eliminating the "Middle-Manager" Distortion)

In hierarchical multi-agent setups, a lead coordinator often receives instructions from a human and attempts to summarize, rephrase, or interpret those directives before delegating them to worker agents.

- **The Failure Mode (Middle-Manager Drift):**
  - Summarization strips critical nuance, developer constraints, negative criteria, and edge-case caveats. By the time a worker agent acts, the delegated prompt has drifted significantly from the user's intent.
- **The Solution (Verbatim Forwarding):**
  - The manager agent must pass the user's raw prompt, specifications, and audio transcriptions **verbatim** to worker agents:
    ```markdown
    User Prompt: "Refactor the authentication handler to use Argon2id. Do NOT touch the existing session table schema under any circumstances."

    ❌ Suboptimal (Paraphrased by Coordinator):
    "Worker, update our auth handler with modern hashing algorithms."

    ✅ Optimal (Verbatim Delegation):
    "Worker, you are assigned the auth module. The primary operator issued the following exact directive:
    >>>
    Refactor the authentication handler to use Argon2id. Do NOT touch the existing session table schema under any circumstances.
    <<<
    Execute strictly according to these verbatim bounds."
    ```
- **Trade-off:** Minimal token increase in exchange for eliminating multi-hop semantic drift.

---

### 7. The Composite Pipeline (End-to-End Orchestration Architecture)

The individual patterns can be composed into a comprehensive end-to-end development lifecycle that matches the rigors of production software engineering.

```
Phase 1: Architecture & Design
  │   └── Pattern 4: Council of Models (Cross-family blind deliberation)
  ▼
Phase 2: Scoping & Delegation
  │   └── Pattern 6: Verbatim Delegation (Direct transmission of constraints)
  ▼
Phase 3: Execution & Implementation
  │   ├── Pattern 2: Work Lanes (Parallelization for modular subsystems)
  │   ├── Pattern 3: Best of N (Speculative search for hard algorithmic bottlenecks)
  │   └── Pattern 1: Builder + Verifier (Continuous turn-by-turn verification)
  ▼
Phase 4: Pre-Release Quality Assurance
  │   └── Pattern 5: Team of Reviewers (Faceted security, edge-case, and simplicity audit)
  ▼
Final Ship / Merge
```

### Empirical Proof of Concept: Zero-Dependency C++ Simulation Engine
To test the limits of this composite orchestration architecture, CS Dojo applied it to develop a complete, zero-dependency 3D physics and wave simulation engine from scratch in pure C++ (modeling rigid-body collisions, optical ray mechanics, and physically simulated acoustic wave propagation):
* **Token Budget:** $\approx 6\text{ billion}$ tokens consumed.
* **Output Volume:** $\approx 80,000$ lines of production C++ code built over 1 week.
* **Takeaway:** Autonomous execution over multi-million token budgets is viable only when structured pipelines prevent the coordination tax from derailing intermediate workers.

---

## Pattern Selection Matrix & Orchestration Heuristics

| Orchestration Pattern | Primary Domain | Evaluation Oracle | Context Management | Core Failure Mode Mitigated |
| :--- | :--- | :--- | :--- | :--- |
| **1. Builder + Verifier** | Medium coding tasks, single-feature implementations | Automated tests + Verifier agent | Fresh, isolated context for Verifier | Confirmation bias & self-rationalization |
| **2. Work Lanes** | Modular, decoupled multi-file features | Static analysis & build integration | Isolated sub-directory / module scopes | Workspace merge conflicts & context bloat |
| **3. Best of N** | Hard algorithmic tasks, complex debugging | Strict deterministic suite (unit tests, CI) | Parallel isolated Git worktrees | Premature commitment to dead-end paths |
| **4. Council of Models** | System architecture, API design, aesthetic choices | Cross-model blind peer voting | Multi-family ensembling (Claude, Gemini, GPT) | Monolithic training biases & shared blind spots |
| **5. Team of Reviewers** | Comprehensive code audits, PR reviews | Facet-specific checklists | Parallel single-focus sub-agents | Cognitive dilution & superficial audits |
| **6. Verbatim Delegation** | Hierarchical / multi-tier agent workflows | User prompt validation | Exact quote forwarding (zero paraphrasing) | Middle-manager telephone game & semantic drift |
| **7. Composite Pipeline** | Greenfield software systems, large codebases | Tiered oracles (Evals $\to$ Reviewers) | Staged lifecycles across development phases | Coordination tax & compounding failure rates |

---

## Best Practices Checklist

- [ ] **Default to Simplicity:** For small, well-scoped tasks, use a single thread. Only introduce multi-agent orchestration when the problem demands parallel exploration, faceted review, or strict verification boundaries.
- [ ] **Enforce Fresh-Context Verification:** Never allow an agent to verify its own complex output within the same context window; spin up an independent verifier with a clean slate.
- [ ] **Respect Sequential Coupling:** Do not split tasks into parallel work lanes unless module boundaries are strictly orthogonal. Serial dependencies must run sequentially.
- [ ] **Pair Best of N with Deterministic Oracles:** Reserve speculative Best of N search for tasks backed by comprehensive unit tests or compiler feedback.
- [ ] **Anonymize Model Deliberation:** Strip model attribution tags when conducting multi-model design reviews to ensure objective peer evaluation.
- [ ] **Constrain Reviewer Scope:** Require reviewer agents to audit exactly one facet (e.g., security or simplicity) to maximize defect detection density.
- [ ] **Forward Prompts Verbatim:** Prevent coordinator agents from summarizing human instructions; mandate raw verbatim quoting to downstream worker agents.
