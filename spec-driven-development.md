# Spec-Driven Development: The Discipline Behind Reliable AI Coding
*[[Based on deepsense.ai](references/raw-spec-driven-development-the-discipline-behind-reliable-ai-coding)]*

## The Core Challenge
While generative AI enables engineering teams to produce code at unprecedented speeds, it often causes them to deliver functional software slower. This paradox stems from the breakdown of **"vibe coding"** at production scale. Conversational, ad-hoc prompts (e.g., *"please implement feature X"*) function as extremely low-fidelity specifications. While LLMs execute individual prompts faithfully, developer intent and requirements mutate over conversational turns, resulting in architectural divergence, compounding technical debt, and context decay.

As natural language emerges as the primary programming interface, the foundational challenge of software engineering remains unchanged: rigorously defining **what to build** and **what "done" looks like**. **Spec-Driven Development (SDD)** shifts engineering effort from manual code authoring to formal intent definition, automated planning, and disciplined review gates.

---

## Main Points

### 1. Specification Maturity Models
Software teams interact with specifications across three progressive operational stages:

| Model | Workflow Mechanics | Git Persistence | Current Viability |
| :--- | :--- | :--- | :--- |
| **Spec-First** | The LLM generates a transient spec to execute a prompt, which is discarded once code is created. | None (ephemeral) | Common in ad-hoc prompting; prone to context loss. |
| **Spec-on-Court** *(Spec-in-Repo)* | Both the specification and generated code are committed to version control and kept strictly synchronized. | High (specs & code co-exist) | **Production State of the Art** (e.g., GitHub Spec Kit, OpenSpec, Cairo). |
| **Spec-as-Source** | The specification is the sole source of truth; code is treated as an ephemeral, disposable compiled binary. | Spec only (code regenerated on demand) | Aspirational; limited today by non-deterministic model drift. |

### 2. The Structured SDD Lifecycle
SDD systems establish a multi-phase compilation pipeline from global project invariants down to executable code:

```
+--------------------------------------------------------------------------+
|                       Project Constitution / Memory Bank                 |
|            (Global tech stack, security rules, architectural guidelines) |
+--------------------------------------------------------------------------+
                                     |
                                     v
+----------------+      +----------------+      +----------------+      +----------------+
| 1. Specify     | ---> | 2. Plan        | ---> | 3. Tasks       | ---> | 4. Implement   |
| (EARS/Gherkin  |      | (Architecture, |      | (Atomic,       |      | (Agent code    |
| Requirements)  |      | API contracts) |      | parallel items)|      | generation)    |
+----------------+      +----------------+      +----------------+      +----------------+
        ^                       ^                       ^                       ^
  [Human Gate]            [Human Gate]            [Human Gate]            [Reviewer Mode]
```

1. **Project Constitution / Memory Bank:**
   * Global context injected into every session (analogous to `CLAUDE.md` or `agents.md`, but structurally integrated into the tooling harness).
   * Enforces core architectural constraints, stack choices, and non-negotiable security standards across all features.
2. **Phase 1: Specify (`specify`):**
   * Translates unstructured intent into formal, unambiguous requirements using formalized syntaxes such as **EARS** (Easy Approach to Requirements Syntax), **Gherkin** (`Given-When-Then`), or **RFC 2119** keywords (`MUST`, `SHOULD`, `MAY`).
   * **Mandatory Human Verification Gate:** The generated specification artifact must be manually reviewed and approved before proceeding.
3. **Phase 2: Plan (`plan`):**
   * Deconstructs the specification into an architectural roadmap: technological trade-offs, research spikes, database schemas, and explicit API contracts.
4. **Phase 3: Tasks (`tasks`):**
   * Breaks down the plan into fine-grained, self-contained implementation units.
   * Enables concurrent execution where agent harnesses support parallel execution branches.
5. **Phase 4: Implement (`implement`):**
   * Agents execute discrete tasks with the constitution, specification, and plan pinned in context.
   * **The Role Shift:** Human developers transition from code typists to rigorous code and specification reviewers.

### 3. Tooling Landscape
SDD tooling currently groups into four distinct paradigms:

* **Dedicated SDD Platforms:** Standalone CLI/agent harnesses designed specifically around the spec-plan-task lifecycle (e.g., **GitHub Spec Kit**, **OpenSpec**, **Cairo**).
* **Lightweight Methodologies & Frameworks:** Standardized markdown templates and process manifestos integrated into standard coding environments.
* **Agent-Native Harnesses:** Custom orchestrations built via agent skills (e.g., Claude Code skills or custom toolkits).
* **DIY File-Based Systems:** Static markdown specs placed within a `/docs` hierarchy and manually referenced from project instruction files (`agents.md`).

### 4. Trade-Offs: Architectural Benefits vs. Failure Modes

#### Benefits
* **Intent Fidelity & Determinism:** Written specifications provide an unambiguous, auditable record of product requirements that eliminates the misunderstandings common in iterative prompting.
* **Context Persistence Across Sessions:** Because specifications are committed to Git, context survives agent session wipes and context window compaction.
* **Low-Cost Pivots:** Changing product direction requires updating the high-level specification and re-running task generation, rather than manually refactoring entangled codebases.
* **Cross-Disciplinary Bridge:** Formal specs (like Gherkin/EARS) remain readable by product managers, QA engineers, and non-technical stakeholders to confirm intent before code is written.

#### Drawbacks & Practical Pitfalls
* **Markdown Proliferation & Review Overhead:** The volume of generated artifacts (constitutions, specs, plans, task checklists) expands rapidly, risking human review fatigue.
* **Spec Drift:** Because foundation models are non-deterministic, generated code can subtly deviate from approved specifications unless verified with deterministic tests or harnesses.
* **Tooling Instability:** The rapid evolution of AI tooling means frameworks can become deprecated or abandoned quickly, requiring workflow migrations.
* **Greenfield vs. Brownfield Disparity:** Most SDD tooling excels in greenfield repositories but introduces high friction when retrofitted into complex, pre-existing legacy codebases (though OpenSpec offers greater brownfield flexibility).
* **The "Micro-Waterfall" Dynamic:** SDD structures work sequentially (Requirements $\rightarrow$ Architecture $\rightarrow$ Tasks $\rightarrow$ Implementation). However, because AI completes these phases in minutes rather than months, it retains rapid agile feedback loops.

---

## Best Practices Checklist

* [ ] **Enforce the Triviality Filter:** Do not apply SDD ceremony to quick one-off scripts, simple bug fixes, or throwaway exploratory spikes.
* [ ] **Audit the Constitution for Context Noise:** Actively test whether instructions in the global constitution demonstrably alter agent behavior; remove any rules that do not impact output to conserve attention budget.
* [ ] **Practice Manual Spec Authorship First:** Learn to write EARS and Gherkin specifications by hand before delegating spec drafting to an LLM.
* [ ] **Co-Author and Refine with AI:** Once proficient, use LLMs interactively during the specification phase to actively challenge edge cases, expose ambiguities, and flag missing requirements.
* [ ] **Never Skip the Pre-Implementation Gate:** Always inspect and approve the generated spec, plan, and task list before triggering code generation—remedying flaws in the specification costs orders of magnitude less time and tokens than debugging bad generated code.
* [ ] **Treat Code as Downstream Artifact:** Anchor the source of truth in version-controlled specifications, moving closer to treating generated code as a verifiable, reproducible output.
