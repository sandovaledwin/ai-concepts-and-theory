# Ontologies as Guardrails for AI Agents
*[[Based on Frank Coyle (UC Berkeley) / AI Engineer](references/raw-ontologies-as-guardrails-for-agents-frank-coyle-uc-berkeley)]*

## Introduction

Large language models (LLMs) operate as probabilistic "brains in a box." Trained across massive corpora, they navigate high-dimensional latent embedding spaces (typically 4,096+ dimensions) rather than querying discrete relational databases or executing formal logical deductions. Consequently, hallucinations and semantic drift are not accidental software bugs; they are intrinsic characteristics of stochastic, next-token generation. When these probabilistic engines are embedded within autonomous while loops, the Böhm-Jacopini structured program theorem guarantees Turing completeness—elevating them into unbounded execution engines capable of executing arbitrary code, triggering external side effects, and compounding errors.

To deploy autonomous agents safely in enterprise environments, engineering teams must transition toward **Neurosymbolic AI**: combining the probabilistic flexibility of neural LLMs on the inside with deterministic, logical constraints on the outside. By modeling the agent loop as a classical data flow diagram (DFD) and anchoring execution to formal ontologies—structured conceptualizations spanning taxonomies, knowledge graphs, and constraint languages—practitioners can construct deterministic semantic guardrails that inspect, validate, and govern agent behavior at critical lifecycle boundaries.

---

## Main Points

### 1. The Neurosymbolic Paradigm: Probabilistic Core vs. Symbolic Shell

AI development has historically progressed along two parallel lineages:
*   **Agentic / Connectionist AI:** Tracing from John McCarthy's coining of AI and Marvin Minsky's *Society of Mind* to modern transformer-based foundation models. Characterized by high adaptability, pattern recognition, and latent space navigation.
*   **Symbolic AI & Ontologies:** Rooted in formal philosophy (Aristotle's categories, Quine's bound variables) and formalized by Tom Gruber (1993) as *"a formal specification of a shared conceptualization."* Characterized by explicit logic, deterministic inference, and zero hallucination.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Neurosymbolic AI Engine                         │
├───────────────────────────────────┬────────────────────────────────────┤
│     Probabilistic Core (LLM)      │       Symbolic Shell (Ontology)    │
├───────────────────────────────────┼────────────────────────────────────┤
│ • High-dimensional latent space   │ • Explicit, discrete graph triples │
│ • Tokens in, tokens out           │ • Deterministic inference rules    │
│ • Intuition & intent extraction   │ • Structural & semantic validation │
│ • Inherently probabilistic        │ • Mathematically provable facts    │
│ • Risk: Hallucination & drift     │ • Limitation: Manual modeling cost │
└───────────────────────────────────┴────────────────────────────────────┘
```

Earlier expert systems failed to scale because they attempted to encode universal, open-ended human knowledge manually. However, in modern agent architectures, the LLM provides universal linguistic comprehension, while symbolic ontologies only need to model bounded enterprise domains to enforce policy invariants.

---

### 2. Agent Loops, Turing Completeness, and Data Flow Interception

The transformative power—and operational risk—of modern agents stems directly from loop execution:

*   **Böhm-Jacopini Structured Program Theorem:** Any computable algorithm can be expressed using only three control structures: **sequence**, **selection** (`if/then`), and **iteration** (`while` loops). By giving an LLM control over loop conditions and tool selection, developers grant the model full **Turing computability**.
*   **The Loop as a Data Flow Diagram (DFD):** Decomposing the execution loop into a sequential data pipeline exposes explicit interface boundaries where guardrails can intercept execution without polluting agent logic.

```
                    ┌─────────────────────────┐
                    │       User Prompt       │
                    └────────────┬────────────┘
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │ Prompt & Tool Assembly  │
                    └────────────┬────────────┘
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │    LLM Forward Pass     │
                    │  ("Brain in the Box")   │
                    └────────────┬────────────┘
                                 │
                       Inspect stop_reason
                                 │
        ┌────────────────────────┴────────────────────────┐
        │ stop_reason == "tool_use"                       │ stop_reason == "end_turn"
        ▼                                                 ▼
