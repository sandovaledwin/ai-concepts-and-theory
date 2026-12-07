
# AI Theory & Concepts

Notes on how AI agents are built and run: prompts, system prompts, context management, harnesses, and the theory behind them.

## AI Business Ideas

- [[ai-service-agencies|Stop Building Apps. YC Says Build This Instead]]
  — Why the next trillion-dollar AI opportunities are software companies operating as service firms: shifting from commoditized point apps to outcome ownership, exploiting the 6:1 enterprise labor-to-tool spend multiple, and deploying the five-step NEVSB framework (Niche, Edge, Validation, Buyer Signals, Supplier Decoupling).

- [[saas-moats-in-2026|The Only SaaS Moats Left in 2026]]
  — Why AI commoditization triggers simultaneous supply and demand shocks that render classic SaaS defensibility obsolete: analyzing the 10 economic attack vectors, the collapse of feature-based pricing, and the eight resilient moats (buyer trust, systems of record, permission to act, unchecked work, official certifications, multi-party coordination, compounding learning loops, and grueling operations) required to survive and retain institutional M&A multiples.

## Notes

- [[effective-context-engineering|Effective Context Engineering for AI Agents]]
  — Prompt engineering → context engineering: context as a finite attention budget, the anatomy of good context (system prompt, tools, few-shot examples), just-in-time retrieval & progressive disclosure, and the three long-horizon techniques (compaction, structured note-taking, sub-agents).

- [[effective-harnesses-engineering|Effective Harnesses for Long-Running Agents]]
  — Bridging sessions across context windows: an Initializer Agent (`init.sh`, `claude-progress.txt`, first git commit, JSON feature list) plus a Coding Agent that ships one feature at a time behind a fixed startup routine and end-to-end testing.

- [[prompt-engineering-openai|Prompt Engineering (OpenAI)]]
  — Practical prompting for the OpenAI API: model selection (reasoning vs. GPT models), the `developer`/`user` authority hierarchy, prompts-as-code with pinned snapshots and evals, prompt anatomy (Identity → Instructions → Examples → Context) with Markdown + XML, prompt caching, few-shot learning, RAG and context windows, plus playbooks for coding, front-end, and agentic tasks.

- [[system-prompt-guide-with-examples|How to Write a System Prompt That Actually Works]]
  — Anatomy of a production system prompt (role, constraints, format, tone, grounding), length heuristics (3–5 sentences vs. 1–2 pages), differences across OpenAI, Anthropic, and Google, plus six domain prompt patterns (customer support, code review, research, editing, data analysis, project management).

- [[demystifying-evals-for-ai-agents|Demystifying Evals for AI Agents]]
  — Why evals matter (escaping reactive loops, compound value), core anatomy (tasks, trials, graders, transcripts, outcomes, harnesses), grader archetypes (code-based, model-based, human), evaluating agent domains (coding, conversational, research, computer use), statistical interpretation (pass@k vs. pass^k), the zero-to-one roadmap, and holistic evaluation via the Swiss cheese model.

- [[contextual-retrieval|Contextual Retrieval]]
  — Overcoming context loss in traditional RAG: situational chunk contextualization via lightweight LLMs, hybrid Contextual Embeddings + Contextual BM25, prompt caching for cost-effective ingestion ($1.02/M tokens), and cross-encoder reranking to reduce retrieval failures by up to 67%.

- [[prompt-caching|Prompt Caching]]
  — How prompt caching reuses KV cache states across requests: prefix matching mechanics, explicit vs. implicit breakpoints, write/read pricing and the minimum length trap ($L_{\mathrm{break\text{-}even}}$ formula), cache routing and multi-tenant security, and architectural patterns for long-horizon agents.

- [[context-rot-is-a-harness-problem|Context Rot Is a Harness Problem]]
  — Why agent performance degradation stems from unmanaged context rather than model limitations: an architectural framework featuring dual-tier memory (`agent.md`/`memory.md`), three-tier progressive disclosure for skills, active/passive LSP integration, and dual-threshold context compaction.

