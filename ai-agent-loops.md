# 4 Types of AI Agent Loops: From Human-Led to Autonomous
*[[Based on IBM Technology](references/raw-4-types-of-ai-agent-loops-from-human-led-to-autonomous)]*

## The Core Challenge
AI agents operate autonomously through closed feedback loops: taking actions in an environment, observing outcomes, and adjusting subsequent behavior until an objective is met. However, autonomy is not an all-or-nothing proposition. In production engineering, deploying an agent requires determining the exact boundaries of human involvement across three critical control points:
1. **Goal Setting & Initiation:** Who defines the objective and triggers execution?
2. **Stopping Condition Judgment:** Who evaluates intermediate progress and decides when the loop has reached completion?
3. **Verification & Review:** Who inspects the final output before changes are committed or promoted?

Failing to calibrate these control points creates severe engineering failure modes: over-relying on humans creates severe scaling bottlenecks and reviewer fatigue, while premature end-to-end autonomy without robust stopping conditions causes runaway execution loops and silent hallucinations. Structuring agent architectures into four distinct loop archetypes—**Interactive**, **Delegated**, **Scheduled**, and **Event-Driven**—provides a practical framework for scaling autonomy safely.

---

## Anatomy of the Foundational Agent Loop
Every agentic loop, regardless of autonomy level, shares the same underlying four-stage state machine:

```
           ┌────────────────────────┐
           │      Set Goal /        │
           │   Receive Directive    │
           └───────────┬────────────┘
                       │
                       ▼
           ┌────────────────────────┐
           │         Action         │◄────────────────┐
           │ (File edit, CLI, tool) │                 │
           └───────────┬────────────┘                 │
                       │                              │
                       ▼                              │
           ┌────────────────────────┐                 │
           │       Observation      │                 │
           │  (Read output, logs)   │                 │
           └───────────┬────────────┘                 │
                       │                              │
                       ▼                              │ (Loop continues)
           ┌────────────────────────┐                 │
           │       Adjustment       │                 │
           │ (Re-plan / synthesize) │                 │
           └───────────┬────────────┘                 │
                       │                              │
                       ▼                              │
              /──────────────────\                    │
             <  Stopping Condition >─── [ Fail / More Work ]
              \──────────────────/
                       │
                       │ [ Pass / Complete ]
                       ▼
           ┌────────────────────────┐
           │      Final Review      │
           └────────────────────────┘
```

The transition between loop archetypes is governed entirely by how the entry trigger, the stopping condition check, and the final review gate are automated.

---

## The 4 Agent Loop Architectures

### 1. The Interactive Loop (Human-in-the-Loop per Turn)
In an Interactive Loop, a human operator sits directly inside the conversational cycle, initiating every task and judging every turn.

```
[ Human: Prompt / Goal ] ──► [ Agent: Action ──► Observe ──► Adjust ]
                                        │
[ Human: Evaluate Output ] ◄────────────┘
         │
         ├──► Done (Exit)
         └──► Not Done ──► [ Human: Next Prompt ] ──► (Repeat)
```

- **Mechanics:** 
  - The human specifies an initial goal via natural language prompting.
  - The agent executes one or more internal steps (e.g., executing a command or editing a code snippet).
  - The agent returns its output to the human, who serves as the stopping condition evaluator.
  - If the task is satisfactory, the loop terminates; if unsatisfactory or incomplete, the human provides corrective guidance and re-triggers the loop.
- **Ideal Use Cases:** 
  - Exploratory research, ambiguous creative tasks, and novel domain problem-solving where no deterministic finish line exists.
- **Trade-offs & Constraints:**
  - *High Cognitive Overhead:* Cannot scale to repetitive workflows; human judgment becomes the system latency bottleneck.

---

### 2. The Delegated Loop (Automated Exit Condition & Post-Hoc Review)
The Delegated Loop decouples the human from step-by-step judgment by pairing the objective with an explicit, machine-verifiable stopping condition.

```
[ Human: Goal + Stopping Condition ]
                 │
                 ▼
     ┌──► [ Agent: Action ]
     │           │
     │           ▼
     │    [ Agent: Observe ]
     │           │
     │           ▼
     │    [ Agent: Adjust ]
     │           │
     │           ▼
     │   /───────────────\
     └──<  AI / Eval Check >─── [ Fail: Continue Loop ]
         \───────────────/
                 │ [ Pass ]
                 ▼
      [ Human: Review Batch/Result ]
```

- **Mechanics:**
  - The human initiates the goal with a concrete boundary (e.g., *"Upgrade outdated dependencies and stop only when the build suite passes with zero test failures"*).
  - After the adjust stage, an automated evaluation check (model-based or deterministic code check) judges whether the stopping condition has been satisfied.
  - The agent iterates autonomously until the check passes.
  - Once complete, the synthesized result is presented to the human for final post-hoc review.
- **Ideal Use Cases:**
  - Refactoring, bug fixes, migration tasks, and scenarios with objective ground truth (e.g., compiler checks, unit test suites, linter output).
- **Trade-offs & Constraints:**
  - Requires well-defined verification criteria; if stopping conditions are poorly specified, agents risk spinning in infinite correction cycles or settling on false positives.

---

### 3. The Scheduled Loop (Time-Triggered Execution)
The Scheduled Loop eliminates human initiation by binding execution to a temporal cadence (e.g., cron trigger or fixed-interval scheduler).

```
[ Clock / Schedule Trigger (e.g., Nightly) ]
                 │
                 ▼
    [ Pre-configured Human Goal ]
                 │
                 ▼
┌───────► [ Agent Execution Loop ]
│                │
│                ▼
│        /───────────────\
└───────<  Stopping Check >─── [ Fail ]
         \───────────────/
                 │ [ Pass ]
                 ▼
      [ Human: Review Result / Adjust Cadence ]
```