┌──────────────────────────────┐                ┌──────────────────┐
│  PRE-TOOL GUARDRAIL          │                │ Final Response   │
│  • Pydantic: Type/regex check│                │ to User          │
│  • SHACL: Graph shape check  │                └──────────────────┘
│  • SPARQL: Fact verification │
└──────────────┬───────────────┘
               │ (Valid)
               ▼
┌──────────────────────────────┐
│        Tool Execution        │
│       (API / Database)       │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  POST-TOOL GUARDRAIL         │
│  • Output schema compliance  │
│  • Semantic result validation│
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ Context Update / Next Turn   │
└──────────────────────────────┘
```

#### Native Lifecycle Hooks
Frontier agent architectures (such as Claude Code and modern harnesses) expose event hooks that allow external guardrail injection at native boundaries:
*   `session_start` / `session_end`: Environment setup and memory compression.
*   `user_prompt_submit`: Input sanitization and policy screening.
*   `permission_request`: Human-in-the-loop escalation for sensitive mutations.
*   `pre_tool_use`: Pre-flight parameter inspection, schema validation, and precondition checks.
*   `post_tool_use`: Output sanitization, fact checking, and postcondition verification.

---

### 3. Semantic Grounding: The 4-Layer Knowledge Ladder

A recurring failure mode in multi-agent and human-agent collaboration is semantic ambiguity—exemplified by the classic philosophical query: *"Is a hot dog a sandwich?"* If an agent and an API disagree on domain boundaries, silent execution failures occur. Resolving this requires a four-tier knowledge hierarchy:

```
┌────────────────────────────────────────────────────────┐
│ Layer 4: Guardrails & Rules (SHACL, SWRL, ODRL)       │
│ • Enforces policies, integrity constraints, and shapes │
├────────────────────────────────────────────────────────┤
│ Layer 3: Knowledge Graph (Instance Triples)            │
│ • Grounded domain facts: (Subject, Predicate, Object)  │
├────────────────────────────────────────────────────────┤
│ Layer 2: Ontology (Classes, Relations, Inferences)     │
│ • Formal models: OWL, RDFS (Taxonomy + Logic)          │
├────────────────────────────────────────────────────────┤
│ Layer 1: Taxonomy & Glossary                           │
│ • Normalized terms, synonyms, controlled vocabularies  │
└────────────────────────────────────────────────────────┘
```

1.  **Taxonomy (Glossary Layer):** Standardizes terminology across organizational silos. Establishes unambiguous definitions and synonym dictionaries so terms like "order," "invoice," and "purchase" map predictably.
2.  **Ontology (Structural / Conceptual Layer):** Defines classes, inheritance hierarchies (e.g., `Person` → `Customer` → `EliteCustomer`), and relational properties using formal ontology languages.
3.  **Knowledge Graph (Ground Truth Layer):** Populates the ontological schema with instance-level RDF triples representing real-world organizational state.
4.  **Guardrails (Constraint & Policy Layer):** Imposes mathematical constraints, cardinality limits, and regulatory policies over the graph and tool interactions.

---

### 4. Jump-Starting Ontologies: The "Pick and Roll" Strategy

Developing ontologies from scratch is labor-intensive. The **"Pick and Roll"** heuristic advises teams to **pick** established public ontologies and **roll** them into domain-specific architectures:

*   **`schema.org`:** Standardized schemas for commercial entities, orders, organizations, and digital actions.
*   **`FOAF` (Friend of a Friend):** Modeling human identities, social relations, and agent-to-human relationships.
*   **`SKOS` (Simple Knowledge Organization System):** Representing controlled vocabularies, taxonomies, and thesauri.
*   **`PROV-O` (W3C Provenance Ontology):** Modeling the lifecycle of artifacts through three core primitives: **Entities** (data/artifacts), **Activities** (processes/tool runs), and **Agents** (LLMs/users executing actions).
*   **Ontology Discovery Tools:** Automated explorers (e.g., *OntoExplorer*) allow engineering teams to input natural language domain descriptions and extract matching formal vocabularies.
*   **Acquisition Vectors:**
    *   *Top-Down:* Eliciting rules and taxonomies directly from enterprise domain experts.
    *   *Bottom-Up:* Mining customer support logs, database schemas, and API request payloads.

---

### 5. Relational Inference: RDFS, OWL, and First-Class Predicates

Ontologies provide deductive reasoning capabilities that shrink the token context window by inferring implicit facts without LLM generation:

*   **RDFS (RDF Schema) Domain and Range Inference:**
    Defining property semantics allows reasoners to infer node types automatically.
    $$\forall x, y: \text{orders}(x, y) \implies (x \in \text{Customer}) \land (y \in \text{Product})$$
*   **OWL (Web Ontology Language) Property Characteristics:**
    *   *Transitive Properties:* Ensures hierarchical inheritance without explicit token declarations.
        $$\text{locatedIn}(a, b) \land \text{locatedIn}(b, c) \implies \text{locatedIn}(a, c)$$
        *(e.g., Denver in Colorado, Colorado in USA $\implies$ Denver in USA).*
    *   *Inverse Properties:* Preserves bi-directional queryability across agent tools.
        $$\text{orders}(x, y) \iff \text{orderedBy}(y, x)$$
    *   *Functional Properties & Identity:* `owl:sameAs` performs deterministic entity resolution, consolidating duplicate records across distinct enterprise data silos into a unified entity.
*   **Relations as First-Class Entities:**
    Unlike relational database foreign keys (which merely connect table rows), knowledge graph predicates are independent entities. Edges can hold rich contextual metadata: creation timestamps, provenance signatures (`prov:wasGeneratedBy`), confidence scores, and authorizing agent IDs.

---

### 6. The Defense-in-Depth Semantic Guardrail Stack

A robust agent harness implements layered validation gates across the data flow pipeline, matching specific technologies to their corresponding failure modes:

| Layer | Technology | Primary Role | Interception Point | Verification Question |
| :--- | :--- | :--- | :--- | :--- |
| **Syntactic & Type** | **Pydantic** | Validates data shapes, JSON types, and regex patterns. | Pre-Tool Execution | *"Is the parameter payload well-formed and type-safe?"* |
| **Structural Graph** | **SHACL** | Enforces shape constraints, property types, and min/max cardinalities. | Pre-Tool / Post-Tool | *"Does the payload conform to the domain graph topology?"* |
| **Factual Truth** | **SPARQL** | Graph query verification against enterprise Knowledge Graph. | Pre-Tool Execution | *"Is the factual claim asserted by the LLM true?"* |
| **Policy & Business Logic** | **SWRL / ODRL** | Enforces declarative inference rules, permissions, and licensing. | Agent Orchestrator | *"Is the proposed action permitted under business policy?"* |
| **Audit & Governance** | **PROV-O** | Captures immutable execution traces, activities, and agent attribution. | Post-Tool Telemetry | *"Which model and tool execution produced this state?"* |

#### Practical Guardrail Mechanics
*   **SHACL (Shapes Constraint Language):** Intercepts tool calls before external API invocation. If an LLM generates a refund request missing a required `sh:minCount 1` customer identifier, SHACL blocks execution and returns a structured schema violation message to the agent loop.
*   **SPARQL Integrity Checks:** Before executing destructive mutations (e.g., executing a bank wire transfer or database delete), the harness executes a targeted SPARQL query against the internal knowledge graph to verify preconditions (e.g., account status, authorization limits).
*   **SWRL (Semantic Web Rule Language):** Dynamically evaluates rule-based logic (e.g., *"If customer tier is Elite AND order value > $500, apply automatic expedited shipping"*) without relying on LLM prompt adherence.

---

## Conclusion & Implementation Checklist

*Unconstrained probabilistic LLMs cannot guarantee deterministic safety in autonomous agentic loops. Neurosymbolic architectures solve this vulnerability by enveloping probabilistic token generators within formal symbolic constraints*:

1.  **Map the Loop to Data Flow:** Isolate `pre_tool_use` and `post_tool_use` hook points to intercept data before it mutates external state.
2.  **Establish a Shared Taxonomy:** Eliminate ambiguous definitions (the "hot dog problem") by agreeing upon an enterprise glossary and synonym mapping.
3.  **Reuse Foundational Vocabularies:** Jump-start semantic models via `schema.org`, `FOAF`, `SKOS`, and `PROV-O` rather than authoring bespoke schemas from scratch.
4.  **Enforce Multi-Tier Guardrails:** Combine Pydantic for syntactic type checking, SHACL for graph topology validation, and SPARQL queries for factual grounding.
5.  **Maintain Immutable Provenance:** Use PROV-O primitives to attach cryptographic attribution, activity logs, and authorizing agent identities to all state mutations.