- [[turn-ai-agent-bugs-into-regression-tests|Turn AI Agent Bugs into Regression Tests]]
  — Converting production failures into deterministic regression tests via Hamel Hussein's Error Analysis Framework and Kitaru replays: session sampling, cohort clustering, deterministic code-based evaluators, tool caching policies (`fail` vs. `passthrough`), and safe model swapping.

- [[evals-101|Evals 101: Building, Testing, and Monitoring AI Systems]]
  — A practical guide to evaluating LLM applications: the three core primitives (tasks, datasets, scores), the 2×2 diagnostic matrix for calibrating tasks vs. scorers, offline experimentation vs. online span-level monitoring, and establishing the evaluation flywheel with human-in-the-loop triage.

- [[spec-driven-development|Spec-Driven Development: The Discipline Behind Reliable AI Coding]]
  — Moving beyond vibe coding: formalizing requirements via EARS/Gherkin specifications, the three maturity models (spec-first, spec-on-court, spec-as-source), structured four-phase agent workflows (Constitution → Specify → Plan → Tasks → Implement), and mitigating spec drift.

- [[multi-agent-research-system|How We Built Our Multi-Agent Research System]]
  — Production multi-agent architecture from Anthropic: orchestrator-worker delegation, search as context compression, token scaling economics (explaining 80% of BrowseComp variance), dual-layer parallelization, LLM-as-judge rubrics, and durable stateful execution.

- [[llm-cost-optimization|LLM Cost Optimization: 5 Levers That Cut API Spend 70-85%]]
  — Five architectural levers to reduce compounding agent API spend by 70–85%: dynamic model routing, verbatim context compaction (zero hallucination at 33k tok/s), prompt trimming and structured outputs, prefix caching (90% read discount), and asynchronous batching (up to 95% combined discount).

- [[ai-agent-loops|4 Types of AI Agent Loops: From Human-Led to Autonomous]]
  — The architectural spectrum of agentic autonomy: foundational Action-Observe-Adjust mechanics, the four loop archetypes (Interactive, Delegated, Scheduled, and Event-Driven), stopping condition delegation, and multi-agent reviewer exception handling.