- **Mechanics:**
  - A human writes a goal template once (e.g., *"Inspect repository dependencies nightly, identify security patches, and open upgrade branches"*).
  - A system clock triggers the delegated execution loop automatically.
  - The agent completes the task using internal stopping criteria.
  - The human only engages asynchronously to inspect compiled outputs, merge verified artifacts, or tune the scheduling interval when the loop's utility declines.
- **Ideal Use Cases:**
  - Maintenance tasks that degrade or go stale over time: continuous vulnerability patching, data drift monitoring, stale documentation audits, and recurring batch reconciliation.
- **Trade-offs & Constraints:**
  - Susceptible to notification fatigue if the agent runs too frequently without meaningful state changes.

---

### 4. The Event-Driven Loop (Autonomous Execution with Multi-Agent Exception Handling)
The Event-Driven Loop represents the highest degree of autonomy, eliminating both temporal polling and routine human review by reacting dynamically to external stimuli and employing multi-agent peer verification.

```
[ External System Event (e.g., PR Opened, Webhook) ]
                 │
                 ▼
[ Dynamically Tailored Goal Generated from Event Payload ]
                 │
                 ▼
┌───────► [ Primary Agent: Action ──► Observe ──► Adjust ]
│                │
│                ▼
│        /───────────────\
└───────<  Stopping Check >─── [ Fail ]
         \───────────────/
                 │ [ Pass: Loop Complete ]
                 ▼
    [ Reviewer Agent (Fresh Context / Different Model) ]
                 │
                 ├────────────────────────┬────────────────────────┐
                 ▼                        ▼                        ▼
           [ Approved ]             [ Not Done ]              [ Uncertain ]
                 │                        │                        │
                 ▼                        ▼                        ▼
       [ Work Done / Merged ]   [ Restart Agent Loop     [ Escalate to Human:
                                  with Reviewer Notes ]   Exception Review Only ]
```

- **Mechanics:**
  - Triggered by external system events (e.g., GitHub pull request opened, alert fired, customer ticket submitted).
  - The goal is generated dynamically from the payload of the event.
  - The primary agent executes within a delegated loop until its internal stopping check passes.
  - **The Multi-Agent Review Gate:** Instead of routing work directly to a human, a secondary **Reviewer Agent** inspects the completed artifact.
    - *Fresh Context Isolation:* The reviewer starts with a clean context window, preventing confirmation bias or context rot accumulated by the primary agent.
    - *Model Heterogeneity:* Often powered by a different or higher-capacity model optimized for critical evaluation and code review.
  - **Three-Way Branching:**
    1. **Approved:** The task completes automatically (e.g., auto-merging PR, closing ticket).
    2. **Not Done / Defective:** The reviewer generates diagnostic feedback, restarting the primary loop for remediation.
    3. **Uncertain / High Risk:** Escalated to a human operator.
- **The Human Role:** Shifted entirely from primary reviewer to **exception handler**, reviewing only high-entropy boundary cases.
- **Ideal Use Cases:**
  - Production CI/CD automated triage, real-time security remediation, automated PR code review and test generation.

---

## Architectural Comparison Matrix

| Dimension | 1. Interactive Loop | 2. Delegated Loop | 3. Scheduled Loop | 4. Event-Driven Loop |
| :--- | :--- | :--- | :--- | :--- |
| **Initiation Trigger** | Human operator prompt | Human operator prompt | Clock / Cron schedule | External event / Webhook |
| **Goal Definition** | Ad-hoc per turn | Defined once with stopping rule | Static template configured once | Dynamically synthesized from event payload |
| **Stopping Condition** | Human judgment at each turn | Automated AI / test harness check | Automated AI / test harness check | Automated AI / test harness check |
| **Final Verification** | Human operator | Human operator (post-hoc) | Human operator (asynchronous) | Secondary Reviewer Agent (Human on exception) |
| **Human Bottleneck** | Continuous (every step) | Periodic (per completed batch) | Low (asynchronous review) | Minimal (exception escalation only) |
| **Context Hygiene** | High risk of conversational bloat | Scoped to single task run | Scoped to scheduled interval | Strict isolation via dual-agent fresh context |
| **Primary Domain** | Exploratory / fuzzy problems | Deterministic development tasks | Stale / recurring maintenance | Real-time reactive workflows & CI/CD |

---

## Architectural Heuristics & Implementation Guidelines

1. **Match Loop Type to Finish Line Measurability:**
   - If success criteria are fuzzy or subjective, remain in an **Interactive Loop**.
   - Do not transition to a **Delegated Loop** until you can provide a measurable stopping condition (e.g., unit test suite, compiler exit code, or strict JSON schema validator).

2. **Decouple the Producer and the Reviewer:**
   - In autonomous **Event-Driven Loops**, never allow the agent that generated the work to conduct the final sign-off.
   - Deploy an independent **Reviewer Agent** operating with an empty context window. An agent evaluating its own reasoning trajectory is prone to hallucination reinforcement.

3. **Design for Graceful Escalation:**
   - Autonomous systems should fail towards human intervention. The Reviewer Agent must have an explicit `UNCERTAIN` or `ESCALATE` state, ensuring humans spend attention strictly on edge cases rather than boilerplate verification.

4. **Mitigate Schedule Drift:**
   - For **Scheduled Loops**, implement output deduplication and state change detection. If the target environment has not drifted since the prior run, terminate early to avoid redundant API spend and empty notification spam.