- [[jev-ai-model|What Is Jev? The AI Model That Doesn't Generate Text]]
  — TypeSafe's non-generative System 1 AI architecture: evaluating concurrent structured queries without autoregressive text generation, probability calibration via RLCD (Reinforcement Learning for Calibrated Decisions), programmatic threshold routing, and hybrid System 1/2 orchestration.

- [[ontologies-as-guardrails-for-agents|Ontologies as Guardrails for AI Agents]]
  — Neurosymbolic architectures bridging probabilistic LLMs with formal deterministic ontologies: modeling the agent loop as a data flow with pre/post-tool hooks, the four-tier knowledge hierarchy (taxonomy → ontology → knowledge graph → guardrails), and semantic validation stacks (Pydantic, SHACL, SPARQL, SWRL).

- [[agent-orchestration-patterns|7 Agent Orchestration Patterns Backed by Research]]
  — Seven research-backed multi-agent patterns to overcome the coordination tax: Builder-Verifier separation, independent work lanes, Best-of-N parallel search, Council of Models blind deliberation, specialized reviewer teams, verbatim delegation to eliminate middle-manager rot, and composite pipeline synthesis.

- [[ontology-vs-taxonomy-vs-knowledge-graph-vs-semantic-layer|Ontology vs Taxonomy vs Knowledge Graph vs Semantic Layer: What's the Difference?]]
  — Disambiguating the five semantic data architecture primitives: the rulebook (ontology) vs. scoreboard (knowledge graph) mental model, automated reasoning with W3C OWL, grounding probabilistic LLMs against schema guessing, and avoiding the four enterprise anti-patterns.

# Neural Networks and Deep Learning

- [[introduction-to-neural-networks-and-deep-learning|Introduction to Neural Networks and Deep Learning]]
  — Foundations of modern deep learning: overcoming Polanyi's paradox and manual feature engineering, the "sensor + DL" paradigm, logistic regression as a 0-hidden-layer network, the mathematical necessity of nonlinear activations (ReLU), parameter counting mechanics, and architectural degrees of freedom.

- [[training-deep-neural-networks|Training Deep Neural Networks]]
  — Core mechanics of neural network optimization: formulating discrepancy via Binary Cross-Entropy (BCE) loss, gradient descent dynamics and learning rates, high-dimensional non-convex landscapes (saddle points vs. local minima), reverse-mode backpropagation on GPU hardware, and stochastic gradient descent (minibatch SGD/Adam) for scalable training.

# Cloud Infrastructure

## AWS Cloud

- [[aws-organizations-terminology-and-concepts|Terminology and Concepts for AWS Organizations]]
  — Multi-account governance primitives in AWS: hierarchical tree structures (Root, OUs, accounts), authorization guardrails (principal-centric SCPs vs. resource-centric RCPs), declarative configuration policies, and operational separation via delegated administrator accounts.

## Google Cloud

- [[google-cloud-resource-hierarchy|Google Cloud Resource Hierarchy]]
  — The parent-child governance model in Google Cloud: identity binding via Cloud Identity / Google Workspace, the four-tier hierarchy (Organization → Folders → Projects → Service Resources), centralized asset ownership, and policy inheritance mechanics.

## Raw sources

- [[references/raw-effective-context-engineering-for-ai-agents|Raw: Effective Context Engineering]]
- [[references/raw-effective-harnesses-for-long-running-agents|Raw: Effective Harnesses]]
- [[references/raw-demystifying-evals-for-ai-agents|Raw: Demystifying Evals for AI Agents]]
- [[references/raw-prompt-engineering-openai|Raw: Prompt Engineering (OpenAI)]]
- [[references/raw-system-prompt-guide-with-examples|Raw: System Prompt Guide with Examples]]
- [[references/raw-contextual-retrieval|Raw: Contextual Retrieval]]
- [[references/raw-prompt-caching|Raw: Prompt Caching]]
- [[references/raw-context-rot-is-a-harness-problem|Raw: Context Rot Is a Harness Problem]]
- [[references/raw-turn-ai-agent-bugs-into-regression-tests|Raw: Turn AI Agent Bugs Into Regression Tests]]
- [[references/raw-evals-101-doug-guthrie-braintrust|Raw: Evals 101 (Braintrust)]]
- [[references/raw-spec-driven-development-the-discipline-behind-reliable-ai-coding|Raw: Spec-Driven Development]]
- [[references/raw-multi-agent-research-system|Raw: Multi-Agent Research System]]
- [[references/raw-llm-cost-optimization|Raw: LLM Cost Optimization]]
- [[references/raw-4-types-of-ai-agent-loops-from-human-led-to-autonomous|Raw: 4 Types of AI Agent Loops]]
- [[references/raw-what-is-jev-the-ai-model-that-doesnt-generate-text|Raw: What Is Jev?]]
- [[references/raw-ontologies-as-guardrails-for-agents-frank-coyle-uc-berkeley|Raw: Ontologies as Guardrails for Agents]]
- [[references/raw-7-agent-orchestration-patterns-backed-by-research|Raw: 7 Agent Orchestration Patterns]]
- [[references/raw-1-introduction-to-neural-networks-and-deep-learning-training-deep-nns|Raw: Introduction to Neural Networks and Deep Learning]]
- [[references/raw-2-training-deep-nns|Raw: Training Deep Neural Networks]]
- [[references/raw-ontology-vs-taxonomy-vs-knowledge-graph-vs-semantic-layer-whats-the-difference|Raw: Ontology vs Taxonomy vs Knowledge Graph vs Semantic Layer]]
- [[references/raw-terminology-and-concepts-for-aws-organizations|Raw: Terminology and Concepts for AWS Organizations]]
- [[references/raw-google-cloud-resource-hierarchy|Raw: Google Cloud Resource Hierarchy]]
- [[references/raw-stop-building-apps-yc-says-build-this-instead|Raw: Stop Building Apps: Build AI Services Instead]]
- [[references/raw-the-only-saas-moats-left-in-2026|Raw: The Only SaaS Moats Left in 2026]]
