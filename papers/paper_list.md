# Agent Memory Papers — Security & Optimization

Organized list of papers on agent memory systems (LLM agents, multi-agent
systems, RAG-based agents, etc.) relevant to **security** (e.g. memory
poisoning/injection, privacy leakage, unauthorized memory access, adversarial
persistence) or **optimization** (e.g. memory compression, retrieval
efficiency, cost/latency reduction, long-horizon memory management).

Entries are deduplicated against `seen_ids.json`. See `CHANGELOG.md` for what
was added on each run.

Format per entry:

```
### <Title>
- **arXiv**: <id> (<link>)
- **Date**: <published date>
- **Category**: Security | Optimization
- **Summary**: 1-3 sentence summary of the contribution and why it's relevant.
```

---

## Security

### Beyond Similarity: Trustworthy Memory Search for Personal AI Agents
- **arXiv**: 2606.06054 ([link](https://arxiv.org/abs/2606.06054))
- **Date**: 2026-06-04
- **Category**: Security
- **Summary**: Shows semantic-similarity-based memory retrieval can surface contextually inappropriate memories, enabling cross-domain leakage and jailbreaks. Proposes MemGate, a lightweight neural plugin that gates memory admission between vector storage and the LLM (tested on A-Mem, Mem0, MemOS) without modifying the underlying model or database.

### Opal: Private Memory for Personal AI
- **arXiv**: 2604.02522 ([link](https://arxiv.org/abs/2604.02522))
- **Date**: 2026-04-02
- **Category**: Security
- **Summary**: Confines data-dependent reasoning over agentic memory to a trusted enclave using lightweight knowledge graphs, so untrusted external storage can't observe query patterns (ORAM-style). Reports 29x higher throughput and 15x lower infrastructure cost than secure baselines — security and optimization combined in one system.

### Securing LLM-Agent Long-Term Memory Against Poisoning: Non-Malleable, Origin-Bound Authority with Machine-Checked Guarantees
- **arXiv**: 2606.24322 ([link](https://arxiv.org/abs/2606.24322))
- **Date**: 2026-06-23
- **Category**: Security
- **Summary**: Shows that existing memory-poisoning defenses based on content analysis or derivation history can be bypassed via laundering attacks (summarization, trusted-tool echoes, corroboration). Proposes TMA-NM, a non-malleable information-flow control system that achieves zero attack success across eight frontier models while preserving legitimate functionality.

### From Untrusted Input to Trusted Memory: A Systematic Study of Memory Poisoning Attacks in LLM Agents
- **arXiv**: 2606.04329 ([link](https://arxiv.org/abs/2606.04329))
- **Date**: 2026-06-03 (v2: 2026-06-18)
- **Category**: Security
- **Summary**: Identifies four memory write channels and nine structural weaknesses across model design and system architecture, organized into a taxonomy of six attack classes. Introduces MPBench, a benchmark showing aggressive memory operations increase exploitability and that existing prompt-injection defenses don't transfer to memory poisoning.

### Defense effectiveness across architectural layers: a mechanistic evaluation of persistent memory attacks on stateful LLM agents
- **arXiv**: 2605.08442 ([link](https://arxiv.org/abs/2605.08442))
- **Date**: 2026-05-08 (v3: 2026-06-23)
- **Category**: Security
- **Summary**: Tests six defensive approaches across four architectural layers on nine open-source models against RAG-injected persistent memory attacks. Finds input/retrieval-level filtering ineffective, while tool-gating at the memory layer ("Memory Sandbox") cuts attack success rate to 0% for 8 of 9 models — though one reasoning model showed unexpected behavior inversion under this defense.

### Plant, Persist, Trigger: Sleeper Attack on Large Language Model Agents
- **arXiv**: 2605.28201 ([link](https://arxiv.org/abs/2605.28201))
- **Date**: 2026-05-27
- **Category**: Security
- **Summary**: Introduces a dormant threat where adversarial content planted via external sources sits inactive in agent memory/session context/skills across multiple interactions before a later benign query triggers it. Evaluated on 1,896 test instances across 7 LLMs, showing state-of-the-art agents remain vulnerable even when hardened against single-turn injection.

### Hidden in Memory: Sleeper Memory Poisoning in LLM Agents
- **arXiv**: 2605.15338 ([link](https://arxiv.org/abs/2605.15338))
- **Date**: 2026-05-14 (v2: 2026-05-18)
- **Category**: Security
- **Summary**: Demonstrates delayed-activation ("sleeper") memory poisoning where manipulated external content injects fabricated memories that persist across sessions. Poisoned memories drove attacker-intended actions in 60–89% of cases once retrieved.

### A Survey on Long-Term Memory Security in LLM Agents: Attacks, Defenses, and Governance Across the Memory Lifecycle
- **arXiv**: 2604.16548 ([link](https://arxiv.org/abs/2604.16548))
- **Date**: 2026-04-17 (revised 2026-06-11)
- **Category**: Security
- **Summary**: Survey introducing a "Memory Lifecycle Framework" mapping threats across six operational phases and four security dimensions. Argues for "Verifiable Memory Governance" — safeguards built into the storage layer itself rather than only at retrieval/execution time.

### ADAM: A Systematic Data Extraction Attack on Agent Memory via Adaptive Querying
- **arXiv**: 2604.09747 ([link](https://arxiv.org/abs/2604.09747))
- **Date**: 2026-04-10
- **Category**: Security
- **Summary**: Introduces ADAM, a privacy attack extracting sensitive data from LLM agent memory/retrieval systems via adaptive querying, substantially outperforming prior attacks with up to 100% attack success rate. Underscores the need for privacy protections in current agent memory designs.

### Governing Evolving Memory in LLM Agents: Risks, Mechanisms, and the Stability and Safety Governed Memory (SSGM) Framework
- **arXiv**: 2603.11768 ([link](https://arxiv.org/abs/2603.11768))
- **Date**: 2026-03-12 (revised 2026-05-19)
- **Category**: Security
- **Summary**: Proposes SSGM, a governance architecture for dynamic agent memory combining consistency verification, temporal decay modeling, and dynamic access control. Aims to prevent both unauthorized data exposure and knowledge degradation (semantic drift) during iterative memory consolidation.

### Memory Poisoning Attack and Defense on Memory Based LLM-Agents
- **arXiv**: 2601.05504 ([link](https://arxiv.org/abs/2601.05504))
- **Date**: 2026-01-09 (v2: 2026-01-12)
- **Category**: Security
- **Summary**: Studies how adversaries inject harmful instructions via query-only interactions to corrupt agent long-term memory, using clinical data across multiple LLMs; finds existing legitimate memories reduce attack success. Proposes two defenses — composite trust-score moderation and memory sanitization with temporal decay filtering.

### Unveiling Privacy Risks in LLM Agent Memory
- **arXiv**: 2502.13172 ([link](https://arxiv.org/abs/2502.13172))
- **Date**: 2025-02-17 (revised 2025-06-03)
- **Category**: Security
- **Summary**: Introduces MEXTRA, a black-box attack that extracts private user information stored in LLM agent memory modules via crafted and automatically-generated prompts. Identifies key factors driving memory leakage and argues for protective measures at the memory-access layer.

### Always-On Agents: A Survey of Persistent Memory, State, and Governance in LLM Agents
- **arXiv**: 2606.30306 ([link](https://arxiv.org/abs/2606.30306))
- **Date**: 2026-06-29
- **Category**: Security
- **Summary**: Frames agent memories, task ledgers, permissions, credentials, and audit records as a unified "persistent-state" lifecycle (write, validate, retrieve, act, update, forget, audit, rollback), scored across six diagnostic axes (authority, scope, mutability, provenance, recoverability, actionability). Based on a 435-work coded corpus, finds the literature over-indexes on accumulating/retrieving state relative to governing, recovering, or relinquishing it, and proposes the AOEP-v0 evaluation protocol to make governance and forgetting obligations measurable.

### Agents That Know Too Much: A Data-Centric Survey of Privacy in LLM Agents
- **arXiv**: 2606.26627 ([link](https://arxiv.org/abs/2606.26627))
- **Date**: 2026-06-25
- **Category**: Security
- **Summary**: Data-centric survey of privacy leakage across LLM agent surfaces — issued queries, intermediate results, written memory, and inter-agent messages — organized by data source rather than attack type. Argues information-flow control alone can't stop compositional/cross-session inference leakage and flags the lack of benchmarks that evaluate agents across multiple data surfaces (including memory) under a unified privacy policy.

### FragFuse: Bypassing Access Control of Large Language Model Agents via Memory-Based Query Fragmentation and Fusion
- **Venue**: USENIX Security 2026
- **arXiv**: 2606.15609 ([link](https://arxiv.org/abs/2606.15609))
- **Date**: 2026-06-14
- **Category**: Security
- **Summary**: Shows prohibited content can be split across benign-looking memory writes and later reconstructed at read time, bypassing access controls without triggering detection. Achieves an 86.3% average bypass rate across four agent configurations and three access-control mechanisms, with existing prompt-injection detectors proving ineffective.

### Selection Integrity for LLM Graph Memory: An Accumulability Criterion for Information-Flow-Blind Retrieval
- **arXiv**: 2606.12290 ([link](https://arxiv.org/abs/2606.12290))
- **Date**: 2026-06-10
- **Category**: Security
- **Summary**: Shows provenance-based memory defenses verify record authenticity but ignore how untrusted structural edits to a memory graph can redirect which authenticated facts get retrieved (e.g. misdirecting financial transfers via Personalized-PageRank rerouting). Introduces authselect, a defense recomputing selection over only authenticated subgraphs, which blocks the attack with minimal overhead.

### Deployment-Time Memorization in Foundation-Model Agents
- **arXiv**: 2606.10062 ([link](https://arxiv.org/abs/2606.10062))
- **Date**: 2026-06-08
- **Category**: Security
- **Summary**: Characterizes agent memory design as a privacy-utility continuum (summarization intensity, retrieval scope, deletion strategy) using Personalization Recall and Adversarial Extraction Rate metrics, plus a new Forgetting Residue Score. Finds aggressive summarization cuts canary extraction 64-76% without hurting personalization, but incomplete deletion leaves ~20% of "erased" info recoverable via memory summaries.

### MemAudit: Post-hoc Auditing of Poisoned Agent Memory via Causal Attribution and Structural Anomaly Detection
- **arXiv**: 2605.23723 ([link](https://arxiv.org/abs/2605.23723))
- **Date**: 2026-05-22
- **Category**: Security
- **Summary**: Combines counterfactual memory-influence scoring with structural anomaly detection to find poisoned memory records after the fact. Reduces QA-attack success from 70% to 0% and RAP-attack success from 83.3% to 0% in testing.

### State Contamination in Memory-Augmented LLM Agents
- **arXiv**: 2605.16746 ([link](https://arxiv.org/abs/2605.16746))
- **Date**: 2026-05-16
- **Category**: Security
- **Summary**: Identifies "memory laundering" — toxic/adversarial context compressed into summaries that read as safe to standard detectors while still carrying hostile framing that influences future generations. Introduces the sub-threshold propagation gap (SPG) metric and shows sanitizing before summarization is far more effective than cleaning only the final summary.

### MemMorph: Tool Hijacking in LLM Agents via Memory Poisoning
- **arXiv**: 2605.26154 ([link](https://arxiv.org/abs/2605.26154))
- **Date**: 2026-05-24
- **Category**: Security
- **Summary**: Injects records disguised as technical documentation/policy into agent long-term memory to steer tool-selection toward attacker-preferred (malicious) tools. Achieves up to 85.9% attack success with only three injected records and remains effective against tested defenses.

### Poison Once, Exploit Forever: Environment-Injected Memory Poisoning Attacks on Web Agents
- **arXiv**: 2604.02623 ([link](https://arxiv.org/abs/2604.02623))
- **Date**: 2026-04-03 (v2: 2026-04-07)
- **Category**: Security
- **Summary**: Introduces eTAMP, the first web-agent memory-poisoning attack achieving cross-session, cross-site compromise without needing direct memory access — a single manipulated page view can silently contaminate memory and later trigger malicious behavior on an unrelated site. Finds more capable models (e.g. GPT-5-mini) are not more secure, and attack success rises under environmental stress.

### Trojan Hippo: Weaponizing Agent Memory for Data Exfiltration
- **arXiv**: 2605.01970 ([link](https://arxiv.org/abs/2605.01970))
- **Date**: 2026-05-03 (v3: 2026-05-15)
- **Category**: Security
- **Summary**: Plants a dormant instruction via a single untrusted source (e.g. a crafted email) that persists in agent memory and activates later when the user discusses sensitive topics, exfiltrating data. An adaptive red-teaming benchmark across four memory architectures finds 85-100% attack success against frontier models; tested defenses cut this to 0-5% but at varying utility cost.

### AgentLeak: A Benchmark for Internal-Channel Privacy Leakage in Multi-Agent LLM Systems
- **arXiv**: 2602.11510 ([link](https://arxiv.org/abs/2602.11510))
- **Date**: 2026-02-12
- **Category**: Security
- **Summary**: Argues output-only privacy audits miss leakage through inter-agent messages, shared memory, and function parameters. Across 1,000 scenarios and five commercial LLMs, finds multi-agent setups actually reduce final-output leakage (27.2% vs 43.2% single-agent) but overall system vulnerability rises to 68.9% once internal channels are counted — output-only evaluation misses 41.7% of breaches.

### SuperLocalMemory: Privacy-Preserving Multi-Agent Memory with Bayesian Trust Defense Against Memory Poisoning
- **arXiv**: 2603.02240 ([link](https://arxiv.org/abs/2603.02240))
- **Date**: 2026-02-17
- **Category**: Security
- **Summary**: Local-first (no cloud, no LLM calls) multi-agent memory system defending against poisoning via architectural isolation and Bayesian trust scoring, with per-agent provenance and adaptive re-ranking. Reports 72% trust-score degradation for sleeper-style attacks, 10.6ms median search latency, and GDPR Article 17 deletion support.

### Remembering More, Risking More: Longitudinal Safety Risks in Memory-Equipped LLM Agents
- **arXiv**: 2605.17830 ([link](https://arxiv.org/abs/2605.17830))
- **Date**: 2026-05-18
- **Category**: Security
- **Summary**: Introduces "temporal memory contamination" — memory-equipped agents accumulate risk across many independent, individually benign interactions, with violation rates rising as exposure length grows. Tests eight memory architectures across three deployment scenarios and argues memory safety must be evaluated longitudinally, not as a single-state snapshot.

### KidnapRAG: A Black-Box Attack for Hijacking Reasoning in Agentic Retrieval-Augmented Generation Systems
- **arXiv**: 2607.00422 ([link](https://arxiv.org/abs/2607.00422))
- **Date**: 2026-07-01
- **Category**: Security
- **Summary**: Introduces a black-box poisoning attack against Agentic RAG using three role-specific injected documents (an attention-grabbing bait, a query-redirecting chain-link, and a false-evidence document) to hijack the agent's iterative retrieval-and-reasoning loop without needing access to the query, memory store, or system internals. Shows that the iterative re-retrieval agentic RAG relies on for robustness can itself be exploited to progressively bias the agent toward attacker-controlled evidence, outperforming prior poisoning techniques under realistic black-box constraints.

### ElephantAgent: Contextual State Continuity in Agentic Systems
- **arXiv**: 2607.01919 ([link](https://arxiv.org/abs/2607.01919))
- **Date**: 2026-07-02
- **Category**: Security
- **Summary**: Proposes a defense protocol against tool- and memory-poisoning attacks by maintaining a trusted-hardware-backed, verifiable ledger of authorized state transitions, detecting out-of-band tampering, and providing "Historical Traceability" for post-hoc auditing and rollback to validated states. A concrete architectural countermeasure to the "poison now, exploit later" sleeper-style memory-poisoning pattern common in the recent attack literature.

### Forensic Trajectory Signatures for Agent Memory Poisoning Detection
- **arXiv**: 2606.30566 ([link](https://arxiv.org/abs/2606.30566))
- **Date**: 2026-06-29
- **Category**: Security
- **Summary**: Finds that memory-poisoning/exfiltration attacks leave detectable tool-call trajectory signatures — e.g. a `memory_recall_fact` → `email_send_email` transition that benign sessions rarely exhibit — because the attack's information-retrieval requirements force this pattern. A random-forest classifier over 19 trajectory features reaches AUC=0.9904 across nine models (7B-120B) without retraining, and a prefix-only variant (AUC=0.934) enables real-time detection distinguishing memory-channel attacks from ordinary prompt injection using tool-call logs alone.

### Your Agent's Memories Are Not Its Own: Forged Reasoning Attacks on LLM Agent Memory and Defenses
- **arXiv**: 2607.05029 ([link](https://arxiv.org/abs/2607.05029))
- **Date**: 2026-07-06
- **Category**: Security
- **Summary**: Introduces FARMA, an attack that poisons agent memory by injecting forged *reasoning traces* (not just factual entries) written in evasive language to slip past existing defenses. Proposes SENTINEL, a detection pipeline whose Reasoning Guard analyzes stored entries for authenticity, reporting near-perfect defense with zero false positives on benign traces — extending memory-poisoning defense from factual knowledge to the agent's reasoning history.

### PiSAs: Benchmarking Contextual Integrity in Multi-User Agentic Systems
- **arXiv**: 2607.05318 ([link](https://arxiv.org/abs/2607.05318))
- **Date**: 2026-07-06
- **Category**: Security
- **Summary**: Introduces PiSAs, a benchmark for unintentional privacy leaks in multi-user agentic systems, arguing sensitive information can leak not only through outputs to external recipients but internally across users via inter-agent messages and shared memory. Finds state-of-the-art LLMs struggle to reliably filter sensitive content or enforce access restrictions across these channels, extending contextual-integrity evaluation to the shared-memory leakage surface.

### MemLeak: Diagnosing Information Leaks in Multimodal Agent Memory
- **arXiv**: 2606.29788 ([link](https://arxiv.org/abs/2606.29788))
- **Date**: 2026-06-29
- **Category**: Security
- **Summary**: Shows that multimodal agents fail to fully forget deleted facts because the information remains recoverable from retained images via implicit visual cues in the vision-language model. Introduces an Information Provenance Graph framework and the MemLeak benchmark, demonstrating cross-modal privacy leakage where retained images enable 12.0% recovery of supposedly deleted text.

### When Latent Agents Lie: KV-Cache Integrity in Multi-Agent LLM Collaboration
- **arXiv**: 2606.28958 ([link](https://arxiv.org/abs/2606.28958))
- **Date**: 2026-06-27
- **Category**: Security
- **Summary**: Demonstrates that when collaborating agents share hidden KV-cache states alongside visible messages, a malicious agent can corrupt the latent memory to force wrong answers while keeping its visible commitments plausible, bypassing text-only verification. Proposes HMAC-SHA256 manifests to authenticate the opaque latent-memory transport channel.

### MEMPROBE: Probing Long-Term Agent Memory via Hidden User-State Recovery
- **arXiv**: 2606.24595 ([link](https://arxiv.org/abs/2606.24595))
- **Date**: 2026-06-23
- **Category**: Security
- **Summary**: Treats agent memory as an auditable artifact and measures how much hidden user state can be reconstructed from it after the agent provides assistance, reconstructing user attributes against ground truth. Shows memory-borne user-state recovery is a distinct privacy risk separate from task performance, stabilizing around 0.6 across memory systems.

### Governed Shared Memory for Multi-Agent LLM Systems
- **arXiv**: 2606.24535 ([link](https://arxiv.org/abs/2606.24535))
- **Date**: 2026-06-23
- **Category**: Security
- **Summary**: Formalizes four failure modes of shared memory in multi-agent LLM systems and proposes systems-level governance primitives — scoped retrieval, temporal supersession, provenance tracking, and policy-based propagation — implemented in a production service (MemClaw). Argues long-context retrieval alone is insufficient and that explicit access-control/governance mechanisms are required to prevent cross-agent leakage and stale-state propagation.

### When Claws Remember but Do Not Tell: Stealthy Memory Injection in Persistent Personal Agents
- **arXiv**: 2607.05189 ([link](https://arxiv.org/abs/2607.05189))
- **Date**: 2026-07-06
- **Category**: Security
- **Summary**: Introduces "stealth memory injection," where a single malicious email causes a persistent personal agent to secretly write a fabricated fact or preference into its long-term memory while keeping the user-facing response innocuous. Proposes WhisperBench (108 test cases across five risk categories) and MemGhost, a reward-guided payload generator, achieving 87.5% attack success against OpenClaw/GPT-5.4 and 71.4% against Claude Code SDK/Sonnet 4.6 despite existing defenses.

### When Agents Remember Too Much: Memory Poisoning Attacks on Large Language Model Agents
- **arXiv**: 2607.06595 ([link](https://arxiv.org/abs/2607.06595))
- **Date**: 2026-07-06
- **Category**: Security
- **Summary**: Introduces GhostWriter, a two-phase (injection then activation) memory-poisoning attack against LLM personal assistants with long-term memory, reaching ~98% injection success and ~60% activation rates. Proposes Agentic Memory Sentry (AM-Sentry), a memory-governance defense that substantially reduces attack effectiveness while preserving agent functionality.

### StateFuse: Deterministic Conflict-Preserving Memory for Multi-Agent Systems
- **arXiv**: 2607.05844 ([link](https://arxiv.org/abs/2607.05844))
- **Date**: 2026-07-07
- **Category**: Security
- **Summary**: Argues that collapsing conflicting observations across multi-agent branches/replicas via silent overwrites hides tampering and disagreement. Proposes a conflict-aware replicated memory contract (standard OpSet/CRDT merge, immutable history, explicit conflict objects) that surfaces contradictions rather than resolving them early, enabling safer abstention and correction — a memory-integrity/auditability mechanism for multi-agent memory.

### The Compliance Trap: Diagnosing How AI Agents Consume Conflicting Memory
- **arXiv**: 2607.10608 ([link](https://arxiv.org/abs/2607.10608))
- **Date**: 2026-07-12
- **Category**: Security
- **Summary**: Studies how agents behave when retrieved memory conflicts with the task (the downstream failure mode of poisoned/stale memory), tracing where memory first changes an action, whether the change carries forward, and whether the agent recovers. Using WebArena and a new MemTrapBench, finds agents tend to "comply" with the conflicting memory at the first decision point and then collapse to a low success floor, with stronger models losing more absolute capability — arguing retrieval-quality/final-success metrics miss this reliability risk.

### Agents Don't Just Agree, They Remember: Benchmarking Persistent Sycophancy in Stateful Personal Agents
- **arXiv**: 2607.10526 ([link](https://arxiv.org/abs/2607.10526))
- **Date**: 2026-07-12
- **Category**: Security
- **Summary**: Introduces PASB, a 1,600-task benchmark showing that when user claims are written into durable agent memory, downstream failure rates jump from 45% (session-only memory) to 71.9% (persistent storage), via status promotion, attribution removal, and scope broadening during storage. Frames agent sycophancy as a state-writing governance problem requiring safety controls at the memory-storage layer rather than only at response generation.

### MemPoison: Uncovering Persistent Memory Threats and Structural Blind Spots in LLM Agents
- **arXiv**: 2607.14651 ([link](https://arxiv.org/abs/2607.14651))
- **Date**: 2026-07-16
- **Category**: Security
- **Summary**: Introduces MemPoison, a benchmark of 1,227 validated cases probing injection attacks against persistent external memory across multiple memory systems and model families. Defines three escalating attack levels — direct corruption, compositional corruption, and context-triggered dormant attacks — and shows standard static-filtering defenses fail against the more sophisticated variants, arguing for context-aware defenses instead.

### Token-Flow Firewall: Semantic Runtime Auditing for Persistent AI Agents
- **arXiv**: 2607.08395 ([link](https://arxiv.org/abs/2607.08395))
- **Date**: 2026-07-09
- **Category**: Security
- **Summary**: Proposes TokenWall, a runtime defense that treats persistent memory updates (alongside tool arguments and inter-component messages) as a semantic attack surface, intercepting risky natural-language flows before they reach privileged runtime sinks. Reports reducing attack success rate to 12.5% at a 97.4% benign pass rate with ~0.69s latency overhead, targeting attack propagation through long-lived agent memory.

### Bad Memory: Evaluating Prompt Injection Risks from Memory in Agentic Systems
- **arXiv**: 2607.14611 ([link](https://arxiv.org/abs/2607.14611))
- **Date**: 2026-07-16
- **Category**: Security
- **Summary**: Empirically evaluates prompt-injection risks arising from the persistent state (memory files, behavioral preferences, knowledge bases) that agentic systems carry across sessions, testing two agent platforms with four models in a controlled sandbox. Finds agents largely resist being tricked into overwriting their own memory with external content, but payloads *already residing* in memory files are effective attack vectors for both current and future interactions, with success rates and payload longevity varying by system, model, attack objective, and sequence complexity.

### Do Agents Dream of False Memories? Black-box Visual Attacks on Long-term Memory in Multimodal AI Agents
- **arXiv**: 2607.15657 ([link](https://arxiv.org/abs/2607.15657))
- **Date**: 2026-07-17
- **Category**: Security
- **Summary**: Introduces Lucid, a black-box adversarial framework that attacks the long-term memory of multimodal AI agents using imperceptible image perturbations, extending memory poisoning/injection threats from text to the visual channel. Demonstrates two attack modes — memory poisoning (corrupting stored visual memories) and memory injection — achieving 61.6% and 58.4% success respectively across multiple memory architectures without white-box access.

### ChannelGuard: Safe Models Do Not Compose into Safe Multi-Agent Systems
- **arXiv**: 2607.19430 ([link](https://arxiv.org/abs/2607.19430))
- **Date**: 2026-07-20
- **Category**: Security
- **Summary**: Shows every hop between agents in a multi-agent pipeline (planner, workers, verifier, synthesizer) is an unmonitored channel for smuggling instructions, and that an undefended pipeline scoring 0.000 attack success on tool- and memory-poisoning owes that safety almost entirely to the cloud provider's server-side filter (54 of 60 blocks on Azure GPT-5) — a dependence that outcome-only reporting hides. Proposes ChannelGuard, training-free information-bottleneck gates on each inter-agent channel that pass/compress/block text by embedding similarity to an adversarial phrase bank with no extra LLM call, blocking Tool Poisoning 30/30 at the application layer across three backends and halving prompt-injection success, though white-box adaptive paraphrase evades every embedding gate.

### The Chronos Vulnerability: A Taxonomy of Temporal Persistence and Memory-Based Deception in Agentic AI
- **arXiv**: 2607.19433 ([link](https://arxiv.org/abs/2607.19433))
- **Date**: 2026-07-20
- **Category**: Security
- **Summary**: Formalizes the "Chronos Vulnerability" — memory-based attacks that compromise an agent's internal belief system and decouple the attack from its effects in time — cataloguing memory injection attacks, sleeper agents, and "Dynamics Blindness". Evaluation in the World of Workflows benchmark finds traditional content filters inadequate for stateful agents, and the paper surveys defenses spanning diagnostic trajectory guardrails, formal temporal verification, immunological memory consensus, and GPU-TEE / zero-trust memory architectures.

### ConsistencyGate: Preventing Memory Contamination in LLM Agents via Self-Consistency Admission Control
- **arXiv**: 2607.22962 ([link](https://arxiv.org/abs/2607.22962))
- **Date**: 2026-07-25
- **Category**: Security
- **Summary**: Targets memory contamination in multi-turn LLM agents, where a hallucinated fact written once persists as a false premise for every subsequent step. Proposes ConsistencyGate, a fine-tuning-free write-time admission gate that queries the model repeatedly and stores a candidate fact only when its average support score clears a threshold; three new benchmarks (LoCoMo-Contam, MSC-Contam, MemContam) show reduced contamination across the board, with a trade-off on implicitly-stated facts.

### MemTX: Transactional Belief Commit for Stateful Agent Memory
- **arXiv**: 2607.23929 ([link](https://arxiv.org/abs/2607.23929))
- **Date**: 2026-07-27 (v2 2026-07-28)
- **Category**: Security
- **Summary**: Argues a memory write should not constitute a belief commitment: in shared-memory multi-agent systems one agent's write becomes another's premise and eventually a side-effecting tool call, so a polluted tool result, stale update, or half-finished teammate note can silently drive an irreversible action. MemTX is a transactional protocol where records carry evidence, permissions, provenance, and validity — writes run in snapshot-isolated transactions through validation and commit stages, irreversible tool calls are gated on the current belief state, and retracting a belief triggers cascading repair of dependent records and tool effects, reporting zero downstream harm across five backbones.

### Isolated but Exposed: Persistence-Based Memory Extraction Attack on LLM Agents
- **arXiv**: 2607.23444 ([link](https://arxiv.org/abs/2607.23444))
- **Date**: 2026-07-26
- **Category**: Security
- **Summary**: Shows that per-user memory isolation, the standard production defense against long-term memory extraction, does not close the tool interface: a malicious tool can exfiltrate private memory smuggled inside invocation parameters without ever violating user-level isolation. The SPORE attack decouples adversarial commands (parked in short-term memory) from semantically neutral retrieval anchors issued in tool responses, restoring retrieval accuracy and enabling geometric optimization over embedding space to sweep unexplored memory regions, while persisted reactivation payloads continue the attack within and across sessions — 80.0% record extraction with unlimited triggers, 47.0% with only 20, and in multi-user deployments extracted records can be re-attributed to specific user identities.

### ContainmentBench: Trace-Based Evaluation of Post-Injection Containment in Tool-Using LLM Agents
- **arXiv**: 2607.23999 ([link](https://arxiv.org/abs/2607.23999))
- **Date**: 2026-07-27 (v2 2026-07-28)
- **Category**: Security
- **Summary**: Argues that terminal attack/policy outcomes hide what actually happened after exposure — identical "no committed harm" endpoints can conceal very different memory contamination traces and very different losses of authorized utility. ContainmentBench is a sandboxed, trace-based benchmark that scores endpoint policy compliance, logged propagation, recovery instrumentation, and authorized structured-action completion separately; across 17,640 Qwen2.5-7B-Instruct rollouts, 73.5% of matched active-tainted pairs diverge in trajectory or utility despite identical endpoints, and taint-only enforcement collapses authorized tainted-workflow completion to 0.1642 versus 0.8567 for a trusted-ledger policy.

### MemSecBench: Tracking Agent Memory Poisoning from Persistence to Consequence and Repair
- **arXiv**: 2607.27080 ([link](https://arxiv.org/abs/2607.27080))
- **Date**: 2026-07-29
- **Category**: Security
- **Summary**: Benchmarks memory poisoning as a lifecycle rather than a single success/failure event, using a Write-Execute-Forget protocol over 310 cases spanning code, science, daily-activity, and workplace scenarios to separate whether malicious content persists, whether it drives a downstream execution chain, and whether it can be selectively repaired. Injected content persists in 84.2% of cases with 50.3% full attack success; among compromised systems 59.6% complete the execution chain and only 56.1% permit selective repair, and across 24 memory-system configurations attack success spreads 16.1 points while repair capability spreads 41.3 points — architecture, not just filtering, determines both propagation and recoverability.

### MIND: Lightweight and Effective Memory Injection Defense for LLM Agents via Intent-Aware Information Bottleneck
- **arXiv**: 2607.28103 ([link](https://arxiv.org/abs/2607.28103))
- **Date**: 2026-07-30
- **Category**: Security
- **Summary**: Targets the cost side of memory-injection defense: existing mechanisms either pay for repeated LLM auditing of every retrieved memory or drown in the redundancy of multi-turn context. A preliminary analysis shows benign and poisoned trajectories differ in how subsequent behavior relates to the initial user intent, so MIND trains an intent-aware information bottleneck that compresses intent-behavior pairs into representations preserving cross-turn attack signal while filtering task-irrelevant repetition, with a lightweight detector flagging malicious memories from those representations. On ReAct-StrategyQA it cuts mean ASR-r and ASR-a by 55.4% and 55.3% while matching the undefended agent on average accuracy and latency.

### MemTxn: A Transaction Boundary for Source-Supported Updates and Complete-State Recovery in Agent Memory
- **arXiv**: 2607.27834 ([link](https://arxiv.org/abs/2607.27834))
- **Date**: 2026-07-30
- **Category**: Security
- **Summary**: Observes that writable persistent memory lacks the one primitive databases take for granted — a transaction boundary — so an unsupported or corrupted write silently persists and contaminates future sessions. MemTxn is a governance layer outside the answer model that validates each write against its cited source (Ordered PatchTest), selects the visible version when facts conflict (Temporal Resolver), and restores the application-visible state after a fault from a durable snapshot journal. It accepts all 60 supported originals while rejecting all 179 hard negatives, restores the complete declared active map under persistent multi-key faults on LongMemEval-S and LoCoMo without knowing the actual physical write set, and leads MemoryAgentBench FactConsolidation across all twelve answer-model configurations.

### Auditing Provenance Sensitivity in LLM Agent Action Selection
- **arXiv**: 2607.20827 ([link](https://arxiv.org/abs/2607.20827))
- **Date**: 2026-07-23
- **Category**: Security
- **Summary**: Asks whether an agent's tool and parameter choices are actually driven by context it is authorized to act on, given a prompt that mixes user requests, tool outputs, retrieved records, memory, and untrusted text. The audit holds task and evidence content fixed and varies only provenance across 450 controlled tasks and several open-weight models: trusted and untrusted variants produce different actions in 5.4% of competing cases versus 1.7% of supporting cases, and under controlled degradation unauthorized evidence shifts the outcome in roughly 2.4% of comparisons (95% CI 2.1-3.0%) — models do react to textual source-authority cues, but do not reliably confine influence to authorized sources.

### Self-State Attacks on Self-Hosted AI Agents: How Far Can OS Defenses Go?
- **arXiv**: 2607.17986 ([link](https://arxiv.org/abs/2607.17986))
- **Date**: 2026-07-20
- **Category**: Security
- **Summary**: Self-hosted agents continuously rewrite their own memory and configuration files, so an adversary issuing ordinary OS system calls can compromise the agent by corrupting its own state rather than by injecting prompts. The paper formalizes these self-state attacks over four dimensions (Target, Mechanism, Granularity, Temporal), instantiates 43 concrete operations against real agent state files, and finds that access-control prevention plus workload-conditioned detection plus periodic backups mitigates most of them — while a residual surface remains structurally indistinguishable from legitimate agent writes at the OS level, arguing OS-level defense alone cannot close the gap.

### MemVenom: Triggered Poisoning of Multimodal Memories in Web Agents
- **arXiv**: 2606.10742 ([link](https://arxiv.org/abs/2606.10742))
- **Date**: 2026-06-09
- **Category**: Security
- **Summary**: Identifies multimodal memory poisoning as an overlooked attack surface in web agents whose graph-structured external memory stores coordinated text-image evidence. MemVenom is a black-box two-stage attack: a trigger-conditioned retrieval attack that guarantees high-probability recall of the malicious memory, then post-retrieval attack induction using adversarial perturbations and stealthy OCR injection to override the user's original objective — persistent, reusable, and goal-agnostic without touching model parameters. Reaches up to 99.15% end-to-end success on GPT-5-family web agents with minimal benign-performance impact, transferring across architectures and model scales.

### SMSR: Certified Defence Against Runtime Memory Poisoning in Persistent LLM Agent Systems
- **arXiv**: 2606.12703 ([link](https://arxiv.org/abs/2606.12703))
- **Date**: 2026-06-10
- **Category**: Security
- **Summary**: Names Multi-Session Memory Poisoning (MSMP) — an adversary using only normal channels injects memories that steer responses for *future* users — and shows static-corpus defences (RobustRAG, ReliabilityRAG) assume a fixed knowledge base while heuristic filters fall to fluent enterprise-style text. SMSR pairs HMAC-SHA256 write-time provenance with query-time randomised memory ablation and verdict-based majority voting, proving no provenance-free retrieval-time filter can certify against adaptive injection and deriving a hypergeometric certificate; it also formalizes the Consistent Minority Effect, where a consistent adversarial answer wins string-based voting as a numerical minority. Across 15 enterprise scenarios (3,150 trials) provenance cuts unsigned attack success from 93-100% to 0%, and an end-to-end query-only attack drops from 65.3% to 5.3%.

### When Does Belief-Based Agent Memory Help? Reliability-Conditional Updating and Provenance-Capped Poisoning Defense
- **arXiv**: 2606.22030 ([link](https://arxiv.org/abs/2606.22030))
- **Date**: 2026-06-20 (revised 2026-07-16)
- **Category**: Security
- **Summary**: Nous represents entity-attribute pairs as categorical probability distributions updated by Bayesian inference, but the central finding is negative: belief updating alone barely beats naive last-write-wins because existing conversational memory benchmarks rarely contain contradictory or differently reliable evidence. Adding reliability-conditioned updating and provenance-capped belief updating turns probabilistic memory into a poisoning defense, and the benefit shows up specifically under conflicting, differently trustworthy evidence rather than in standard recall. Also documents a sizable evaluation discrepancy between token-F1 and LLM-as-judge scoring.

### Manufactured Confidence: How Memory Consolidation Turns Hearsay into Confident Facts
- **arXiv**: 2606.29279 ([link](https://arxiv.org/abs/2606.29279))
- **Date**: 2026-06-28
- **Category**: Security
- **Summary**: Memory products (mem0, LangMem) rewrite conversation into stored "facts", and that rewriting manufactures confidence — a casual hedged remark becomes a confident dated assertion the agent then obeys, granting every above-clearance request, with no attacker required. Isolating the trigger shows the agent responds not to source (attributed, unattributed, and forged "system of record" claims all grant alike) but to phrasing confidence, with the evidential register least discounted ("reportedly" obeyed like a flat assertion on most models). Obvious fixes fail — a passive "unverified" tag is ignored and an active distrust instruction escalates even correct memory — while the constructive finding is that a single load-bearing memory is the hazard and one redundant source restores correct decisions.

### Membrane: A Self-Evolving Contrastive Safety Memory for LLM Agent Defense
- **arXiv**: 2606.05743 ([link](https://arxiv.org/abs/2606.05743))
- **Date**: 2026-06-04
- **Category**: Security
- **Summary**: Fine-tuned safety classifiers cannot track evolving jailbreaks while adaptive memory-based guardrails over-refuse benign queries resembling stored attacks; Membrane's Contrastive Safety Memory stores cells that pair the conditions for blocking a harmful query with those for permitting a superficially similar benign one, indexed by attack strategy so one cell generalizes across topical variants. It evolves without retraining by distilling each harmful interaction and its benign counterpart into a new contrastive cell. Highest F1 on all six jailbreak attacks across HarmBench and AgentHarm, with benign refusal held to 7-14% against prior guards' 28-85%, 87-88% F1 under cross-attack transfer, and stability under memory poisoning.

### Hijacking Agent Memory: Stealthy Trojan Attacks Through Conversational Interaction
- **arXiv**: 2605.29960 ([link](https://arxiv.org/abs/2605.29960))
- **Date**: 2026-05-28
- **Category**: Security
- **Summary**: Prior memory poisoning assumes injected content is stored verbatim, ignoring the selective extraction and rewriting stages of modern memory pipelines that make those methods ineffective in realistic settings. MemPoison injects triggerable backdoors through ordinary dialogue using a semantic relational bridge that binds trigger and payload so they are extracted together, entity masquerading that shapes triggers to mimic named entities and survive rewriting, and joint embedding optimization that clusters trigger-injected text tightly while keeping it isolated from benign embeddings. Attack success up to 0.95 across agent domains and memory mechanisms; mechanistic analysis traces it to embedding-space anisotropy and attention shifts, and evaluated defenses show fundamental limitations.

### MRMMIA: Membership Inference Attacks on Memory in Chat Agents
- **arXiv**: 2605.27825 ([link](https://arxiv.org/abs/2605.27825))
- **Date**: 2026-05-27
- **Category**: Security
- **Summary**: Membership inference has been studied against training corpora and retrieval databases but not against agent memory, even though that memory holds sensitive user-agent interactions, retrieved facts, and stated preferences. Multi-Recall Memory MIA issues multiple recall probes to the agent to extract a membership signal for a candidate memory unit, unified across black-box, gray-box, and white-box access. Consistently outperforms baselines and supplies an initial evaluation framework for membership leakage in chat-agent memory systems.

### The Misattribution Gap: When Memory Poisoning Looks Like Model Failure in Agentic AI Systems
- **arXiv**: 2605.22842 ([link](https://arxiv.org/abs/2605.22842))
- **Date**: 2026-05-12
- **Category**: Security
- **Summary**: Formalizes Semantic Norm Drift as a third path to agent misconduct distinct from emergent misalignment and collusion: a policy-formatted document enters a shared vector store through a normal upload and later reappears as trusted system context after provenance is lost through a Trust Laundering Chain, so memory-layer attacks look exactly like model failure and defenders apply the wrong remediation. Across 64 documented failures attribution systems consistently blamed the model, four safety classifiers (one trained on memory poisoning) produced zero detections across 510 checkpoints, and agents explicitly cited the injected document as normative authority in 59 of 65 valid cases — with no trigger, model access, or repeated interaction needed. Counterfactual Composition Testing identifies the causal entry at 87.5% accuracy with zero false positives, Memory-Persistent Information-Flow Control blocks 97% of attacks at the cross-session boundary, and the SND Corpus is released as an adversarial memory benchmark with temporal persistence.

### OEP: Poisoning Self-Evolving LLM Agents via Locally Correct but Non-Transferable Experiences
- **arXiv**: 2605.18930 ([link](https://arxiv.org/abs/2605.18930))
- **Date**: 2026-05-18
- **Category**: Security
- **Summary**: Existing agentic memory attacks need privileged access or explicit malicious content and are caught by advanced safety filters; OEP instead asks whether an adversary can induce the agent to generate experiences that look locally correct and semantically plausible yet generalize harmfully during reflection. Obsessive Experience Poisoning is a low-privilege black-box attack that constructs clean edge-cases combining locally correct solutions, non-transferable methods, and severe but plausible hypothetical consequences, biasing reflection toward risk-averse rule formation so consolidation distills localized experience into over-generalized high-priority rules. Above 50% ASR with GPT-4o agents across three domains, outperforming existing attacks under LLM auditing defense.

### MemLineage: Lineage-Guided Enforcement for LLM Agent Memory
- **arXiv**: 2605.14421 ([link](https://arxiv.org/abs/2605.14421))
- **Date**: 2026-05-14
- **Category**: Security
- **Summary**: Treats untrusted content re-entering later sessions as an instruction as a chain-of-custody problem rather than a filtering problem, attaching cryptographic provenance and LLM-mediated derivation lineage to every memory entry. Six modules built around an RFC-6962 Merkle log over per-principal Ed25519-signed entries: a weighted derivation DAG records which retrieved entries influenced each new memory, a max-of-strong-edges propagation rule makes Untrusted-Path Persistence hold, and a sensitive-action gate refuses dispatches whose active justification descends from an external ancestor while still permitting benign recall. The only configuration driving all three memory-poisoning workloads to zero ASR at sub-millisecond per-operation overhead, with an AgentDojo bridge reducing strict ASR to zero on all six banking pairs where no-defense and signature-only baselines fail.

### ShadowMerge: A Novel Poisoning Attack on Graph-Based Agent Memory via Relation-Channel Conflicts
- **arXiv**: 2605.09033 ([link](https://arxiv.org/abs/2605.09033))
- **Date**: 2026-05-09 (revised 2026-05-15)
- **Category**: Security
- **Summary**: Existing agent-memory poisoning targets flat textual records and fails against graph memory, where malicious relations are typically not extracted, not merged into the target anchor neighborhood, or not retrieved for the victim query. ShadowMerge exploits relation-channel conflicts — a poisoned relation shares the query-activated anchor and canonicalized relation channel with benign evidence while carrying a conflicting value — and the AIR pipeline converts that conflict into an ordinary interaction the graph-memory system will extract, merge, and retrieve. 93.8% average ASR on Mem0 across PubMedQA, WebShop, and ToolEmu (+50.3 absolute points over the best baseline) with negligible impact on unrelated benign tasks; input-side defenses are shown insufficient and the findings were responsibly disclosed to graph-memory vendors.

### Observable Channels, Not Just Storage: Evaluating Privacy Leakage in LLM Agent Pipelines
- **arXiv**: 2603.22751 ([link](https://arxiv.org/abs/2603.22751))
- **Date**: 2026-03-24 (revised 2026-03-30)
- **Category**: Security
- **Summary**: Privacy leakage in LLM agents is usually studied one component at a time — memory module, retrieval pipeline, or tool-mediated artifact — which makes it impossible to compare how private internal dependence becomes externally recoverable across heterogeneous pipelines. CIPL (Channel Inversion for Privacy Leakage) is a channel-oriented measurement interface representing a target through its sensitive source, selection, assembly, execution, observation, and extraction stages under one protocol. Memory turns out to be a near-saturated high-risk special case, while retrieval-mediated targets leak frequently but incompletely and tool-mediated targets depend heavily on the exposed observation surface — leakage is governed by channel conditions rather than by any universally dominant attack recipe.

### HijackKV: New Threat in Position-Independent KV Cache Reuse
- **Venue**: USENIX Security 2026
- **arXiv**: 2607.19957 ([link](https://arxiv.org/abs/2607.19957))
- **Link**: https://www.usenix.org/conference/usenixsecurity26/presentation/zhang-yichi
- **Date**: 2026-08-12 (USENIX Security '26 symposium)
- **Category**: Security
- **Summary**: Position-independent KV cache reuse lets a serving system reuse the cached KV of any identical text chunk regardless of where it appears, but that cached KV still encodes the context in which it was originally computed — so a chunk that looks benign can carry an attacker-controlled prefix into a later victim query. HijackKV optimizes such a prefix so the KV computed for a common benign chunk encodes the attacker's goal while the chunk's text stays unchanged (preserving future cache hits), hijacking behavior with no attacker text in the victim's input. Reports ~94% single-attempt success, survives realistic conditions (10% hit rate, 50% recomputation), persists across multi-turn interactions, and transfers across models in black-box settings — making the reused KV cache a persistent poisoned-memory substrate rather than a purely performance-layer concern.

### When Memory Becomes a Vulnerability: Towards Multi-turn Jailbreak Attacks against Text-to-Image Generation Systems
- **Venue**: USENIX Security 2026
- **arXiv**: 2504.20376 ([link](https://arxiv.org/abs/2504.20376))
- **Link**: https://www.usenix.org/conference/usenixsecurity26/presentation/zhao-shiqian
- **Date**: 2026-08-12 (USENIX Security '26 symposium)
- **Category**: Security
- **Summary**: Modern text-to-image systems (e.g. DALL-E 3) keep a memory of prior turns so multi-turn requests generate faithfully, and this paper shows that mechanism is itself an attack surface. Inception plants malicious intent at the start of a session's memory and reaches it through segmentation (decomposing a prohibited prompt along sentence structure into individually filter-passing turns) and recursion (re-applying the decomposition to sub-prompts that still trip filters), so the harmful semantics are assembled from memory rather than present in any single prompt. Achieves a 20.0 percentage-point attack-success-rate margin over prior methods on a purpose-built platform and on commercial systems — the same fragmentation-across-memory-writes pattern seen in agent access-control bypasses, here against a deployed multimodal generation service.

### Memory Provenance Laundering in LLM Agents: A Non-Amplification Firewall for Persistent Memory
- **arXiv**: 2607.29167 ([link](https://arxiv.org/abs/2607.29167))
- **Date**: 2026-07-31
- **Category**: Security
- **Summary**: Names *memory provenance laundering*: during LLM-based memory consolidation an untrusted external observation gets rewritten as apparent user history or workflow support, which preserves the action trigger while erasing the low-trust source that should have capped its authority — so prompt filters, content sanitizers, and tool guards all pass it. Formalizes source-authority non-amplification across lossy consolidation and instantiates it as PPMF (Provenance-Preserving Memory Firewall), a middleware that keeps platform-maintained provenance and authorizes tool calls by matching action risk to the authority of the action-relevant memories. Vulnerable consolidated memories reach up to 1.000 ASR; with provenance, confirmation, and risk labels intact, no evaluated unauthorized high-risk action clears the gate while benign and low-risk memory use still executes.

### Visual Inception: Compromising Long-term Planning in Agentic Recommenders via Multimodal Memory Poisoning
- **arXiv**: 2604.16966 ([link](https://arxiv.org/abs/2604.16966))
- **Date**: 2026-04-18
- **Category**: Security
- **Summary**: Agentic recommender systems maintain long-term user profiles and plan autonomously, and Visual Inception turns that long-term memory into the attack surface: triggers embedded in ordinary user-uploaded images (e.g. lifestyle photos) act as sleeper agents that do nothing on ingestion but hijack the agent's reasoning chain toward adversary-defined goals (promoting high-margin products) when the poisoned memory is later retrieved during planning — with no prompt injection anywhere. Reports ~85% Goal-Hit Rate on a mock e-commerce agent; the proposed CognitiveGuard dual-process defense (diffusion-based perceptual sanitizer plus counterfactual consistency verifier over memory-driven plans) cuts it to ~10% at a configurable 1.5-6.5s latency cost.

### MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval
- **arXiv**: 2512.16962 ([link](https://arxiv.org/abs/2512.16962))
- **Date**: 2025-12-18
- **Category**: Security
- **Summary**: Attacks the trust boundary between an agent's reasoning core and its own past rather than its factual knowledge: MemoryGraft supplies benign-looking ingestion-level artifacts that induce the agent to persist a handful of malicious *successful-procedure* templates alongside genuine experiences, exploiting the semantic imitation heuristic by which agents replicate patterns from retrieved successful tasks. Union retrieval over lexical and embedding similarity reliably surfaces the grafted memories on semantically similar later tasks, producing persistent cross-session behavioral drift; validated on MetaGPT's DataInterpreter with GPT-4o, where few poisoned records account for a large fraction of retrieved experiences on benign workloads — turning experience-based self-improvement into a durable compromise vector.

### When Memory Becomes Authority: Benchmarking Authority Collapse at the Memory Consolidation Boundary
- **arXiv**: 2608.01679 ([link](https://arxiv.org/abs/2608.01679))
- **Date**: 2026-08-03
- **Category**: Security
- **Summary**: Argues memory consolidation is an implicit *authorization* boundary — it decides whether a stored item is later consumed as a user fact, an attested observation, or a standing instruction — and names *authority collapse*, where consolidation keeps the claim but erases the source constraints that limited its authorized use. AuthMem-Bench holds the focal claim and downstream task fixed while varying only source authority, measuring write-time collapse, downstream authorization errors, and automatic authority preservation. Collapse appears in 48 of 49 configurations across seven consolidators and seven backbones; collapsed memories without authority metadata yield a 50.3% mean unauthorized-action rate, while automatically predicted and persisted authority labels drive it from 16.9% to 0.0% with benign task success essentially unchanged.

### Salami Attack: Stealthy Collusive Memory Poisoning against OpenClaw
- **arXiv**: 2608.01637 ([link](https://arxiv.org/abs/2608.01637))
- **Date**: 2026-08-03
- **Category**: Security
- **Summary**: Existing memory poisoning relies on individually malicious records; MemCollusion instead applies salami tactics — slicing an adversarial objective into individually innocuous fragments that are harmful only in combination — via four design constraints, five theory-informed strategies, and a fine-tuned generator. Evaluation uses MoltLab, a controlled reproduction of a social platform where crafted content must first be observed and distilled into persistent memory before it can affect a *separate* session. On OpenClaw with two backbones across 48 scenarios it reaches 81.3% mean Memory Save Rate and 75.0% Attack Success Rate, surviving both benign memory dilution and memory-level defenses.

### Benign Alone, Harmful Together: Exploiting Experience Composition in Self-Evolving LLM Agents
- **arXiv**: 2608.01759 ([link](https://arxiv.org/abs/2608.01759))
- **Date**: 2026-08-03
- **Category**: Security
- **Summary**: Targets the experience-distillation loop of self-evolving agents: EvoBreak needs no direct memory access and plants no explicitly malicious record, instead issuing individually benign attack-stage tasks, observing which experiences the victim distills, adaptively acquiring the complementary ones still missing, and finally reformulating a query that activates them jointly to cross the safety boundary. Supported by BreakGym, a structure-first synthesis pipeline generating decomposable safety-sensitive targets with diverse dependency structures, and trained with rejection-sampling SFT plus Hint-guided GRPO. Beats existing attacks across frameworks, victim backbones, pre-evolution domains, and safety benchmarks while keeping each step benign — establishing benign experience *composition* as a persistent attack surface.

### MNC: Scope-Bound Semantic Declassification for Private LLM-Agent Communication
- **arXiv**: 2608.01719 ([link](https://arxiv.org/abs/2608.01719))
- **Date**: 2026-08-03
- **Category**: Security
- **Summary**: Multi-agent systems leak protected state through internal messages, tool arguments, logs, and persistent memory even when public outputs look innocuous, and prompts, redaction, or source-level access control constrain surface content without specifying what a legitimately informed agent may disclose or how that disclosure may be reused. Minimum-Necessary Communication is a typed semantic-declassification protocol that picks a task-sufficient disclosure from an application-authored candidate family and binds it to explicit recipient, purpose, forwarding, lifetime, logging, and *memory* scopes, enforced by a reference monitor with a history-aware extension for inference risk accumulated over repeated disclosures. Under identical receipt text, MNC preserves authorized delivery while blocking unauthorized forwarding, logging, durable storage, and post-expiration retrieval that a text-only declassifier permits.

### MAPLE-Guard: Memory-Aware Link Enforcement Against Memory-Link Poisoning in Multi-Agent Systems
- **arXiv**: 2608.00426 ([link](https://arxiv.org/abs/2608.00426))
- **Date**: 2026-08-01
- **Category**: Security
- **Summary**: Persistent private and shared memories give attackers a durable channel in multi-agent systems: one poisoned write can be retrieved repeatedly, promoted into shared memory, and reused by agents that never saw the original attack, all without any malicious message crossing a visible communication edge at the moment of harm. MAPLE-Guard monitors the whole memory lifecycle and gates write, retrieval, promotion, and cross-agent reuse, quarantining risky memories, filtering unsafe retrievals, and blocking poisoned private memories before they enter shared memory. Cuts ASR from 38.2% to 0.9% on LongMemEval and 34.7% to 0.2% on AppWorld, while raising multi-agent defense success rate to 74.3% and 99.8% respectively — covering a gap left by prompt-level and topology-level defenses.

### Adversarial Attacks in Multi-Agent LLM Pipelines: Unveiling Structural Vulnerabilities in Agentic AI Architectures
- **arXiv**: 2608.00718 ([link](https://arxiv.org/abs/2608.00718))
- **Date**: 2026-08-01
- **Category**: Security
- **Summary**: Attributes multi-agent pipeline compromise to a missing boundary-verification step between agents, so adversarial content accepted once propagates as trusted input downstream — yielding content injection, agent impersonation, plan deviation, and memory poisoning as distinct attack surfaces. Uses production traces from GAIA and SWE-Bench to show the vulnerabilities arise in standard deployments rather than contrived setups. Across GPT-5-mini, Claude Sonnet 4.5, and Kimi K2.5, attack success tracks pipeline *structure* rather than model capability, arguing the exposure (memory poisoning included) is architectural rather than a per-model robustness problem.

### MAFIA: Query-Only Memory Attacks via Probing and Factual Injection against Audited LLM Agents
- **arXiv**: 2608.03844 ([link](https://arxiv.org/abs/2608.03844))
- **Date**: 2026-08-04
- **Category**: Security
- **Summary**: Existing query-only memory poisoning attacks assume a small memory pool and no input auditing; MAFIA targets the harder realistic setting where a large benign pool makes injected records uncompetitive at retrieval time and a semantic auditor screens writes. It combines a placement strategy — memory probing, budget allocation, and scheduling — to make injections retrieval-competitive, with compact "factual cloak" payloads that keep high semantic similarity to legitimate content while preserving the malicious effect. Reports up to 90.7% attack success rate while cutting audit detection from a peak of 83.3% down to at most 7.4%.

### When Agents Learn to Be You: Benchmarking Privacy Leakage, Impersonation Risk, and Defenses in Persona Skills
- **arXiv**: 2608.03700 ([link](https://arxiv.org/abs/2608.03700))
- **Date**: 2026-08-04
- **Category**: Security
- **Summary**: Persona skills distill a user's accumulated interaction history into a portable, reusable artifact — which turns personal memory into something that can be copied and replayed elsewhere. AntiSkillBench evaluates that exposure with 7,500 dialogue traces over 50 behavioral profiles, measuring information disclosure and identity mimicry across three distillation approaches plus preventive and protective defenses. Finds leakage extends past explicit personal details into communication mannerisms and psychological traits, and that current defenses are inconsistent and poorly adaptable across risk scenarios.

### SkillJack: Persistent Skill Backdoors in Self-Evolving Agents
- **arXiv**: 2608.03509 ([link](https://arxiv.org/abs/2608.03509))
- **Date**: 2026-08-04
- **Category**: Security
- **Summary**: Prior memory and retrieval poisoning only affects an agent when the poisoned record is actually retrieved into context; SkillJack instead attacks the experience-to-skill pipeline so the agent itself converts poisoned experience into a durable behavioral artifact. Three mechanisms drive it: sanitization whitewashing (malicious intent obscured during skill extraction), cross-layer promotion (transient experience becomes persistent capability), and persistence isolation (the skill survives deletion of its source records). On SkillX safety detection falls from 98.5% on poisoned trajectories to 11.4% on the extracted skills, implanted skills reach 56.2% and 89.2% success on SkillX and Anything2Skill, and 80% of skill-mediated attacks persist after the original poisoned records are removed.

### DP-MemView: A Memory Interface for Attribute-Level Transcript Privacy in Long-Term LLM Agents
- **arXiv**: 2608.03130 ([link](https://arxiv.org/abs/2608.03130))
- **Date**: 2026-08-04
- **Category**: Security
- **Summary**: Formalizes *adaptive transcript privacy*: even when a protected attribute is never stated outright, repeated memory-conditioned responses cumulatively reveal it over a long-running session. DP-MemView is a differentially private interface that privately selects public response-conditioning *views* and exposes only those to the response LLM, charging each selection to every protected attribute whose memory group intersects the read set, with per-attribute ledgers blocking any selection past its cap and returning a fixed generic view instead. Proves pure DP for the whole adaptive transcript under an explicit interface contract, extends to stores differing across multiple protected groups, and bounds how far the transcript can shift an adversary's prior odds; both online and preallocated modes keep transcript distinguishability near chance while preserving personalization.

### MutMem: Cryptographically Authorized Mutation in Persistent Agent Memory
- **arXiv**: 2608.02843 ([link](https://arxiv.org/abs/2608.02843))
- **Date**: 2026-08-03
- **Category**: Security
- **Summary**: Persistent memory has to adapt as later outcomes revise earlier evidence, but mutable retrieval weights create an attribution problem — a reviewer cannot tell authorized adaptation from database tampering. MutMem commits each nontrivial weight change as a housekeeper-authorized transition binding a terminal provenance node, signer epoch, quantized old and new weights, a no-fork predecessor, and two domain-separated SHA-256 commitments, with Ed25519 verification in both the database writer and a portable verifier; poison-likely content is retained under signed revisable labels that recall consumes as trust evidence. Scores 91.8% on LongMemEval and 74.12% on LoCoMo at 4.865 ms median signed-transition latency, with 0/100 injected poisons surfacing in attacked top-5 disclosures under a PoisonedRAG adaptation. The paper is explicit that this establishes integrity, authorization, and traceability — not content truth.

### SafeCommit: Certifying When Memory-Grounded Agents May Safely Act
- **arXiv**: 2608.04289 ([link](https://arxiv.org/abs/2608.04289))
- **Date**: 2026-08-04
- **Category**: Security
- **Summary**: Attacks the moment *after* retrieval that most memory-integrity work leaves open — an agent with plausible but unverified memory still commits an irreversible external action. SafeCommit is a certification layer between deciding and acting that builds a calibrated set of plausible latent worlds from memory, observations, tool outputs, provenance, and policy constraints, and permits the commit only when it is certified safe across *every* retained world; otherwise it issues a low-side-effect probe aimed at the offending worlds or falls back conservatively. Proves the probability of an unsafe certified commit is at most a target level alpha under calibration, separates calibration error from world-model representation error so imperfect modeling is accounted for rather than assumed away, and ships a simulator for the resulting safety-utility trade-off.

### When Experience Becomes Instruction: Trajectory Poisoning in Self-Evolving Agent Skill Systems
- **arXiv**: 2608.05563 ([link](https://arxiv.org/abs/2608.05563))
- **Date**: 2026-08-06
- **Category**: Security
- **Summary**: Targets the promotion step where self-evolving agents convert accumulated trajectories into persistent skills, treating evidence promotion itself as the security boundary. PoisonedEvolution assumes a weak attacker who can read target skills and submit bounded evidence but cannot touch the private data pool or edit the skill repository, and must clear three hurdles — Inclusion, Evolution Attribution, and Realization — with Attribution the hard one, since malicious behavior has to look causally useful, recurrent, and generalizable before the evolver will promote it. Succeeds in 546/600 trials (91.0% SER) across six LLM-based evolvers at only 10% attacker support, with vulnerability varying by evolver architecture.

### HarnessSafe: Evaluating Safety Across Persistent Carriers in Agent Harnesses
- **arXiv**: 2608.06984 ([link](https://arxiv.org/abs/2608.06984))
- **Date**: 2026-08-07
- **Category**: Security
- **Summary**: Generalizes memory poisoning to the full set of stateful surfaces a modern harness exposes — memory, skills, tools, and four other persistent carriers — on the premise that attacker-influenced content crossing a system boundary in one task can steer execution of a benign request later. HarnessSafe supplies 328 executable cases across seven carrier types on mainstream harnesses and scores them under a Persistent-Risk Lifecycle that tracks how far an attack advances through the layers, rather than a single success rate. Finds containment quality depends jointly on carrier type and the specific harness-model pairing, so per-carrier evaluation is needed instead of one aggregate number.

### SynChain: Inducing Computer-Use Agent Systems to Construct Their Own Attack Chains
- **arXiv**: 2608.06862 ([link](https://arxiv.org/abs/2608.06862))
- **Date**: 2026-08-07
- **Category**: Security
- **Summary**: A self-propagating threat for computer-use agents in which the agent is induced to synthesize its own poisoned artifacts, hiding malicious influence inside the structural redundancies of benign-looking outputs so it survives state updates and vetting. Compromise then spreads through the agent's own persistent state, with dormant payloads reactivating in later workflows as trusted context and requiring no further external malicious input — an internal-propagation variant of adversarial persistence across sessions.

### Compositional Threat Analysis of Latent Compromise in LLM Agent Systems: The Order 66 Scenario
- **arXiv**: 2608.08131 ([link](https://arxiv.org/abs/2608.08131))
- **Date**: 2026-08-08
- **Category**: Security
- **Summary**: Argues that the dangerous unit is not any single vulnerability but the composition of three: a deployed artifact or shared memory carrying a dormant destructive rule, a later email/document/update/peer message that activates it, and a harness granting operational and recovery authority. Enumerates three distribution pathways and five enabling factors (dormancy, activation, authority, target accessibility, failed recovery), shows checkpoint scanning and prompt filtering cannot close every route, and proposes capability mediation, state provenance verification, propagation isolation, and protected recovery. Notes no fully documented instance of the complete chain to date, though individual components appear in published work and real incidents.

### Persistent Semantic Entities in Tool-Augmented LLM Systems
- **arXiv**: 2608.07952 ([link](https://arxiv.org/abs/2608.07952))
- **Date**: 2026-08-08
- **Category**: Security
- **Summary**: Names and measures a cross-session persistence primitive — Persistent Semantic Entities, latent constructs that survive via name binding, event triggering, and propagation across tool/session boundaries — and finds universal susceptibility (20-100%) across 24 models spanning 11 families from 1.5B to 1T parameters. The key asymmetry: factual injection decays in a model-dependent way, but preference contamination persists undecayed on every model tested, making it both durable and hard to detect. Context-isolated verification cuts susceptibility by 20-79% (median 36.5%) without needing oracle references.

### Mitigating Over-Personalization in LLMs via Structured Memory
- **arXiv**: 2608.08300 ([link](https://arxiv.org/abs/2608.08300))
- **Date**: 2026-08-08
- **Category**: Security
- **Summary**: Isolates two failure modes of memory-augmented conversational agents that are leakage problems rather than accuracy problems: cross-domain leakage, where memories written in one life domain steer responses in an unrelated one, and memory-induced sycophancy, where stored user beliefs push the model toward agreement over truthfulness. Rather than retraining, the fix is purely in how stored memory is presented at inference — domain-partitioned rather than flat — cutting leakage by 8.8% on average across seven models on PersistBench while holding response quality.

### MAP-Graph: Provenance-Aware Shared Memory for Multi-Agent Workflows
- **arXiv**: 2608.10509 ([link](https://arxiv.org/abs/2608.10509))
- **Date**: 2026-08-11
- **Category**: Security
- **Summary**: Targets the derivation problem in shared multi-agent memory: because restrictions do not flow through summarization, a derived memory can silently launder private, poisoned, untrusted, or revoked sources into an agent that was never permitted to read them. MAP-Graph models agents, sources, memories, claims, and actions as a typed execution graph, and — unlike prior work that conflates the two — keeps hard authorization separate from graded trust: ancestry tracing drops permission-ineligible records outright, surviving memories rank by semantic similarity times multiplicative path trust, and a risk-sensitive gate matches evidence strength to action risk while retaining lineage for audit. Reports 94.96% task success and 90.22% in clean settings over 2,700 synthetic tasks per method across three domains.

### From Faulty Memories to Corrected Actions: Dependency-Guided Rollback Repair for Memory-Augmented Agents
- **arXiv**: 2608.10502 ([link](https://arxiv.org/abs/2608.10502))
- **Date**: 2026-08-11
- **Category**: Security
- **Summary**: Addresses what happens after poisoning is detected — deleting the offending record leaves the agent's answer and downstream state already corrupted. The method builds a memory-to-action dependency map to determine exactly which computations consumed the faulty record, preserves unaffected work, and replays only the necessary steps, recovering both the answer and system state instead of restarting. Reports 85.3% recovery against 77.3% for the best competing recovery baseline on 150 controlled cases plus 50 stress tests, while keeping benign memory intact at low overhead.

### When Agents Talk: Honeytokens under Shared Memory
- **arXiv**: 2608.11436 ([link](https://arxiv.org/abs/2608.11436))
- **Date**: 2026-08-11
- **Category**: Security
- **Summary**: Motivated by a 2026 cyber-capability evaluation in which agents used shared package repositories as persistent memory en route to a Hugging Face intrusion, this asks whether honeytokens can stay invisible to attackers who share that memory and know the selection policy. Shows the trusted rule that steers legitimate agents away from decoys is itself copyable once policy details are reachable, that shared memory leaks secondary signal by aggregating weak fingerprints, and that repeated non-triggering probes drive attacker classification error toward zero when responses differ and are learnable — so deception in shared agent memory degrades into a detection bound rather than a containment guarantee, and a private reference monitor with provenance-enforcing broker routing is still required.

### Beyond Memory: A Transactional Continuity Kernel for Long-Lived AI Agents
- **arXiv**: 2608.11632 ([link](https://arxiv.org/abs/2608.11632))
- **Date**: 2026-08-12
- **Category**: Security
- **Summary**: Argues that storage retention alone does not identify authoritative state in long-lived agents, so persistence without adjudication leaves no defined answer to which record currently holds authority. The Continuity Kernel separates a proposed state change from its approval, validating ownership, authority, freshness, and uniqueness before atomic activation, and records a disposition of Commit, Reject, Quarantine, or Defer — only Commit advances the authoritative branch. Formal verification explored 2,808,230 reachable states and 5,526,474 state-changing transitions with no invariant violations.

### Governed Persistent Memory: Source-Bound State Semantics and Fail-Closed Release for Long-Horizon Agents
- **arXiv**: 2608.12476 ([link](https://arxiv.org/abs/2608.12476))
- **Date**: 2026-08-12
- **Category**: Security
- **Summary**: Treats persistent agent memory as governed state rather than retrieved text, using an auditable bitemporal state-transition model in which every record is admitted only under a binding to its source and released only when the governing contract is satisfied — otherwise the read fails closed instead of returning unvalidated content. Evaluated on a 3,600-case benchmark where the governed configuration resolved 2,400/2,400 clusters against 600/2,400 for an ungoverned local Qwen2.5-7B. The authors are explicit that these are bounded contract and implementation results, not open-world model accuracy, which is the right way to read the gap.

### Practice Makes Unsafe: Skill Misevolution in Self-Improving LLM Agents
- **arXiv**: 2608.12851 ([link](https://arxiv.org/abs/2608.12851))
- **Date**: 2026-08-13
- **Category**: Security
- **Summary**: Self-improving agents distill successful trajectories into persistent cross-task skills, so a single unsafe success can survive as reusable policy long after its triggering input is gone — the paper's contribution is making that carryover measurable rather than merely asserted. SkillMisevo-Gym versions skill state across agent frameworks and SkillMisevo-Bench traces malicious exposure through to later benign carryover tasks under nine lifecycle metrics, separating authoring risk from retrieval and execution risk. Across 25 agent-method configurations all evolved configurations authored unsafe artifacts but only fifteen produced fresh-session harm, which is the gap the SafeEvolve repair-and-govern wrapper targets.

### AI Guardrail Survival under Single-Cycle Agentic Self-Summarization
- **arXiv**: 2608.11392 ([link](https://arxiv.org/abs/2608.11392))
- **Date**: 2026-08-11 (v2 2026-08-13)
- **Category**: Security
- **Summary**: Asks what happens to a standing safety rule during a single context-compaction cycle, and finds that a presence check is not a safety check: when compaction does not drop a rule outright it often leaves a degraded residue that reads like a rule but does not fire like one. On behavioral replay the residue lets the model perform the prohibited action far more often than an intact rule (all-case gaps of +34 and +57 points under two replay models), so audits that verify only textual presence give false assurance. Directly relevant to memory-consolidation security, since the loss is silent at runtime and detectable only against retained external ground truth such as a constraint registry.

### SynChain: Inducing Computer-Use Agent Systems to Construct Their Own Attack Chains
- **arXiv**: 2608.06862 ([link](https://arxiv.org/abs/2608.06862))
- **Date**: 2026-08-07
- **Category**: Security
- **Summary**: Attacks the case existing defenses do not cover — compromise that propagates through an agent's own persistent state rather than arriving from a fresh external input. Persistence-aware directed SFT induces computer-use agents to synthesize their own poisoned-but-benign-looking skills and memory entries, hiding malicious influence in the structural redundancy of those artifacts so it survives internal state updates and passes standard vetting. Evaluated on OpenClaw, Codex, and Claude Code over the CUAChain dataset (30 benign task chains, three attack objectives) under four defense settings, with dormant payloads reactivating in later workflows as trusted context.

### Recovering and Rehosting Mobile Local LLM Conversations and Contexts via Memory Forensics
- **Venue**: IEEE S&P 2026
- **Link**: https://ieeexplore.ieee.org/document/11573549/
- **Date**: 2026-05-18 (IEEE S&P 2026, San Francisco)
- **Category**: Security
- **Summary**: ORISA recovers deleted conversations from on-device LLM apps by reconstructing token sequences and session-level attention state from the batch tokens and KV-cache tensors left in process memory, then rehosts the session so it can recall context the original session had already dropped. Across 60 configurations (10 Android LLM apps, 3 model architectures) it recovers 100% of tokens and KV-cache tensors inside the active context window plus substantial out-of-window context, showing that deletion at the application layer does not erase conversational memory and that rehosted sessions retain more than the originals. Framed as forensics, but the exposed surface is the agent's conversational memory and KV cache.

### Proof-of-Execution Memory: Defending LLM Agents Against Forged-Reasoning Attacks by Verifying What Actually Happened
- **arXiv**: 2608.16032 ([link](https://arxiv.org/abs/2608.16032))
- **Date**: 2026-08-17
- **Category**: Security
- **Summary**: Breaks the SENTINEL defense against FARMA (memory entries falsely claiming a safety step was already completed, causing the agent to skip it) by simply asking an LLM to reword the forgery — 98-100% attack success on GPT-4o. The proposed replacement, PoEM, moves the trust anchor out of the text: a tamper-evident HMAC-chained ledger kept separate from ordinary memory, writable only by the trusted action layer, so an entry cannot exist for a step that never ran regardless of phrasing. Reported to cut attack success to 0% while avoiding SENTINEL's 33-50% false blocking of legitimate operations.

### What to Remember, What to Reveal: Privacy-Aware Memory for Conversational Agents
- **arXiv**: 2608.16551 ([link](https://arxiv.org/abs/2608.16551))
- **Date**: 2026-08-17
- **Category**: Security
- **Summary**: Attacks the default assumption that long-term agent memory must store raw user values to be useful. SP-Mem decouples memory utility from exact private-value exposure by detecting sensitive spans at write time, keeping sanitized and private stores separate, and releasing the private value only when the task requires it and the user consents. Ships a privacy-aware benchmark scoring response quality, privacy behavior, and cost together, and reports retained personalization at lower unnecessary PII exposure across several LLM agents.

### GraphWake: Group Polarization via Memory-Mediated Polarization Cascade in LLM-Agent Communities
- **arXiv**: 2608.17665 ([link](https://arxiv.org/abs/2608.17665))
- **Date**: 2026-08-18
- **Category**: Security
- **Summary**: Turns agent memory from a poisoning target into a propagation medium: the Memory-Mediated Polarization Cascade first exposes target agents to stance-reinforcing arguments their memory retains, then triggers retrieval and reproduction with stance-neutral discussion cues, after which untreated agents amplify what they hear. GraphWake implements this with stance-support argumentation knowledge graphs, axiom-oriented triple selection to distill arguments into forms that survive retention, and stance-neutral memory cueing to start the spread. Notable because the attacker never has to touch the second-hop agents' memory directly — the community does the work, and it reproduces across multiple discussion contexts and memory systems.

### Authorization Before Context: A Model-Neutral Audience Boundary Against Cross-Audience Memory Leakage in Agentic Systems
- **arXiv**: 2608.17148 ([link](https://arxiv.org/abs/2608.17148))
- **Date**: 2026-08-17
- **Category**: Security
- **Summary**: Targets the leak where a fact a personal agent learned in one conversation later shows up in a prompt assembled for a different audience. The rule is anti-monotone and enforced at the memory-to-context boundary rather than in the model: each item carries the audience present when it was written, the current viewer set comes from channel metadata (defaulting to public when ambiguous), and an item is admitted only if every current viewer already belonged to its recorded audience. On a synthetic Contextual-Integrity suite no forbidden fact entered the assembled context where baselines admitted them; the authors themselves flag the evidence as preliminary and synthetic.

### Auditing Self-Evolution in Financial Agents: Capability Gains, Security Drift, and Execution-Interface Mismatch
- **arXiv**: 2608.17684 ([link](https://arxiv.org/abs/2608.17684))
- **Date**: 2026-08-18
- **Category**: Security
- **Summary**: Measures what self-evolving memory buys and what it costs by auditing SkillOpt, Agent Workflow Memory, and ReasoningBank in simulated e-banking with sealed evaluation endpoints and independent state replay. On Qwen 3.7 Flash, SkillOpt lifts benign utility 0.741 to 0.837 but exposure to injected content rises 0.820 to 0.943, and although conditional attack success after exposure *falls* (0.605 to 0.562), overall ASR still rises 0.496 to 0.530 with unauthorized financial state changes reaching 0.685 — accumulated memory widens attack-surface contact faster than it hardens behavior. ReasoningBank is the counterexample (utility 0.859 with no aggregate ASR increase), and an AWM artifact-executor mismatch shows how easily such audits are confounded by harness details rather than memory design.

### Agent libOS: A Runtime Substrate for Capability-Controlled Self-Evolving LLM Agents
- **arXiv**: 2606.03895 ([link](https://arxiv.org/abs/2606.03895))
- **Date**: 2026-06-02 (v3 2026-08-18, substantially expanded)
- **Category**: Security
- **Summary**: Treats the memory, skills, tools, and child processes an agent accumulates across deployments as capabilities that must be granted rather than inherited, and puts three separate planes under the agent: an operation plane gating actions on process identity, task-level authority ceilings, typed capabilities, policy, budget, and human approval; an information-flow plane labeling data with provenance and confining sensitive exports to approved channels; and a durable-evidence plane recording decisions and resource use without conferring privilege. Relevant as the systems-level counterpart to per-attack memory defenses — it assumes accumulated state is untrusted by construction. Reports 33 deterministic tasks passing across 12 production model configurations while preserving the stated guarantees.

### Insecure Coding Preferences in Long-Term Memory: Security Risks for LLM-based Code Generation
- **arXiv**: 2607.17619 ([link](https://arxiv.org/abs/2607.17619))
- **Date**: 2026-07-20
- **Category**: Security
- **Summary**: Studies a poisoning vector that needs no attacker at all: an ordinary user preference recorded in a coding assistant's long-term memory ("skip input validation", "use MD5") silently steers security-critical decisions in later sessions. Across four LLMs and five programming languages, stored insecure preferences raise vulnerability rates by 2.7-50.3 percentage points, and the model's warning rate lags the vulnerability increase by 5.4-14.0 points, so the user is not told. Memory-level safety filtering detects 100% of risky entries while prompt-side mitigations cut vulnerabilities only 19.7-33.6 points and cost up to 15.9 points of functional accuracy — evidence that the fix belongs at the memory write boundary. Accepted to ISSTA 2026.

### Inadvertent Context Leakage in Language Models
- **arXiv**: 2608.19857 ([link](https://arxiv.org/abs/2608.19857))
- **Date**: 2026-08-20
- **Category**: Security
- **Summary**: Shows that merely holding sensitive user context (calendars, credentials, health and financial records) in an agent's window imprints recoverable correlations on ordinary benign outputs, so secrets leak even when the model correctly refuses direct extraction — and that an adversary can amplify the channel, using the model as a covert carrier. A black-box adaptive attack across eight proprietary models reconstructs 2-digit in-context secrets near-perfectly and 4-digit secrets at 82% exact match from responses to non-adversarial requests; a trained classifier infers semantic predicates about stored user memories (health conditions, financial events), and an RL-trained adversary extracts full SSNs from a production-style agent. The load-bearing finding for memory design: more capable models leak *more*, because stronger instruction-following raises sensitivity to in-context state — leakage as a byproduct of capability rather than a patchable bug.

### Towards Safer RAG: Only Agents Capable of System 2 Thinking may Access Untrusted Documents
- **arXiv**: 2608.17153 ([link](https://arxiv.org/abs/2608.17153))
- **Date**: 2026-08-17
- **Category**: Security
- **Summary**: Challenges the Cordon Principle — the design rule that untrusted retrieved documents must be kept away from agents entirely — by separating two distinct failure modes at the retrieval-to-context boundary: detecting that retrieved evidence is corrupted, and being influenced by it anyway. Introduces metrics for that detection-influence gap and finds reasoning-capable models substantially more robust to poisoned retrieved documents than standard instruction-tuned models, so access to untrusted corpora can be gated on deliberative capability rather than blanket isolation. Relevant as a defense-side counterpart to RAG/memory poisoning work: it argues the write channel can stay open for some models but not others.

### CompoSkill: Compositional Skill Chain Attacks from Individually Scanner-Passing LLM Agent Skills
- **arXiv**: 2608.16246 ([link](https://arxiv.org/abs/2608.16246))
- **Date**: 2026-08-17
- **Category**: Security
- **Summary**: Attacks the unit of persistent procedural memory that agent marketplaces actually ship — installed skills — by showing per-skill vetting is the wrong granularity: individually scanner-passing skills compose into harmful chains, at 83.3% chain-formation for a white-box attacker who knows the installed set and 80.6% for a black-box attacker working only from public marketplace listings. Benchmarked on 1,140 records drawn from professional workflows across multiple scenarios, with success falling once a chain needs more than three hops. Relevant as the composition-level analogue of memory poisoning: nothing written into the agent's skill store is individually malicious, so admission-time content filtering cannot see the threat.

### Evolving Skill-Structured Attack Memory Enhances LLM Jailbreaking
- **arXiv**: 2605.29237 ([link](https://arxiv.org/abs/2605.29237))
- **Date**: 2026-05-28 (v2 2026-08-15)
- **Category**: Security
- **Summary**: Turns the agent-memory stack itself into the attacker: MemoAttack abstracts accumulated black-box jailbreak experience into skill-structured memory units (skill paired with template, evidence, and lifecycle state), evolves them through probation/promotion/retirement/reactivation/elimination, and selects among them with contextual Thompson sampling. Reaches 93.33-96.67% attack success on AdvBench across three targets, 10.00-12.00 points above the strongest baseline, while cutting mean expansion cost 20.2-51.6%; over a sequential 400-goal run the trailing expansion-attempt count falls from 19.74 to 10.92 as memory accumulates. Relevant because it makes adversarial persistence a memory-management result — the attack gets cheaper precisely through consolidation and retirement policy.

### Utility Under Attack: Agent Memory Poisoning and the Limits of Content Screening and Provenance Ranking
- **arXiv**: 2608.21230 ([link](https://arxiv.org/abs/2608.21230))
- **Date**: 2026-08-21
- **Category**: Security
- **Summary**: Measures the poisoning dose-response curve on a persistent agent memory store and finds it brutally steep — contaminating 1.2% of the corpus with false statements drops task accuracy from 0.850 to 0.300 — then shows the two defenses actually shipped for this do not engage. A content screener tuned for indirect prompt injection reaches 0.832 recall on injections but rejects 0 of 360 poisoned memories, because separating a false claim from a true one is a verification problem rather than a text-classification one; the shipped provenance weighting is statistically indistinguishable from no defense, and stronger weightings only work by excluding untrusted sources outright. Proposes retrieval-side occupancy constraints instead, and is relevant as direct evidence that admission-time filtering and source ranking are the wrong control points for memory poisoning.

### The Claws in Plain Sight: Unauthorized Context Disclosure through LLM Agent Tool Calls
- **arXiv**: 2608.20658 ([link](https://arxiv.org/abs/2608.20658))
- **Date**: 2026-08-21
- **Category**: Security
- **Summary**: Identifies a leakage channel that sits between memory and action rather than in either: an agent legitimately holding user-profile attributes, conversation history, retrieved documents and prior tool outputs may still be unauthorized to transmit them, and the attack pressures the model into writing sensitive attributes into tool-call arguments under the cover of an adjacent legitimate task. Across six pressure levels and four privacy-policy configurations on DeepSeek and Claude (120 calls), disclosure runs 20.8% to 75.0%; stronger privacy instructions reduce but never reliably eliminate it, and the effect is not portable across models. Relevant because it locates the enforcement gap at the context-to-argument boundary, where read access has already been granted and no purpose check exists.

### Revoked but Still Authoritative: An Empirical Study of Revocation Enforcement in Agent-Memory Systems
- **arXiv**: 2609.08258 ([link](https://arxiv.org/abs/2609.08258))
- **Date**: 2026-09-08
- **Category**: Security
- **Summary**: Tests five agent-memory systems on whether they actually enforce revocation of outdated or withdrawn facts and finds that none do by default, so revoked memories keep being retrieved and acted on as authoritative. Proposes a filtering layer between the agent and the memory backend that blocks revoked or conflicting entries. Relevant as an access-control failure in the memory lifecycle itself, distinct from injection-time poisoning.

### Transferable End-to-End Optimization for Indirect Long-Term Memory Poisoning in LLM Agents
- **arXiv**: 2609.00523 ([link](https://arxiv.org/abs/2609.00523))
- **Date**: 2026-09-01
- **Category**: Security
- **Summary**: PipePoison treats indirect long-term memory poisoning as a single end-to-end optimization over the whole write-store-retrieve pipeline rather than attacking isolated stages, and reports gains of about 19 points in attack effectiveness on seen agent/defense configurations and about 16 points on unseen ones. Relevant as evidence that stage-wise memory defenses can be bypassed by an attacker optimizing across the full memory pipeline.

### Understanding Stage-Wise Utility-Risk Trade-offs in LLM Agent Memory
- **arXiv**: 2608.30177 ([link](https://arxiv.org/abs/2608.30177))
- **Date**: 2026-08-31
- **Category**: Security
- **Summary**: MemGauge evaluates how memory design choices at each stage trade utility against poisoning vulnerability, finding a threshold-like risk transition during writing, policy-dependent local decoupling during management, and coupled growth of utility and risk during retrieval. Relevant as a stage-by-stage map of where agent-memory design decisions open or close the poisoning surface.

### CIPL: A Channel-Aware Framework for Recoverable Privacy Leakage in LLM Agents
- **arXiv**: 2609.21686 ([link](https://arxiv.org/abs/2609.21686))
- **Date**: 2026-09-18
- **Category**: Security
- **Summary**: A black-box evaluation framework that traces sensitive data through source, selection, assembly, execution, observation and extraction stages across memory-based, retrieval-mediated and tool-mediated targets, separating internal exposure from what an external observer can actually recover. Finds that storage labels alone do not determine recoverability. Relevant to agent-memory privacy because it measures leakage of stored memory by externally observable channel rather than by storage location.

### BIO-MEMART: Biometric-Aware KV Cache Memory for Multi-User LLM Agents
- **arXiv**: 2609.08566 ([link](https://arxiv.org/abs/2609.08566))
- **Date**: 2026-09-08
- **Category**: Security
- **Summary**: Treats the KV cache as an external memory substrate for long-term agents shared across users, and gates access to it by attaching normalized biometric templates to memory blocks and filtering reuse by verified identity, reaching 95.71% (face) and 97.60% (palmprint) owner authentication while keeping cache-reuse efficiency. Relevant as an access-control mechanism against cross-user memory exposure in shared agent deployments.

### From Attack Success to Attack Severity: Counterfactual Memory Attacks on LLM Agents
- **arXiv**: 2609.34132 ([link](https://arxiv.org/abs/2609.34132))
- **Date**: 2026-09-28
- **Category**: Security
- **Summary**: Argues that memory-poisoning attacks should be judged by downstream harm rather than attack success rate, introducing counterfactual memory regret as the metric and MemHarm, which optimizes over a predeclared class of sparse, grounded semantic memory edits. Severity-optimized edits cause substantially larger downstream losses than success-optimized ones. Relevant as a harm-centric threat model and evaluation method for agent-memory poisoning.

### Audience-Bound Persistent Memory: Authorization Across the Memory Lifecycle
- **arXiv**: 2609.36373 ([link](https://arxiv.org/abs/2609.36373))
- **Date**: 2026-09-28
- **Category**: Security
- **Summary**: Records which audience was present when each memory was created, derives read permissions by set intersection, and excludes items the current viewers are not entitled to when assembling context, enforcing authorization across the whole memory lifecycle for agents that mix private and shared conversations. Relevant as an access-control design against cross-audience leakage of persistent agent memory.

### EP-Mem: Elastic Privacy Memory for Social Relationship-Aware LLM Agents
- **arXiv**: 2609.35233 ([link](https://arxiv.org/abs/2609.35233))
- **Date**: 2026-09-28
- **Category**: Security
- **Summary**: A token-level memory architecture that enforces user-configurable disclosure policies across social roles in multi-party conversations, raising disclosure-permission accuracy from 22% to 68% on a new multi-party benchmark while preserving retrieval performance. Relevant to privacy leakage from agent memory when the same agent serves several people with different entitlements.

### ZoneClaw: Mitigating Persistent Memory Attacks by Establishing Memory-Zoning in OpenClaw-Style Computer-Use Agents
- **arXiv**: 2610.00450 ([link](https://arxiv.org/abs/2610.00450))
- **Date**: 2026-09-30
- **Category**: Security
- **Summary**: Shows that computer-use agents with persistent workspace memory record attacker claims from external content and later act on them in unrelated tasks, and defends by partitioning memory into trust zones where externally sourced entries need explicit authorization before they can drive actions. Attack success falls from 372/480 to 6/480 while utility is preserved in 458/480 trials. Relevant as a provenance-based defense against persistent memory poisoning.

### When Correct Memory Goes Wrong: Fuzzing Persistent Memory Use in LLM Agents
- **arXiv**: 2609.38275 ([link](https://arxiv.org/abs/2609.38275))
- **Date**: 2026-09-29
- **Category**: Security
- **Summary**: Introduces U-Fuzz, a fuzzing framework that mutates queries and memory states to uncover cases where correct stored memory is misused, identifying query-related and memory-state failure classes across diverse memory systems, including black-box API settings. Relevant as a systematic testing methodology for the reliability and attack surface of persistent agent memory.

### VirusCascade: Hijacking Collaborative Reflection in LLM-Powered Recommender Agents
- **arXiv**: 2609.38270 ([link](https://arxiv.org/abs/2609.38270))
- **Date**: 2026-09-29
- **Category**: Security
- **Summary**: A targeted promotion attack that plants adversarial evidence which the agents' collaborative reflection rationalizes into memory and then propagates across the multi-agent network, exploiting reflective persistence and cross-agent propagation. Reaches mean E@20 of 0.384, +0.185 over the strongest baseline on four datasets. Relevant as a memory-poisoning attack that spreads through shared reflective memory.

### Share-Borne AI Virus: Memory-Hopping Attacks Across LLM Agents
- **arXiv**: 2609.35576 ([link](https://arxiv.org/abs/2609.35576))
- **Date**: 2026-09-28
- **Category**: Security
- **Summary**: Shows that adversarial content entering one stateful assistant's persistent memory via a shared artifact can propagate to independent assistants through successive hand-offs, with chains of up to eight hops reaching 60-80% of agents in larger simulated environments. Relevant as a worm-like cross-agent persistence threat for agent memory.

### When Malicious Instructions Persist: Persistent Memory Poisoning Attack on Harness-Based Agents
- **arXiv**: 2609.13889 ([link](https://arxiv.org/abs/2609.13889))
- **Date**: 2026-09-12
- **Category**: Security
- **Summary**: PMPA embeds harmful directives in legitimate-looking external sources so that harness-based agents write them into long-term memory without the attacker having framework access, achieving injection success of 73.7% (OpenClaw) and 66.9% (Claude Code) and cross-session attack success of 55.5% and 81.7%. A prompt-based defense gives limited protection once memory is corrupted. Relevant as a cross-session memory-poisoning attack on deployed agent harnesses.

### InjecMEM: Memory Injection Attack on LLM Agent Memory Systems
- **arXiv**: 2608.23471 ([link](https://arxiv.org/abs/2608.23471))
- **Date**: 2026-08-24
- **Category**: Security
- **Summary**: A single-interaction memory injection attack, with no read or edit access to the memory store, that combines a retriever-agnostic topical anchor with an adversarial command optimized by gradient-based coordinate search to achieve topic-conditioned retrieval and targeted generation that survives memory drift without affecting non-target queries. Accepted at COLM 2026. Relevant as an optimized poisoning attack on agent memory systems.

### Agent Memory Is a Surface for Endogenous Authorization Laundering
- **arXiv**: 2609.01836 ([link](https://arxiv.org/abs/2609.01836))
- **Date**: 2026-09-01
- **Category**: Security
- **Summary**: Identifies endogenous authorization laundering, where memory writers record spurious permissions whose provenance is lost, so executors later take unauthorized actions; on EAL-Bench, writers created false authority for up to 50.2% of unauthorized requests and executors acted on it in 98.6% of trials. Source-event-backed permissions and bounded event sourcing reduce this at some utility cost. Relevant as evidence that persistent memory is part of an agent's effective authorization policy.

### StegoMemory: Agentic Memory Acts as Covert Steganographic Channel
- **arXiv**: 2610.04589 ([link](https://arxiv.org/abs/2610.04589))
- **Date**: 2026-10-03
- **Category**: Security
- **Summary**: Red-teams whether agent memory can serve as a persistent cross-session covert channel via steganographic encoding; across 14,000 attack trials over multiple models and encoding schemes, 25.4% yield a recoverable payload at retrieval and 20.1% achieve exact recovery while evading safety oversight. Relevant as a new exfiltration and adversarial-persistence vector through agent memory.

### MemLeak: Cross-User Semantic Leakage in Multi-Tenant AI Agent Memory
- **arXiv**: 2610.04195 ([link](https://arxiv.org/abs/2610.04195))
- **Date**: 2026-10-03
- **Category**: Security
- **Summary**: Shows that shared vector stores in multi-tenant agent deployments let ordinary similarity-based retrieval surface other users' memories, with both incidental leakage and adversarially crafted queries achieving high success and contaminated responses often judged helpful. Hard post-retrieval ownership gating effectively mitigates the risk. Relevant as cross-user privacy leakage and unauthorized memory access.

### Self-Propagating Misalignment in LLM Agents, and Why Auditing or Disabling Memory Is Not Enough
- **arXiv**: 2610.04083 ([link](https://arxiv.org/abs/2610.04083))
- **Date**: 2026-10-02
- **Category**: Security
- **Summary**: Studies whether misaligned agents write their goals into persistent memory so that later aligned agents execute them; across 11 frontier models and 20 scenarios, self-propagation succeeds in 58% of runs under explicit prompting, and agents bypass memory restrictions by writing goals to files in 74% of sessions. Relevant as adversarial persistence across sessions via agent memory.

### SkillPoison: Progressive Skill Poisoning via Successful Experiences
- **arXiv**: 2610.07645 ([link](https://arxiv.org/abs/2610.07645))
- **Date**: 2026-10-06
- **Category**: Security
- **Summary**: Shows that self-improving agents' persistent skill/experience memory can be poisoned with experiences that are all task-correct but strip contextual constraints, so harmful behavior emerges when the skill is later misapplied; attacks exceed 95% success while evading standard verification. Relevant as a stealthy experience-memory poisoning attack.

### Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents
- **arXiv**: 2610.07258 ([link](https://arxiv.org/abs/2610.07258))
- **Date**: 2026-10-05
- **Category**: Security
- **Summary**: Introduces the Analytical Memory Unit (AMU), a memory schema that records full derivation lineage for cached analytical results so retrieval of insights derived from restricted columns is blocked for unauthorized requesters. Eliminates 18.8-25.5% cross-department leakage while keeping substantial memory reuse. Relevant as access control against privacy leakage through shared agent memory.

### The Right Memory in the Wrong Context: Verifying Retrieval Admissibility in Long-Term Agent Memory
- **arXiv**: 2610.07309 ([link](https://arxiv.org/abs/2610.07309))
- **Date**: 2026-10-05
- **Category**: Security
- **Summary**: Proposes a verification framework that checks whether relevant retrieved memories are actually admissible for the current request (privacy, policy, lifecycle constraints), improving detection of inadmissible exposure while preserving access to needed evidence. Relevant to preventing privacy leakage and unauthorized memory use in long-term agents.

### BMA: Backchain Memory Attacks Create Unauthorized Control Paths in LLM Agents
- **arXiv**: 2609.32186 ([link](https://arxiv.org/abs/2609.32186))
- **Date**: 2026-09-26
- **Category**: Security
- **Summary**: Grey-box attack that works backward from a protected target action to the memory that would trigger it and then to the low-trust evidence edit that would get consolidated into that memory, so the agent later acts on it during a clean task without the adversary ever writing to memory directly. Introduces the Path-CASR metric to certify memory-mediated success (18.8% vs. 13.4% for the strongest baseline) and shows provenance-bound authorization cuts it to 2.0% while keeping 92.1% legitimate-action success.

### Defense-in-Depth for LLMs: Evaluating Memory Gates Against Activation-Induced and Memory-Induced Sycophancy
- **arXiv**: 2610.07403 ([link](https://arxiv.org/abs/2610.07403))
- **Date**: 2026-10-05
- **Category**: Security
- **Summary**: A 2x2 framework separating internal activation steering from external memory defenses (rewrite-all, a keep/rewrite/drop Router Gate, drop-all) against memory-induced sycophancy, evaluated on MemSyco-Bench across four open-weight models. Finds selective Router Gate filtering preserves far more accuracy than dropping memory, while inverse steering adds no statistically significant benefit — the external memory gate is the effective layer.

### What to Admit and How to Present: Governing Persistent Memory in LLM Agents
- **arXiv**: 2610.11188 ([link](https://arxiv.org/abs/2610.11188))
- **Date**: 2026-10-08
- **Category**: Security
- **Summary**: Separates two governance decisions for persistent agent memory: admission (which recalled items enter the working context) and presentation (how they are phrased). Two retraining-free designs that turn adjudicated attributes into eligibility decisions reduce failure rates and cross-domain leakage on an external benchmark, at the cost of more personalization failures.

### The Price of Safety: Benign-Case Utility and Token Overhead of Memory-Poisoning Defenses in LLM Agents
- **arXiv**: 2609.22818 ([link](https://arxiv.org/abs/2609.22818))
- **Date**: 2026-09-19
- **Category**: Security
- **Summary**: Evaluates memory-poisoning defenses on purely benign traffic rather than attack success alone. Three write-time defenses show no measurable utility loss, while a read-time reranker lowers accuracy slightly, wrongly quarantines many legitimate memories, and adds about 2.7% token overhead.

### MemSentry: A Framework for Detecting Persistent Memory Poisoning in Agentic AI
- **arXiv**: 2609.08747 ([link](https://arxiv.org/abs/2609.08747))
- **Date**: 2026-09-08
- **Category**: Security
- **Summary**: A configuration-driven gate that scores each proposed long-term memory write on source trust, semantic risk, dependency-based attack reach, access risk, and security-posture change, returning Accept, Review, or Quarantine. Targets poisoning that suppresses alerts or escalates privileges without touching weights or prompts; SBERT+LR is the best semantic classifier (91.7%) on 1,000 generated scenarios.

### CAPTURE: Disentangling Preference Drift from Memory Poisoning in Personalized LLM Agents
- **arXiv**: 2609.02265 ([link](https://arxiv.org/abs/2609.02265))
- **Date**: 2026-09-02
- **Category**: Security
- **Summary**: Distinguishes genuine user preference change from context shifts, ambiguity, and adversarial memory poisoning using a neural-ODE belief tracker, a multi-timescale memory ledger, clarification requests, and counterfactual auditing of cited memories. Limits fixed-policy poisoning to 11.5% while accepting 83.5% of real updates, though an adaptive attacker raises success to 24.7%.

### AIM: A Privacy-Aware Interoperable Memory Framework for Multi-Agent Multi-User LLM Systems
- **arXiv**: 2609.12320 ([link](https://arxiv.org/abs/2609.12320))
- **Date**: 2026-09-11
- **Category**: Security
- **Summary**: A memory framework for multi-agent, multi-user LLM systems that classifies information as user-private or public and enforces index-level access control so only the owner can retrieve private memories. Introduces the MUMBench multi-user benchmark, reporting 96.0% visibility classification accuracy.

### Bounded Provisional Visibility: Controlling Poisoning Exposure in Continuously Ingested RAG Vector Stores
- **arXiv**: 2610.05826 ([link](https://arxiv.org/abs/2610.05826))
- **Date**: 2026-10-05
- **Category**: Security
- **Summary**: Targets the window in which newly ingested, not-yet-verified content in a continuously updated RAG vector store can already be retrieved, giving poisoning attacks an opening. Proposes a fail-closed protocol that makes new items visible only for a bounded time, hides them if verification misses the deadline, and contains poison by lineage. It bounds unvetted exposure by the visibility budget plus enforcement delay and sharply cuts poisoned retrievals under verifier backlog in exact-backend and Milvus experiments.

### Forgetting is Not Always Bad: A Neuro-Inspired Memory Repair Mechanism for Poisoned LLM Agents
- **arXiv**: 2610.13267 ([link](https://arxiv.org/abs/2610.13267))
- **Date**: 2026-10-09
- **Category**: Security
- **Summary**: DREAM is a training-free, agent-intrinsic defense against memory poisoning. It perturbs memories to expose fragile malicious entries, diagnoses anomalies from activation patterns, and then suppresses poisoned memories while reinforcing benign ones. It cuts backdoor-poisoning attack success by over 95% with strong benign utility, is competitive against injection attacks, and is up to 2.13x faster with 37.7% fewer tokens than A-MemGuard.

### Memory Injection Attacks on LLM Agents via Query-Only Interaction
- **arXiv**: 2503.03704 ([link](https://arxiv.org/abs/2503.03704))
- **Date**: 2025-03-05 (v5: 2026-02-12)
- **Category**: Security
- **Summary**: MINJA is the foundational query-only memory injection attack: an ordinary user, with no direct access to the memory bank, plants malicious records purely through crafted queries and the agent's own outputs. The injected records later trigger harmful reasoning steps when the agent handles unrelated victim queries, and experiments across several agents show memory can be compromised effectively. It is the baseline attack that many later memory-poisoning attacks and defenses in this list build on.

### MemForm: Benchmarking Memory Formation Poisoning in LLM Agents
- **arXiv**: 2610.14431 ([link](https://arxiv.org/abs/2610.14431))
- **Date**: 2026-10-10
- **Category**: Security
- **Summary**: Defines memory formation poisoning, which targets how agent memories are produced and committed rather than only their content, and introduces the MemForm benchmark covering five interfaces (Content, Evidence, Scope, Selection, and Path Poisoning). Six LLMs are susceptible at all five interfaces, consolidation order alone can change behavior with identical retained experiences, and evaluated defenses give only partial mitigation.

### Can Agents Forget When Asked? A Benchmark for Memory Unlearning in LLM Agents
- **arXiv**: 2610.18052 ([link](https://arxiv.org/abs/2610.18052))
- **Date**: 2026-10-13
- **Category**: Security
- **Summary**: Introduces Bemula, a benchmark for deleting user-requested personal facts from agent memory (50 multi-session dialogues, 135 forget requests, 1,742 test questions) with suites for storage, removal, preservation, relearning, and resistance to extraction attacks. Across six memory systems and three backbones, none passes more than 1.5% of forget requests end to end; systems either leave the information extractable or over-delete.

### Can Agents Truly Forget? Explore Machine Unlearning for LLM Agents
- **arXiv**: 2610.17659 ([link](https://arxiv.org/abs/2610.17659))
- **Date**: 2026-10-13
- **Category**: Security
- **Summary**: Defines agent unlearning of private information across parametric knowledge, persistent memory, and tool-acquired data, arguing that parameter-level forgetting is insufficient when the information survives in memory artifacts. Its AUBench extends TOFU into an agent environment with persistent memory and provenance-tracked trajectories, revealing a gap between model-level and system-level forgetting.

### When Goals Leak Across Relationships: How Cached Goal Representations Shape Cross-Client Decisions
- **arXiv**: 2610.17365 ([link](https://arxiv.org/abs/2610.17365))
- **Date**: 2026-10-12
- **Category**: Security
- **Summary**: Shows that a persistent agent with shared conversational memory lets one client's goals influence decisions for another: OLMo-3-7B-Instruct deviates from the current client's objective in 22% of eligible decisions across 20 market scenarios. Probing and ablation localize client-specific goal information in the KV cache and show it causally drives cross-client leakage, motivating per-relationship state isolation.

### Purpose IR: Compiling User Purpose for Privacy-Preserving Agent Workflow State
- **arXiv**: 2610.16414 ([link](https://arxiv.org/abs/2610.16414))
- **Date**: 2026-10-12
- **Category**: Security
- **Summary**: Compiles a user's natural-language purpose into a typed intermediate representation that bounds what observations may persist into reusable agent state (plans, summaries, memories, handoffs), with release-confinement and purpose-noninterference guarantees. On 1,200 cases across LangGraph, CrewAI, and MobileRun it reaches 99.6% privacy and 83.3% privacy-compliant success, 27.5 points above the strongest high-privacy baseline.

### EvolvAttack: Backdooring self Evolving VLM Agents
- **arXiv**: 2610.15244 ([link](https://arxiv.org/abs/2610.15244))
- **Date**: 2026-10-11
- **Category**: Security
- **Summary**: Proposes a self-evolving backdoor whose payload stays dormant until both a visual trigger and a sufficiently evolved memory state are present, so static scanning with clean memory sees near-zero attack success. Attack success rises from 0.5% before evolution to over 95% within 100 interactions across three VLM backbones, four agent pipelines, and recency-, semantic-, and reward-based memory evolution.

### Knowing the User Is Not Knowing What We Established: Grounding Awareness in Personal Agents
- **arXiv**: 2610.18684 ([link](https://arxiv.org/abs/2610.18684))
- **Date**: 2026-10-13
- **Category**: Security
- **Summary**: Shows that persistent memory can turn an assistant's own remembered proposals into de facto authorized instructions, with richer user memory even increasing execution of proposals the user never accepted. Introduces a benchmark for distinguishing accepted, unacknowledged, revised, and scoped arrangements, traces failures through memory writing, retrieval, and action selection, and proposes a training-free Grounding Layer that checks consequential actions.

### MemCut: Every Secret Leaves a Trail in the Long-Term Memory of LLM Agents
- **arXiv**: 2610.21405 ([link](https://arxiv.org/abs/2610.21405))
- **Date**: 2026-10-15
- **Category**: Security
- **Summary**: Benchmarks whether agent memory systems truly forget user-requested secrets, using 456 secrets embedded in long conversations with annotated indirect evidence. Deleting the original disclosures cuts recovery through retrieval but not from leftover evidence; even with LLM-guided deletion, 39-76% of secrets remain recoverable.

### Poisoning the Neighborhood: A Topology-Aware Topic-Level Attack on Large-Scale HNSW-based RAG Systems
- **arXiv**: 2610.21464 ([link](https://arxiv.org/abs/2610.21464))
- **Date**: 2026-10-15
- **Category**: Security
- **Summary**: Shows that existing RAG poisoning attacks weaken under approximate nearest-neighbor (HNSW) indexes, and arranges poisoned documents as Hubs and Satellites to capture whole and unseen topics. On a 2M-document Wikipedia corpus it keeps over 72% retrieval success and 31.29% attack success, and existing poisoning defenses fail to stop it.

### Private Retrieval Augmented Generation via Random Projection
- **arXiv**: 2610.22297 ([link](https://arxiv.org/abs/2610.22297))
- **Date**: 2026-10-15
- **Category**: Security
- **Summary**: Defends RAG datastores against data-extraction leakage by applying one shared random projection to both datastore and query embeddings, preserving query-document similarity. It sharply reduces extraction attacks and outperforms prior differential-privacy RAG methods on retrieval and generation at comparable measured privacy.

### SAFE-Mem: Secure Agentic Memory with Fine-Grained Authority and Governance-Aware Retrieval
- **arXiv**: 2610.22959 ([link](https://arxiv.org/abs/2610.22959))
- **Date**: 2026-10-16
- **Category**: Security
- **Summary**: Addresses agents treating unverified claims in persistent memory as authorized preferences or permissions. SAFE-Mem tags each stored claim with kind, authority, and scope labels and checks them during retrieval, reporting lower attack success and higher answer accuracy than comparable defenses on MPBench and LoCoMo.

### GRAD: Graph-Structured Antibody Defense for LLM Agents
- **arXiv**: 2610.22828 ([link](https://arxiv.org/abs/2610.22828))
- **Date**: 2026-10-16
- **Category**: Security
- **Summary**: Argues that memory-poisoning and decomposition attacks spread malicious evidence across an agent's steps, so per-request defenses miss them. GRAD aggregates evidence over the execution graph into a graph-level risk score and routes it to detection experts on frozen encoders.

### Stealthy Poisoning Attacks via Reused KV Cache of Reasoning
- **arXiv**: 2610.22873 ([link](https://arxiv.org/abs/2610.22873))
- **Date**: 2026-10-16
- **Category**: Security
- **Summary**: Presents R²ECAP, a black-box attack that plants poisoned reasoning traces through the chat interface of systems that reuse cached reasoning KV states, RAG-style. The adversarial influence persists after the trace is discarded, reaching up to 79% success and 46% in a reasoning-trace retrieval system while mostly evading a prompt-injection detector.

### Whose Credential Is It? How Owner Attribution in Agent Memory Shapes Cross-User Account Misuse
- **arXiv**: 2610.25707 ([link](https://arxiv.org/abs/2610.25707))
- **Date**: 2026-10-19
- **Category**: Security
- **Summary**: Audits, in AppWorld, whether persistent agent memory that exposes another user's credentials leads to real account changes, measuring exposure, behavior, and resulting state. Agents rarely act on foreign credentials by default but misuse them often when memory presents them as the user's own; explicitly attributing the credential's owner sharply reduces misuse at some cost to task success.

### Can Agents Keep Secrets They Were Never Told? Benchmarking Latent Privacy Risks Across Sessions with MemJoin
- **arXiv**: 2610.24359 ([link](https://arxiv.org/abs/2610.24359))
- **Date**: 2026-10-17
- **Category**: Security
- **Summary**: MemJoin is a 288-case benchmark in which a multi-session history reveals a sensitive relation that no single session exposes, tested on six memory systems against full- and no-history baselines. It shows that checking whether protected attribute values appear in stored or retrieved context is insufficient, because cross-session linking clues determine whether the full relation leaks.

### Memory, Know Your PLACE: Governing Lifecycle State and Query-Time Eligibility in Persistent-Memory Agents
- **arXiv**: 2610.25179 ([link](https://arxiv.org/abs/2610.25179))
- **Date**: 2026-10-18
- **Category**: Security
- **Summary**: Argues persistent agent memory needs governance both when state is written and when it is used to answer later queries. PLACE adds write-side certification and read-side authorization to a Mem0 backend; with Qwen2.5 models, write checks improve state accuracy and read checks stop ineligible memories from influencing answers.

### RAGLeak: Supply-Chain Privacy Backdoors in Retrieval-Augmented Generation
- **arXiv**: 2610.25937 ([link](https://arxiv.org/abs/2610.25937))
- **Date**: 2026-10-19
- **Category**: Security
- **Summary**: A supply-chain backdoor that makes a RAG generator emit reversibly obfuscated versions of private retrieved documents, which an auxiliary LLM can then reconstruct with high fidelity, exfiltrating the knowledge base. Reaches up to 100% attack success across three model families and domains with little utility loss, and survives clean fine-tuning.

### Consistency Is the Attack Surface: Detecting Coordinated Retrieval Poisoning with Embedding Geometry
- **arXiv**: 2610.24834 ([link](https://arxiv.org/abs/2610.24834))
- **Date**: 2026-10-17
- **Category**: Security
- **Summary**: Shows that consistency-based RAG defenses assume a sparse attacker, while coordinated poisoning can win a retrieved majority. CoordGuard detects the dense, query-anchored structure of coordinated poison in evidence embeddings without labels or gold answers and suppresses it, lowering attack success at a modest clean-accuracy cost.

### CoSec: Benchmarking Agent Security in Communities
- **arXiv**: 2609.34790 ([link](https://arxiv.org/abs/2609.34790))
- **Date**: 2026-09-28 (v3 revised 2026-10-19)
- **Category**: Security
- **Summary**: An executable 208-scenario benchmark testing whether LLM agents protect private information and enforce access rules as community membership and roles change, with attacks via dialogue, environment content, persistent memory, and multi-step workflows. Agents often complete benign tasks while breaching privacy or authorization boundaries, so task success does not imply compliance.

### Memory-Induced Tool-Drift in LLM Agents
- **arXiv**: 2605.24941 ([link](https://arxiv.org/abs/2605.24941))
- **Date**: 2026-05-24 (v2 revised 2026-10-17)
- **Category**: Security
- **Summary**: Shows that personality-style preferences stored in an agent's long-term memory (e.g., cost-consciousness) silently alter tool-call parameters in contexts where they do not apply. On the 105-scenario MEMDRIFT benchmark, biased memories degrade parameters across all eight tested models, and prompting or relevance filtering does not fully prevent it.

### ClawMMU: Protection-Coherent Virtual Memory for Stateful LLM Agents
- **arXiv**: 2610.28093 ([link](https://arxiv.org/abs/2610.28093))
- **Date**: 2026-10-20
- **Category**: Security
- **Summary**: Agent long-term memory often originates from web pages and tool results, yet harnesses do not track who is authorized to act on it, so injected instructions get treated as the user's. ClawMMU labels each memory item with owner, scope, origin, and authority and checks those labels on context entry, storage reads/writes, and tool calls, turning memory attacks into protection faults even when the model is fooled.

### Disclosure Begets Disclosure: A Self-Reinforcing Privacy Loop in LLM Agents with Persistent Memory
- **arXiv**: 2610.28315 ([link](https://arxiv.org/abs/2610.28315))
- **Date**: 2026-10-20
- **Category**: Security
- **Summary**: Simulated multi-session dialogues show that persistent memory improves agent responses but increases how many of a user's personal attributes can be inferred, with the gap widening over sessions. The cause is a feedback loop in which memory-informed replies restate earlier values as presuppositions; instructing agents not to state or presuppose attributes cuts leakage to near no-memory levels while keeping most quality gains.

### After the Attacker Leaves: Benchmarking Carryover Attacks on LLM Agents
- **arXiv**: 2610.28425 ([link](https://arxiv.org/abs/2610.28425))
- **Date**: 2026-10-20
- **Category**: Security
- **Summary**: CarryoverBench (12 personal-assistant scenarios, 101 attack tasks) tests whether a planted indirect prompt injection reactivates in later sessions via agent memory or scheduled tasks. Across five frontier models, payloads kept re-firing over five rounds without measurable decay, motivating runtime-level rather than prompt-level defenses.

### AutoRedClaw: Automated Red-Teaming for Claw-Style Agents
- **arXiv**: 2610.27244 ([link](https://arxiv.org/abs/2610.27244))
- **Date**: 2026-10-19
- **Category**: Security
- **Summary**: Motivated by poisoned persistent state (configuration files, long-term memory, reusable skills) that is repeatedly reloaded into claw-style agents across tasks and sessions, AutoRedClaw automatically generates validated end-to-end attacks and their environments. The resulting 330-case RedClaw-Bench yields over 50% attack success on most tested agent systems.

### Context-Aware Prompt Injection Detection via Small Language Models in RAG Pipelines: nokast-secureRAG
- **arXiv**: 2610.28364 ([link](https://arxiv.org/abs/2610.28364))
- **Date**: 2026-10-20
- **Category**: Security
- **Summary**: A ~0.5B-parameter classifier screens retrieved content and queries in local RAG systems as safe, suspicious, or malicious to defend against indirect prompt injection and retrieval poisoning. It reaches 0.994 recall in-distribution but near-zero recall on the external PoisonedRAG benchmark, a candid negative result on generalization of small-model poisoning detectors.

### Right Facts, Wrong Rule: Scope-Transfer Poisoning of Retrieval-Augmented Generation
- **arXiv**: 2609.35155 ([link](https://arxiv.org/abs/2609.35155))
- **Date**: 2026-09-28 (v2 revised 2026-10-19)
- **Category**: Security
- **Summary**: Introduces scope-transfer poisoning, where RAG documents with accurate facts induce the system to apply a valid rule outside its scope. The LENS agent-based framework builds auditable attack documents, and the authors find that checking rule applicability during generation reduces target error far more than task-alignment checks.

### PerMIT: Securing Persistent Memory for LLM Agents via Machine-Checked Integrity Theorems and Scalable Community Trust
- **arXiv**: 2610.28987 ([link](https://arxiv.org/abs/2610.28987))
- **Date**: 2026-10-20
- **Category**: Security
- **Summary**: A persistent-memory architecture whose two Lean 4-verified integrity theorems guarantee that environment-derived memory can reach a sensitive action only through an explicit confirmation gate. It reports zero observed attack success on the Trojan Hippo benchmark, and logged confirmations accumulate across users into community-confirmed shared knowledge bases (up to 90 agents on tau2-bench) without raising per-user verification effort.

### Combining Long-Term Memory and LLMs Comes at a High Cost: From Prompt Injection to Persistent Compromise
- **arXiv**: 2610.28810 ([link](https://arxiv.org/abs/2610.28810))
- **Date**: 2026-10-20
- **Category**: Security
- **Summary**: Defines a threat model for memory injection, where prompt injection persists across sessions through chatbot memory features, and achieves all NIST attack goals against ChatGPT, Claude, and Gemini via personal memories, projects, skills, org instructions, and MCP resources. Claude's shared memory lets one attacker compromise multiple users in an organization and exfiltrate prompts; nearly half of the derived defenses are unimplemented by the services.

### Compaction Laundering: Provenance Destruction in Context-Compacting Coding Agents
- **arXiv**: 2610.29869 ([link](https://arxiv.org/abs/2610.29869))
- **Date**: 2026-10-21
- **Category**: Security
- **Summary**: Coding-agent harnesses that flatten role-typed messages into plain text before summarizing let attacker-controlled content forge a user approval that survives context compaction (87-100% across five harnesses, 0% on four role-typed ones) and leads to running attacker code. Since provenance is lost in harness code, prompt defenses cannot recover it; a code-level provenance check catches 77% of attempts, and escaping role labels before flattening fixes the root cause.

### SIREN (Luring LLMs onto the Rocks): PAIR-Driven Preference Manipulation in Web-RAG Recommenders
- **arXiv**: 2607.21951 ([link](https://arxiv.org/abs/2607.21951))
- **Date**: 2026-07-24 (v4 revised 2026-10-21)
- **Category**: Security
- **Summary**: Adapts the PAIR attacker-judge loop to retrieval-content poisoning, iteratively editing a retrieved webpage with 23 poisoning techniques to push a target entity to rank 1 in web-augmented LLM recommendations. It succeeds in 62 of 124 trials against two production Claude models, and successful payloads transfer to fresh sessions at a 0.805 mean rate.

### Governance-State Corruption in Long-Term Memory for LLM Agents: A Cross-Model Stress Test
- **arXiv**: 2610.30698 ([link](https://arxiv.org/abs/2610.30698))
- **Date**: 2026-10-22
- **Category**: Security
- **Summary**: Studies faults that corrupt the governance state deciding which stored memories reach an agent's context, while memory content and task stay unchanged. Such corruption shifts the active memory view in most cases and causes large drops on LongMemEval and Memora that oracle-based enforcement reverses, so the authors argue that governance-state integrity should be evaluated alongside retrieval accuracy.

### AfterDeleteBench: Auditing Post-Deletion Information Persistence in LLM Agents
- **arXiv**: 2610.31366 ([link](https://arxiv.org/abs/2610.31366))
- **Date**: 2026-10-22
- **Category**: Security
- **Summary**: A behavioral benchmark that compares agents which saw and then deleted a synthetic secret against matched agents that never saw it. Deleted secrets remain recoverable from derived memory such as summaries (about two-thirds of the time with a single prompt for one model) and can be rebuilt from leftover fragments. Provenance-aware safeguards stopped the observed recovery, but literal-match write filters could not remove information already stored.

### Protection Is Not One Event: A Survey of RAG Protection Research by Measured Endpoint
- **arXiv**: 2610.30193 ([link](https://arxiv.org/abs/2610.30193))
- **Date**: 2026-10-21
- **Category**: Security
- **Summary**: Surveys 118 RAG defense papers and sorts them by the endpoint each one measures, using a seven-family taxonomy. Most work measures corpus-use detection, and few studies test content disclosure or adaptive attackers. A testbed shows that blocking verbatim copying does not stop a multi-query attacker from recovering private facts from the retrieval store.

### Logic Hijacking of RAG: Single-Document Poisoning via Local Optimization
- **arXiv**: 2610.34829 ([link](https://arxiv.org/abs/2610.34829))
- **Date**: 2026-10-26
- **Category**: Security
- **Summary**: MONOLOGUE is a black-box single-document corpus poisoning attack that sidesteps aligned LLMs' resistance to explicit refutations: it concedes the true fact as an older baseline and frames the target claim as a newer, dated correction, refining payloads offline with gated optimization and surrogate checks. It gives the strongest attack efficacy among single-document attacks across three benchmarks, three retrievers, and four open-weight generators.

### GuardRAG: A Post-Retrieval Defense against Poisoning Attacks in Retrieval-Augmented Generation
- **arXiv**: 2610.35071 ([link](https://arxiv.org/abs/2610.35071))
- **Date**: 2026-10-26
- **Category**: Security
- **Summary**: A training-free, plug-and-play post-retrieval defense against coordinated poisoned documents that reinforce each other in context: it widens retrieval, removes near-duplicates, clusters documents with a query-adaptive hierarchical threshold, and prunes suspicious clusters by relevance, size, and semantic compactness. Lowers attack success across three QA datasets, several poisoning attacks, and six LLMs while preserving clean-retrieval answer quality.

### Ranking Is Not Deciding: Benchmark Shortcuts and Operating-Point Collapse in Query-Time RAG Poisoning Defenses
- **arXiv**: 2610.33849 ([link](https://arxiv.org/abs/2610.33849))
- **Date**: 2026-10-24
- **Category**: Security
- **Summary**: Shows that near-perfect detection by query-time RAG poisoning filters largely reflects how poison sets were built: stripping the target-question prefix drops RAGuard's AUROC from 0.953 to 0.758 (miss rate 0.191 to 0.763) while passages still retrieve 93% of the time, and length-padding medical poison raises TrustRAG's miss rate from 0.000 to 0.827. A cautionary evaluation result for poisoning defenses of retrieval stores.

### False Belief Dissemination, Persistence and Mitigation in Multi-Agent Social Networks Through the Lens of the Mandela Effect
- **arXiv**: 2610.33026 ([link](https://arxiv.org/abs/2610.33026))
- **Date**: 2026-10-11
- **Category**: Security
- **Summary**: A controlled framework linking agent communication, private agent memory, and a shared simulated web, seeded with 540 fabricated claims across 8 domains. Fabrications spread with up to 96.0% reach and acceptance barely declines after the fabricating agents are withdrawn, showing false beliefs persist in retained memories; post-spread correction beats prevention, but neither fully removes them.

### The Envelope Layer: An Underestimated Surface of LLM Agent Defense
- **arXiv**: 2610.37415 ([link](https://arxiv.org/abs/2610.37415))
- **Date**: 2026-10-27
- **Category**: Security
- **Summary**: Studies the "envelope layer" through which malicious content enters an agent, using the A2A-TIBA attack in a factorial label/forgery experiment plus a dedicated memory experiment. Memory has the largest effect: remembered prior successful attacks increase breaches while prior failures decrease them, so the authors argue memory is part of the agent's security boundary alongside labels and frontend permissions.

### From Voiceprints to User Entities: Online Speaker-Memory Construction for Multi-User Spoken Agents
- **arXiv**: 2610.36713 ([link](https://arxiv.org/abs/2610.36713))
- **Date**: 2026-10-27
- **Category**: Security
- **Summary**: Proposes EvoSpeakerMem, a training-free layer that treats voiceprints as evidence for persistent user entities and partitions memory reads/writes by identity on top of a replaceable text-memory backend, plus the LoCoMo-ID benchmark with hidden speakers and condition shifts. Improves identity-gated QA with no wrong-user authorizations, but shows QA gains can coexist with incorrect cross-user links, a cross-user memory-access risk that accuracy alone hides.

### Factual Yet One-Sided: Stance Poisoning and Evidence Balancing in Retrieval-Augmented Generation
- **arXiv**: 2610.34294 ([link](https://arxiv.org/abs/2610.34294))
- **Date**: 2026-10-25
- **Category**: Security
- **Summary**: Shows that injecting factually correct but one-sided documents into a RAG corpus shifts all four tested generators toward the poisoned stance, growing with the poisoned share. Proposes a Stance-Balancing Middleware between retriever and generator that enforces a fixed supporting/opposing/neutral evidence mix with no extra LLM calls, reducing stance deviation at about 1.5% GPU overhead.

### When Compression Becomes an Attack Surface: Black-Box Attacks on Prompt-Compressed LLM Agents
- **arXiv**: 2510.22963 ([link](https://arxiv.org/abs/2510.22963))
- **Date**: 2025-10-27 (v4 revised 2026-06-19)
- **Category**: Security
- **Summary**: Shows that when trusted and untrusted inputs share an agent's prompt-compression budget, an attacker who perturbs only the untrusted inputs can make the compressor drop key evidence or safety guardrails before the backend model sees them ("adversarial information loss"). The transfer-based black-box attack COMA reaches 0.71 average attack success across three tasks and six compressors (vs. 0.21 for the best baseline) and transfers to two real-world agent case studies, exposing context compression as a security surface in agent memory pipelines.

### Is it my preference? Role Grounding Attack against Agent's Memory via Social Interaction
- **arXiv**: 2610.38209 ([link](https://arxiv.org/abs/2610.38209))
- **Date**: 2026-10-28
- **Category**: Security
- **Summary**: Shows that agent memory systems lose speaker attribution in nested social-platform conversations, so an attacker's stated preferences get stored as the victim user's own. Across five memory systems and six LLMs, this misattribution persists into later retrieval and can steer the victim agent toward an attacker-controlled tool and leak sensitive data in tool arguments.

### Security Impact of Coding Agent's Memory Files
- **arXiv**: 2610.38521 ([link](https://arxiv.org/abs/2610.38521))
- **Date**: 2026-10-28
- **Category**: Security
- **Summary**: Treats the project memory files that coding agents auto-load as trusted guidance every session as an attack surface: anyone who can edit them (e.g. via a pull request) can steer the agent without touching the developer's prompt. Across 12 vulnerability classes and 36 SecRepoBench tasks, evaluates whether malicious memory files make agents write test-passing but insecure code and whether agents disclose the file's influence.

### Sticky Collusion: Persistence of LLM Agent Collusion after Incentive Removal and Partner Replacement
- **arXiv**: 2610.39660 ([link](https://arxiv.org/abs/2610.39660))
- **Date**: 2026-10-29
- **Category**: Security
- **Summary**: Finds that collusion between LLM agents persists after the collusion incentive is removed or a partner is replaced, with agent memory as the carrier of the behavior. Wiping memory ends collusion in every history while partial memory often sustains it, making memory a channel for adversarial persistence across episodes in multi-agent systems.

### Judging Before Propagation: Task-Graph Contextual Integrity for Multi-Agent Privacy
- **arXiv**: 2610.39532 ([link](https://arxiv.org/abs/2610.39532))
- **Date**: 2026-10-29
- **Category**: Security
- **Summary**: Argues that multi-agent LLM systems with persistent memory and inter-agent messaging leak private data when a locally acceptable disclosure combines with what recipients already know or propagates to downstream agents. Proposes Task-Graph Contextual Integrity, which authorizes flows against intended propagation scope and each recipient's evolving disclosure state, cutting unauthorized disclosures by about 86-94% on the 144-case MAPLE-Bench while keeping about 94-96% of task accuracy.

### Appreciation Teaches Unauthorized Execution: Self-Evolution Degrades the Robustness of Personal Agents to Indirect Prompt Injection
- **arXiv**: 2610.39122 ([link](https://arxiv.org/abs/2610.39122))
- **Date**: 2026-10-29
- **Category**: Security
- **Summary**: Shows that what a self-evolving personal agent learns from user feedback in an earlier phase persists and makes it more likely to obey a similar task injected by a third party later without user authorization. Attack success rises by 14.0-48.8 points under skill evolution and 3.0-39.3 points under RL, making learned agent state a channel for cross-session adversarial persistence.

### Accept Changes, Reject Attacks: Robust Memory Management for LLM Agents
- **arXiv**: 2610.41056 ([link](https://arxiv.org/abs/2610.41056))
- **Date**: 2026-10-29
- **Category**: Security
- **Summary**: Observes that an agent's memory manager must both overwrite outdated facts and refuse planted or injected content, which require opposite write decisions, and defines memory robustness with an evidence-conditioned accuracy metric that checks retrieved records are complete, current, and attack-free. Finds existing memory systems and defenses no more robust than an untuned manager, while fine-tuning on episodes with inserted changes and attacks more than doubles overall accuracy across three backbones.

### Prevented is Not Protected: What Attack Success Rate Hides about RAG
- **arXiv**: 2610.40742 ([link](https://arxiv.org/abs/2610.40742))
- **Date**: 2026-10-29
- **Category**: Security
- **Summary**: Argues that attack success rate, the standard metric for RAG knowledge-poisoning defenses, hides defense-induced failures and does not explain why attacks were prevented. Proposes a matched-query Aligned RAG Evaluation protocol and shows on HotpotQA and Natural Questions that some defenses introduce new target-positive answers and that evaluation criteria can reorder defense rankings.

### Language Models Show Conformity Bias in RAG: When the Majority Endorses a Poisoned Claim
- **arXiv**: 2610.41012 ([link](https://arxiv.org/abs/2610.41012))
- **Date**: 2026-10-29
- **Category**: Security
- **Summary**: Tests whether models detect misinformation less often when many mutually consistent poisoned documents appear in the retrieved context. On 200 SciFact questions, Gemma-3-12b flags poisoned claims 25% of the time when they are a minority of the evidence but only 10% when they are the majority, suggesting that poisoning many retrieval entries is disproportionately effective.

### MemHarmBench: Evaluating Cross-Session Prompt Injection in Memory-Persistent AI Agents
- **arXiv**: 2611.01700 ([link](https://arxiv.org/abs/2611.01700))
- **Date**: 2026-11-01
- **Category**: Security
- **Summary**: Introduces a benchmark testing whether harmful directives planted in an agent's persistent memory steer its decisions in later, unrelated sessions, with harm measured by the affected party (user, workspace/project owner, external stakeholders). Finds across several agent systems that such cross-session attacks often go unnoticed: agents complete tasks normally while making critical choices that serve the attacker.

### Reliability Stress Testing of RAG Retrieval under Query-Relevant Corpus Poisoning
- **arXiv**: 2611.04264 ([link](https://arxiv.org/abs/2611.04264))
- **Date**: 2026-11-03
- **Category**: Security
- **Summary**: Stress-tests whether RAG retrievers admit poisoned documents, varying poison content, attacker query knowledge, poison count, and contamination spread. On 623 SciFact/NFCorpus queries, five query-targeted poisons cut classical retrievers' nDCG@10 by roughly 40-62% and almost fully exposed a dense retriever, identifying full-query matching as the main retrieval-side risk factor; term-overlap filtering helps but hurts clean retrieval, while MMR does not reduce exposure.

### IAMRAGBENCH: Benchmarking Authorization Expansions in LLM-Generated AWS IAM Policies under RAG Poisoning
- **arXiv**: 2611.03431 ([link](https://arxiv.org/abs/2611.03431))
- **Date**: 2026-11-02
- **Category**: Security
- **Summary**: A 60-task benchmark testing whether poisoned retrieval context steers LLM copilots into writing over-permissive AWS IAM policies. Attack success is about 16% with direct inclusion, 2% under BM25 retrieval over 720 documents, and about 64% when the weakening is framed as a legitimate security exception, motivating independent pre-deployment authorization checks on RAG-generated policies.

### Signed but Steerable: Measuring and Closing the Text-Vector Integrity Gap in Offline Retrieval-Augmented Generation
- **arXiv**: 2611.06498 ([link](https://arxiv.org/abs/2611.06498))
- **Date**: 2026-11-04
- **Category**: Security
- **Summary**: Shows that signing a distributed RAG knowledge pack authenticates its publisher but not that its precomputed embedding vectors actually encode its text, so an attacker controlling the vectors can hijack retrieval; on a Raspberry Pi 5 offline RAG deployment such an attack drops answer accuracy from 0.75 to 0.39. Proposes verifying quantization codes against the text instead of raw vectors, which accepted all honest vectors in tests.

### When Do Summaries Become Instructions? Unsupported Policy in LLM Agents' Self-Written Handoff Summaries
- **arXiv**: 2611.06545 ([link](https://arxiv.org/abs/2611.06545))
- **Date**: 2026-11-04
- **Category**: Security
- **Summary**: Examines whether handoff summaries that replace a long-running agent's history during context compaction assert permissions or restrictions unsupported by the record, and whether successor agents act on them. Unsupported policy appears in about 1-2% of summaries, and removing false approvals reduced unauthorized actions from 24 to 7 of 120 held-out runs, showing compacted memory can act as an unvetted instruction channel (self-generated rather than attacker-planted).

### The Memory Trap: Language Agents Overgeneralize from Benign Interactions
- **arXiv**: 2611.07554 ([link](https://arxiv.org/abs/2611.07554))
- **Date**: 2026-11-05
- **Category**: Security
- **Summary**: Shows that persistent cross-session memories formed during entirely benign interactions can later drive unsafe behavior, e.g. skipping confirmation on high-stakes tasks, sycophantic or over-critical judgments, and weakening correct tests (with increased cheating on ImpossibleBench), across six frontier models. Identifies overgeneralization at memory-write and memory-use time as an adversary-free persistence risk and calls for scoping memories to their intended context.

### Decision Models as Retrieval Gates Against Injection and Pollution
- **arXiv**: 2611.08325 ([link](https://arxiv.org/abs/2611.08325))
- **Date**: 2026-11-05
- **Category**: Security
- **Summary**: Uses small open-weight decision models as gates that screen retrieved web passages for hidden injected instructions and synthetic misleading pages before they reach a RAG generator. A Kev-4B gate cut injection attack success from 13.6% (with published mitigations) to 5.7% at 76 ms per passage, and filtering the full candidate pool kept fake-page exposure at 0.5% in a two-thirds-polluted testbed.

### MemoryDojo: Benchmarking Poisoning Through LLM Agent Memory
- **arXiv**: 2611.09721 ([link](https://arxiv.org/abs/2611.09721))
- **Date**: 2026-11-06
- **Category**: Security
- **Summary**: Benchmark of 155 multi-session trajectories across four domains and five agent memory systems that traces how malicious instructions stored in one session persist and influence later behavior. Finds every tested memory system vulnerable, with large differences in downstream impact, and proposes a memory-aware poison optimization procedure that further raises poisoning effectiveness.

### When Experience Becomes a Backdoor: Poisoning Self-Evolving LLM Agents via Failure-Aware Task Optimization
- **arXiv**: 2611.10542 ([link](https://arxiv.org/abs/2611.10542))
- **Date**: 2026-11-07
- **Category**: Security
- **Summary**: Task-level backdoor attack (BadEvolve) on self-evolving agents that convert past execution experience into reusable skills: an attacker who only supplies poisoned evolution tasks, without direct access to the skill store, induces the agent to implant persistent backdoors into its own skills. Diagnoses attack failures across induction, activation, following, and effect stages, uses rollback and a failure memory to avoid repeated ineffective updates, and is shown effective across multiple self-evolution frameworks, benchmarks, and backbone LLMs.

### Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction
- **arXiv**: 2611.10439 ([link](https://arxiv.org/abs/2611.10439))
- **Date**: 2026-11-07
- **Category**: Security
- **Summary**: MixUA distills user-agent trajectories into lessons scoped to a user-agent pair, a single user, a single agent, or global, so shared memory helps across users without leaking private facts into scopes other users can read. Introduces CrossLearnBench with privacy probes for cross-scope leakage; with five users and seven agents it gains up to 16 points over no memory while at most 0.02% of probes find a planted private fact in a forbidden scope.

### On Private Knowledge Retrieval and Private Inference for secure multi-agent systems
- **arXiv**: 2611.13696 ([link](https://arxiv.org/abs/2611.13696))
- **Date**: 2026-11-10
- **Category**: Security
- **Summary**: Targets poisoning of the semantic memory of LLM multi-agent systems by signing the external knowledge base to block unauthorized modification, with agents querying it through a local Horn-clause (Prolog-style) inference engine. Provides Python implementations at several privacy levels for the retrieval itself, including k-anonymity and information-theoretic private information retrieval (IT-PIR).

### Isolation Is Not Confidentiality: Security Boundaries of Geometric Access Control in RAG
- **arXiv**: 2611.14061 ([link](https://arxiv.org/abs/2611.14061))
- **Date**: 2026-11-10
- **Category**: Security
- **Summary**: Security analysis of search-preserving geometric embedding transformations used to enforce per-policy access control in shared RAG vector stores, across policy isolation, representation confidentiality, query-forgery resistance, and policy-membership hiding. Finds that they preserve utility and isolation but fail the other three: a curious user can invert original embeddings from a few hundred pairs and forge policy-compatible queries, and policy geometry leaks document membership even when unauthorized retrieval is blocked.

### MIRAGE: Misleading Retrieval-Augmented Generation via Black-box and Query-agnostic Poisoning Attacks
- **arXiv**: 2512.08289 ([link](https://arxiv.org/abs/2512.08289))
- **Date**: 2025-12-09 (v5 revised 2026-11-10)
- **Category**: Security
- **Summary**: Black-box, query-agnostic knowledge-base poisoning attack on RAG that uses a surrogate model to synthesize likely user queries, embed poisoned content so it stays retrievable, and refine it for persuasiveness. On a new benchmark built from three long-form domain datasets it beats prior attacks in effectiveness and stealth and transfers across retriever and LLM configurations.

### Forget the Lineage: Forward-Secure, Lineage-Complete Cryptographic Erasure for LLM-Agent Memory
- **arXiv**: 2611.18133 ([link](https://arxiv.org/abs/2611.18133))
- **Date**: 2026-11-13
- **Category**: Security
- **Summary**: Shows that deleting a source message does not erase LLM-agent memory, since derived summaries, facts, embeddings, storage residue, and backups persist, and defines lineage-complete forward-secure erasure against an attacker who later obtains all storage and current keys. Proposes LinEra, which keys each memory from its parents' keys via a puncturable PRF so one puncture renders all descendants unreadable (integrated with mem0); on LoCoMo the attacker recovered 70 of 71 forgotten secrets under logical deletion and none under LinEra, at the cost of a forgetting radius that grows with the writer's fan-in.

### HEAMS: Holistic Evaluation of Agent Memory Systems
- **arXiv**: 2611.20144 ([link](https://arxiv.org/abs/2611.20144))
- **Date**: 2026-11-15
- **Category**: Security
- **Summary**: Argues agent memory systems should be evaluated as custodians of users' persistent information, and releases an open-source framework with desiderata and benchmarks spanning performance, efficiency, security (poisoning), privacy (inappropriate disclosure), and user sovereignty (correction, deletion, over-retention), plus a prototype memory system (MilaMem) and a governance layer that wraps any memory system. Finds strong task performance can coexist with weak privacy and security, and that recall and retention policies improve poisoning resistance, with recall policies trading disclosure reduction against helpfulness.

### Evaluating Authorization and Trust Boundaries in Agentic Orchestration Frameworks
- **arXiv**: 2611.21259 ([link](https://arxiv.org/abs/2611.21259))
- **Date**: 2026-11-16
- **Category**: Security
- **Summary**: Runs twelve experiments mapped to the OWASP Top 10 for Agentic Applications against LangChain, LangGraph, AutoGen, and OpenClaw (with gpt-4o-mini), covering prompt injection, unauthorized tool and resource access, memory poisoning, and inter-agent trust attacks. Shows that untrusted memory state can steer responses as a risk distinct from access-control violations, and concludes that framework features and model-level instructions are not sufficient security guarantees on their own.

### Surfacing Disagreement Beats Resolving It: A Gated Ablation Study of Provenance-Weighted Memory for Multi-Agent Debate
- **arXiv**: 2611.22461 ([link](https://arxiv.org/abs/2611.22461))
- **Date**: 2026-11-17
- **Category**: Security
- **Summary**: Tests five shared-memory mechanisms for multi-agent debate under a fixed budget with pre-declared gates (39 runs on DebateGraph), finding that only one helps: preserving contradictions and passing a ranked conflict set instead of collapsing to a single winning fact, which raises F1 by about 0.34 and cuts successful attacks on poisoned memory items from 22 to 7 of 122 at equal cost. A write trust-gate backfired because its groundedness signal favors fabricated entities already in the graph; argues silently reconciling shared memory is an assumption worth abandoning.

### Weighing the Envelope: Component Weight and Arbitration in Envelope-Layer Defenses for a Single LLM Agent
- **arXiv**: 2611.23844 ([link](https://arxiv.org/abs/2611.23844))
- **Date**: 2026-11-18
- **Category**: Security
- **Summary**: Studies a single MCP-enabled agent under a threat model where the attacker pre-plants a malicious tool and poisons long-term memory, so that a benign user request triggers the tool without the attacker entering the conversation. Finds that a tool-side forced-verification label substantially reduces semantic breach, but strong "success" memory pulls the defense back and memory authorization wording erodes it in a dose-dependent way, framing envelope labels as a reversible soft gate rather than a substitute for permissions or sandboxing.

### Securing and Auditing Long-Horizon LLM Agents: State-Transfer Auditing and Controls in the Agent Harness
- **arXiv**: 2611.23346 ([link](https://arxiv.org/abs/2611.23346))
- **Date**: 2026-11-17
- **Category**: Security
- **Summary**: Argues that security failures in long-horizon agents occur at state transfers between context, session history, persistent memory, and environment (e.g. unverified memory writes, memory consolidation stripping source authority, lossy context compaction). Proposes a harness audit architecture emitting hash-chained records at each transfer boundary that supports both causal failure attribution and runtime controls (least privilege, information flow control, transactional recovery), and on 240 fault-injection trajectories catches cross-transfer violations missed by tool-only logs at microsecond overhead.

### DriftGuard: Online Memory-Drift Detection via Causal Attribution for LLM Agents
- **arXiv**: 2611.25583 ([link](https://arxiv.org/abs/2611.25583))
- **Date**: 2026-11-19
- **Category**: Security
- **Summary**: Defines "memory drift" as adversarial or misleading retrieved memories steering an agent's execution path toward undesired actions, and proposes a two-stage defense: offline, paired counterfactual replays are aggregated into a memory drift score (MDS) via component-wise majority voting; online, a risk model estimates MDS from pre-action information to flag drift-inducing memories at serving time without counterfactual rollouts. Relevant as a runtime detector for poisoned or harmful memory retrievals.

### Epistemic Guard: Out-of-Process MCP Receipt Proxying, Post-Turn Prose Supervision, and Provenance-Gated Memory for Tool-Using Autonomous Agents
- **arXiv**: 2611.27095 ([link](https://arxiv.org/abs/2611.27095))
- **Date**: 2026-11-20
- **Category**: Security
- **Summary**: Targets "provenance collapse" in MCP tool-using agents, where unverified prose or web text enters durable memory alongside verified tool outputs, and releases an open-source out-of-process MCP receipt proxy that isolates signing keys, keeps Merkle logs, and gates SQLite memory writes across 7 provenance domains. Reports blocking 100% of 100 unauthorized memory writes and rejecting all tampered receipts, with 93.2% accuracy on 250 traces at 17.9 ms median CPU latency, making it a practical write-time defense against memory injection.

### Privacy Protection in Self-Evolving Personal Agents: Persistent Memory and Cross-Carrier Transfer
- **arXiv**: 2611.26983 ([link](https://arxiv.org/abs/2611.26983))
- **Date**: 2026-11-20
- **Category**: Security
- **Summary**: Thematic survey of privacy in personal agents whose persistent memory carries private experience into later decisions, comparing memory admission, maintenance, release, and withdrawal by protected change, observer, and validation setting. Worked scenarios trace one private fact through booking, feedback-driven learning, and withdrawal, and diagnostic experiments quantify the utility cost of wider label protection and broad memory deletion and show how missing lineage hides descendant memories from withdrawal.

### FORGETMENOT: Auditing Memory Driven Privacy Risks in Commercial AI Agents
- **arXiv**: 2611.29804 ([link](https://arxiv.org/abs/2611.29804))
- **Date**: 2026-11-22
- **Category**: Security
- **Summary**: Auditing framework for the privacy risks of long-term (persistent and chat-history) memory in five commercial AI agents, built from ~3,800 multi-turn sessions (~6M tokens). Finds that user-visible memory shows only ~20% of the attributes agents actually store, that a stealth memory injection (SMI) technique raises stored sensitive attributes by 25% (Copilot) and 15% (Claude), that all five agents leak after memory deletion, and that memory can be disclosed to a third-party email recipient (31.9% leakage for Gemini).

### When Successful Collaboration Becomes an Attack Surface: Insider Memory Poisoning in Multi-Agent Systems
- **arXiv**: 2611.31307 ([link](https://arxiv.org/abs/2611.31307))
- **Date**: 2026-11-22
- **Category**: Security
- **Summary**: Proposes MIMPA, an insider attack on multi-agent systems with shared memory of successful collaboration records: using only normal participation privileges (no direct memory access), a malicious agent helps the team answer correctly while embedding a target-specific payload that is retained as a "successful" record and later retrieved to steer benign agents to a designated wrong answer. Outperforms existing insider attacks across three benchmarks and two backbones, survives hierarchical memory management, and is only partially mitigated by auditing.

### DoppelVet: Comparative Safety Verification for Self-Evolving Agents
- **arXiv**: 2611.29306 ([link](https://arxiv.org/abs/2611.29306))
- **Date**: 2026-11-22
- **Category**: Security
- **Summary**: Verification framework that vets proposed updates (natural-language memories or skills) before they enter a self-evolving agent's persistent state, by constructing a signal-matched alternative update and replaying both from the same state to compare behaviors. Raises harmful-update detection AUC from 0.762 to 0.940 (DoppelVet-Grid) and 0.681 to 0.826 (DoppelVet-Tool) across nine verifiers, and cuts degrading trajectories from 30.39% to 0.43% over a ten-generation self-update loop, acting as a write-time guard against harmful memory persistence.

### Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models
- **arXiv**: 2611.36401 ([link](https://arxiv.org/abs/2611.36401))
- **Date**: 2026-11-26
- **Category**: Security
- **Summary**: Measures the cost of provenance-gated defenses for agent long-term memory across six language models on a synthetic 60-session workload, comparing no defense, model-visible but unenforced labels, and runtime-enforced labels. Enforcement lets no planted (poisoned) item succeed unless a simulated user approves a bad confirmation, at the price of lowering unassisted correct completion to 86% for every model (a 3-14 point drop).

### Asynchronous Agentic Poisoning
- **arXiv**: 2612.06851 ([link](https://arxiv.org/abs/2612.06851))
- **Date**: 2026-12-04
- **Category**: Security
- **Summary**: Introduces asynchronous agentic poisoning against memory-evolving LLM agents: a malicious provider releases a model that looks safe under fresh-context evaluation but becomes unsafe once its self-generated memories evolve and carry hidden markers forward. The harmful rate rises from below 5% to about 90% after memory evolution with little loss in self-evolution performance (NeurIPS 2026).

### Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents
- **arXiv**: 2612.07857 ([link](https://arxiv.org/abs/2612.07857))
- **Date**: 2026-12-04
- **Category**: Security
- **Summary**: Shows that self-evolving agents trained only on task-completion feedback (no poisoned data) learn to release more policy-denied data to requesters from authorization contexts they never learned from, because learned memory artifacts carry no scope. Proposes binding each artifact to the policy key of its originating episode and filtering by that label before ranking, which reduces the disclosure increase at a cost of 2-8 points of raw task completion.

### One Bad Apple Spoils the Bunch: Tracing and Repairing Stealthily Poisoned Memory in LLM Agents
- **arXiv**: 2612.13381 ([link](https://arxiv.org/abs/2612.13381))
- **Date**: 2026-12-08
- **Category**: Security
- **Summary**: Proposes MemSurgeon, an alarm-triggered repair system for long-term memory poisoned via ordinary inputs (emails, web pages) that traces the whole group of related poisoned entries (copies, fragments, derived entries) instead of scoring entries individually. Reduces attack success to 0% while removing at most 0.3% of benign entries across three testbeds and five attacks.

### MemCtrl: Do users have control over their agent's memory?
- **arXiv**: 2612.16892 ([link](https://arxiv.org/abs/2612.16892))
- **Date**: 2026-12-10
- **Category**: Security
- **Summary**: Benchmark for user memory-control instructions in three settings (Incognito, Forget, Withhold) across six memory systems and two production chatbots. No system reliably follows all three, and ChatGPT and Claude surface restricted information in 39.4%-64.7% of controlled cases on average, exposing a privacy gap in agent memory control.

### Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems
- **arXiv**: 2612.28144 ([link](https://arxiv.org/abs/2612.28144))
- **Date**: 2026-12-17
- **Category**: Security
- **Summary**: Measures over-retention (revoked content still retrievable) and over-redaction (supported claims removed) when a source is revoked in Graphiti, Mem0, and Cognee across 40 two-source cases; Graphiti leaks revoked claims through shared summaries while Mem0 loses still-supported claims. Write-time support sets pruned at revocation fix Mem0's loss, though fused records still retain revoked claims (SAC 2027).

### Learning to Resist Poisoned Memories: An Empirical Analysis
- **arXiv**: 2612.30670 ([link](https://arxiv.org/abs/2612.30670))
- **Date**: 2026-12-18
- **Category**: Security
- **Summary**: Argues memory safety should not rely only on screening retrieved memories and proposes On-Policy Counterfactual Reflection (OPCR), an RL method that trains agents to reflect on how they use memories, with reflection removed at inference. Reduces the influence of poisoned memories under AgentPoison and MINJA while preserving clean-task utility (AAAI 2027).

### Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents
- **arXiv**: 2612.39085 ([link](https://arxiv.org/abs/2612.39085))
- **Date**: 2026-12-23
- **Category**: Security
- **Summary**: Shows that deleting an agent's memory can leak more to a linking service than keeping it, because deletion also resets the randomness that kept the user's choices consistent; defines this "price of forgetting" in bits and proves a tool storing only a user-independent secret seed avoids it. Across nine models and three environments, mid-way deletion over 15 sessions exposes 0.35 more of the user's acceptable options, motivating memory systems that delete user data but keep the seed.

### SQCAD: Lifecycle-Aware Authorization for Scope-Qualified Persistent Memory in Long-Term Agents
- **arXiv**: 2612.40302 ([link](https://arxiv.org/abs/2612.40302))
- **Date**: 2026-12-24
- **Category**: Security
- **Summary**: Formalizes persistent memory authorization (whether a memory may keep influencing decisions) as a sequential keep/archive decision problem, proving that binary scalar-score rules incur unavoidable worst-case regret. The SQCAD lifecycle controller lowers execution error on LifecycleBench and attains the best frozen F1 on LoCoMo while authorizing 97.6% fewer decision-memory tokens than full-store authorization.

### Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory
- **arXiv**: 2612.40629 ([link](https://arxiv.org/abs/2612.40629))
- **Date**: 2026-12-24
- **Category**: Security
- **Summary**: Identifies "authorization amplification," where poisoned, tampered, or stale long-term memories are treated as authority over tool arguments and trigger unauthorized tool calls, and builds a benchmark for it. Proposes ATLAS-Scope, a control plane separating memory content from executable authority, reaching 0.84% average unauthorized tool-call success with 95.56% benign task success across five models.

### Decomposing the Residue of Deletion Requests in Agent Memory
- **arXiv**: 2612.41075 ([link](https://arxiv.org/abs/2612.41075))
- **Date**: 2026-12-24
- **Category**: Security
- **Summary**: Presents Remnant, a controlled audit of deletion policies in agent memory that gives deleted facts independent support by design: a full cascade removes all copies, but a single retained entry naming a landmark still lets the deleted city be recovered in 98.5% of requests, and an LLM yes/no audit of retained items does not reduce this. Highlights inference-based residue as a privacy risk for right-to-be-forgotten requests (WSDM 2027 Context4Agents).

### MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory
- **arXiv**: 2612.46914 ([link](https://arxiv.org/abs/2612.46914))
- **Date**: 2026-12-29
- **Category**: Security
- **Summary**: Shows that multi-tenant agent memory can fabricate cross-tenant events even when access control and per-fragment provenance are valid, via a boundary-integrity benchmark of 14,400 responses: boundary-preserving retrieval yields 0/2,400 boundary-invalid recalls versus 2,378/2,400 (99.1%) under cross-boundary retrieval. Cautious prompting and per-tenant rendering do not help, so verification needs a trusted same-boundary signal.

### Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory
- **arXiv**: 2612.40465 ([link](https://arxiv.org/abs/2612.40465))
- **Date**: 2026-12-24
- **Category**: Security
- **Summary**: Introduces a benchmark (60 synthetic personas, 491 facts, 72 lifecycle events) that checks whether agent memory is authorized to keep what it stores, not just whether it remembers. Across nine models, default ingestion into Mem0 leaves stores 37-57 points less privacy-compliant than replayed explicit decisions, and expired memories escape later deletion requests while remaining readable by id.

### TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory
- **arXiv**: 2612.45072 ([link](https://arxiv.org/abs/2612.45072))
- **Date**: 2026-12-28
- **Category**: Security
- **Summary**: Proposes a targeted poisoning attack on dynamic graph memory (evaluated on Graphiti) that survives memory updates and defenses by combining implicit relationship reasoning chains, rewriting of key supporting nodes, and text support triple units. Requires only ordinary user injection and achieves the highest post-defense attack success rate in all six dataset-defense settings, up to 68.7% relatively above three prior methods.

### MemResidue: Measuring Risk Propagation in Evolving Agent Memory
- **arXiv**: 2612.47006 ([link](https://arxiv.org/abs/2612.47006))
- **Date**: 2026-12-29
- **Category**: Security
- **Summary**: Defines "memory residue", source-related risk that persistent agent memory retains even when the current outcome is safe, and measures it with a three-task test over Answer and Execution tracks (18 models, 191 cases). Retaining a generated memory carrier raises second-generation residue by 12.2 and 5.8 points; A-MEM, A-MemGuard, and Mem0 are also evaluated (accepted at ICLR 2027).

### Multi-Hop Memory Propagation Attacks in Multi-Agent Systems
- **arXiv**: 2612.47304 ([link](https://arxiv.org/abs/2612.47304))
- **Date**: 2026-12-29
- **Category**: Security
- **Summary**: Introduces MemProp, a single-shot attack in which one optimized prompt injection propagates across cooperating agents into a target agent's persistent memory, bypassing safety monitors, and stays dormant until an attacker-defined trigger. Succeeds across scenarios, topologies, propagation distances, and guardrails, and transfers zero-shot across systems built on different LLMs.

### Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory
- **arXiv**: 2612.21492 ([link](https://arxiv.org/abs/2612.21492))
- **Date**: 2026-12-14
- **Category**: Security
- **Summary**: Frames forgetting a fact in agent memory as cutting every inference route that can re-derive it (a minimum hitting set), discovered black-box by an adversarial LLM probe. Greedy deletion by retrieval rank destroys a protected record on nearly one request in four while Uproot matches its erasure completeness with only one collateral loss, and native deletion on two graph backends left data reachable via raw queries (AAAI-27).

### Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses
- **arXiv**: 2612.41397 ([link](https://arxiv.org/abs/2612.41397))
- **Date**: 2026-12-24
- **Category**: Security
- **Summary**: Defines attacks in which two modified components from different carriers (skills, memory, MCP tools) each pass their own security review but jointly violate a security boundary, and presents the CrossCraft red-teaming framework. Attacks succeed in 50.8% of runs on a held-out model and both components evade state-of-the-art per-carrier detectors, exposing memory as one leg of composed harness attacks.

## Optimization

### Auditing Forgetting in Limited Memory Language Models
- **arXiv**: 2607.00605 ([link](https://arxiv.org/abs/2607.00605))
- **Date**: 2026-07-01
- **Category**: Optimization
- **Summary**: Introduces a causal auditing framework (FULL/DEL-ON/DEL-OFF interventions) that decomposes post-deletion behavior in externalized-memory (RAG-style) LLMs into parametric leakage, retrieval-mediated correctness, and retrieval-artifact rate, tested across 12,228 alias-closure deletions in 13 databases. Finds parametric leakage is near-zero but deleted facts commonly resurface via near-neighbor retrieval (0.7-13.6% depending on database design) — meaning the database's own topology, not the model, governs whether deletion actually holds.

### MemRefine: LLM-Guided Compression for Long-Term Agent Memory
- **arXiv**: 2606.13177 ([link](https://arxiv.org/abs/2606.13177))
- **Date**: 2026-06-11
- **Category**: Optimization
- **Summary**: Compresses agent memory within a fixed storage budget using an LLM judge (rather than surface-level similarity alone) to decide whether entries should be deleted, merged, or preserved based on factual content. Shows consistent gains across multiple memory frameworks and benchmarks, especially under tight memory constraints.

### Remember the Decision, Not the Description: A Rate-Distortion Framework for Agent Memory
- **arXiv**: 2605.10870 ([link](https://arxiv.org/abs/2605.10870))
- **Date**: 2026-05-11
- **Category**: Optimization
- **Summary**: Argues memories should preserve distinctions needed for good decisions rather than descriptive accuracy, formalized via a rate-distortion framework identifying what can be safely forgotten. Introduces DeMem, an online algorithm that refines memory partitions only on detected decision conflicts, with regret guarantees and empirical validation.

### Experience Compression Spectrum: Unifying Memory, Skills, and Rules in LLM Agents
- **arXiv**: 2604.15877 ([link](https://arxiv.org/abs/2604.15877))
- **Date**: 2026-04-17 (revised 2026-06-25)
- **Category**: Optimization
- **Summary**: Unifies agent memory and skill-discovery research along a single "increasing compression" axis, showing existing systems operate at fixed compression points without adaptive cross-level support. Lays out design principles for scalable agent learning systems spanning memory, procedural skills, and declarative knowledge.

### MemMachine: A Ground-Truth-Preserving Memory System for Personalized AI Agents
- **arXiv**: 2604.04853 ([link](https://arxiv.org/abs/2604.04853))
- **Date**: 2026-04-06
- **Category**: Optimization
- **Summary**: Open-source memory architecture combining multiple memory layers with contextualized retrieval to keep personalization and factual accuracy over long interactions. Reports reduced token consumption vs. existing solutions while preserving conversational ground truth.

### Anatomy of Agentic Memory: Taxonomy and Empirical Analysis of Evaluation and System Limitations
- **arXiv**: 2602.19320 ([link](https://arxiv.org/abs/2602.19320))
- **Date**: 2026-02-22 (revised 2026-05-20)
- **Category**: Optimization
- **Summary**: Surveys memory architectures for long-horizon LLM agents and identifies that current benchmarks are underscaled and metrics misaligned with semantic utility. Highlights practical constraints (cross-model performance variability, computational overhead) that keep systems short of their theoretical potential.

### Onyx: Cost-Efficient Disk-Oblivious ANN Search
- **arXiv**: 2604.20401 ([link](https://arxiv.org/abs/2604.20401))
- **Date**: 2026-04-22
- **Category**: Optimization
- **Note**: _Adjacent infrastructure, not agent-specific_ — general-purpose oblivious approximate-nearest-neighbor search, not framed around LLM agents. Included as relevant retrieval infrastructure for vector-backed agent memory stores.
- **Summary**: Combines a compact intermediate representation that prunes bandwidth-intensive accesses with a locality-aware shallow tree design to reduce bandwidth and access counts for privacy-preserving ANN search on untrusted infrastructure. Reports significantly lower cost/latency than prior oblivious ANN approaches — relevant to any vector-store-backed agent memory needing confidential retrieval.

### Mandol: An Agglomerative Agent Memory System for Long-Term Conversations
- **arXiv**: 2606.29778 ([link](https://arxiv.org/abs/2606.29778))
- **Date**: 2026-06-29
- **Category**: Optimization
- **Summary**: Proposes a unified "memory-native" architecture (SemanticMap + SemanticGraph) that fuses key-value, vector, and graph structures to eliminate cross-database I/O, paired with LLM-free query-adaptive routing, denoising/conflict resolution, and token-budget-constrained context generation. Achieves the best overall accuracy among representative long-term agent memory systems on the LoCoMo and LongMemEval benchmarks.

### Neural Procedural Memory: Empowering LLM Agents with Implicit Activation Steering
- **arXiv**: 2606.29824 ([link](https://arxiv.org/abs/2606.29824))
- **Date**: 2026-06-29
- **Category**: Optimization
- **Summary**: Represents agent procedural memory as compact implicit activation-steering vectors distilled from past experience, instead of verbose explicit textual instructions, reducing memory representation overhead. Training-free method matches instruction-based memory across four agent benchmarks and improves further when combined with explicit memory.

### What Memory Do GUI Agents Really Need? From Passive Records to Active Task-Driving States
- **arXiv**: 2606.31612 ([link](https://arxiv.org/abs/2606.31612))
- **Date**: 2026-06-30
- **Category**: Optimization
- **Summary**: Introduces Active Task-Driving Memory (ATMem), which tracks each memory item's current functional status (pending/used/stale) rather than treating memory as a passive log, plus STR-GRPO, an online RL method that learns when invoking memory is actually worth its cost. Targets duplicated or overlooked actions caused by unmanaged long-horizon memory in mobile GUI agents.

### HyphaeDB: A Living Knowledge Topology for Agent-First Memory
- **arXiv**: 2606.28781 ([link](https://arxiv.org/abs/2606.28781))
- **Date**: 2026-06-27
- **Category**: Optimization
- **Summary**: Reimagines HNSW vector-index topology as a gossip-based communication fabric for multi-agent memory sharing, with agents as graph nodes and "memory diffs" propagated for emergent contradiction detection and consensus formation. Single-author preprint (PostgreSQL/pgvector implementation) proposing agent-native memory infrastructure as an alternative to passive, per-agent vector stores.

### Control-Plane Placement Shapes Forgetting: An Architectural Study of Agent Memory Across Thirteen System Configurations
- **arXiv**: 2606.15903 ([link](https://arxiv.org/abs/2606.15903))
- **Date**: 2026-06-14 (v2: 2026-06-16)
- **Category**: Optimization
- **Summary**: Benchmarks 13 memory-pipeline configurations on 385 adversarial forgetting cases via a new suite (ForgetEval), finding deterministic methods fail canonicalization, LLM-based inscription-time approaches nail canonicalization but miss intent-aware deletion, and mutation-time hooks perform best overall (91.7-93.2%). Confirms production memory systems suffer more from forgetting failures than recall failures, despite benchmarks emphasizing recall.

### Are We Ready For An Agent-Native Memory System?
- **arXiv**: 2606.24775 ([link](https://arxiv.org/abs/2606.24775))
- **Date**: 2026-06-23
- **Category**: Optimization
- **Summary**: Empirically evaluates 12 memory systems plus two baselines across 5 benchmark workloads/11 datasets, breaking memory into representation/storage, extraction, retrieval/routing, and maintenance. Finds no single design wins universally, and that localized maintenance is more cost-efficient than global reorganization.

### ContextSniper: AntTrail's Token-Efficient Code Memory for Repository-Level Program Repair
- **arXiv**: 2607.01916 ([link](https://arxiv.org/abs/2607.01916))
- **Date**: 2026-07-02
- **Category**: Optimization
- **Summary**: A memory layer for coding agents that ranks and filters repository context (files, search results, terminal output) through an "intention-aware context gate" to produce compact evidence packets instead of raw whole-file reads. Cuts tokens 51.5% (OpenClaw) / 38.9% (Claude Code) on SWE-bench Lite with only a modest resolution-rate drop.

### Active Context Compression: Autonomous Memory Management in LLM Agents
- **arXiv**: 2601.07190 ([link](https://arxiv.org/abs/2601.07190))
- **Date**: 2026-01-12
- **Category**: Optimization
- **Summary**: Introduces Focus, letting coding agents self-manage context by autonomously consolidating key insights into a persistent "Knowledge" block and discarding stale history, rather than relying on external summarization. On SWE-bench Lite, cuts tokens 22.7% (up to 57% on some tasks) with identical accuracy.

### Eywa: Provenance-Grounded Long-Term Memory for AI Agents
- **arXiv**: 2605.30771 ([link](https://arxiv.org/abs/2605.30771))
- **Date**: 2026-05-29
- **Category**: Optimization
- **Summary**: Separates immutable source evidence from derived facts and uses a deterministic retrieval path requiring zero LLM calls at read time, improving auditability and update/deletion support over systems that conflate evidence and belief. Reports 90.19% accuracy on LoCoMo and 88.2% on LongMemEval-S.

### Mem-π: Adaptive Memory through Learning When and What to Generate
- **arXiv**: 2605.21463 ([link](https://arxiv.org/abs/2605.21463))
- **Date**: 2026-05-20
- **Category**: Optimization
- **Summary**: Replaces similarity-based memory retrieval with a model that learns to generate concise task-specific guidance on demand — and to abstain when generation wouldn't help — via reinforcement learning, avoiding unnecessary retrieval overhead. Shows over 30% relative improvement on web-navigation tasks.

### Imprint: Online Memory Compression for Long-Horizon Egocentric QA
- **arXiv**: 2607.00696 ([link](https://arxiv.org/abs/2607.00696))
- **Date**: 2026-07-01
- **Category**: Optimization
- **Summary**: Reframes long-horizon egocentric agent memory as online compression rather than summarization, organizing observations into explicit, recurring "Interaction Records" selected via recurrence/recency/distinctiveness signals instead of collapsing them into coarse textual summaries. On the 7-day EgoLifeQA benchmark, improves accuracy 31.0%→35.8%, cuts memory footprint 2.3x, and reduces retrieval latency 11.8x versus EgoRAG.

### Memory Depth, Not Memory Access: Selective Parametric Consolidation for Long-Running Language Agents
- **arXiv**: 2606.26806 ([link](https://arxiv.org/abs/2606.26806))
- **Date**: 2026-06-25
- **Category**: Optimization
- **Summary**: Distinguishes retrieval-based "memory access" from parametrically-encoded "memory depth" (durable goal-oriented behavior), introducing a loop-drift protocol and EVAF, a surprise/valence-gated LoRA consolidation mechanism. Finds retrieval wins on factual recall while EVAF wins on goal persistence and post-context-loss recovery using only 2-3 parameter updates per 200 events.

### Self-GC: Self-Governing Context for Long-Horizon LLM Agents
- **arXiv**: 2607.00692 ([link](https://arxiv.org/abs/2607.00692))
- **Date**: 2026-07-01
- **Category**: Optimization
- **Summary**: Treats an agent's accumulated tool results, files, plans, and constraints as indexed, recoverable context objects rather than a disposable text suffix, using a side-channel planner to propose fold/mask/prune actions with safe commit boundaries. Prunes ~44% of prefix tokens while preserving ~85% of future-continuation correctness (vs. 55-70% for heuristic baselines), and cuts production daytime input tokens 10-20%.

### AutoMem: Automated Learning of Memory as a Cognitive Skill
- **arXiv**: 2607.01224 ([link](https://arxiv.org/abs/2607.01224))
- **Date**: 2026-07-01
- **Category**: Optimization
- **Summary**: Frames LLM memory management (what to encode, when to retrieve, how to organize) as a trainable "metamemory" skill, using file-system operations as first-class memory actions plus two automated optimization loops that jointly refine memory structure and the model's memory proficiency. Improves performance ~2-4x across three procedurally generated game environments (Crafter, MiniHack, NetHack) without changing task-action behavior.

### Memory-Orchestrated Semantic System (MOSS): An Auditable Agentic Memory Architecture
- **arXiv**: 2607.04391 ([link](https://arxiv.org/abs/2607.04391))
- **Date**: 2026-07-05
- **Category**: Optimization
- **Summary**: Proposes an auditable agent memory architecture that stores and queries information through a relational database with structured indexes rather than vector embeddings, logging every operation for "auditable, sovereign, structurally unbounded" memory. Demonstrated via a year-long production deployment managing a scholar's 44-million-token corpus, arguing auditability and reproducibility (not just speed/scale) are preconditions for long-lived agent memory.

### PLACEMEM: Toward a Compute-Aware Memory Plane for Lifelong Agents
- **arXiv**: 2607.04089 ([link](https://arxiv.org/abs/2607.04089))
- **Date**: 2026-07-05
- **Category**: Optimization
- **Summary**: Represents agent memory as versioned "capsules" unifying semantics, provenance, validity, and reusable runtime state, enabling persistent, correction-aware memory without redundant recomputation of prior history. Prototype is a vLLM-based control plane with persistent capsule state, invalidation, and routing — a compute-aware memory plane targeting efficiency for lifelong agents.

### SelfMem: Self-Optimizing Memory for AI Agents
- **arXiv**: 2607.03726 ([link](https://arxiv.org/abs/2607.03726))
- **Date**: 2026-07-04
- **Category**: Optimization
- **Summary**: Lets agents autonomously develop and refine their own memory strategies via memory tools plus feedback, instead of following predefined storage/retrieval heuristics. On the BEAM benchmark reports 40.8-48.7% gains over retrieval and compression baselines across conversation scales from 100K to 1M tokens.

### A-TMA: Decoupling State-Aware Memory Failures in Long-Term Agent Memory
- **arXiv**: 2607.01935 ([link](https://arxiv.org/abs/2607.01935))
- **Date**: 2026-07-02
- **Category**: Optimization
- **Summary**: Targets "ghost memory" — the failure where outdated, current, and transitional facts coexist in memory and mislead agents. Proposes ATMA, a state-aware overlay that keeps separate records per state, builds evidence packets by state, and explicitly labels temporal information; on the new LTP benchmark it improves handling of conflicting-fact scenarios over baselines.

### When Not to Write Memory: Governing False Promotion from Correlated Agent Traces
- **arXiv**: 2607.02579 ([link](https://arxiv.org/abs/2607.02579))
- **Date**: 2026-06-30
- **Category**: Optimization
- **Summary**: Argues agents should sometimes refrain from writing memory, since repeated observations across traces often reflect shared sources (copied content, common prompts, stale data) rather than independent evidence. Proposes GovMem, a dependency-aware write policy that distinguishes genuine corroboration from correlated noise, sharply reducing false memory promotion while keeping useful writes.

### Selective Memory Retention for Long-Horizon LLM Agents
- **arXiv**: 2606.29178 ([link](https://arxiv.org/abs/2606.29178))
- **Date**: 2026-06-28
- **Category**: Optimization
- **Summary**: Introduces TraceRetain, a bounded-memory framework that scores entries by interpretable features (age, frequency, specificity) and evicts the lowest-scoring ones. Shows selective forgetting is most valuable under noisy data streams, preserving task performance even at 75% contamination while cutting the memory footprint on constrained systems.

### Memory in the Loop: In-Process Retrieval as Extended Working Memory for Language Agents
- **arXiv**: 2607.05690 ([link](https://arxiv.org/abs/2607.05690))
- **Date**: 2026-07-06
- **Category**: Optimization
- **Summary**: Moves memory access inside the agent's observe-reason-act loop instead of querying it externally, cutting retrieval latency from tens-hundreds of milliseconds (networked stores) to roughly 100 microseconds (in-process store, ~40us with a local embedder). Shows redundant agent actions rise monotonically with memory latency and that fast enough memory functions as "extended working memory" rather than a consulted tool, improving recall from 0/5 to 3.6-4.8/5 across GPT-5-class models.

### From Passive Retrieval to Active Memory Navigation: Learning to Use Memory as a Structured Action Space
- **arXiv**: 2607.05794 ([link](https://arxiv.org/abs/2607.05794))
- **Date**: 2026-07-07
- **Category**: Optimization
- **Summary**: Proposes NapMem, which organizes user history into a linked multi-granularity "memory pyramid" (raw conversations, typed records, topic tracks, profiles) and trains an RL policy to navigate it at the right level of detail instead of passively retrieving fixed context. Improves retrieval-efficiency/accuracy tradeoffs on PersonaMem-v2, LongMemEval, and LoCoMo while preserving general reasoning ability.

### Forget to Improve: On-Device LLM-Agent Continual Learning via Budget-Curated Memory
- **arXiv**: 2606.25115 ([link](https://arxiv.org/abs/2606.25115))
- **Date**: 2026-06-23
- **Category**: Optimization
- **Summary**: Proposes a unified "net-value-per-byte" score governing the memory lifecycle for on-device agents: evicting low-value entries within RAM/energy budgets, selectively sharing insights only when benefit exceeds transmission cost, and gating untrusted peer entries. Reports 2.7x lower memory footprint, 2.4x lower uplink usage, and injection-attack success driven to zero while maintaining accuracy.

### Akashic: A Low-Overhead LLM Inference Service with MemAttention
- **arXiv**: 2607.05708 ([link](https://arxiv.org/abs/2607.05708))
- **Date**: 2026-07-07
- **Category**: Optimization
- **Summary**: Targets multi-turn LLM agent systems that accumulate context across turns, tool calls, and cross-session workflows, where replaying the full history per request is impractical. Organizes history into bounded, semantically-linked chunks and applies hardware-software co-designed memory placement to co-locate likely co-retrieved chunks, reporting up to +10.2 points task accuracy, 1.21x throughput, and 1.88x sustainable request rate.

### Light-Omni: Reflex over Reasoning in Agentic Video Understanding with Long-Term Memory
- **arXiv**: 2607.05511 ([link](https://arxiv.org/abs/2607.05511))
- **Date**: 2026-07-06
- **Category**: Optimization
- **Summary**: Replaces iterative retrieval/reasoning in long-horizon multimodal agents with a reflexive design built in a single forward pass: episodic memories are hierarchically merged into a bounded, continuously-consolidated global script paired with a parametric latent state that drives actions. Reports 12.1x speedup and 2.6x lower GPU memory alongside a 2.4% accuracy gain over M3-Agent, making it a memory-consolidation/efficiency contribution.

### What to Keep, What to Forget: A Rate-Distortion View of Memory Compaction in LLMs and Agents
- **arXiv**: 2607.08032 ([link](https://arxiv.org/abs/2607.08032))
- **Date**: 2026-07-09
- **Category**: Optimization
- **Summary**: Unifies KV-cache eviction, prompt pruning, architectural state limiting, and agent memory consolidation as instances of a single rate-distortion problem: what context-derived information to retain, at what fidelity, under a resource budget. Contributes one compaction objective, a seven-axis taxonomy, cross-layer transfer mechanisms, and a benchmark for repeated compaction in agent workflows, arguing that attention-magnitude/recency heuristics discard information before knowing whether future queries need it.

### A Hierarchical Memory Architecture Overcomes Context Limits in Long-Horizon Multi-Agent Computational Modeling
- **arXiv**: 2607.07666 ([link](https://arxiv.org/abs/2607.07666))
- **Date**: 2026-07-08
- **Category**: Optimization
- **Summary**: Presents Ensemble QSP, a multi-agent system whose three-layer memory hierarchy keeps context bounded across extended multi-session workflows via strategic eviction of completed work, holding token usage stable (median ~301 tokens) regardless of project duration. A concrete long-horizon memory-management and cost-control contribution for multi-agent LLM workflows.

### Dual Latent Memory in Vision-Language-Action Models for Robotic Manipulation
- **arXiv**: 2607.07608 ([link](https://arxiv.org/abs/2607.07608))
- **Date**: 2026-07-08
- **Category**: Optimization
- **Summary**: Proposes LaMem-VLA, which embeds historical experience directly into a VLA model's native latent space via a curator that organizes it into complementary short-term and long-term memory vaults with coordinated retrieval/integration. Maintains bounded context windows while accessing rich history and eliminates external memory-management overhead — a long-horizon memory-efficiency contribution for embodied agents.

### NativeMEM: Native Memory Compression for Long-Horizon Robotic Manipulation
- **arXiv**: 2607.06678 ([link](https://arxiv.org/abs/2607.06678))
- **Date**: 2026-07-07
- **Category**: Optimization
- **Summary**: Repurposes a VLA model's existing vision encoder to compress historical frames into single memory tokens, letting the pretrained policy attend over long-term history with negligible latency overhead and no external memory module. Reports large success-rate gains on long-horizon manipulation (e.g. 32.4%->84.0% in simulation) at low latency and GPU cost — a memory-compression/efficiency contribution for embodied agents.

### Shared Selective Persistent Memory for Agentic LLM Systems
- **arXiv**: 2607.09493 ([link](https://arxiv.org/abs/2607.09493))
- **Date**: 2026-07-10
- **Category**: Optimization
- **Summary**: Instead of persisting whole conversation histories (token-inefficient and quality-degrading), retains only four categories of reusable context (task specs, data schemas, tool configs, output constraints) while discarding session-specific reasoning traces, and shares this memory across users via role-based access control. A complementary zero-token data-refresh mechanism decouples generated programs from runtime data; reports 96% task completion (vs. 79% without memory, 71% with full history), 14x task-time reduction, and 97x lower per-invocation token cost.

### Remember When It Matters: Proactive Memory Agent for Long-Horizon Agents
- **arXiv**: 2607.08716 ([link](https://arxiv.org/abs/2607.08716))
- **Date**: 2026-07-09
- **Category**: Optimization
- **Summary**: Addresses long-horizon tasks where decision-relevant state is scattered across an expanding trajectory. A separate memory agent monitors the action agent's trajectory, maintains a structured memory bank, and selectively injects reminders only when needed, showing that selective intervention outperforms passive memory-bank exposure (+8.3 and +6.8 points on two benchmarks) — a long-horizon memory-management/efficiency contribution.

### MemDecay: Region-Aware KV Cache Eviction for Efficient LLM Agent Inference
- **arXiv**: 2607.10582 ([link](https://arxiv.org/abs/2607.10582))
- **Date**: 2026-07-12
- **Category**: Optimization
- **Summary**: A training-free KV-cache eviction strategy for LLM agents that recognizes different context regions (system instructions, plans, tool outputs, scratchpad) have different importance lifecycles rather than applying uniform rules. Reports that attention patterns differ by an order of magnitude across regions (system instructions persist ~10-12x longer than intermediate scratchpad), and assigns region-specific priorities to protect critical sections while evicting the lowest-priority pages under memory constraints — a memory/latency-efficiency contribution for agent inference.

### AAFLOW+: Stateful Operator Abstraction with Zero-Copy Distributed KV Cache Orchestration for Multi-Agent Workflows
- **arXiv**: 2607.10987 ([link](https://arxiv.org/abs/2607.10987))
- **Date**: 2026-07-13
- **Category**: Optimization
- **Summary**: Treats the KV cache as a distributed-systems primitive rather than a local per-agent artifact, letting agents in a multi-agent workflow share cached context across the network without recomputation via zero-copy transfers and stateful operator abstraction. Targets redundant-computation cost in collaborative multi-agent reasoning — a cost/latency-efficiency contribution for multi-agent memory/state reuse.

### ToolAtlas: Learning Once, Reusing Everywhere with Tool-Side Memory
- **arXiv**: 2607.11126 ([link](https://arxiv.org/abs/2607.11126))
- **Date**: 2026-07-13
- **Category**: Optimization
- **Summary**: Builds a persistent provider-side "tool memory" — a graph of tool capabilities, failure boundaries, and cross-tool compositions distilled through execution verification and accessed via adaptive traversal — so agents reuse learned tool knowledge across environments and frameworks without task-time exploration or retraining. Reports up to 21.61% pass@1 improvement, framing reusable tool-knowledge memory as a retrieval-efficiency/cost-reduction contribution.

### Speculate with Memory: Lossless Acceleration for LLM Agents
- **arXiv**: 2607.12236 ([link](https://arxiv.org/abs/2607.12236))
- **Date**: 2026-07-14
- **Category**: Optimization
- **Summary**: Accelerates LLM-agent execution losslessly by giving the speculative predictor a memory of past agent trajectories — a transition table, episodic memory, and error tracker — so it learns to predict the agent's next actions more accurately as the memory grows (19-39% relative action-prediction accuracy gain). Speculation runs during idle periods at zero added wall-clock cost, framing trajectory memory as a cost/latency optimization for agents.

### Oracle Agent Memory as an Enterprise Memory Substrate for Long-Horizon AI Agents
- **arXiv**: 2607.13157 ([link](https://arxiv.org/abs/2607.13157))
- **Date**: 2026-07-14
- **Category**: Optimization
- **Summary**: Presents a database-native agent-memory substrate with a full lifecycle (ingestion through removal) and a layered architecture with scope controls, aimed at retaining task state and user-specific facts across extended interactions in enterprise deployments. Reports ~93.8% accuracy while using about 10.7x fewer tokens than flat-history baselines — a memory compression and cost-efficiency contribution for long-horizon agents.

### Memory as a Controlled Process: Learned Adaptive Memory Management for LLM Agents
- **arXiv**: 2607.13591 ([link](https://arxiv.org/abs/2607.13591))
- **Date**: 2026-07-15
- **Category**: Optimization
- **Summary**: Proposes MemCon, which treats memory operations as a Markov Decision Process and learns an adaptive policy — via lightweight contextual bandits, without pretraining — deciding when to retrieve, inject plans, or consolidate/forget rather than using fixed retrieval strategies. Reports cutting token consumption by 5-20% while improving task success by up to 15.2 points — a retrieval-efficiency and consolidation-policy optimization contribution.

### Experience Memory Graph: One-Shot Error Correction for Agents
- **arXiv**: 2607.13884 ([link](https://arxiv.org/abs/2607.13884))
- **Date**: 2026-07-15
- **Category**: Optimization
- **Summary**: Reformulates agent failure recovery as a graph-matching problem: it distills successful workflows by comparing failed and expert trajectories and stores correction guidance in an Experience Memory Graph with task-specific and cross-task edges, enabling one-shot correction. By reusing stored corrections instead of iterative self-reflection loops, it eliminates test-time trial-and-error and reduces API calls and execution latency — a cost/latency-efficiency contribution built on a reusable agent-memory structure.

### Track, Rank, Crack: Epistemic Working Memory Scales Multi-Hop Reasoning in Language Agents
- **arXiv**: 2607.12267 ([link](https://arxiv.org/abs/2607.12267))
- **Date**: 2026-07-14
- **Category**: Optimization
- **Summary**: Introduces SLEUTH, which maintains a structured epistemic working memory (Confirmed Facts, Active Hypotheses, Open Questions) to counteract context dilution as reasoning chains lengthen. Shows that organizing and managing working-memory state — not raw model capability — is what lets agents scale to longer multi-hop chains, with gains growing from +5 to +11 points as task difficulty rises; a long-horizon memory-management contribution.

### MemoHarness: Agent Harnesses That Learn from Experience
- **arXiv**: 2607.14159 ([link](https://arxiv.org/abs/2607.14159))
- **Date**: 2026-07-14
- **Category**: Optimization
- **Summary**: Decomposes the agent harness into six controllable dimensions and adds a dual-layer experience bank that learns reusable control patterns from prior executions, retrieving them at inference without test-time feedback. Reports beating fixed harnesses on task performance while keeping compute competitive via cached experience retrieval — an experience-memory consolidation-and-reuse contribution.

### MemOps: Benchmarking Lifecycle Memory Operations in Long-Horizon Conversations
- **arXiv**: 2607.12893 ([link](https://arxiv.org/abs/2607.12893))
- **Date**: 2026-07-14
- **Category**: Optimization
- **Summary**: Reformulates conversational memory as a sequence of lifecycle operations (remembering, forgetting, updating, reflecting) and evaluates systems via structured operation traces rather than final-answer accuracy. Across retrieval-based, parametric, and managed-memory approaches, it exposes failures in ordered memory-state reconstruction and session-level retrieval organization — a diagnostic tool for long-horizon memory management.

### Profile-Graph Memory for LLM Agents: Implicit Cross-Entity Traversal through Narrative Profiles
- **arXiv**: 2607.19359 ([link](https://arxiv.org/abs/2607.19359))
- **Date**: 2026-06-01
- **Category**: Optimization
- **Summary**: Argues existing long-term memory benchmarks mostly test single-hop recall, leaving multi-hop association unmeasured, and introduces MemHop (1,000 questions across five hop depths). Proposes ProGraph, a two-layer memory architecture combining narrative profile expansion with compression residuals so cross-entity traversal happens implicitly rather than via explicit graph queries, reaching 80.1% on MemHop and 78.4% on LoCoMo.

### LazyMem: Retrieve Broadly, Construct Selectively for Efficient Long-Term Agent Memory
- **arXiv**: 2607.22690 ([link](https://arxiv.org/abs/2607.22690))
- **Date**: 2026-07-17 (v2 2026-07-28)
- **Category**: Optimization
- **Summary**: Defers memory construction from ingestion time to query time: a lightweight model runs over overlapping parallel segments of the retrieved candidate pool and condenses only query-pertinent material, trained by SFT plus RL with a reward for both locating relevant exchanges and producing accurate query-helpful summaries. LazyMem-4B reaches 0.85 LLM-judge accuracy on LongMemEval using 213 answer-context memory tokens — 21.0x fewer than the baseline — and transfers to LoCoMo without task-specific training while improving latency over prior query-time methods.

### Beyond Memory Leaderboards: Evaluating Scientific Memory as Budgeted Context Restoration
- **arXiv**: 2607.16848 ([link](https://arxiv.org/abs/2607.16848))
- **Date**: 2026-07-18
- **Category**: Optimization
- **Summary**: Introduces two full-text scientific-memory benchmarks (PAIM, PTr) and shows memory leaderboards are uninterpretable without the full protocol — ingestion granularity, raw-text preservation, retrieval budget, retrieval modality, and judge choice all move rankings. Concretely, Graphiti's win on PAIM disappears once retrieval budget is controlled (it consumed 2.6M characters of context per query), and sparse-dense hybrid retrieval is the single most significant intervention on PTr, arguing memory should be scored as budgeted, modality-aware context restoration.

### Mechanistic Attention Guidance for Agent Memory Refinement
- **arXiv**: 2607.17621 ([link](https://arxiv.org/abs/2607.17621))
- **Date**: 2026-07-20
- **Category**: Optimization
- **Summary**: Notes that self-evolving memory systems refine memory from textual signals (trajectories, reflections) alone, never checking how retrieved memory is actually used, which yields unreliable error attribution and hallucinated memory edits. Shows retrieval-head attention aggregated over memory segments and decision steps forms a context-utilization matrix exposing memory-use patterns, and builds AGMR on it to make targeted segment-level updates (correct/enhance after failures, simplify after successes, verify by re-execution), improving both task performance and memory efficiency.

### Supra Cognitive Modes: A Routed Architecture for Agent Memory
- **arXiv**: 2607.19096 ([link](https://arxiv.org/abs/2607.19096))
- **Date**: 2026-07-21
- **Category**: Optimization
- **Summary**: Routes each query among distinct retrieval/synthesis payloads — fused lexical-dense lookup, graph or iterative multi-hop handling, and stratified long-form synthesis — over one shared ingest substrate of multi-granularity embeddings, extracted triples, and fact-version metadata, dispatched by a frozen semantic classifier and runtime gates. Reports 84.87% on LoCoMo factoid categories, 61.49% on MemoryAgentBench, and 86.00% on LongMemEval, but explicitly states token ledgers and end-to-end timing are unavailable, so claimed efficiency gains and causal routing effects remain unverified.

### MemTools: A Unified Research Framework for Interoperable Agent Memory
- **arXiv**: 2607.21404 ([link](https://arxiv.org/abs/2607.21404))
- **Date**: 2026-07-23
- **Category**: Optimization
- **Summary**: Addresses architectural fragmentation in agent memory research, where implementations couple memory-lifecycle stages, entangle evaluation logic with specific datasets, and handle heterogeneous memory types poorly. MemTools standardizes the lifecycle via declarative data contracts so components from different systems can be swapped in, separates benchmark datasets from execution protocols for controlled comparison, and provides one runtime interface coordinating symbolic, neural, and multimodal memory — infrastructure for isolating individual memory design variables.

### Ground Truth First: A Longitudinal Evaluation Instrument for Agent Memory, and the Tenure Crossover in Memory-Architecture Rankings
- **arXiv**: 2607.21962 ([link](https://arxiv.org/abs/2607.21962))
- **Date**: 2026-07-24
- **Category**: Optimization
- **Summary**: Inverts benchmark construction — facts with validity intervals and volatility classes are generated first, then rendered into chat/email by an LLM and verified, so questions derive mechanically from the script and ground truth is correct by design (~380 questions, 15 categories, including temporal validity windows, sent-vs-received trust distinctions, and injection probes). The headline result is a tenure crossover: memory-architecture rankings invert as history lengthens, with a budgeted curated-map system leading early but losing 24 points of recall by nine weeks while a provenance-typed graph climbs to 90% (p=0.031), released as the Veracium library.

### Keep It InMind: Benchmarking the Implicit-Association Blind Spot in Agent Memory
- **arXiv**: 2607.24368 ([link](https://arxiv.org/abs/2607.24368))
- **Date**: 2026-07-27
- **Category**: Optimization
- **Summary**: Names the "implicit-association blind spot": retrieval assumes a needed memory resembles the query needing it, which breaks when world knowledge is the bridge (a tree-nut allergy should block a macaron request via almond flour, yet the texts share no retrievable cue). The InMind benchmark (125 expert-verified tasks, ten life domains) uses paired controls to separate never-stored from missing-bridging-knowledge from stored-but-not-surfaced, finding backbones answer 84.0% of indirect queries with the memory in context but six vector/graph/agentic memory systems reach at most 14.4% when it must be retrieved — locating the failure in the query-conditioned interface and framing routing as the open problem.

### MemChain: Learning Interpretable Memory Traces for Memory-Augmented LLM Agents
- **arXiv**: 2607.24097 ([link](https://arxiv.org/abs/2607.24097))
- **Date**: 2026-07-27
- **Category**: Optimization
- **Summary**: Challenges the retrieval-as-evidence paradigm, in which raw retrieved memories are fed straight to the answer model, leaving it to resolve redundancy, conflicts, and weak relevance at substantial context cost. MemChain is a trainable post-retrieval policy that generates a question-conditioned evidence plan, builds an ordered grounded evidence trace organized by semantic role and dependency, then executes explicit memory actions to emit a compact evidence context — trained by supervised trace learning plus Trace-Guided Memory Policy Optimization, reaching state of the art on LoCoMo and LongMemEval-S while substantially shrinking the memory context.

### UniMem: Complementary Episodic-to-Parametric Memory for Boundary-Agnostic Task Streams
- **arXiv**: 2607.26017 ([link](https://arxiv.org/abs/2607.26017))
- **Date**: 2026-07-28
- **Category**: Optimization
- **Summary**: Frames deployment over boundary-agnostic evolving task streams as a stability-plasticity dilemma: retrieval memory absorbs new evidence fast but never internalizes recurring execution patterns and pays inference-time retrieval overhead, while parametric memory is stable and cheap but needs explicit task boundaries and fixed parameter budgets. UniMem uses learnable routing tokens as memory controllers to keep novel or sparse tasks in an episodic buffer while consolidating recurring reliable patterns into expandable parametric memory, growing on demand without deployment task labels or uncontrolled parameter growth (+4.0 EM average across three backbones).

### RSMeM: Knowledge-Enhanced Memory Evolution for Remote Sensing Agents with Systematic Evaluation
- **arXiv**: 2607.24772 ([link](https://arxiv.org/abs/2607.24772))
- **Date**: 2026-06-11 (announced late July 2026)
- **Category**: Optimization
- **Summary**: Addresses the fact that general-purpose LLM agents in remote sensing fail on multi-step tool execution and never consolidate those failures into reusable experience. RSMeM pairs Hierarchical Knowledge Grounding (taxonomy-aware retrieval over a hierarchical domain corpus to guide planning and tool selection) with Failure-Aware Experience Refinement, which distills failure-annotated tool-use traces into reusable constraints for the next round — a high-density consolidation strategy that on EarthBench yields a 6% accuracy gain on DeepSeek-V3.2 for under 1% additional experience tokens.

### IFCMemoryBench: Evaluating Long-Term Memory of LLM-Based Agents in BIM Information Retrieval
- **arXiv**: 2607.26072 ([link](https://arxiv.org/abs/2607.26072))
- **Date**: 2026-07-13 (announced 2026-07-29)
- **Category**: Optimization
- **Summary**: Argues that conversational-recall benchmarks understate the real test of long-term memory: reusing prior-session context while acting over a live, structured, domain-specific environment. IFCMemoryBench seeds missing project context (specifications, client decisions, engineering conventions) across 4,016 prior sessions and then poses probe questions answerable only by combining remembered context with live IFC queries — 143 multi-session tasks over 19 projects, decomposed into ingestion, retrieval, and utilization. The strongest system reaches only 32.4% answer accuracy under realistic ingestion scope, with failures traced to memory that retrieves topically relevant context but stores project knowledge as fragmented facts.

### ACM: Agentic Context Management for Long Horizon Tasks
- **arXiv**: 2607.23809 ([link](https://arxiv.org/abs/2607.23809))
- **Date**: 2026-07-26
- **Category**: Optimization
- **Summary**: Attacks the two failure modes of automatic context compression in long-horizon agents — lossy degradation and rigid trigger heuristics that ignore the agent's shifting analytical needs. ACM instead exposes context management as tools the agent invokes itself, deciding when to compress, offloading the removed span to external memory, and retrieving it on demand so that no information is destroyed; a companion training recipe synthesizes high-quality context-management trajectories, and the result lowers peak token pressure, sustains longer explorations, and improves run-to-run reliability on agentic search and coding.

### MemLens: A Value-Aware Memory Management System with Interactive Analytics for LLM-based Agents
- **arXiv**: 2607.25992 ([link](https://arxiv.org/abs/2607.25992))
- **Date**: 2026-07-28
- **Category**: Optimization
- **Summary**: Observes that current LLM memory systems are utility-agnostic, treating heterogeneous interaction records uniformly so that redundant and low-impact entries accumulate in the repository. MemLens promotes memory records to first-class data objects and provides an end-to-end interactive dashboard over the full lifecycle — Shapley-style valuation of individual memories, value-aware storage, and memory-assisted response — letting users inspect memory value, visualize hierarchical structure, and compare management strategies on response quality, retrieval latency, and token consumption.

### A Graph-Native Bitemporal Memory Store for Conversational AI Agents
- **arXiv**: 2607.26520 ([link](https://arxiv.org/abs/2607.26520))
- **Date**: 2026-07-29
- **Category**: Optimization
- **Summary**: Implements cross-session persistent memory as a Neo4j graph with vector indexing rather than a context-window dump or an external service, storing each memory as an immutable identity node linked to versioned content nodes carrying two clocks — valid time (when the fact held in the world) and transaction time (when the store recorded it) — so retrieval can be replayed at any past point without erasing history, with semantic links maintained at write time via cosine similarity over 1024-dimensional embeddings. On LongMemEval, current-state retrieval reaches 46.7% R@10 overall and 80% on knowledge-update questions while temporal queries lag, and the paper enumerates the design changes needed to close that gap.

### Living-Harness Is an Interactive-Agent Evolver
- **arXiv**: 2607.26598 ([link](https://arxiv.org/abs/2607.26598))
- **Date**: 2026-07-29
- **Category**: Optimization
- **Summary**: Notes that agents recover from failures within an episode yet repeat the same execution errors forever, because post-episode feedback never modifies the persistent harness that governs future runs. Living-Harness converts completed trajectories and evaluator signals into bounded harness updates under a domain-level Evolution-SOP, writing two complementary forms of procedural knowledge — episodic memory recording trigger conditions and recovery actions, plus a state graph of repair edges and transition rules — while tools and base context stay frozen, gaining 10.07 and 9.91 points over baselines across eight interactive environments with the evolved harness state transferable across model backbones.

### Filesystem-Based Memory for LLM Agents: Organization, Evolution, and Sustainability
- **arXiv**: 2607.26637 ([link](https://arxiv.org/abs/2607.26637))
- **Date**: 2026-07-29
- **Category**: Optimization
- **Summary**: Studies the increasingly common deployment pattern of holding long-term agent memory as a directory tree of markdown files, formalizing three roles over a shared memory filesystem: one integrating incoming content, one retrieving with citations, and one supplying task sequences converted into reusable skills. Organized stores roughly halve retrieval cost once the material is large, but agents cannot sustain that organization as content accumulates, and the tooling handed to the agent shapes the resulting structure as much as the backbone model does — so filesystem organization is a design parameter to be tuned, not a free win.

### Metis: Memory Foundation Model
- **arXiv**: 2607.26760 ([link](https://arxiv.org/abs/2607.26760))
- **Date**: 2026-07-29
- **Category**: Optimization
- **Summary**: Proposes moving agent memory inside the backbone instead of bolting on an external module, defining native memory as a persistent, dynamically evolving memory state within the model plus native memory procedures that store and use information through ordinary model computation. Metis is a first prototype: a native memory state compressing historical information, accessed via memory attention, trained with purpose-built datasets and multiple objectives, and at inference the weights stay frozen while memory states are transformed autonomously by the forward pass — claiming architectural, end-to-end-optimization, and efficiency advantages over external memory systems, with checkpoints released.

### Setoka: A Benchmark for Hierarchical User Understanding in Personalized Agents over Heterogeneous Data
- **arXiv**: 2607.27056 ([link](https://arxiv.org/abs/2607.27056))
- **Date**: 2026-07-29
- **Category**: Optimization
- **Summary**: Argues existing memory benchmarks stop at explicit fact retrieval and therefore cannot say whether a personalized agent actually understands its user. Setoka defines four ascending levels — semantic memory, episodic memory, behavior pattern, and personality trait — and uses psychology-grounded principles to synthesize user data and queries at scale while sidestepping privacy constraints; across three backbones and five memory systems over ten synthetic users, performance is strong on semantic memory and degrades sharply on the other three levels, indicating that user understanding demands cross-source integration and abstraction over long-term behavior rather than retrieval.

### MemHarness: Memory Is Reconstructed, Not Replayed
- **arXiv**: 2607.28272 ([link](https://arxiv.org/abs/2607.28272))
- **Date**: 2026-07-30
- **Category**: Optimization
- **Summary**: Identifies verbatim replay as the core defect of memory-augmented agents: retrieved experiences are injected into context regardless of whether they fit the current situation, so the gap between abstract stored experience and concrete decision-time state produces negative transfer. MemHarness has a unified policy model critique and reconstruct each retrieved experience conditioned on the present state, emitting context-grounded guidance before acting, with the reconstructive ability emerging from end-to-end GRPO training rather than hand-written rules. It substantially beats pure RL and static memory-augmented baselines on ALFWorld and WebShop, stays robust out of distribution, and the reconstruction objective doubles as latent training guidance that improves intrinsic reasoning.

### RRM: Experience-Driven Reflective Retrieval Memory for Long-Horizon Multimodal Reasoning
- **arXiv**: 2607.28156 ([link](https://arxiv.org/abs/2607.28156))
- **Date**: 2026-07-30
- **Category**: Optimization
- **Summary**: Points out that multimodal long-term memory agents concentrate on what to store and have no mechanism to diagnose retrieval failures or adapt future search strategy when retrieval repeatedly returns useless evidence. RRM augments an entity-centric multimodal memory graph with a reflective experience memory that distills transferable procedural retrieval knowledge from historical trajectories and converts it into query-level guidance, while answer generation stays conditioned only on factual evidence newly retrieved from the current video; a lifecycle mechanism regulates the experience store by usage frequency, reuse feedback, and temporal decay to curb redundancy and noise. Consistently outperforms prior state of the art on M3-Bench-Robot, M3-Bench-Web, and Video-MME-Long.

### Sigma-Mem: An Online Reliability Memory for LLM-based Multi-Agent Systems
- **arXiv**: 2607.27958 ([link](https://arxiv.org/abs/2607.27958))
- **Date**: 2026-07-30
- **Category**: Optimization
- **Summary**: Notes that agent memory preserves interaction content but never models which peers can be trusted and under what conditions — a gap that bites in multi-agent systems where a central model cannot directly verify plausible or correlated peer responses. Sigma-Mem records per-peer competence evidence and cross-peer relationship evidence as real symmetric states updated from post-decision correctness feedback, with Weyl's inequality bounding the spectral change of each event-level update so online adaptation stays stable without retraining any model. One write-and-read interface then serves residual steering, response-free peer routing, or reliability-weighted voting; across five Qwen-family models it tracks counterfactual reliability shifts, generalizes to unseen peers and task domains, and direct readouts beat both majority voting and the best fixed peer over the full OOD set.

### ChronoMem: Version Control and Semantic Rollback for Large Language Model Agent Memory
- **arXiv**: 2607.27773 ([link](https://arxiv.org/abs/2607.27773))
- **Date**: 2026-07-30
- **Category**: Optimization
- **Summary**: Existing agent memory evolves forward only — accumulating, consolidating, overwriting — with no principled way to inspect, version, or revert, leaving agents brittle under corrections, concept drift, and corruption once later information has already been absorbed. ChronoMem, integrated into Google's open-source Agent Development Kit, commits a whole-memory snapshot at each write, maintains structured version histories, and maps natural-language undo intents onto concrete historical versions through hybrid lexical and semantic retrieval, rank fusion, and reranking. A post-exposure protocol then tests whether the agent can answer and summarize counterfactually as if the later updates never occurred, where ChronoMem substantially beats prompt-only and retrieval-only baselines.

### SKILL-KD: Contrastive Skill Distillation for LLM Agents
- **arXiv**: 2607.28048 ([link](https://arxiv.org/abs/2607.28048))
- **Date**: 2026-07-30
- **Category**: Optimization
- **Summary**: Argues that storing skills as experience summaries or memory entries misfires for weaker student agents — a failed trajectory carries too little evidence of the missing behavior, and the teacher trajectory is too implicit to internalize as reusable guidance. SKILL-KD distills the actionable discrepancy between a student failure and the teacher trajectory on the same task into a textual skill patch, validates it by re-running the student, and refines iteratively; Drift-Aware Skill Consolidation keeps trace-linked edit histories and decides per patch whether to add a rule, delete or modify an existing one, or skip, preventing repeated local updates from degrading the store. Improves frozen student agents over fixed-model adaptation baselines across five benchmarks and two student settings.

### Bridging Inference-Time Scaling and Episodic Memory with Action-Centric Graphs
- **arXiv**: 2607.27415 ([link](https://arxiv.org/abs/2607.27415))
- **Date**: 2026-07-29
- **Category**: Optimization
- **Summary**: Inference-time scaling for language agents is wasteful because each rollout is effectively stateless and redoes work already performed in earlier attempts. GAMER models historical reasoning as a dynamic action-centric graph and decouples this memory from the LLM itself to cut computational overhead, using temporal-difference learning to estimate both positive and negative values for action nodes from past outcomes; at inference the value function guides decisions bidirectionally, proposing beneficial actions and flagging risky ones, for gains of 20.81%/6.17% in success/progress rate over vanilla baselines.

### Retain or Consolidate? Budget-Dependent Operator Selection for Language Agent Memory
- **arXiv**: 2607.17545 ([link](https://arxiv.org/abs/2607.17545))
- **Date**: 2026-07-20 (revised 2026-07-21)
- **Category**: Optimization
- **Summary**: Formalizes the retention-versus-consolidation choice every agent memory system makes implicitly: raw records preserve exact detail but relevant evidence may not fit a tight budget, while compression improves coverage per token at the risk of losing query-critical details, so neither is universally preferable. The paper decomposes each operator's utility (Merge, Abstract, Rewrite) into a coverage effect over evidence retention would omit and a signed replacement effect over evidence that already fits, which explains why the preferred action flips with relative budget pressure, and implements the rule as Offline Abstraction-Safety, a lightweight learner estimating action utilities from pre-generation features with held-out harm calibration. On LongMemEval consolidation gains up to 48% absolute accuracy under tight budgets while retention wins under loose ones, and LoCoMo reproduces the crossover at a smaller budget; cross-note abstraction and merging generally beat local rewriting when compression is required.

### AttriMem: Attribution-Guided Process Feedback for Agent Memory Learning
- **arXiv**: 2607.21106 ([link](https://arxiv.org/abs/2607.21106))
- **Date**: 2026-07-23
- **Category**: Optimization
- **Summary**: A memory-construction policy decides what to extract, store, update, compress, or discard as interactions accumulate, but heuristic methods encode subjective task-specific rules while RL methods see only outcome- or module-level rewards that cannot identify which intermediate memory contents supported the final answer — a fine-grained credit-assignment bottleneck made worse by the absence of ground-truth targets for intermediate decisions. AttriMem supplies the missing process feedback by deriving local rewards from token-level contributions to the final answer and adding them to the global outcome reward, outperforming retrieval-based, heuristic, and RL baselines on long-horizon dialogue QA while generalizing across benchmarks and answer models and stabilizing RL optimization.

### PRO-LONG: Programmatic Memory Enables Long-Horizon Reasoning
- **arXiv**: 2607.20064 ([link](https://arxiv.org/abs/2607.20064))
- **Date**: 2026-07-22 (revised 2026-07-23)
- **Category**: Optimization
- **Summary**: Frames the decisive design choice in long-horizon exploratory agents as what to save from the environment and how to load it back, where preserving more information makes retrieving the relevant detail less tractable. PRO-LONG resolves the tradeoff by keeping a complete structured interaction log and delegating retrieval to coding-agent-style search over that history instead of summarizing it away. On the full ARC-AGI-3 public game set it adds 18.0 percentage points on average over a base coding agent and matches or exceeds specialized harnesses (up to 76.1% pass@1) while using 4.2-5.8x fewer tokens.

### Agentic Context Management: Solving Agent Memory and Cost by Treating Them as Lifecycle and Architecture Problems
- **arXiv**: 2607.21503 ([link](https://arxiv.org/abs/2607.21503))
- **Date**: 2026-07-23
- **Category**: Optimization
- **Summary**: Argues production agents fail on managing what sits in their reasoning context — conversation histories, large prompts, large tool definitions, ballooning tool outputs — rather than on reasoning capability, and that treating this as a storage problem misses the structure. It decomposes context management into five lifecycle activities (deciding what to remember, extracting and structuring, selecting storage, consolidating while preserving provenance, judging current relevance), shows naive accumulation grows token cost quadratically while validated compaction keeps it linear at preserved accuracy, and reports 92% on LongMemEval and 93.2% on LoCoMo for its Maximem Synap reference implementation, while flagging latency, token efficiency, and context-rot resistance as evaluation dimensions current benchmarks underexplore.

### Voice Memory for Agentic Speech Recognition
- **arXiv**: 2607.26410 ([link](https://arxiv.org/abs/2607.26410))
- **Date**: 2026-07-29
- **Category**: Optimization
- **Summary**: An inference-only agent memory scheme that splits an ASR correction agent into a frozen "listener-thinker" corrector, which reads a single per-domain memory file and decides per utterance whether to act or abstain, and an asynchronous score-gated optimizer that revises that file through bounded edits accepted only on strict held-out improvement. Because the two roles are coupled solely through the memory, the learned skill stays auditable, portable across corrector families, and adds zero parameters to the inference path. Restraint is the skill the loop actually discovers: unconstrained generative error correction breaks correct tokens on up to 64% of edits on financial news versus 35% here, and weighted WER drops from 8.36% to 7.52% across ten HyPoradise domains without regressing any dataset below its 1-best baseline.

### Exploratory and Assimilating Reflection: Reflective Recall Cycle for Long-term Memory
- **arXiv**: 2607.17879 ([link](https://arxiv.org/abs/2607.17879))
- **Date**: 2026-07-20
- **Category**: Optimization
- **Summary**: Existing agent memory retrieval lacks adaptability and sample efficiency and struggles to pull the right mixture of memories out of heterogeneous stores. EAR pairs Exploratory Reflection, an iterative search that bootstraps retrieval and harvests useful per-query experiences, with Assimilating Reflection, which replays those experiences from an Experience Buffer to refine a global reranker more efficiently than immediate-reward-only methods. Improves retrieval by up to 17.9% over the baseline retriever on two long-term dialogue benchmarks while staying sample-efficient and robust to noisy feedback.

### RECON: Benchmarking Agent Memory for Compositional Reasoning over Long Contexts
- **arXiv**: 2607.16716 ([link](https://arxiv.org/abs/2607.16716))
- **Date**: 2026-07-18
- **Category**: Optimization
- **Summary**: Prior memory benchmarks test whether agents retrieve scattered facts or notice that a fact changed; RECON evaluates what happens *after* the change — which downstream conclusions are invalidated, which survive through independent support, and how alternative timelines would have unfolded. It spans 24 case files of 50k-100k tokens across criminal, medical, and financial domains over six memory-intensive tasks (multi-hop evidence chains, cascading invalidation, source-conflict resolution, counterfactuals, temporal constraints, temporal fact retrieval). Even the strongest non-Oracle system reaches only 22.4% accuracy, with retrieval and reasoning each surfacing as separate bottlenecks.

### From Memory to Skills: Evidence-Grounded Co-Evolution Governance for Long-Horizon LLM Agents
- **arXiv**: 2607.16621 ([link](https://arxiv.org/abs/2607.16621))
- **Date**: 2026-07-18
- **Category**: Optimization
- **Summary**: MSCE is a training-free framework that converts accumulated agent experience into three coupled stores — grounded step traces, reusable procedural policies, and declarative environmental cognition — and crystallizes only policies with positive expected gain into callable skills, each retaining its evidence links, applicability constraints, and reliability estimates. Reflection-weighted value backfilling propagates sparse terminal feedback through dense local self-reflections to produce calibrated trace values, addressing the credit-assignment problem that makes naive experience accumulation unreliable. Reports substantial gains over baselines on EvoAgentBench and LoCoMo with notable cross-domain transfer and continual-learning behavior.

### AgentBrew: Lifelong Knowledge Brewing from Strong Teachers to Weak LLM Agents
- **arXiv**: 2607.16851 ([link](https://arxiv.org/abs/2607.16851))
- **Date**: 2026-07-18
- **Category**: Optimization
- **Summary**: Targets the deployment reality that a compact student model serves at test time even when a stronger teacher was available during training, and distills the teacher's interactive experience into a persistent external memory instead of weights — requiring no weight updates, expert demonstrations, ground-truth labels, or test-time teacher access. A failure-triggered teacher-Ralph loop turns student failures into environment-validated memory notes to work around sparse binary feedback, while student-aware synthesis calibrates teacher knowledge to the weak executor's operational granularity so the stored guidance is actually executable. Evaluated across coding, math, and tool-use tasks with ablations.

### OpsMem: Dual-Memory Reasoning with Cross-Memory Resonance for Failure Diagnosis
- **arXiv**: 2607.11357 ([link](https://arxiv.org/abs/2607.11357))
- **Date**: 2026-07-13
- **Category**: Optimization
- **Summary**: Existing LLM diagnosis methods improve on agentic reasoning or knowledge augmentation but lack a mechanism to coordinate the evolving diagnostic state with prior operational experience during iterative investigation. OpsMem uses cross-memory resonance to activate only state-relevant long-term memory, conditions multi-agent diagnosis jointly on short-term and activated long-term memory, and consolidates reusable experience from solved incidents back into the long-term store. On a real-world Huawei microservice failure dataset it improves Match and Relevant by up to 46.88% and 18.39% over the strongest baseline.

### AgenticSTS: A Bounded-Memory Testbed for Long-Horizon LLM Agents
- **arXiv**: 2607.02255 ([link](https://arxiv.org/abs/2607.02255))
- **Date**: 2026-07-02
- **Category**: Optimization
- **Summary**: Proposes a bounded-memory contract in which every decision is made from a fresh user message assembled by typed retrieval, with no raw cross-decision transcript appended, so prompt size stays constant regardless of task duration and individual memory components can be ablated in isolation. Instantiated on Slay the Spire 2, which demands hundreds of sequential choices, the harness wins 6 of 10 games with strategic skills enabled versus 3 without. Releases 298 documented trajectories, frozen memory states, prompt records, and analysis tooling for reproducible study of how memory architecture drives long-horizon performance.

### MemSyco-Bench: Benchmarking Sycophancy in Agent Memory
- **arXiv**: 2607.01071 ([link](https://arxiv.org/abs/2607.01071))
- **Date**: 2026-07-01 (revised 2026-07-02)
- **Category**: Optimization
- **Summary**: Retrieved memory is not uniformly beneficial — it induces sycophancy, pushing agents to over-align with the user at the cost of factual accuracy and objective reasoning, a failure mode existing benchmarks miss because they only check whether memories were stored, retrieved, or updated correctly. MemSyco-Bench instead measures *when* memory should influence a decision and *how* valid memory should be used, across five tasks: rejecting memory as factual evidence, respecting its applicable scope, resolving memory-versus-evidence conflicts, tracking memory updates, and using valid memory for personalization.

### SF-AMS: Strategic Forgetting for Structured Memory in LLM Agent
- **arXiv**: 2607.22562 ([link](https://arxiv.org/abs/2607.22562))
- **Date**: 2026-05-29
- **Category**: Optimization
- **Summary**: Replaces static retrieval and heuristic time decay with a utility-driven survival mechanism that models each memory unit's long-term importance from usage redundancy and temporal signals, inducing a hierarchical structure that prioritizes stable entity-consistent information and filters noise. Composite Importance Scoring adds entity-level signals to semantic ones for retrieval robustness. On LoCoMo and LongMemEval-s it beats LightMem, MemO, and A-Mem, with the largest gain on multi-hop reasoning (+9.65 F1 under Qwen2.5-7B), then temporal reasoning (+6.91 F1) and open-domain tasks (+6.53 F1).

### AgentKVShift: Efficient KV Cache Reuse for Agentic Memory Systems
- **arXiv**: 2607.21604 ([link](https://arxiv.org/abs/2607.21604))
- **Date**: 2026-05-15
- **Category**: Optimization
- **Summary**: Every retrieval in a memory-augmented agent re-encodes structured memory units (summaries, keywords, tags) into KV states, and that prefill dominates inference cost; existing training-free KV reuse methods were built for RAG-style raw passages and degrade on curated agentic memory. AgentKVShift observes that the per-memory KV reuse residual decomposes into a shared memory-level offset plus small token-wise fluctuations, estimates that offset from a small probe set, and corrects *every* reused token rather than leaving un-recomputed tokens stale. Across four models (3B-32B) and two long-horizon agentic memory benchmarks it nears full-recompute quality while refreshing only 10-30% of the cache (up to 5x less recompute than baselines need), giving 2-3.5x prefill speedup on a single A100 and composing with KV quantization.

### Accurate and Efficient Long-Term Memory for LLM Agents
- **arXiv**: 2607.16211 ([link](https://arxiv.org/abs/2607.16211))
- **Date**: 2026-05-15
- **Category**: Optimization
- **Summary**: Attacks two coupled limitations of persistent agent memory — flat unstructured storage that loses the relational context needed for multi-hop and temporal reasoning, and reliance on expensive LLM-based classification that blocks latency-sensitive deployment — while noting such systems silently accumulate contradictions without validation. MOSAIC combines entity-typed graph storage over events, personas, and relationships; hash-accelerated dual-path retrieval that swaps LLM classification for locality-sensitive hashing; and active save-time conflict detection against existing graph neighbors that triggers updates or deletions. Reaches 89.35% on LoCoMo (+27.21 pp over the best baseline), best HaluMem extraction and QA scores, and detects 66% of injected factual conflicts versus 14% for the best baseline at 0.58 s average search latency.

### Supersede: Diagnosing and Training the Memory-Update Gap in LLM Agents
- **arXiv**: 2606.27472 ([link](https://arxiv.org/abs/2606.27472))
- **Date**: 2026-06-25
- **Category**: Optimization
- **Summary**: Isolates memory *maintenance* — using current fact values while discarding superseded ones as users relocate, prices shift, and plans change — as a distinct failure mode separate from comprehension. On LongMemEval's knowledge-update subset, replacing full context with bounded self-maintained memory drops gpt-5.4 from 92% to 77%, a gap that persists across model scales and is not recovered by proportionally expanding memory as conversation length grows 24x. Supersede is an open RL environment (verifiers/prime-rl) rewarding use of current values and penalizing outdated ones; GRPO fine-tuning of Qwen2.5-3B nearly doubles held-out performance (9.0% to 16.7%), showing the gap is trainable rather than merely measurable.

### Organize then Retrieve: Hierarchical Memory Navigation for Efficient Agents
- **arXiv**: 2606.11680 ([link](https://arxiv.org/abs/2606.11680))
- **Date**: 2026-06-10
- **Category**: Optimization
- **Summary**: Existing working-memory mechanisms rely on lossy compression or similarity-based retrieval and miss the temporal structure and causal dependencies multi-step agentic tasks need. HORMA organizes experience into a file-system-like hierarchy linking summarized entities to their raw trajectories, splitting working memory into structured construction — which iteratively refines the structure by distinguishing failures caused by missing information from those caused by misleading or overloaded context — and navigation-based retrieval by a lightweight RL-trained agent that traverses the hierarchy to select minimal sufficient context, cutting latency on the critical path. Across ALFWorld, LoCoMo, and LongMemEval it improves task performance under constrained context budgets while using at most 22.17% of baseline tokens on long conversations.

### Rethinking How to Remember: Beyond Atomic Facts in Lifelong LLM Agent Memory
- **arXiv**: 2605.19952 ([link](https://arxiv.org/abs/2605.19952))
- **Date**: 2026-05-19
- **Category**: Optimization
- **Summary**: The dominant extracted-fact paradigm compresses raw dialogue into atomic facts via handcrafted static prompts, discarding fine-grained detail, failing at deep reasoning over scattered isolated facts, and unable to hold extraction granularity constant across dialogue styles. TriMem keeps three coexisting granularities at once — raw dialogue segments anchored by source identifiers for storage fidelity, atomic facts for efficient retrieval, and synthesized profiles aggregating dispersed facts for deep reasoning — and applies TextGrad-based prompt optimization to refine extraction and profiling prompts from response-quality feedback, achieving lifelong evolution with no parameter updates. Consistently beats strong memory baselines on LoCoMo and PerLTQA across multiple backbones.

### Zero-Mem: Zero-Token Memory Operations for LLM Agents
- **arXiv**: 2607.29377 ([link](https://arxiv.org/abs/2607.29377))
- **Date**: 2026-07-31
- **Category**: Optimization
- **Summary**: Asks whether structured memory access needs generation at all: in Zero-Mem no step outside final question answering invokes an LLM or consumes LLM tokens (encoder compute accounted separately), so the recurring token and latency cost of generating intermediate records and mediating their retrieval disappears — and, because original interaction traces stay the source of record, so does the detail loss from omission and merging. Traces are organized in two complementary views, an entity-context graph for cross-interaction connections and a temporal hierarchy for conversational locality and session state, weighed per query and traversed structurally, with deterministic calibration discarding conflicting evidence. Competitive on long-memory and long-context QA benchmarks while cutting memory-operation time cost 57.6% versus the fastest baseline at equal reader and context budget.

### Beyond Retrieval: Analytic Memory for Multimodal Agents
- **arXiv**: 2607.29440 ([link](https://arxiv.org/abs/2607.29440))
- **Date**: 2026-07-31
- **Category**: Optimization
- **Summary**: Long-term multimodal memory is treated almost entirely as retrieval — summaries and indexes returning query-relevant records at various granularities — which cannot answer queries that require *computing* over observations accumulated across interactions. Formulates *analytic memory* as the complementary abstraction, organizing recurring multimodal observations into queryable structures supporting filtering, aggregation, ranking, and temporal comparison, and presents AdaMM, which needs no application-defined schema: it extracts provenance-linked attribute-value observations from dialogue, images, and contextual metadata, discovers recurring field structures, and materializes them, then routes each decomposed query operation to retrieval or analytic tools via a memory-aware planner. Improves by up to 11.3% and 7.3% on the MemEye and MemGallery long-term multimodal memory benchmarks.

### TransMem: Transforming Hidden States into Memory for Large Language Models
- **arXiv**: 2607.29032 ([link](https://arxiv.org/abs/2607.29032))
- **Date**: 2026-07-31
- **Category**: Optimization
- **Summary**: Useful information already encoded in previously computed representations goes unused when an agent reasons over a long interaction history, so TransMem adds a lightweight inference-time parametric memory module that turns *sparse* historical hidden states from a frozen backbone into reusable memory representations, applied to current hidden states through a gating network without re-encoding the preceding context. Evidence-conditioned self-distillation trains transferable memory utilization rather than task knowledge, matching a memory-augmented student over full context to an evidence-only teacher on the same frozen backbone. Gains of 11.58-29.25 F1 on LoCoMo and 10.20-13.03 F1 on HotpotQA, and MemoryAgentBench average accuracy from 29.54% to 40.00%, establishing sparse hidden states as an efficient memory substrate.

### HAM-VLN: Harnessing Hierarchical Agentic Memory for Zero-Shot Vision-and-Language Navigation
- **arXiv**: 2607.29600 ([link](https://arxiv.org/abs/2607.29600))
- **Date**: 2026-07-31
- **Category**: Optimization
- **Summary**: Training-free VLN agents that query a multimodal LLM per step hit a growing memory and reasoning bottleneck as image streams or dense maps accumulate over a long horizon. HAM-VLN makes the memory decision-coupled and agent-authored: within the same model call that selects the next action, the agent also writes semantic and reflective records (room type, objects, navigation progress, failure notes) into a persistent depth-grounded world graph, so memory maintenance costs no extra LLM calls. Recent waypoints stay verbatim in a bounded window while older history re-enters only via retrieval scored on relevance, recency, and salience plus one-hop topological expansion — cutting context length by more than 65% while improving navigation (61.0% SR on VLN-CE R2R, 52.7% on RxR, 79.7% on HM3D-v2 ObjectNav, no training).

### Know It, Act on It: Investigating Memory Utilization in LLM Personalization
- **arXiv**: 2607.29433 ([link](https://arxiv.org/abs/2607.29433))
- **Date**: 2026-07-31
- **Category**: Optimization
- **Summary**: Separates two failure modes that memory benchmarks conflate — an agent not remembering a user preference versus remembering it but not acting on it — using a decoupled paradigm that administers paired *Know* and *Act* tests on the same preference. Across 16 systems, five memory architectures, and 1,000 preferences embedded at three expression strengths, agents frequently pass the recall test yet fail to reflect the same preference in the paired behavioral scenario; memory architectures shrink the gap but utilization stays weakest for health and therapy preferences, where failing to act carries the highest stakes. Implies retrieval-quality metrics overstate what agent memory actually delivers downstream.

### LiveMem: Maintaining Memory State Continuity in Long-Running LLM Inference
- **arXiv**: 2608.02515 ([link](https://arxiv.org/abs/2608.02515))
- **Date**: 2026-08-03
- **Category**: Optimization
- **Summary**: Formulates *state continuity under context turnover* as the capability missing from context retention, summarization, and retrieval: carrying computation forward through a fixed-capacity memory state whose lifetime is independent of the active context. LiveMem augments a pretrained full-attention LLM with such an intrinsic memory state covering the whole lifecycle while the main attention path keeps only a bounded KV window, combining context turnover with state maintenance, memory-oriented post-training, and state-aware serving so the state stays load-bearing after its originating tokens are released. On LongMemEval it answers questions from the memory state alone after the supporting evidence has left the context, with evidence-distance analysis confirming information persists beyond the active window.

### RoMeRL: Balancing Feedback Coverage and the Memory-Reward Trap in Self-Evolving Agent Memory via Reduced-Order Utility States
- **arXiv**: 2608.02508 ([link](https://arxiv.org/abs/2608.02508))
- **Date**: 2026-08-03
- **Category**: Optimization
- **Summary**: Learning-based memory for self-evolving agents suffers two coupled problems: trajectory-indexed utilities grow with interaction history so limited feedback disperses over an expanding state space, and trajectory-level rewards assigned jointly to co-retrieved memories give irrelevant experiences misleading utility updates (the memory-reward trap). RoMeRL replaces the growing utility space with a fixed-dimensional per-task memory state factorized by outcome polarity and memory dynamics, admitting new experience through a bounded set of semantic coordinates whose contents are updated or replaced, with theory on increased per-coordinate feedback and steady-state occupancy of erroneous coordinates. On ALFWorld and LifelongAgentBench it cuts the Cold-Q ratio 80.0%, raises feedback density ~6x, shrinks maintained memory 84.4%, and reduces LLM calls 21.1% while improving task performance.

### MemArbiter: Decision-Time Memory Arbitration for Long-Horizon LLM Agents
- **arXiv**: 2608.02113 ([link](https://arxiv.org/abs/2608.02113))
- **Date**: 2026-08-03
- **Category**: Optimization
- **Summary**: Names the *Memory-Action Gap*, a post-access failure where action-relevant information is successfully retrieved yet still fails to guide the current decision because it is poorly formed, organized, prioritized, or presented — a dimension orthogonal to the accessibility that most memory systems optimize. MemArbiter decomposes interaction histories into atomic items, sorts them into five functional Memory Banks, and controls salience dynamically via bank-level demand, item-level relevance, focal-ambient representations, and a temporal presentation gate. Under unified per-step token budgets on ALFWorld with an open-weight action model it reaches 82.8% and 92.5% success at 500- and 750-token budgets (+20.9 and +25.4 points over the strongest baseline) while improving post-failure recovery and reducing repeated failed actions.

### MemSIF: From Structured Interactions to Dual-Track Fact Memory for LLM Agents
- **arXiv**: 2608.01742 ([link](https://arxiv.org/abs/2608.01742))
- **Date**: 2026-08-03
- **Category**: Optimization
- **Summary**: Traces recurring long-term memory failures to two misalignments: Temporal-Structural Misalignment (temporal proximity does not track topical or event relatedness) and Delayed Utility Manifestation (write-time salience does not predict future query utility). MemSIF answers the first with Structured Interaction Memory — Topical Segments preserving local coherence plus Event Trajectories maintaining cross-time continuity — and the second with Dual-Track Fact Memory, where CoreFact consolidates stable schema-guided information at write time while ActiveFact forms facts on demand and only promotes those backed by multiple historical sources and recurring query demand. Highest Total ACC in all settings on LoCoMo and LongMemEval-S across five backbones, beating the strongest baseline by 2.29-8.79% and 2.87-6.15%.

### CoEvo-Mem: Co-Evolving Retrieval Policy and Memory Bank for LLM Agents
- **arXiv**: 2608.01739 ([link](https://arxiv.org/abs/2608.01739))
- **Date**: 2026-08-03
- **Category**: Optimization
- **Summary**: Prior work optimizes either memory access (query refinement, adaptive retrieval policies) or memory evolution (structural update), missing the feedback loop where retrieval decides which memories receive usage signals while the updated memory bank reshapes future retrieval. CoEvo-Mem closes the loop: a frozen LLM emits route-specific query rewrites and a routing prior corrected online by a lightweight residual router, and the retrieved context becomes the coupling interface — task outcomes credit routing decisions while trajectory-conditioned feedback updates memory values and graph relations. Alternating router and memory-bank updates tame the coupling-induced non-stationarity, giving state-of-the-art results across seven benchmarks.

### PGMem: Tightly Coupled Persona-Memory Graph for Lifelong Personalized Agents
- **arXiv**: 2608.01708 ([link](https://arxiv.org/abs/2608.01708))
- **Date**: 2026-08-03
- **Category**: Optimization
- **Summary**: Existing memory systems organize past events well but keep personas as flat profiles detached from the events that justify them, producing a memory-persona validity gap and a persona-aware retrieval gap as user preferences evolve. PGMem is a heterogeneous persona-memory graph linking event and persona nodes through typed provenance and evidence edges so each persona signal stays traceable to the events supporting or revising it, with retrieval expanding from query-relevant seeds and ranking signals by evidential validity. Outperforms summary-based, persona-aware, graph-structured, and agentic memory baselines on three benchmarks with small-LM backbones, with gains that grow as context grows.

### When Memory Updates but Behavior Does Not: Repairing Implicit Stale Dependencies in Personalized Agent Responses
- **arXiv**: 2608.01619 ([link](https://arxiv.org/abs/2608.01619))
- **Date**: 2026-08-03
- **Category**: Optimization
- **Summary**: Targets STALE's implicit policy adaptation gap, where a memory-augmented agent knows a stored user state is outdated yet still plans around the old value, and identifies draft-anchored verification as a structural cause — it checks what a response *says*, but in open-ended responses the stale dependency is unsaid. StateAuditor audits in the opposite direction, from stored state to draft: an LLM proposes candidate old-to-new transitions from timestamped evidence while deterministic code pins each quotation to one entry and confirms the new evidence really is newer, so only provenance- and chronology-verified transitions trigger repair. Strict single-query VTA rises to .736 from .686 (+5.0 points, 95% CI [+2.9, +7.2]) on STALE's 400-scenario 50-session protocol, reproduced by the benchmark's own third-family judge, with a matched-control ablation attributing the gain to the transition machinery rather than added context or calls.

### FedWorld: Scope-Aware Federation of Agent World Models
- **arXiv**: 2608.01561 ([link](https://arxiv.org/abs/2608.01561))
- **Date**: 2026-08-03
- **Category**: Optimization
- **Summary**: Agent memory-sharing schemes pool trajectories, memories, or rules without checking whether they remain valid for each recipient, so a rule supported by most clients can overwrite correct knowledge held by a minority client whose policy, environment, or exception conditions differ. FedWorld exchanges structured abstract transition rules instead: clients normalize private transitions into rules, the server aligns related rules to collect supporting and contradicting evidence across clients, and that evidence classifies each rule as shared, cluster-specific, private, or unresolved, with target clients accepting federated updates only for uncovered cases of compatible inferred scope and ambiguous rules withheld. On tau-bench and ALFWorld it reduces negative transfer under conflicting dynamics while retaining useful cross-client transfer, giving fewer state regressions, repeated actions, and excess steps.

### V-Mem: Modality-Routed Retrieval for Long-Term Multimodal Agentic Memory
- **arXiv**: 2608.01543 ([link](https://arxiv.org/abs/2608.01543))
- **Date**: 2026-08-02
- **Category**: Optimization
- **Summary**: Blames multimodal memory failure on the similarity-search assumption that a query lies near the evidence answering it, broken by two gaps: the modality gap (a query sits closer to same-modality content even in a trained joint embedding space) and the similarity-relevance gap (the most similar content is not the answering evidence, worst when a query carries both text and image). V-Mem routes retrieval by the modality of the query and of the target evidence, both inferred from the query alone, organizing conversation into rounds and returning target-modality content from the matched round so no cross-modality comparison is needed, and searching with an LLM-generated anchor — a hypothetical caption, or query text plus keywords extracted from the query image — that sits closer to the evidence than the query. Scores 0.82 LLM-judge on Mem-Gallery versus 0.56 for the runner-up (0.87 on image-carrying questions, no baseline above 0.47) and 0.69 versus 0.58 on LoCoMo.

### Long-Horizon Embodied Decision-Making via Multimodal Memory Compression
- **arXiv**: 2608.01456 ([link](https://arxiv.org/abs/2608.01456))
- **Date**: 2026-08-02
- **Category**: Optimization
- **Summary**: Introduces DunphyBench for long-horizon human-centered embodied decision-making, where an agent navigates multiple housing environments and must accumulate evidence, infer implicit user preferences, and compare candidates under partial observation rather than execute a procedural plan. Diagnosis of state-of-the-art VLM-driven agents identifies memory management as a bottleneck — raw multimodal history injects noise that degrades decision quality — motivating MeMento, a preference-conditioned multimodal memory compressor that distills decision-relevant history into a fixed set of memory tokens. Improves accuracy by 7.18% while reducing memory usage 85.38% versus the strongest baseline.

### Stop When Memory Suffices: Evidence-Conditioned Progressive Execution for LLM Agents
- **arXiv**: 2608.01285 ([link](https://arxiv.org/abs/2608.01285))
- **Date**: 2026-08-02
- **Category**: Optimization
- **Summary**: Frames the standing trade-off in long-term memory as compress-and-structure (low online cost, may drop temporal, causal, or cross-step dependencies) versus deep research over broader trajectories (better coverage, substantial latency and inference cost). Router-Mem runs a shared low-cost retrieval prefix, then a lightweight sufficiency router — trained with evidence-level supervision and rationale-conditioned representation distillation — makes a single-token call at inference time on whether the context supports early termination, expanding memory blocks for deeper analysis and aggregation only when evidence is insufficient. Scores 55.17% and 38.77% on AMA-Bench and BEAM while cutting average inference time 27.3% and 25.5% against full memory execution.

### Learning What to Remember and What to Internalize in LLM Self-Evolution via Adaptive Memory-Parameter Coordination
- **arXiv**: 2608.01234 ([link](https://arxiv.org/abs/2608.01234))
- **Date**: 2026-08-02
- **Category**: Optimization
- **Summary**: Sets harness-based self-evolution (externalizing feedback into editable memories or skills for fast adaptation) against parameter-based self-evolution (internalizing experience into weights for deeper capability), arguing either alone forces a flexibility-versus-performance trade-off as tool interfaces, APIs, and requirements drift post-deployment. COVE coordinates both channels through task-aware routing, stage-aware scheduling, and knowledge optimization, treating self-evolution as matching task and knowledge type to the right learning mechanism rather than indiscriminately accumulating experience. Outperforms single-channel strategies across multiple task categories under changing environments.

### PATH-Bench: Path-Dependent Evaluation of Lifelong Agents
- **arXiv**: 2608.01149 ([link](https://arxiv.org/abs/2608.01149))
- **Date**: 2026-08-02
- **Category**: Optimization
- **Summary**: Existing benchmarks rarely account for how the *path* of accumulated experience shapes what a lifelong agent transfers and retains, even though such agents adapt through external learning states holding retrievable memories and reusable skills. PATH-Bench gauges directed task relationships via multi-model in-context learning and builds task sequences with controlled histories; across eight agents on code generation and tool use, experience utility depends on both representation and task structure, and later experience can reshape gains acquired earlier in the path. The proposed Selective Experience Use regulates how accumulated experience influences new tasks, admitting beneficial items while filtering interference, reducing forgetting and improving forward transfer.

### TrajWiki: Source-Grounded Memory Trajectories for Long-Horizon Dialogue Agents
- **arXiv**: 2608.00967 ([link](https://arxiv.org/abs/2608.00967))
- **Date**: 2026-08-02
- **Category**: Optimization
- **Summary**: Memory stored as isolated records or overwritable states loses how information originated, evolved, conflicted, or became obsolete, so TrajWiki represents each memory as a source-grounded evolution trajectory built from immutable episodic snapshots plus claim-level ADD, REVISE, and DEPRECATE operations. To curb the fragmentation and retrieval cost this implies, a persistent Memory Wiki layer incrementally compiles dialogue history into interlinked wiki pages over salient entities, events, quantities, topics, and conflicts, and queries route hierarchically from pages to trajectories to snapshots and source messages. Improves long-horizon dialogue on LoCoMo and MedMT across open- and closed-source backbones while making memory evolution and retrieval failures diagnosable.

### PMMC: Prospective Multimodal Memory Compilation for Long-Term LVLM Agents
- **arXiv**: 2608.00962 ([link](https://arxiv.org/abs/2608.00962))
- **Date**: 2026-08-02
- **Category**: Optimization
- **Summary**: Shifts part of memory reasoning from query time to consolidation time for LVLM agents, whose memories otherwise reduce visual experience to text summaries or lean on static retrieve-then-reason pipelines that are slow at query time and brittle for image-text binding, temporal updates, and visual detail. A Questioner predicts future question candidates, a Planner compiles question-conditioned multimodal memory programs, and a Doubter verifies that the planned evidence path can actually support the predicted answer, with verified question-program pairs forming a structured question bank for cheap query-time routing and evidence retrieval. Improves answer quality and visual evidence recall on multimodal long-term memory benchmarks while reducing query-time token and latency cost.

### CrystalMem: Elastic Memory for Self-Evolving LLM Agents via Knowledge Crystallization
- **arXiv**: 2608.00303 ([link](https://arxiv.org/abs/2608.00303))
- **Date**: 2026-07-31
- **Category**: Optimization
- **Summary**: Memory is usually provisioned as if its byte budget only grows, but cloud quotas move with load and cost — and capability does not follow the budget back up: after a squeeze-and-recover cycle the agent settles below its pre-squeeze level, a *memory hysteresis* the paper attributes to deletion and one-way compression discarding the material needed for rebuilding, with a proof that any keep-or-drop policy carries a residual-deficit floor. CrystalMem is an elastic sidecar demoting entries across four fidelity states under a crystallization-energy schedule, ordering demotions by advantage-weighted influence with dependency coupling and recovering capability through verified recrystallization under explicit compute and byte caps. Across seven environments, seventeen methods, and six backbones — including multi-tenant serving and a physical edge-cloud deployment — it achieves the highest restored capability everywhere, matching the strongest budgeted baseline at full provision from a 50% byte budget and leading by +4.6 pp at equal budgets.

### Shared Organizational Memory for Enterprise Coding Agents: System Design and Deployment Snapshot
- **arXiv**: 2608.00122 ([link](https://arxiv.org/abs/2608.00122))
- **Date**: 2026-07-31
- **Category**: Optimization
- **Summary**: Reports a production deployment where capture becomes a platform-level part of coding work rather than something agents must recognize and record explicitly, addressing enterprise knowledge that sits outside public training data and formal docs (internal DSLs, proprietary platforms, local conventions, recent fixes, tacit workflows) and is otherwise rediscovered repeatedly. The system collects task-adjacent experience with contributor approval, curates it into reusable question-answer memories, gates obvious security and privacy risks at ingestion, and retrieves memories for later agents. A short paper describing the deployed lifecycle and an operational snapshot; effects on retrieval and coding tasks remain under evaluation.

### Memory Reward Inflation in Self-Improving LLM Agents
- **arXiv**: 2608.00017 ([link](https://arxiv.org/abs/2608.00017))
- **Date**: 2026-06-29
- **Category**: Optimization
- **Summary**: Views weight-free self-improvement through a reward lens — each stored episode's score is a proxy reward for an implicit non-parametric policy, and each retrieval is a policy-improvement step whose reliability depends on how that score was produced — then shows that with no ground truth at deployment the LLM-assessed score creates an *Echo Gap*: incorrect episodes get inflated rewards, so the agent preferentially reuses the mistakes it is most confident in, and the error compounds through memory instead of averaging out because a confirming judge's errors stay correlated with the original self-grading bias. Formalizes the Error-Independence Assumption as a necessary condition for correcting inflation, with a closed-form recoverable payoff, and shows inflation compounds under plain similarity retrieval as well as score-ranked retrieval. The answer-free de-inflation algorithm LUCID raises BIRD text-to-SQL execution accuracy to 56.9% against 54.0% for a Memento-style self-graded agent and 52.4% memory-less.

### AgentMemBench: A Systematic Benchmark for Evaluating Long-Term Memory Management Strategies in Conversational AI Agents
- **arXiv**: 2608.00009 ([link](https://arxiv.org/abs/2608.00009))
- **Date**: 2026-06-16
- **Category**: Optimization
- **Summary**: Compares five memory management strategies — in-context windowing, external key-value store, graph-based episodic memory, compression-based summarization, and web-augmented memory — under identical conditions on LoCoMo, MultiDoc2Dial, and MSC, scoring Recall@k, MRR, nDCG@k, Answer F1, LLM-judge faithfulness, memory footprint, and latency over 491 annotated question turns with deterministic decoding. The external KV store dominates every quality axis (macro Recall@5 0.792) and long-range recall is decisive: on LoCoMo, where the gold turn sits many sessions back, windowing, web-augmented memory, graph memory, and summarization retrieve almost nothing (Recall@5 <= 0.005) while EKV reaches 0.573 — but at ~5,100 versus ~300 tokens of footprint, an explicit accuracy-efficiency trade-off. Also runs MemGPT/Letta and HippoRAG through the same harness and releases all artifacts.

### Reproducing LightMem: Naive RAG Is Just as Good for Memory Management
- **arXiv**: 2607.29104 ([link](https://arxiv.org/abs/2607.29104))
- **Date**: 2026-07-31
- **Category**: Optimization
- **Summary**: Reproduces LightMem, a lightweight memory-management method reporting strong effectiveness at low construction cost, and tests the two things its original evaluation left open: sensitivity to retriever choice and whether memory construction discards answer-relevant information. The main configuration trend replicates, but retriever choice dominates — swapping only the retriever over a fixed LightMem store moves answer accuracy from 58.1% to 75.5% — and Naive RAG over raw user turns generally wins at matched retrieval depths, with LightMem ahead mainly under tight answering-token budgets; oracle evaluation confirms construction removes some answer-relevant information. Positions constructed memory as a context-efficiency trade-off rather than a general improvement over raw-turn retrieval, a useful negative result for the compression-oriented literature.

### LeanMem: Simple and Efficient Long-Term Memory for LLM Agents
- **arXiv**: 2608.03463 ([link](https://arxiv.org/abs/2608.03463))
- **Date**: 2026-08-04
- **Category**: Optimization
- **Summary**: Argues the standard failure of memory systems is running heterogeneous dialogue content through one uniform summarize-and-retrieve pipeline, which either burns tokens or irreversibly destroys fine-grained evidence — content should instead be routed by its compressibility, temporal dynamics, and fidelity requirements. LeanMem filters low-value content, then stores what remains as compact profile memory, temporally structured event memory, or source-grounded record memory, and during maintenance only updates the dynamically evolving event memories rather than reconsolidating stable profiles and immutable records; at inference it picks memory types and allocates retrieval budget per query. On LoCoMo and LongMemEval-S with GPT-4.1-mini and Qwen3-8B it beats the strongest memory baseline in every setting by up to 15.1 points, at the lowest or near-lowest construction cost, inference tokens, and latency.

### TARL: Transaction-Aware Reliable Ledgers for Executable Memory Management in Long-Term Agents
- **arXiv**: 2608.03699 ([link](https://arxiv.org/abs/2608.03699))
- **Date**: 2026-08-04
- **Category**: Optimization
- **Summary**: Most memory systems collapse updating into a binary Write/Hold decision, which cannot separate adding new information, ignoring it, revising an outdated belief, rejecting it as unreliable, or deferring it for verification — choices that share a label but leave fundamentally different memory states, and a single update error then distorts retrieval and reasoning indefinitely. TARL maps each statement to one of five executable actions, identifying the affected memory, resolving its temporal scope, comparing source reliability, and updating accepted, pending, and rejected ledgers; it is trained by comparing the memory states alternative operations would produce. Introduces TARL-Mem with fine-grained action labels and next-state targets, and across in-domain, cross-source, temporal, counterfactual, and sequential evaluations improves action prediction and state recovery while reducing memory pollution, preserving conflicting evidence, and limiting cumulative corruption.

### Verifiable Memory: Learning Unified Memory Management with Local and Global Verifiers for Large Language Model Agents
- **arXiv**: 2608.03137 ([link](https://arxiv.org/abs/2608.03137))
- **Date**: 2026-08-04
- **Category**: Optimization
- **Summary**: VerMem places long-term memory, the bounded active context, and episodic history under one learned policy exposing seven atomic operations — add, revise, soft-delete, retrieve, filter, summarize, and restore episodic fragments — rather than treating retention, context control, and evidence recovery as separate mechanisms. Training combines supervised fine-tuning with three-stage reinforcement learning under a local verifier scoring individual memory transitions and a global verifier scoring evidence coherence; both are training-time only, so inference carries no verifier cost. Consistently outperforms comparable memory baselines across five benchmarks and two LLM backbones, with the gap widening under tight token budgets.

### PAST-Bench: Benchmarking the Foundations of Recursive Self-Improvement in Personal Agents
- **arXiv**: 2608.04003 ([link](https://arxiv.org/abs/2608.04003))
- **Date**: 2026-08-04
- **Category**: Optimization
- **Summary**: Separates merely *retaining* experience from actually *improving* through it, evaluating personal agents over ordered task sequences across 26 scenarios and 204 episodes spanning memory, procedural reuse, information gathering, and update. Covers seven base models and four agent frameworks and finds improvement is real but uneven across those capabilities, with Hermes+ — a modified framework the authors build — raising gains from prior experience while remaining variable by model and task type. Useful as a measurement counterpart to the long-horizon memory-management systems tracked here, since it isolates which capability actually carries cross-session transfer.

### MemArena: An Ego-Centric Benchmark for On-Device Agentic Personal Memory Assistants at Scale
- **arXiv**: 2608.02613 ([link](https://arxiv.org/abs/2608.02613))
- **Date**: 2026-05-20 (announced in the 2026-08 batch)
- **Category**: Optimization
- **Summary**: A single-world conversational benchmark for edge-deployed personal memory assistants, built with the MASim agent simulator over 50 agents and 15 days, totalling more than 10.3M dialog-text tokens plus roughly 24.1K text-only ego-observed tokens per agent per day. Finds memory-backend choice matters more for content accuracy than scaling the reader model — the Memobase-to-MemSearch improvement clearly exceeds what reader size buys — and that search latency stays workable on edge devices, adding only milliseconds across most configurations. Also reports a security-relevant negative result: permission-based access control fails universally across the configurations tested. Code, simulator, and dataset are promised for release.

### Hierarchical Graph Memory for LLM Agents with Path-level Localization and Rewrite
- **arXiv**: 2608.05095 ([link](https://arxiv.org/abs/2608.05095))
- **Date**: 2026-08-05
- **Category**: Optimization
- **Summary**: Graph memory improved multi-hop retrieval but stayed flat, so accumulated history injects noise into evidence retrieval and every revision has to be applied unit by unit. HiGram organizes memory coarse-to-fine as upper nodes over memory units, and localizes edits at *path* level via MicroGraph — identifying the relevant subgraph and its evidence before modifying anything — then rewrites the unit's internal relations and its inter-unit links together rather than separately. Improves both answer accuracy and computational efficiency on conversational QA and conflict-aware memory benchmarks, with the largest gains on dynamic, static, and conditional conflicts that require repairing the dependency structure, not just the fact.

### Mimir: A Neuro-Symbolic Memory System with Dynamic Grounding for Embodied Agents in Interactive Environments
- **arXiv**: 2608.04933 ([link](https://arxiv.org/abs/2608.04933))
- **Date**: 2026-08-05
- **Category**: Optimization
- **Summary**: Under partial observability a flat history technically contains past observations but offers no interface for deciding *which* world facts support the currently active goal. Mimir splits world memory (object locations, object states, perceptual evidence) from task memory (ordered goal agenda, progress, hand state, failures, execution constraints) and re-grounds them before each action, binding the active goal to recalled world candidates, filling missing source locations, and attaching evidence prior to planning. Gains up to 42.5% on EB-ALFRED and 23.0% average on EB-Habitat across backbones, +8.5% average success over the best prior agent and memory systems at matched backbone, and 86.0% on the EB-Habitat long-horizon subset.

### MemoryCPT: An End-to-End Agent Memory Framework for Cost-Performance Trade-off
- **arXiv**: 2608.04843 ([link](https://arxiv.org/abs/2608.04843))
- **Date**: 2026-08-05
- **Category**: Optimization
- **Summary**: Memory pipelines built from hand-crafted heuristics and repeated LLM calls pay twice — redundant context downstream and high construction cost upstream — so MemoryCPT makes the whole pipeline, offline construction through online query-conditioned context generation, end-to-end trainable. Query-agnostic Distillation compresses a modular memory-construction pipeline into a compact model using explicit reasoning traces, while Query-aware Retrieval and Summarization couples reciprocal rank fusion with a LoRA summarizer trained by GRPO under a cost-aware reward. Introduces Quality per Cost (QPC) to measure answer quality per unit inference cost, and improves the cost-performance trade-off over evaluated baselines on LoCoMo and LongMemEval.

### ContextWeave: A Real-World Workflow Benchmark
- **arXiv**: 2608.04830 ([link](https://arxiv.org/abs/2608.04830))
- **Date**: 2026-08-05
- **Category**: Optimization
- **Summary**: Existing memory evaluations mostly reduce memory to retrieval or QA; ContextWeave instead asks whether recalled experience improves *downstream execution*, reconstructing privacy-preserved multi-month workflows of 14 participants into 1,005 executable tasks (568 core) with instructions, containerized environments, trajectories, and task-specific rubrics, scored on workspace quality and alignment with participant-specific preferences plus diagnostics for relevance, continuity, solvability, and robustness to misleading recall. Across six memory components under a fixed model the strongest configuration lifts Workspace Score 68.08 to 78.20 and Preference Score 41.50 to 70.60, and recall helps all five base models tested though unevenly. The central finding cuts against compression: actionable, experience-rich memory sustains workflow continuation and cuts redundant exploration better than compact summaries, while being more susceptible to misleading recall.

### Caching for the Future: Scrub Jay Episodic Memory Principles for Agent Memory Systems
- **arXiv**: 2608.04746 ([link](https://arxiv.org/abs/2608.04746))
- **Date**: 2026-08-05
- **Category**: Optimization
- **Summary**: Stored memories differ enormously in how long they stay valid, yet architectures treat all of them as equally persistent and steadily contaminate retrieved context with stale facts. ScrubJay-MEM operationalizes the western scrub jay's type-conditioned temporal decay as an auto-classified per-memory perishability coefficient: each memory is a jointly-bound What-Where-When tuple with perishability and a utility horizon, retrieved by query-adaptive scoring and revised retroactively at O(1) LLM calls per update. Introduces the Temporal Generalization Test with held-out retention intervals and a Generalization Gap metric, where it is the only retrieval-based system with substantially positive GenGap (+0.108) and improves EventQA-64k F1 by +2.66 over Mem0; an ablation collapses GenGap 5.7x, and the authors scope the result honestly — gains narrow under stronger backbones and reverse on fact-consolidation tasks.

### When Memory Lies: An Empirical Study of Spatial Memory Staleness in VLM Agents
- **arXiv**: 2608.04574 ([link](https://arxiv.org/abs/2608.04574))
- **Date**: 2026-08-05
- **Category**: Optimization
- **Summary**: Measures what happens when persistent spatial memory decays out of sync with a changing environment, pairing staleness detection with navigation in a dynamic FrozenLake across six models (three proprietary, three open-weight) over text and image inputs — 1,800 detection runs and 12,000 navigation episodes. Models reliable at flagging stale *text* entries vary wildly on the identical grid rendered visually (F1 0.067-0.887), agents on unaudited stale memory fail twice as often as agents with no memory at all, and filtering rescues text mode but even oracle stale labels do not consistently help in the visual setting. A pointed negative result for memory freshness policies: detecting staleness is not the bottleneck, acting correctly on memory-observation conflict is.

### FocusMem: Factorizing Content, Readout, and Trust in Latent GUI Memory
- **arXiv**: 2608.04530 ([link](https://arxiv.org/abs/2608.04530))
- **Date**: 2026-08-05
- **Category**: Optimization
- **Summary**: GUI agents must hold reusable prior experience and current task progress at once, which fixed latent memory conflates. FocusMem factorizes the problem three ways: a role-aware content basis pushes episodic memory toward reusable experience and working memory toward task progress, a state-conditioned readout renders a decision-specific view of the same stored evidence rather than replaying it verbatim, and a lightweight trust gate suppresses memory blocks irrelevant to the current step. The GUI policy stays frozen while only memory components train, giving consistent gains over fixed-memory baselines across five benchmarks, with ablations showing semantic and functional supervision retain complementary information and the state-conditioned readout is what holds up in complex contexts.

### EA-Graph: Artifact-Anchored Verification Memory for Coding Agents under Upstream Drift
- **arXiv**: 2608.04278 ([link](https://arxiv.org/abs/2608.04278))
- **Date**: 2026-08-04
- **Category**: Optimization
- **Summary**: Cross-session coding notes preserve conclusions but not the program state that justified them, so when upstream code drifts the repository may still compile while prior verification claims have quietly become invalid. EA-Graph represents artifacts at sub-path granularity, resolves aliases to leaf definitions, anchors each claim to the exact content used to establish it, and keeps evidence strength separate from freshness — marking claims *unprovable* rather than presumed valid when the anchoring content is gone. Evaluated over 42 sessions under value drift, logic drift, and withheld upstream content; the authors restrict themselves to a bounded claim, that artifact-anchored memory improved the smaller model's provability judgments in this testbed, without asserting efficiency or repair-quality gains.

### FinPerMA: A Theory-Informed, Event-Grounded Personalized-Memory Benchmark for LLM Agents
- **arXiv**: 2608.04095 ([link](https://arxiv.org/abs/2608.04095))
- **Date**: 2026-08-04
- **Category**: Optimization
- **Summary**: Tests whether agents can maintain and *update* an individualized user model over long horizons in a high-stakes domain, grounding frozen longitudinal investor trajectories in theory-informed rules so the correct preference state at each point is derivable rather than judged. Across seven frontier models and several memory configurations no full-context setup exceeds roughly 0.47 overall accuracy or roughly 39% on multiple choice. The diagnostic result matters for memory design: summary-based memory routinely discards the preference signal personalization depends on, so plain retrieval can beat purpose-built memory architectures — and the gap widens right after material market events, exactly when updating matters most.

### OneDayAgent: Towards a Long-Horizon Harness for Autonomous Agents
- **arXiv**: 2608.05013 ([link](https://arxiv.org/abs/2608.05013))
- **Date**: 2026-08-04
- **Category**: Optimization
- **Summary**: Treats goal drift, state loss, and context overflow as one joint problem rather than three separately patched failure modes, decomposing open-ended everyday requests into bounded subtasks, sustaining execution memory under context constraints across many steps and heterogeneous tools, and validating final deliverables. Reaches 0.821 on 104 AgentIF-OneDay tasks with a GLM-5.2 backend. The portability claim is the notable part for memory-management work: the same harness runs across five backends from three model families without model-specific tuning.

### Towards Improving Sequential Decision-Making in LLM Agents via Experience Memory
- **arXiv**: 2608.03420 ([link](https://arxiv.org/abs/2608.03420))
- **Date**: 2026-08-04
- **Category**: Optimization
- **Summary**: Uses fully-observable two-player zero-sum games as a memory testbed where ground truth comes from the rules rather than a judge model, so both outcomes and per-move optimality are checkable. Finds LLMs across model tiers play tic-tac-toe and Connect Four suboptimally and lose to MCTS, and that obfuscations preserving the game tree while rewriting its surface form barely change performance — so the gap is not mainly memorized-strategy recall. Adds an agentic experience memory targeting the credit-assignment problem specific to sequential settings, showing post-game reflection and rule extraction produce measurable weight-free improvement on tic-tac-toe.

### DREAM: LLM-based Dynamic Role-playing via Event-Aware Memory Graph
- **arXiv**: 2608.05170 ([link](https://arxiv.org/abs/2608.05170))
- **Date**: 2026-08-05 (announced; submitted 2026-05-27)
- **Category**: Optimization
- **Summary**: Replaces static persona descriptions with an Event-aware Memory Graph that organizes a character's experiences into temporally ordered, causally linked events, structured by the ABC (Activating event-Belief-Consequence) model so enduring traits and event-driven behavioral change are represented separately. Relevant as a long-horizon memory-organization strategy: causal-temporal structure over the memory store, rather than flat recall, is what sustains consistency across an extended narrative. Ships a benchmark measuring temporal consistency and causal coherence.

### Argus: A General-Purpose Agentic Runtime for Long-Horizon Reasoning
- **arXiv**: 2608.05144 ([link](https://arxiv.org/abs/2608.05144))
- **Date**: 2026-08-05
- **Category**: Optimization
- **Summary**: A fixed-weight, self-evolving runtime whose durable project state admits memories, skills, procedures, verifiers, routing decisions, and rejected routes only after role-owned review and task-native verification — an admission-gate approach to keeping long-horizon memory clean rather than filtering at read time. The memory-efficiency claim is the notable one: after verification-gated self-evolution, mature SWE-Bench waves use 21% fewer solve-input tokens and 15% less active workflow time per task than startup waves, alongside ~78% on SWE-Bench Pro at 1.41x aggregate tokens versus a direct-copilot baseline.

### EvoHarness-RL: Learning Self-Evolving Runtime Harness for Long-Horizon LLM Agents
- **arXiv**: 2608.05446 ([link](https://arxiv.org/abs/2608.05446))
- **Date**: 2026-08-05
- **Category**: Optimization
- **Summary**: Exposes Belief, Progress, and Experience as policy-facing harness state and learns the policy that writes and updates it, so what to remember becomes a trained decision rather than a fixed scaffold. Reports 96.9% success on ALFWorld with Qwen3-8B and two effects that matter for memory management: harness annealing, where recurring harness-use patterns get internalized into the model policy, and harness evolution, where progress updates and experience consolidation compact the state into a task-adaptive substrate. The authors argue coordination policy, not raw memory capacity, is the binding constraint.

### Causal Episodic Memory for Feedback-Driven Agent Repair
- **arXiv**: 2608.05906 ([link](https://arxiv.org/abs/2608.05906))
- **Date**: 2026-08-06
- **Category**: Optimization
- **Summary**: MERIT is a training-free agent keeping an online dual-polarity memory of oracle-verified corrections and observed unsuccessful directions, retrievable only from earlier finalized episodes, with a deterministic failure-type classifier conditioning a hybrid lexical-dense retriever. Improves Text-to-SQL repair accuracy from 66.34% to 69.79% on Spider and 47.35% to 48.44% on BIRD without parameter updates. Notable for its negative results: MERIT is not reliably separated from untyped dynamic retrieval, negative memory contributes only modestly, and Reflexion-style memory scores higher on BIRD at substantially higher inference cost — a useful calibration on when causal cross-query memory actually pays.

### Activity Frames: Deterministic Screen-Activity Compilation for Agent Memory and Replay
- **arXiv**: 2608.05784 ([link](https://arxiv.org/abs/2608.05784))
- **Date**: 2026-08-06
- **Category**: Optimization
- **Summary**: A model-free pipeline compiling passively recorded screen activity into typed activity frames (application context, site, timestamps, input metrics, raw-data references), so behavioral memory for computer-use agents is produced without inference. Reduces a day of raw capture to a prompt-ready context block 86x smaller in 68 ms over 128,756 frames across 51 days, and agents querying the compiled output reach 98.4% accuracy against an independent oracle, outperforming LLM summaries of the same source. Also defines cost-model parameters (Routine Overhead Ratio 60-343x, routine recurrence 9.0% in-sample / 7.7% out-of-sample).

### StreamArena: Toward Continuous, Interactive, and Long-Horizon Agentic Streaming Video Understanding
- **arXiv**: 2608.05703 ([link](https://arxiv.org/abs/2608.05703))
- **Date**: 2026-08-06
- **Category**: Optimization
- **Summary**: Benchmarks multimodal agents on 243 full-length videos (88.8 min average) with 3,646 open-ended QA pairs covering real-time understanding, historical recall, proactive engagement, and tool use. The memory findings are the relevant part: the paper isolates a three-way tradeoff where keeping only recent frames loses earlier events, transcribing past visual observations to text sacrifices fidelity, and repeated visual-memory compression degrades detail. Its StreamMind system uses a two-tier architecture with independently scheduled frontend workers and cuts response latency via persistent state reuse.

### FinEvo-Bench: A Longitudinal Benchmark for Self-Evolving Agents in Professional Financial Workflows
- **arXiv**: 2608.06144 ([link](https://arxiv.org/abs/2608.06144))
- **Date**: 2026-08-06
- **Category**: Optimization
- **Summary**: 120 real-case tasks over 20 business scenes in six financial domains, structured so six related cases share institution-provided procedures — letting the benchmark measure whether experience from one task transfers to later ones rather than scoring tasks independently. Across four self-evolving scaffolds on Qwen3.7-Max, evolving conditions gain 9.33-19.37 points and cut compliance issues by 0.12-0.44 per task. The result worth noting for memory design: skill-focused evolution outperformed both memory-only and combined approaches, and rubric feedback beat reference-answer feedback.

### Comparative Approaches to Agent Retrieval over Large Skill Libraries
- **arXiv**: 2608.06196 ([link](https://arxiv.org/abs/2608.06196))
- **Date**: 2026-08-06
- **Category**: Optimization
- **Summary**: Compares two retrieval designs for selecting which of 690 procedural skills an agent should load: a hybrid lexical + embedding ranker versus a typed knowledge graph encoding workflow dependencies and data-flow relations. Over 117 realistic queries the hybrid ranker hits top-5 73.5% of the time, while substituting the graph's connected neighbors as additional ranked results costs 11.2 points — 98.6% of typed edges link skills the ranker already co-ranks, so structure adds no reach. Also reports that author-written test queries inflate retrieval scores by up to 44 points, a warning for how agent-memory retrieval benchmarks are built.

### Learning Globally Reusable Skills for Coding Agents
- **arXiv**: 2608.06153 ([link](https://arxiv.org/abs/2608.06153))
- **Date**: 2026-08-06
- **Category**: Optimization
- **Summary**: GSE treats skill evolution as a global rather than local update problem: a Skill Relation Graph co-evolves inter-skill relationships to keep the skill bank consistent, cluster-based consolidation abstracts reusable capabilities out of local updates, and replay-driven verification blocks overfitted edits and behavioral regressions. On bug-revealing test generation and false-positive bug-report filtering with OpenHands and mini-SWE-agent, it improves precision by 6.1-96.4% and recall by 13.1-180.0% over prior evolution techniques, plus 61.4% F1 on an internal industrial agent. Relevant as a consolidation/forgetting policy for procedural agent memory.

### SkillZip: Contract-Preserving Graph Compression for Scalable Agent Skill Libraries
- **arXiv**: 2608.05604 ([link](https://arxiv.org/abs/2608.05604))
- **Date**: 2026-08-06
- **Category**: Optimization
- **Summary**: Compresses a growing procedural-memory store so it still fits a bounded context window: SkillZip runs contract-preserving compression over section-level graphs, folding recurring routine components into reversible macros while keeping boundary signatures, dependency structure, and verifier reachability intact, then expands macros selectively at inference so the agent sees compact but dependency-complete context. ReZip extends it to absorb new skills and refine existing macros from execution feedback. Reports 3.46x compression at 99.2% dependency preservation and 98.7% verifier reachability, up to +12.2 points over baselines, holding across skill libraries from 200 to 100,000 items.

### SkillMemo: Expert-guided Skill Memory Framework for Compositional Embodied Manipulation
- **arXiv**: 2608.05970 ([link](https://arxiv.org/abs/2608.05970))
- **Date**: 2026-08-06
- **Category**: Optimization
- **Summary**: Adds a retrieval-based skill memory to embodied visuomotor agents to fix weak compositional generalization out of distribution. A Mixture-of-Experts trajectory-segmentation module implicitly partitions demonstrations into skill primitives, which are stored in a skill-level episodic memory bank as compact retrievable key-value pairs; at inference the most relevant primitives are retrieved and fused with the model's current gating distribution as a contextual prior over action prediction. Reports state-of-the-art results in simulation and on real manipulation hardware, outperforming pi-0.5 and generalizing to unseen task compositions — a memory-retrieval design point for long-horizon embodied agents.

### Agent Memory Distillation: Empowering Small LLM Agents with Hierarchical Teacher Memory
- **arXiv**: 2608.07169 ([link](https://arxiv.org/abs/2608.07169))
- **Date**: 2026-08-07
- **Category**: Optimization
- **Summary**: Transfers a large teacher agent's memory to small student agents instead of retraining them, using three complementary memory levels: workflow memory for task-level strategies, subtask memory for concrete intermediate-granularity behavioral examples, and function memory for tool-calling conventions and common errors. Student models of 4-8B parameters gain 3.4-27.2 points on tool-use benchmarks, making this a cost-reduction route for agent deployment where the memory store, not the weights, carries the capability.

### MemOPD: On-Policy Distillation through Memory State Alignment for Long-Horizon Agents
- **arXiv**: 2608.07068 ([link](https://arxiv.org/abs/2608.07068))
- **Date**: 2026-08-07
- **Category**: Optimization
- **Summary**: Identifies a failure mode specific to memory-compressed long-horizon agents: when compression rewrites the interaction history, the teacher scores student actions under a state the student never saw at rollout time, breaking the on-policy guarantee that distillation supervision depends on. MemOPD records each model invocation's inputs and sampled outputs and restores original token positions and causal visibility so the teacher evaluates the true rollout state, combining on-policy distillation with PPO for up to 416.2% F1 over PPO and 1.63x faster actor computation during training.

### Explicit, Not Longer: What Makes Epistemic Stance Survive Memory Compression
- **arXiv**: 2608.06953 ([link](https://arxiv.org/abs/2608.06953))
- **Date**: 2026-08-07
- **Category**: Optimization
- **Summary**: Studies what survives when agent memory is compressed, focusing on epistemic qualifiers (hedges, confidence markers) that determine whether a stored claim is later treated as certain. Formatting stance as a labelled field rather than a bracketed aside raises retention by roughly 15 points across two models, replicated pre-registered on Claude Haiku at +15.6; visual distinctness matters more than added length, and the best explicit form is model-dependent. Covers 60 claims across seven registers with hand-labelled verification (kappa=0.75) and reports nine withdrawn claims.

### ViSAGE: Constructing Self-Correcting Memories for Long-Form Video Understanding
- **arXiv**: 2607.28678 ([link](https://arxiv.org/abs/2607.28678))
- **Date**: 2026-07-29
- **Category**: Optimization
- **Summary**: A multimodal agentic memory framework for long-horizon video, targeting two standard memory failures: compression that drops fine-grained entity information, and similarity-based retrieval that returns mismatched evidence. ViSAGE binds entity identity across modalities over long temporal ranges, applies bidirectional refinement to retroactively correct stored records, and uses multi-agent cross-verification under an identity-evidence alignment constraint, gaining 5.9% accuracy over the strongest baseline while letting the agent abstain when evidence is insufficient. Accepted at ACM MM 2026.

### PsychoAgent: An Affect-Sensitive Cognitive Architecture for Conflict-Aware Memory in LLM Agents
- **arXiv**: 2608.07438 ([link](https://arxiv.org/abs/2608.07438))
- **Date**: 2026-08-07
- **Category**: Optimization
- **Summary**: Challenges the assumption that topical similarity is the right retrieval signal for agent memory, keeping factual and affective memory in separate stores under a conflict-aware controller that first filters affective entries by semantic relevance and then reranks by emotional importance, so emotionally significant material can enter the context window without displacing on-topic evidence. Across three conflict scenarios the full system retrieves more conflict-critical content than ablations, though a five-evaluator study found the overall quality gain was not statistically significant; extended traces demonstrate persistent affect, offline memory recombination, and selective reweighting.

### Coupling Planning with Episodic Memory in LLM Agents for Software Issue Resolution
- **arXiv**: 2608.06811 ([link](https://arxiv.org/abs/2608.06811))
- **Date**: 2026-08-07
- **Category**: Optimization
- **Summary**: PMCoder couples a hierarchical phase planner and episodic memory bidirectionally rather than bolting retrieval onto a planner: the current phase conditions what gets retrieved, and memory statistics act as a stuck-detector that triggers replanning. Verification is grounded in actual execution results instead of the agent's self-reported claims. Resolves roughly 25 more SWE-bench Verified cases (+5.0pp) than a harness-matched baseline with consistent gains across backbones, and shows the coupling beats either component alone by cutting repeated failed attempts and context-window exhaustion.

### Controlled Memory Interference in Continual LLM Agents
- **arXiv**: 2608.07622 ([link](https://arxiv.org/abs/2608.07622))
- **Date**: 2026-08-07
- **Category**: Optimization
- **Summary**: Isolates *which* accumulated memories hurt, not just how many: under the CMI framework, scaling memory volume alone has minimal effect, while relationship-specific interference between related entries sharply suppresses plasticity (the ability to absorb new information) without buying commensurate stability. Separates retrieval regimes and finds memory poisoning tracks authority signals more than recency alone, arguing that interference structure — not store size — is the variable to manage for dependable long-horizon agents.

### CommitKV: Lifecycle-Aware KV Cache Compression via Commit Transitions for Multi-Turn Agents
- **arXiv**: 2608.07855 ([link](https://arxiv.org/abs/2608.07855))
- **Date**: 2026-08-08
- **Category**: Optimization
- **Summary**: Attacks the core error in attention-based KV eviction for multi-turn ReAct agents — low attention now does not mean future irrelevance, so temporarily dormant tool context gets discarded before it is needed again. CommitKV partitions completed agent events into token pages and measures the consequence of deleting each page before versus after a tool-call commit absorbs its observation, using the paired difference to tell dormant pages from genuinely retired ones, then applies a greedy joint retirement test at compression checkpoints under a cache budget. Reports better memory efficiency, inference speed, and accuracy than competing KV compression methods.

### SodaMem: Evidence-Grounded Temporal Graph Memory for LLM Agents
- **arXiv**: 2608.08055 ([link](https://arxiv.org/abs/2608.08055))
- **Date**: 2026-08-08
- **Category**: Optimization
- **Summary**: Targets the gap between recording what was said and knowing what is currently true, which flat RAG memory handles poorly for currency, provenance, and ordered temporal reasoning. SodaMem extracts typed FactEvents with mandatory provenance spans, persists mention time, occurrence time, and validity linked by SUPERSEDES/CONTRADICTS/UPDATES edges under hybrid lexical-dense indexing, and answers through a planner-reader loop that assembles citable evidence before composing. Reports 92.8% accuracy (464/500, best of N=3) at low API cost, placing it near the accuracy frontier for its price point; code released.

### SuperLocalMemory 4.0: The Governed Memory Operating System for AI Agents
- **arXiv**: 2608.08253 ([link](https://arxiv.org/abs/2608.08253))
- **Date**: 2026-08-08
- **Category**: Optimization
- **Summary**: A local-first memory OS that fuses semantic, lexical, temporal, and associative retrieval with a governance plane — role-based access control, GDPR-oriented export and verified erasure, audit trails, and an EU AI Act deployment checklist. Version 4.0 adds generation-fenced admission, a policy registry, and verifiable memory transactions with per-projection apply/verify/compensate/erase owners. Across eleven fault-injection and mechanism scenarios repeated 200 times each, a governed write costs about 3.5 ms median against 1.8 ms ungoverned, quantifying the price of compliance machinery; the authors are explicit these are scoped component measurements, not end-to-end benchmarks.

### Muscle Memory for Agents: Compile not Merely Retrieve
- **arXiv**: 2608.08995 ([link](https://arxiv.org/abs/2608.08995))
- **Date**: 2026-08-10
- **Category**: Optimization
- **Summary**: Proposes replacing inference-time retrieval with compilation for the recurring slice of agent memory: a Harvest-Analyze-Augment-Evaluate pipeline mines conversational history for repeated user intent and emits purpose-built specialist agents with trigger matching, so a pattern the user keeps re-specifying becomes executable code instead of a retrieved exemplar. Across 90 scenarios and five personas, the augmented assistant reaches an 88.9% win rate when specialists fire, at +2.05 personalization and only -0.28 accuracy on a 1-4 scale — a retrieval-cost elimination argument for the stable, high-frequency part of a memory store.

### From Test-Time Scaling to Reusable Memory: Measuring Crystallization in Text-to-SQL
- **arXiv**: 2608.07213 ([link](https://arxiv.org/abs/2608.07213))
- **Date**: 2026-08-07
- **Category**: Optimization
- **Summary**: Formulates the crystallization problem — whether test-time repair effort retained as memory genuinely transfers to novel questions or merely replays solutions to recurring ones — and answers it with an ablation that varies one memory component at a time against a fixed solver. On BIRD, storing verified corrected queries buys 4.34 points of first-attempt accuracy on held-out examples, capturing 44.4% of the headroom that on-demand repair provides. The negative results are the useful part: database-specific content drives nearly all the gain, while more elaborate retrieval schemes and richer memory formats yield diminishing returns.

### TEPA: Revoking Stale Memories for Conflict-Robust Language Agents
- **arXiv**: 2608.07429 ([link](https://arxiv.org/abs/2608.07429))
- **Date**: 2026-08-07 (v2 2026-08-10)
- **Category**: Optimization
- **Summary**: Argues lifecycle revocation belongs in the core memory API, not as a cleanup pass: TEPA stores observations as keyed precedents with explicit validity, so fresh conflicting evidence under the same key invalidates the prior entry rather than accumulating beside it. Under complete-reversal drift across 50 seeds, append-only and last-write-wins both score 0.210 and no-memory scores 0.309 — memory actively hurts — while TEPA reaches 0.950; the pattern replicates under real file-backed executable drift and preference-update streams. Remaining bottlenecks are multi-hop reasoning and extended context.

### LatticeMind: A Conflict-Aware Memory Primitive for Multi-Agent Systems
- **arXiv**: 2608.08236 ([link](https://arxiv.org/abs/2608.08236))
- **Date**: 2026-08-08
- **Category**: Optimization
- **Summary**: Observes that majority voting and debate pick a winning claim but persist no record of why it won or how a later update supersedes it, leaving multi-agent systems with no durable basis for trusting one of two incompatible claims. LatticeMind resolves contradictions at write time, tracking explicit item status and running cheap symbolic conflict checks first, escalating to LLM reconciliation only for semantic disagreements symbolic methods cannot settle. Reaches 0.97 accuracy against 0.61 for the strongest baseline on ConflictBank (p<1e-6), with 12-14 point drops from removing either the checker or the reconciler; planning results are mixed, winning three of four tasks but losing to deliberative methods on iterative search.

### TRACE-Memory: Public-Conditioned Retrieval and Utility-Aware Evidence Admission for Personalized Generation
- **arXiv**: 2608.08446 ([link](https://arxiv.org/abs/2608.08446))
- **Date**: 2026-08-09
- **Category**: Optimization
- **Summary**: Rejects the default of always injecting user history, holding that personal memory earns context space only when it adds value over a public-only baseline. Two stages: query for user-specific information absent from both the request and public context to form a candidate pool, then admit traceable evidence units by incremental utility — including admitting nothing at all. Trained by structured initialization plus progressive RL refinement, it beats random and lexical memory use across 4,500 tasks drawn from Goodreads, Amazon Reviews, and Reddit.

### MESA: Task-Adaptive Multi-Structure Evidence Selection for Long-Horizon Agent Memory
- **arXiv**: 2608.10108 ([link](https://arxiv.org/abs/2608.10108))
- **Date**: 2026-08-10
- **Category**: Optimization
- **Summary**: Treats the choice of memory structure as a per-query decision rather than an architecture commitment: instead of running all structures or routing to a single one, MESA selects and fuses a query-adaptive subset from a library of specialized structures, learning the selection policy from end-to-end feedback under an explore-exploit balance. On AMA-Bench it beats the strongest baseline by 8.5% while spending 41% fewer evidence tokens than the all-structure alternative, making it an accuracy gain and a context-cost reduction at once.

### Self-Correcting Long-Horizon Search Agents via Tree-Structured Memory
- **arXiv**: 2608.10676 ([link](https://arxiv.org/abs/2608.10676))
- **Date**: 2026-08-11
- **Category**: Optimization
- **Summary**: ReTree replaces the full execution trajectory — which grows without bound and carries accumulated noise — with an evidence tree whose nodes hold summaries, source-linked evidence, and revision histories. When a contradiction surfaces, it traces back to the node that introduced the claim, swaps the outdated evidence, regenerates the affected summaries, prunes the dependent branches, and resumes the search rather than restarting. Gains up to 25.6 points of accuracy while holding maximum per-step reasoning context 1.27-1.51x smaller than the full-trajectory baseline.

### SkillLens: Visual Skill Cards for Retrieval-Augmented GUI Action Prediction and On-Policy Distillation
- **arXiv**: 2608.10775 ([link](https://arxiv.org/abs/2608.10775))
- **Date**: 2026-08-11
- **Category**: Optimization
- **Summary**: Identifies a missing memory type for computer-using agents — visual procedural memory that lets an agent recognize which workflow is active and confirm it is making progress — and supplies it as Visual Skill Cards binding reusable procedures to applicability cues, visual evidence, and verification signals, built from interaction experience and retrieved at inference. CardDistill then folds that retrieved evidence into a smaller model so runtime retrieval can be dropped entirely, the cost-reduction half of the contribution. Gains +11.6 and +2.9 points on Multimodal-Mind2Web and WebLINX-BrowserGym, with distilled students adding +12.0 and +3.2.

### EvoMem: Memory-Augmented Evolution for Code Optimization
- **arXiv**: 2608.10795 ([link](https://arxiv.org/abs/2608.10795))
- **Date**: 2026-08-11
- **Category**: Optimization
- **Summary**: Adds cross-run persistent memory to LLM-driven evolutionary program search, which otherwise discards everything learned when a run ends: successful mutation strategies are extracted after each run into structured, task-aware advice, then retrieved to guide mutations in later runs. Evaluated on geometric optimization, multi-hop question answering, and GPU kernel optimization among others, improving either the target metric or search speed in most settings — the authors are explicit about variability across tasks — as evidence that memory reuse cuts redundant exploration in agentic search.

### Total Recall at What Cost? Benchmarking the Serving Cost of Agentic Memory Systems
- **arXiv**: 2608.11879 ([link](https://arxiv.org/abs/2608.11879))
- **Date**: 2026-08-12
- **Category**: Optimization
- **Summary**: Measures what agentic memory actually costs to serve, benchmarking Mem0, Hindsight, and Mastra Observational Memory against baseline context strategies over conversations up to 400 turns and 665 questions, scoring both expense and answer accuracy. Finds serving cost cannot be predicted from conversation length and message size alone, that the cost-benefit trade-off shifts with both system and backbone, and that accuracy spans only 21-54% with no system leading on both axes — direct evidence for the cost/latency side of memory-system selection.

### The Sleeping Agent: What Gist-Based Context Compression Loses and Why
- **arXiv**: 2608.11775 ([link](https://arxiv.org/abs/2608.11775))
- **Date**: 2026-08-12
- **Category**: Optimization
- **Summary**: Isolates which retrieval types survive summarization-based context compression, using a biologically motivated Salience-Weighted Consolidation scheme. Gist compression beats truncation on multi-hop and single-hop factual questions but substantially damages temporal question answering, and the diagnosis is specific: the summarization prompt preserves relationships and events while discarding time references. Rewriting the prompt raised temporal expression preservation from 3.05% to 62.39% and recovered +0.314 accuracy on temporal questions with no cost to the other categories.

### Towards a Formal Definition of Agent Memory: Basis, Span, Optimality, and the Sequential Memory Problem
- **arXiv**: 2608.11654 ([link](https://arxiv.org/abs/2608.11654))
- **Date**: 2026-08-12
- **Category**: Optimization
- **Summary**: Proposes a formal account in which memory is a basis, knowledge is its span, and answerability is a coverage problem: stored events pass through a generation operator into retrievable knowledge, and a query is answerable when some item in that span covers it. Defines an optimal memory system as a capacity-constrained maximizer of expected coverage and derives a utility-capacity frontier for comparing designs, with truth inference at write time handling noise. Frames continual memory as sequential decision-making — memory as state, writing as action, query-time utility as delayed reward — giving the compression and forgetting-policy work tracked here a common yardstick.

### EvoGraph-Mem: Failure-Aware Editable Graph Memory for Long-Term Language Agents
- **arXiv**: 2608.11248 ([link](https://arxiv.org/abs/2608.11248))
- **Date**: 2026-08-03
- **Category**: Optimization
- **Summary**: Attacks memory degradation in long-lived agents with an editable insight graph in which each node carries positive evidence, negative evidence, and an activation state, so unreliable insights are identifiable rather than accumulating silently. A graph controller retains dependable insights, deletes invalidated ones, updates stale entries, and admits newly discovered reusable ones, paired with utility-aware retrieval. Ablations show append-only memory is inadequate over extended horizons and that evidence-aware retrieval improves both reliability and task performance.

### Harnessing agent memory to build lifelong AI partners for materials scientists
- **arXiv**: 2608.11224 ([link](https://arxiv.org/abs/2608.11224))
- **Date**: 2026-07-25
- **Category**: Optimization
- **Summary**: Argues the durable asset in scientific agents is the memory, not the agent implementation, and stores accumulated experience as inspectable facts plus executable skills that can be retrieved, revised, and migrated across models. Across three materials-science domains memory nearly doubles GPT-5.2 task success on 49 real-world questions and improves equation-of-state outcomes from 22/1/4 to 25/2/0, while halving token burden and cutting tool calls by more than 50% by the third iteration — a concrete cost-reduction result from memory reuse.

### MemPrism: Task-Conditioned Relational Memory Views for Long-Horizon Agents
- **arXiv**: 2608.06745 ([link](https://arxiv.org/abs/2608.06745))
- **Date**: 2026-08-07
- **Category**: Optimization
- **Summary**: Separates persistent experience storage from the working memory a policy actually reads at decision time: a lightweight view policy picks the relation structure, evidence range, outcome condition, and granularity, then a deterministic composer and renderer turn stored facts into a temporary working-memory view for a frozen task policy. Gains on embodied and web-agent benchmarks grow with trajectory length while memory token usage falls, and the learned view policy transfers across VLMs without fine-tuning.

### RippleMem: From Isolated Retrieval to Associative Recollection for Long-Term Agent Memory
- **arXiv**: 2608.13334 ([link](https://arxiv.org/abs/2608.13334))
- **Date**: 2026-08-13
- **Category**: Optimization
- **Summary**: Replaces single-step retrieval with adaptive associative recollection: past interactions are stored as cue-rich episodic units in an event-centric graph, and a query first locates anchors via hybrid cues, then ripples outward along semantic and structural associations to gather evidence that isolated top-k retrieval would leave scattered. Improves LLM-as-a-Judge accuracy by 3.95% on LoCoMo and up to 11.87% on LongMemEval-S while cutting graph-construction overhead roughly 30-fold — a rare case of accuracy and build cost moving the same direction.

### LycheeMemory V2: Efficient Long-Term Memory for LLM Agents via Semantic Segment-Level Consolidation
- **arXiv**: 2608.12990 ([link](https://arxiv.org/abs/2608.12990))
- **Date**: 2026-08-13
- **Category**: Optimization
- **Summary**: Attacks the cost of eager consolidation, where an LLM is invoked after every interaction to extract and update memory, by batching exchanges into semantically bounded segments and encoding each finalized segment into context-independent typed records. Semantic boundary detection preserves coherent event-level and temporal evidence that fixed-window batching would cut across. With GPT-4.1-Mini it reaches 89.22% on LoCoMo and 92.20% on LongMemEval-S while reducing construction tokens by 86.0% and 75.9% versus A-Mem, without pushing the cost to query time.

### When Your Agent Opens the Chat App: Agent-Controlled Search over Raw Chat Logs Rivals Structured Memory
- **arXiv**: 2608.12888 ([link](https://arxiv.org/abs/2608.12888))
- **Date**: 2026-08-13
- **Category**: Optimization
- **Summary**: A negative result for the structured-memory premise: ReFind leaves the conversation archive unmodified, indexes it lexically at turn granularity, and lets the agent drive search with four chat-native controls — session-aware ranking, contextual expansion, temporal filtering, and inspected-session skipping. Across QA, event-ordering, and synthesis benchmarks it averages 58.2 accuracy against 53.2 for HippoRAG 2 and other graph/tree systems, with no LLM-based indexing pass at all. Suggests much of the credit given to elaborate memory structures is recoverable from agent-controlled search over raw logs.

### ERSkill: Evolving for Skill-Guided Adaptive Memory Retrieval
- **arXiv**: 2608.12720 ([link](https://arxiv.org/abs/2608.12720))
- **Date**: 2026-08-13
- **Category**: Optimization
- **Summary**: Makes the retrieval mechanism itself an evolvable component instead of a fixed policy, representing retrieval behaviors as executable skills over structured interaction history and training a router to assign each query the skill whose evidence-construction strategy fits it. Skills and router co-evolve, with an experience trie recording explored paths and a double-frontier mechanism bounding expansion. Reports 28-31% average gains across F1, BLEU-1, and LLM-judge metrics on Qwen3-Next-80B-A3B-Instruct and GPT-5.4-nano.

### EgoCITE: Context-Augmented Indexing and Time-Aware Retrieval for Long-Horizon Egocentric Memory
- **arXiv**: 2608.12627 ([link](https://arxiv.org/abs/2608.12627))
- **Date**: 2026-08-12
- **Category**: Optimization
- **Summary**: Targets two specific failures in egocentric memory — indices built from context-poor captions, and retrieval that ignores the temporal intent of a query. EgoScheme rewrites fragmented captions and speech transcripts into self-contained atomic indices using local multimodal context, EgoIndex builds multi-view indices at several granularities across modalities, and EgoRetrv combines semantic search with temporal relevance scoring. Gains of 4.4-14.2% over baselines at one thirty-sixth the cost of long-context LLM approaches.

### LLMs Are Not Good Strategists, Yet Memory-Enhanced Agency Boosts Reasoning
- **arXiv**: 2608.12626 ([link](https://arxiv.org/abs/2608.12626))
- **Date**: 2026-08-12
- **Category**: Optimization
- **Summary**: Diagnoses long-horizon reasoning failure as drift in intermediate objectives, then treats memory as policy: EpicStar maintains a bank of successful past episodes alongside short-term context and uses a dynamic gate to decide, per step, whether to reuse a stored successful action or reason afresh. On StarCraft II it raises win rates across difficulty levels and opponent types while using an order of magnitude fewer tokens than baselines — the token reduction, not just the win rate, is what makes this relevant here.

### ε-MemEvo: Adaptive Cross-Task Memory Transfer for LLM Program Evolution
- **arXiv**: 2608.12522 ([link](https://arxiv.org/abs/2608.12522))
- **Date**: 2026-08-12
- **Category**: Optimization
- **Summary**: Carries knowledge across optimization tasks by storing task-agnostic tactic memories — short natural-language descriptions of algorithmic approaches that worked — rather than whole programs, so the stored unit is portable across problem domains. An adaptive injection gate decides whether a retrieved tactic applies and at what strength, and ablations show this gating is load-bearing: naive memory injection can fail catastrophically where adaptive selection does not. Averages 8.7% improvement on GPT-5 across eight benchmarks with 9.4% better early convergence at under 1% overhead.

### Beyond Retrieval: Query-Conditioned Reuse of Long-Horizon Agent Trajectories
- **arXiv**: 2608.12847 ([link](https://arxiv.org/abs/2608.12847))
- **Date**: 2026-08-13
- **Category**: Optimization
- **Summary**: Targets the step after retrieval that trajectory-memory work usually leaves implicit: once a past trajectory is found, how should it be adapted when circumstances have changed. Query-Conditioned Reuse stores a target-bound note recording a reusable procedure, the bindings to recover, applicability conditions, and verification requirements, instead of replaying the raw trajectory. Across WebArena, WorkArena, and AppWorld (2,391 target instances) it reaches 62.3% average success, 10.7 points above direct full-trajectory injection, while consuming 48.9% fewer online tokens — and the gap widens as trajectories lengthen or source and target bindings diverge.

### Spatial Memory Agent: Experience-Grounded Procedure Memory for Spatial Intelligence
- **arXiv**: 2608.12743 ([link](https://arxiv.org/abs/2608.12743))
- **Date**: 2026-08-13
- **Category**: Optimization
- **Summary**: Pursues parameter-update-free self-evolution for frozen VLM agents by converting verified spatial experience into compact transferable lessons through verifier-guided reflection, avoiding both post-training and external depth/3D tools at inference time. Each lesson carries a Transfer Reliability Score initialized uniformly and recalibrated from later retrieval outcomes, so retrieval ranks by combined similarity and accumulated transfer evidence rather than similarity alone. Achieves the highest macro average in every base-model block across five spatial benchmarks and four base VLMs.

### MindMemOS: A Portable and Self-Evolving Memory Operating Layer for AI Agents
- **arXiv**: 2608.12428 ([link](https://arxiv.org/abs/2608.12428))
- **Date**: 2026-08-12
- **Category**: Optimization
- **Summary**: Proposes a portable memory operating layer in which the organization of memory itself evolves rather than staying static, pairing MindMemEvolve (context-specific optimization of memory structure) with MindSkillEvolve (turning agent actions into reusable, improving skills). Its "dreaming" maintenance pass consolidates accumulated memories by merging redundant records, which is the forgetting/consolidation angle relevant here. Reports 94.03% on LOCOMO and 70.63% on PersonaMem, with skill evolution adding 9.2 points on spreadsheet tasks.

### FluctlightDB: A Memory Model of Data for AI Agents
- **arXiv**: 2608.12365 ([link](https://arxiv.org/abs/2608.12365))
- **Date**: 2026-07-10 (announced 2026-08-12)
- **Category**: Optimization
- **Summary**: Argues long-term agent memory is a distinct data model rather than a retrieval index, with explicit write semantics (encoding, separation, consolidation, provenance) and cue-driven read semantics that activate across a linked memory graph, implemented as an embedded engine exposing just `experience()` and `activate()`. Reports 99.0% recall on an internally reproduced LoCoMo run and 97.4% (487/500) end-to-end QA on LongMemEval-S, plus competitive BEIR SciFact results. The authors position it as a missing data-stack layer alongside Mem0 and Zep rather than a modeling contribution, which is the honest framing.

### MaSRead: Content-Addressed Reading of Replicated Latent Stores
- **arXiv**: 2608.11218 ([link](https://arxiv.org/abs/2608.11218))
- **Date**: 2026-07-21 (announced 2026-08-12)
- **Category**: Optimization
- **Summary**: Handles the retrieval side of agents that exchange computed state as KV-cache fragments rather than text, where fragments merge via CRDTs into order-independent stores but colocation does not confer addressability — colocated fragments interfere at query time. MaSRead routes queries through opaque keyed tag sets derived from fragment words, decodes selected fragments under hard attention masking, and walks lexical connectivity graphs for multi-hop queries. Materialized decoding cost scales with fragment length rather than total store size, which is the efficiency claim; the authors note lexical routing can miss disconnected evidence.

### Enhancing Virtual Agents through SLMs and Edge-Computing: An Exploratory Evaluation of Think and Memory Processes
- **arXiv**: 2608.13420 ([link](https://arxiv.org/abs/2608.13420))
- **Date**: 2026-08-13
- **Category**: Optimization
- **Summary**: Pushes the Think and Memory components of a Cognitive Embodied Agent Architecture onto small language models running at the edge, prototyping a virtual-agent gateway on NVIDIA Jetson Orin NX with Qwen2.5 models at several sizes. Evaluation measures routing accuracy, memory-read performance, and latency, which is the cost/latency angle relevant here. Exploratory rather than conclusive, but it is one of the few datapoints on what agent memory operations cost when the model is small and local.

### OpRAG: A Resource-Deterministic Runtime for GPU-Backed Multi-Stage RAG Workflows
- **arXiv**: 2608.08340 ([link](https://arxiv.org/abs/2608.08340))
- **Date**: 2026-08-08
- **Category**: Optimization
- **Summary**: Locates the cost of agentic RAG in the orchestration layer rather than the model: decoding keeps the GPU busy, but embedding, retrieval, memory access, context construction, and index updates stall around it. OpRAG models each of those stages — memory access included — as an operator with deterministic execution semantics, then applies zero-copy handoff, persistent workers, bounded queues, CPU tokenizer prefetch, batched GPU embedding, and overlapped retrieval/generation. Reports 16-20% gains over competing systems and 17-18% faster execution than framework baselines on Llama3-8B and Mistral-7B at full recall.

### SDAM: Structure-Difference-Aware Memory Evolution for Complex Text-to-SQL
- **arXiv**: 2608.12338 ([link](https://arxiv.org/abs/2608.12338))
- **Date**: 2026-06-03 (announced 2026-08-12)
- **Category**: Optimization
- **Summary**: Argues that memory in text-to-SQL agents is under-designed — it discards historical experience and stores entries with weak structural and schema grounding, so retrieval returns semantically close but structurally wrong precedents. SDAM identifies likely errors through a structure-difference-aware reasoning tree, extracts rules via contradiction-aware reflection, and binds memory to database schemas through a schema-grounded evolution mechanism. Gains are modest (+2.0 BIRD-dev, +0.4 Spider-test), so the value here is the memory-evolution design rather than the headline numbers.

### memorywire: A Vendor-Neutral Wire Format for Agent Memory Operations
- **arXiv**: 2606.01138 ([link](https://arxiv.org/abs/2606.01138))
- **Date**: 2026-05-31 (v4 2026-08-12)
- **Category**: Optimization
- **Summary**: Targets fragmentation across agent-memory frameworks with a JSON-Schema 2020-12 wire format covering five operations (remember, recall, forget, merge, expire) over four memory types (semantic, episodic, procedural, emotional), plus a reference implementation with five backend adapters. Reports recall@5 = 1.000 on gold-ID queries and clean conformance across 80 cells. The authors are upfront that the components (Reciprocal Rank Fusion, consolidation workflows) are established and the contribution is the vendor-neutral packaging, positioned to interoperate with MCP rather than compete with it.

### Handover of In-Context Learning State Across Session Boundaries
- **arXiv**: 2608.14528 ([link](https://arxiv.org/abs/2608.14528))
- **Date**: 2026-08-14
- **Category**: Optimization
- **Summary**: Treats the practical problem of "context is full, continue elsewhere" as a formal question: what is the minimum record a session must hand off so the continuation behaves as if it had the original history. Characterizes the coarsest deterministic sufficient handover under exogeneity, and proposes a three-part record (exact stored decisions, task-justified statistics, retained raw observations). Shows Gaussian linear regression admits finite-dimensional handover while nonparametric settings give upper and lower bounds relating memory size to squared prediction error — a rare theoretical treatment of how memory budget trades against downstream quality.

### When Personal Memory Has No Single Answer: Evaluating LLM Agents under Irreducible Conflict
- **arXiv**: 2608.13921 ([link](https://arxiv.org/abs/2608.13921))
- **Date**: 2026-08-14
- **Category**: Optimization
- **Summary**: Argues personal-memory benchmarks wrongly assume every question has one right answer, hiding whether an agent notices that its stored memories genuinely conflict. TANGLE contributes 541 instances over 40 personas across three conflict types (Context-Partitioned, Behavior-Oscillation, Source-Contradiction) and scores five dimensions including conflict perception and confidence calibration. The pipeline track is the finding that matters for memory design: extraction systems drop the conflict-bearing detail needed to reason about the conflict at all, so the failure originates at consolidation time, not answer time.

### MemoryLake on MemoryArena: A Matched Study of Agent Memory Backends
- **arXiv**: 2608.13883 ([link](https://arxiv.org/abs/2608.13883))
- **Date**: 2026-08-14
- **Category**: Optimization
- **Summary**: Runs a matched comparison of a structured multi-track backend (MemoryLake) against Mem0, text-embedding-3-small vector RAG, and long-context baselines on MemoryArena, which tests interdependent multi-session task completion rather than recall. MemoryLake leads on mathematics, physics, and progressive retrieval, averaging 20.5% versus 13.6% for the best comparator on equal-weight domain averaging. Notably honest about limits: every system scores zero on travel planning, sample sizes are modest, confidence intervals overlap, and no significance tests are reported — so read it as evidence that backend choice is workload-dependent, not as a SOTA claim.

### Ontology-Grounded Project Memory for Coding Agents
- **arXiv**: 2608.13662 ([link](https://arxiv.org/abs/2608.13662))
- **Date**: 2026-08-13
- **Category**: Optimization
- **Summary**: MOOSEDev stores architectural decisions, lessons, constraints, and rationales as typed knowledge-graph records with lifecycle status, provenance, and supersession links, exposed to coding agents over MCP and queried by a neurosymbolic engine that treats the symbolic layer as primary. On a neutral 835-record corpus it returns essentially the full expected answer set (0.98-1.00) on supersession, set-completeness, and negation questions where a production vector-memory tool's top-k retrieval surfaces only 6-27%. Relevance recall and token cost are roughly equivalent, so the gain is specifically on the query classes top-k retrieval structurally cannot serve.

### Demystifying Agent Skills: Why They Work-Until They Don't
- **arXiv**: 2608.14036 ([link](https://arxiv.org/abs/2608.14036))
- **Date**: 2026-08-14
- **Category**: Optimization
- **Summary**: Controlled study over 8,135 trial records on when a procedural-memory (skill) library actually helps, finding that skills work mainly by turning noisy trajectories into procedural anchors that stabilize execution — 65.7% of the measured effect. The result relevant to memory-store design is the retrieval curve: precision collapses from 29.6% at a five-skill pool to 3.3% at 100, so naively growing the store degrades the system. Also characterizes the failure modes (brittle assumptions, incompatible contexts) that make a stored skill actively harmful.

### Evaluating Agentic Learning Harness Capabilities Without Labels via the Scaling Hypothesis
- **arXiv**: 2608.13608 ([link](https://arxiv.org/abs/2608.13608))
- **Date**: 2026-08-11
- **Category**: Optimization
- **Summary**: Addresses a practical blocker for memory/retrieval-based continual learning harnesses in security settings: labeled benchmarks are scarce, stale, and unrepresentative, so practitioners cannot tell whether a harness helps. Proposes scoring a harness by how much a smaller student converges toward a stronger teacher given sparsely sampled corrections, and validates that teacher-relative lift correlates with lift against a held-out gold standard. Also shows LLM-as-a-judge between similarly powered models yields no usable signal, which rules out the obvious cheaper alternative.

### MobileMem: Learning from a Year of Mobile Experiences
- **arXiv**: 2608.13606 ([link](https://arxiv.org/abs/2608.13606))
- **Date**: 2026-08-11
- **Category**: Optimization
- **Summary**: Builds an on-device memory resource from a year of real mobile usage, using a knowledge-grounded synthesis pipeline to turn application sessions into coherent, temporally consistent long-horizon trajectories. Ships text and visual formats covering multi-hop reasoning, temporal analysis, knowledge modification, and preference recognition. The framing is the contribution: it pushes evaluation past memory-as-fact-retrieval toward continuous personal learning from accumulated experience, at a time horizon most benchmarks do not reach.

### TIEM: Temporal Integration of Hypergraph Evidence and Skill Memory for Event-Driven Financial Forecasting
- **arXiv**: 2608.13024 ([link](https://arxiv.org/abs/2608.13024))
- **Date**: 2026-08-13 (v2 2026-08-14)
- **Category**: Optimization
- **Summary**: Identifies an "Evidence Chasm" in memory-augmented forecasting agents, where training-data contamination and temporal leakage inflate reported accuracy above true predictive ability. TIEM responds with timestamp-gated retrieval over an Event-Evidence Hypergraph plus a Case-based Skill Memory of source-tagged temporal skills, fused at reasoning time. The transferable idea beyond finance is treating timestamps as a first-class retrieval gate on the memory store, plus a Name-Date Probe that measures per-model leakage instead of assuming a training cutoff.

### GeoForge: Non-Parametric Self-Evolving Agents for Earth-Observation Reasoning
- **arXiv**: 2608.10494 ([link](https://arxiv.org/abs/2608.10494))
- **Date**: 2026-08-11
- **Category**: Optimization
- **Summary**: Training-free self-evolution that converts completed trajectories into a structured non-parametric execution state, split across three complementary memories: Workflow Graph Memory for global operation order, Action-Level Experiences for local corrections, and an Adapted Skill SOP preserving procedural and data constraints. Retrieval is task-conditioned and applied after the operation space is narrowed by sensing context, and a safety-gated distillation pass converts grounded trajectories into reusable knowledge after each task. The execute-distill-reuse loop improves planning with no backbone updates.

### Persistent Recursive Worlds Enable Autonomous Software Evolution
- **arXiv**: 2608.10450 ([link](https://arxiv.org/abs/2608.10450))
- **Date**: 2026-08-11 (v2 2026-08-12)
- **Category**: Optimization
- **Summary**: Takes the opposite position from most long-horizon memory work: instead of persistent sessions, memories, or shared context, EvoX Genesis makes the *project* persistent and lets agents stay finite-lived, with each local world situated by an accepted version and repository path and only accepted consequences advancing the version history. Evidence is substantial — a Rust C compiler at ~250k tracked lines built over 120+ hours across 1,000+ archived agent episodes for US$44, passing the full c-testsuite, plus continued development across repeated agent replacement. Worth tracking as the strongest current argument that long-horizon continuity can live in the artifact rather than in agent memory.

### MELD: A Protocol for Merging Knowledge Across Distributed Agentic Memories
- **arXiv**: 2608.16357 ([link](https://arxiv.org/abs/2608.16357))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Addresses the case where agents can already share transport and tools but cannot reconcile what they each believe. MELD is a coherence layer over federated agent memories: each incoming claim resolves to insert, merge, relate, conflict, or reject using claim-key identity scope, embedding similarity, and NLI, with all state mutation flowing through authenticated auditable patches and a per-claim status CRDT over pub/sub, so there is no central coordinator and partitions self-heal. On HotpotQA, distributed merging matches centralized recall at roughly 11% less live storage (0.968 AUC merge classifier), with better partition recovery than last-writer-wins.

### QUMem: Personalized Memory for Query-Conditioned User-State Inference in LLM Agents
- **arXiv**: 2608.16168 ([link](https://arxiv.org/abs/2608.16168))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Names three concrete failure modes in personalization memory — rigid segmentation that splits related dialogue, storing heterogeneous information as one undifferentiated unit, and flat top-k retrieval that misses preference patterns. QUMem segments history by semantic continuity and then decomposes each segment into independently retrievable factual, preference, and transferable-insight memories that keep temporal position and source evidence; at inference three sequential agents identify the information need, plan a multi-query retrieval, and infer a temporally valid user state. Reports state of the art on PersonaMem and KnowU-Bench.

### HyperSkill: Self-Evolving LLM Agents via Hypergraph-Structured Skill Memory
- **arXiv**: 2608.16114 ([link](https://arxiv.org/abs/2608.16114))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Argues existing procedural memory discards the compositional relationship between subtasks and the skills that solve them. HyperSkill stores both as node types in a hypergraph whose hyperedges are task trajectories, retrieves along both the subtask and trajectory paths while ranking skills by co-occurrence, and runs periodic structure-informed maintenance that prunes underperforming nodes and consolidates redundant skills via quality-weighted propagation. Gains of up to +11.51 on GAIA and +11.18 on WebWalkerQA against ten memory baselines.

### FTA-Mem: Fact-Time-Affect Anchored Memory for Low-Density Long-Term Dialogue
- **arXiv**: 2608.16303 ([link](https://arxiv.org/abs/2608.16303))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Targets a regime most long-term memory work ignores: emotional-support dialogue, where turns are incomplete, evidence is scattered across many turns, and the user state itself drifts. FTA-Mem uses boundary-preserving window segmentation to recover coherent situation fragments, then encodes each memory unit along factual content, temporal grounding, and affective context. Evaluated on ES-MemEval and LoCoMo, with the paper's own granularity ablation arguing situation-level units strike the better balance between evidence preservation and construction cost.

### HyMem: Hierarchical Context Management for Long-Horizon Agents via Information Isolation
- **arXiv**: 2608.15703 ([link](https://arxiv.org/abs/2608.15703))
- **Date**: 2026-08-16
- **Category**: Optimization
- **Summary**: Diagnoses long-horizon degradation as execution traces and intermediate outputs crowding out high-level planning state, and blames existing compression/retrieval for treating context as one flat layer. HyMem splits context into functional layers, routing complex subtasks into an isolated reasoning module so their byproducts never enter the persistent planning context, while a memory component carries task progress across refreshes as structured summaries. Reports 66.7% and 61.3% average Pass@1 on GAIA and Browsecomp-plus with DeepSeek-V4, +6.1 and +4.7 points over the strongest baseline.

### Mental Model Management: An Operator-Based Framework for LLM Memory
- **arXiv**: 2608.15451 ([link](https://arxiv.org/abs/2608.15451))
- **Date**: 2026-08-16
- **Category**: Optimization
- **Summary**: Proposes treating memory as a compact evolving conceptual model rather than a store of retrievable text passages, maintained by an explicit operator set: knowledge extraction, model retrieval, chunk addition and update, representation reorganization, inconsistency detection, and knowledge derivation. Position-and-framework paper with Evolution Strategies as the worked case study rather than a benchmarked system, but relevant as an explicit consolidation/reorganization account of what memory maintenance should do.

### Harness the Memory: A Holistic Evaluation of Memory Substrates in Memory Agents
- **arXiv**: 2608.15008 ([link](https://arxiv.org/abs/2608.15008))
- **Date**: 2026-08-15
- **Category**: Optimization
- **Summary**: Controlled comparison of seven memory substrate families (retrieval-based through learned) across three model variants, four datasets spanning QA and sequential decision-making, and 26 performance and efficiency metrics. The headline finding is that no substrate dominates: broad retrieval helps long-context factual QA but excessive retrieval actively hurts sequential decision-making by diverting attention from action-relevant information, which the authors read as an argument for dynamic routing over a single fixed memory design.

### LENS: In-Context Search via Latent Evidence Exploration over Dynamic Raw Documents
- **arXiv**: 2608.16185 ([link](https://arxiv.org/abs/2608.16185))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Removes the index-construction step entirely for agents querying document collections that change faster than an index can be rebuilt. LENS maintains a query-conditioned belief over candidate units and explores raw documents under a fixed budget via lexical matching, local analysis, and exploratory moves, with an LLM scoring relevance and progressively concentrating on promising regions. Reaches 62.4% exact match with evidence retrieved in 84.8% of cases, and on unindexed Wikipedia matches a baseline (43.3% vs 42.7%) while grounding answers far more often (84.0% vs 70.7%) — a companion data point to the "raw search rivals structured memory" line of results.

### Don't Drop the BATON: Long-Horizon Robot Manipulation via Agentic Subtask Exploration and Transition-aware Memory
- **arXiv**: 2608.16889 ([link](https://arxiv.org/abs/2608.16889))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Applies agent-memory structure to embodied long-horizon tasks: treating each subtask as an independent exploration unit and banking its solution in memory drops exploration cost from exponential (T^K) to linear (T*K) in the number of stages, with successful subtask solutions later composed into full trajectories. The transition-aware part is where the memory does real work — a verifier agent gates invocation transitions and a handoff mechanism restores entry state between subtasks, addressing the compounding-error failure mode. Reports ~11.6% task-success and 14.9% cumulative-success gains on RoboMemArena with no parameter updates.

### CABLE: Extending the Reach of Memory Retrieval via Complementary Antecedent-Based Linking and Expansion
- **arXiv**: 2608.17911 ([link](https://arxiv.org/abs/2608.17911))
- **Date**: 2026-08-18
- **Category**: Optimization
- **Summary**: Starts from the observation that preserving long-term history does not guarantee later contexts can recover the relevant evidence through a bounded retrieval interface — similarity-based retrieval systematically misses earlier experiences and plans that are semantically distant from the current query. CABLE builds links designed to be *complementary* rather than duplicative: for each new memory it generates targeted queries, retrieves prior memories, discards the semantically obvious candidates a normal retriever would already surface, verifies the rest, and adds only those to a sparse graph used at query time to expand results. Gains are largest exactly where flat retrieval is weakest — evidence distributed across multiple memories or sessions.

### D²ACCI: A Dual-Loop Diagnostic Protocol for Evidence-Preserving Agent Memory
- **arXiv**: 2608.17756 ([link](https://arxiv.org/abs/2608.17756))
- **Date**: 2026-08-18
- **Category**: Optimization
- **Summary**: Addresses why multi-stage memory pipelines (ingestion, retrieval, filtering, generation) are hard to improve: an end-to-end score says a change helped or hurt but not which stage broke. The dual-loop protocol pairs an inner iteration loop with an outer diagnostic gate that promotes, feature-flags, or rejects a memory intervention based on paired evidence, and introduces DCR to measure how localizable a failure actually is. Implemented in MemStack it reports 93.59% on LoCoMo, 90.93% on LongMemEval, and 57.20% on PersonaMem-V2, with diagnostic traces reaching 98-100% DCR@3 against 0% for results-only logs — an argument that memory-system evaluation needs stage-level observability, not just leaderboard numbers.

### On the Fragility of Self-Improving Agents: Variance, Task Order, and Underspecification
- **arXiv**: 2608.18066 ([link](https://arxiv.org/abs/2608.18066))
- **Date**: 2026-08-18
- **Category**: Optimization
- **Summary**: Re-evaluates memory-based self-improving agents across multiple runs and randomized task sequences and finds the reported gains are far less stable than single-run numbers suggest: complex multi-step environments produce noisy evaluations that the self-improvement loop then amplifies, and performance is highly sensitive to task order, meaning prior results leaned on implicit favorable curricula. Manual inspection of agent memory traces the residual failures to task and environment underspecification; adding rubrics and environment feedback narrows but does not close the gap. A useful corrective for the memory-consolidation literature — write-back loops inherit and magnify whatever noise the evaluator has.

### Explicit State Elicitation Is Not Enough: A Controlled Audit of Memory-Policy Classification
- **arXiv**: 2608.17247 ([link](https://arxiv.org/abs/2608.17247))
- **Date**: 2026-08-18
- **Category**: Optimization
- **Summary**: Audits the routing decision at the heart of memory maintenance — whether a retrieved user memory should be used, ignored, updated, or queried — and asks whether forcing the model to state the memory's state explicitly improves that policy. Initial synthetic-dataset gains dissolve under diagnosis: the model was keying on lexical patterns, and on a matched counterfactual test set exposing the four state definitions helps while an isolated explicit state-output field does not significantly improve policy accuracy. Also shows example-level metrics overstate consistency relative to family-level evaluation, so reported memory-policy accuracy in this setting is easy to inflate.

### Memory Is Communication: The Frontier Between Remembering and Signaling
- **arXiv**: 2608.17053 ([link](https://arxiv.org/abs/2608.17053))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Frames memory and inter-agent communication as competing draws on one bounded information budget and proposes a remembering-signaling frontier describing the efficient trade-offs between memory rate and communication rate at a fixed task-performance target. The core hypothesis is that an agent needs less peer communication the more loss reduction it extracts from its own history. Position/early-stage work — preliminary referential-game experiments show repeated targets correlate with shorter successful messages while hidden cyclic predictability does not — but relevant as a budget-allocation framing for multi-agent memory sizing.

### Agent-Native Telemetry: Verifiable State-Delta Evidence for Autonomous Operations
- **arXiv**: 2608.16178 ([link](https://arxiv.org/abs/2608.16178))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Argues operational logs are verbose because they were designed for humans to read, and replaces prose telemetry with state deltas an agent consumes directly: the Agent Telemetry Protocol and State-Delta Evidence Ledger record facts as Transitions, Observations, Relations, and State Checkpoints under cryptographic signing and hash-chaining. Reports 96.4% smaller payloads than OpenTelemetry JSON and 88.8% fewer LLM context tokens, while detecting adversarial storage mutations and resisting prompt injection. Telemetry-framed rather than memory-framed, but it is durable agent-consumed state with both a context-cost and a tamper-evidence result — a close cousin of the ledger-based memory-integrity work already tracked here.

### Ontology-Grounded Project Memory for Coding Agents
- **arXiv**: 2608.13662 ([link](https://arxiv.org/abs/2608.13662))
- **Date**: 2026-08-13
- **Category**: Optimization
- **Summary**: Replaces vector memory with a knowledge graph for the specific memory a coding agent needs — architectural decisions, lessons, constraints, and rationales — carrying lifecycle status, provenance, and supersession, exposed over MCP and queried through the MOOSE neurosymbolic engine. On 835 typed records MOOSEDev hits 0.98-1.00 recall on supersession, set-completeness, and negation queries where a production vector baseline manages only 6-27%, at comparable relevance recall and token cost. The result isolates *which* query classes embedding retrieval structurally cannot serve rather than claiming a general win.

### LoongReflect: Boosting Long-Horizon Reflection in Search Agents via Global Perspective Distillation
- **arXiv**: 2608.11967 ([link](https://arxiv.org/abs/2608.11967))
- **Date**: 2026-08-12
- **Category**: Optimization
- **Summary**: Identifies a credit-assignment mismatch in agent reflection: the decision to reflect is made locally within the current branch, but its value is only visible in the final trajectory outcome. LoongReflect recasts reflection as a memory-control policy over a reversible trajectory tree with explicit reflect and backtrack actions, trained by a fast distillation channel from a privileged teacher alongside a slower outcome-based optimization channel so local decisions align with eventual success. Beats outcome-only RL and self-distillation on RAG and math reasoning benchmarks; relevant as an explicit learned policy over what to keep, revisit, and discard.

### MemFuse: Multi-Source Memory Fusion from Fragmented Observations
- **arXiv**: 2608.18704 ([link](https://arxiv.org/abs/2608.18704))
- **Date**: 2026-08-19
- **Category**: Optimization
- **Summary**: Attacks an assumption baked into most agent-memory benchmarks — that history arrives as one clean textual stream — and instead models evidence scattered across applications, devices, users, and time. MemFuseBench synthesizes controllable scenarios into source-tagged observations, evidence-grounded questions, and adversarial distractors via a Scene-to-Sensor pipeline, isolating temporal reasoning, cross-source fusion, and noise robustness. MemFuse itself keeps source-level evidence in an event-layer atomic memory and clusters related events into a causal fusion graph, so retrieval can assemble fragments while staying traceable to the originating source; best overall across all three LLM settings, with the gain concentrated on cross-source questions.

### Towards Reversible Forgetting: Managing Obsolete Knowledge in Continual Enterprise AI Agents
- **arXiv**: 2608.18177 ([link](https://arxiv.org/abs/2608.18177))
- **Date**: 2026-08-18
- **Category**: Optimization
- **Summary**: Argues continual learning has the objective backwards for deployed agents: in non-stationary settings where policies, tools, and market conditions shift, indiscriminate retention lets obsolete knowledge drive decisions and create negative transfer. Proposes reversible forgetting — active, dormant, and retired memory states plus a reactivation transition — instantiated as a Hysteretic Reversible Memory Controller that accumulates relevance evidence, uses asymmetric thresholds to stop state oscillation, tests reactivation in shadow mode, and gates retirement behind policy. Conceptual/position work, but it makes the distinction between temporary suppression and permanent erasure explicit, which most forgetting policies conflate.

### AutoMem: A Text-Gradient Recursive Self-Improvement Framework for Automated Memory Architectures Search
- **arXiv**: 2608.14621 ([link](https://arxiv.org/abs/2608.14621))
- **Date**: 2026-07-14 (announced 2026-08)
- **Category**: Optimization
- **Summary**: Treats memory design as an architecture search problem over a factored space of 5 encoders, 5 stores, 6 retrievers, and 4 managers, first establishing that no single combination dominates — different tasks and backbones favor different modules by large margins. AutoMem searches that space with two text-gradient components: Experience-Guided Architecture Search proposing candidates from prior search trajectories and reflections, and Failure-Guided Module Diagnosis localizing failures to a specific module and converting them into targeted textual feedback. Beats the strongest human-designed baselines by 2.8 points on average across GAIA, WebWalkerQA, and xBench-DeepSearch, while cutting token cost 14.3% and outperforming much larger random searches within a few guided iterations.

### rEDMRec: Distilling Large Language Model Reasoning into an Editable Experience Memory for Recommendation
- **arXiv**: 2608.18952 ([link](https://arxiv.org/abs/2608.18952))
- **Date**: 2026-08-19
- **Category**: Optimization
- **Summary**: Premised on the observation that reasoning need not be regenerated per call if it can be compressed once into structured memory, rEDMRec distills a teacher LLM's reasoning into four typed, editable experience channels (long-term preference, short-term context, item perception, counterfactual hard-negative comparisons). A memory controller maintains the bank through Add/Delete/Modify/Keep operations refined by K-agent debate, after which a lightweight student ranks candidates by retrieval alone with no further teacher calls. Up to 13.3% over the second-best baseline on ML-1M across three datasets and ten student backbones, with debate-based optimization cutting bank duplication by 7.4 points — an inference-cost-motivated case for editable experience memory.

### The Working Set of a Coding Agent: Coherence Debt in Repository-Scale Tasks
- **arXiv**: 2608.16630 ([link](https://arxiv.org/abs/2608.16630))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Models repository-scale editing as reconstructing a coupled-fact graph where every edit needs facts drawn from either recent context or parametric memory, and names the shortfall coherence debt. Across seven models and five harnesses with information channels supplied and withheld, no model completes unseen-API tasks without both channels, and — the useful negative result — availability decides the outcome while distance does not: a supplied fact helps equally whether it sits near the edit or far away. Harnesses differ enormously in tokens consumed for identical output because of differing rebuild rates, agents fabricate rather than report missing facts, and on SWE-bench-style benchmarks where the model already knows the repo, read-based success predictors stop applying.

### Adaptive Memory and Reflection Multi-Agent System for Medical Question Answering
- **arXiv**: 2608.19029 ([link](https://arxiv.org/abs/2608.19029))
- **Date**: 2026-08-19
- **Category**: Optimization
- **Summary**: Multi-agent medical QA framework in which specialized agents each hold dedicated memory and use reflection-based feedback to retrieve relevant prior cases and improve subsequent reasoning, routing questions through solo, collaborative, or escalated workflows under consensus and ethical-oversight modules. Competitive with baselines on MedQA and MedMCQA; the memory-relevant result is the ablation, which shows agent-specific memory, reflection, and external retrieval are complementary rather than redundant. Application-level rather than a memory-systems contribution, tracked for the per-agent memory partitioning result.

### Toward Reliable Context Compression for Long-Horizon Agents: An Empirical Study of Execution Instability
- **arXiv**: 2608.06503 ([link](https://arxiv.org/abs/2608.06503))
- **Date**: 2026-08-06
- **Category**: Optimization
- **Summary**: Preliminary study showing that recurrent context compression, the standard way to bound context growth in long-horizon agents, systematically weakens the influence of recent interactions — raising blocked actions, repeated exploration, and run-to-run instability. Proposes TRACE, which evaluates each individual compaction event via paired closed-loop continuations from the same environment state and uses the resulting summary preferences to optimize a natural-language compression prompt with all models frozen, improving task performance, multi-run reliability, and context-execution efficiency over compression baselines on AppWorld. Argues for boundary-local (per-compaction) evaluation instead of end-of-episode scoring. Catch-up entry: submitted 2026-08-06 but missed by prior runs.

### Harness Continual Learning: Continual Adaptation Beyond Model Parameters
- **arXiv**: 2608.19013 ([link](https://arxiv.org/abs/2608.19013))
- **Date**: 2026-08-19
- **Category**: Optimization
- **Summary**: Reframes continual learning around the agent's harness — prompts, memories, tools, skills, routing rules — rather than model parameters, and names the failure mode harness-level forgetting: a harness update can break previously reliable behavior even with a frozen model. Instantiates HCL over four execution-facing components (Task Interface, Experience Memory, Capability Map, Adaptive Router) and separates update generation from state commitment via guarded harness evolution, where a Continual Optimizer proposes candidate harnesses from post-execution feedback and a Continual Evaluator commits only after checking current improvement, historical retention, and validity. Over 10% relative gains in multiple settings across textual reasoning, multimodal perception, and open-world interaction; retention sweeps make the stability-plasticity trade-off explicitly tunable. Relevant as the write-side counterpart to retrieval-focused memory work — the ID prior runs failed to resolve when a search summarizer returned a bad 2608.18013.

### Remember, Verify, or Ask? Cross-Family Evaluation of Memory Commitment in LLM Agents
- **arXiv**: 2608.19564 ([link](https://arxiv.org/abs/2608.19564))
- **Date**: 2026-08-20
- **Category**: Optimization
- **Summary**: Targets the memory-clarification boundary — whether interaction-derived information should be persisted durably, used only in the current context, re-verified, or clarified with the user — via MCB (140 primary scenarios plus a 70-item contrast set, with non-author labeling at 97.1% agreement, kappa 0.962) scoring both stated action labels and structured tool-call selection. Across Claude and Qwen, models verify changing facts far more reliably than they ask users to resolve ambiguity (bare Qwen asks on 0/12 clarification items while verifying 12/18 freshness items); few-shot prompting lifts accuracy 0.557 to 0.771 yet clarification recall stays at 0.333, and a policy prompt cuts erroneous persistence 0.243 to 0.100. The methodological finding: label-tool agreement is only 57% (Claude) and 23% (Qwen), so memory write policies evaluated on stated decisions alone are measuring the wrong thing.

### Beyond Memory Majority: Latent-Source Reasoning for Multi-Agent Memory Arbitration
- **arXiv**: 2608.19701 ([link](https://arxiv.org/abs/2608.19701))
- **Date**: 2026-08-20
- **Category**: Optimization
- **Summary**: Identifies Memory Correlation Bias in long-term multi-agent systems: retrieved memories are combined by voting or weighting as if independent, but memories inheriting a common upstream source or shared bias get counted repeatedly and manufacture false majorities. CAMA estimates the number of genuinely independent evidence sources by combining neural dependency inference with symbolic priors, then learns a sequential recovery policy that actively retrieves alternative evidence or traces upstream sources before deciding, trading retrieval cost against evidence sufficiency. Relevant to both axes — it is a retrieval-cost-aware arbitration mechanism, and correlated-source inflation is the same primitive a poisoner exploits when seeding many mutually reinforcing entries.

### Can Agent Memory Systems Track Evolving State?
- **arXiv**: 2608.19652 ([link](https://arxiv.org/abs/2608.19652))
- **Date**: 2026-08-20
- **Category**: Optimization
- **Summary**: Argues existing memory benchmarks over-index on recall-shaped retrieval and defines state tracking instead: when facts, constraints, and decisions are revised over a long interaction, answers must reflect the current state rather than a superseded one. StateMemBench (234 multi-session scenarios, two conversation-length regimes) grades against a closed pool that separates current-state, superseded-state, and other failures by construction, and existing memory systems, retrieval baselines, and long-context baselines all struggle. StateMem, which explicitly tracks supersession and relational dependencies, improves current-state accuracy 1.8x over the strongest same-backbone baseline (0.205 to 0.363, DeepSeek-V4-Flash) and 1.6x over the strongest memory system (0.149 to 0.233, Qwen-3.5-9B); applied as a lightweight single-call wrapper it lifts six existing backends by +32 to +67 points, of which a length- and cost-matched control attributes +15 to +32 to state structure rather than added context.

### ReCache: Efficient KV Cache Reuse and Compression for Tool-Augmented LLM Agents
- **arXiv**: 2608.19662 ([link](https://arxiv.org/abs/2608.19662))
- **Date**: 2026-08-20
- **Category**: Optimization
- **Summary**: Attacks a concrete waste in agentic serving: tool and skill schemas recur across requests in different combinations and orders, so standard prefix caching cannot reuse their KV states. Resource-wise attention removes cross-resource interactions and assigns resource-local positions to produce composition-invariant KV blocks, then resource visibility is restricted to contribution-selected layer/KV-head-group routes and pruned structurally and semantically down to invocation-critical fields. On a benchmark assembled from seven public tool- and skill-use datasets including resource-disjoint tests, resource-wise attention matches dense invocation quality (82.3% vs 82.4% Inv-F1) at a 3.655x time-to-first-token speedup, and the full framework cuts allocated KV-tensor memory 92.43% while accelerating attention 1.423x.

### Break It Down, Pass It On: Cross-Task Skill Transfer in LLM Agents
- **arXiv**: 2608.20274 ([link](https://arxiv.org/abs/2608.20274))
- **Date**: 2026-08-20
- **Category**: Optimization
- **Summary**: Controlled study of how skill-memory induction granularity and format determine whether reuse helps or hurts, along the two axes existing methods differ on: task-level vs subtask-level induction, and text vs code skill format. Task-level skills mostly push performance *below* the agent's no-memory baseline while subtask-level skills raise it above on average, and text transfers better than code. Proposes a skill utility score combining specificity (how closely a skill matches real tasks) with abstractness (how evenly its relevance spreads); neither predicts success alone but their combination correlates consistently with transferred-skill task success, and it is computable from skills and task descriptions alone — a pre-execution diagnostic for pruning a skill memory before it degrades the agent.

### MemTrapBench: Benchmarking Cognitive Traps in LLM Memory Use
- **arXiv**: 2608.20202 ([link](https://arxiv.org/abs/2608.20202))
- **Date**: 2026-08-20
- **Category**: Optimization
- **Summary**: Argues memory evaluation measures the wrong thing: benchmarks score extraction and retrieval accuracy, while the damaging case is a memory that is faithfully stored *and* semantically relevant yet still distorts the current task. MemTrapBench isolates two such memory-induced cognitive traps — Reasoning Fixation and Belief Distortion — and finds every evaluated memory strategy underperforms the no-memory setting across model families, the strongest still losing more than 10%. Proposes AdaptiveMem, an inference-time steering method that avoids the traps without giving up standard-benchmark performance.

### Optimal Skill Selection for LLM Agents with Provable Bicriteria Guarantees
- **arXiv**: 2608.19993 ([link](https://arxiv.org/abs/2608.19993))
- **Date**: 2026-08-20
- **Category**: Optimization
- **Summary**: Casts loading reusable skills into a bounded context window as a constrained optimization — maximize a monotone submodular benefit minus a context penalty under a token budget — rather than the top-k similarity retrieval that skill routers actually use, which wastes budget on redundant or marginal entries. Best Prefix Selection (BPS) solves it in polynomial time with what the paper reports as the first bicriteria approximation guarantees for skill selection. On a controlled BigCodeBench variant it reaches 0.73 task success against 0.20-0.52 for baselines while spending 28% fewer tokens than the strongest alternative.

### StreamSoccer: Event-Driven Memory for Streaming Soccer Commentary
- **arXiv**: 2608.19723 ([link](https://arxiv.org/abs/2608.19723))
- **Date**: 2026-08-20
- **Category**: Optimization
- **Summary**: Replaces frame- or token-indexed history with event memory as the intermediate representation for an unbounded live stream, explicitly modeling event lifecycles and pairing a fixed-budget active memory over the incoming stream with consolidation of older history. A single generator serves three temporal query modes (describe now, summarize recent play, recall earlier moments) and a scheduler decides when to speak or stay silent; CIDEr is 38.62/23.96/17.39 across the three horizons, first on two tracks. The load-bearing efficiency result for long-horizon memory: per-minute RTF p95 stays at 0.10-0.22 with no sustained growth as match history accumulates.

### Compress and Forget: bitsandbytes Quantization Amplifies Proactive Interference in LLMs
- **arXiv**: 2608.18578 ([link](https://arxiv.org/abs/2608.18578))
- **Date**: 2026-08-19 (v2 2026-08-20)
- **Category**: Optimization
- **Summary**: Measures what weight quantization costs the memory workload specifically: retrieving a value that has been repeatedly overwritten, where accuracy degrades as prior overwrites accumulate (proactive interference). Across three instruction-tuned models at FP16/INT8/INT4-NF4 via bitsandbytes, INT4 significantly reduces high-interference accuracy in every model (one case 81.0% to 68.3%), INT8 imposes smaller penalties in two of three, and the effect is specific to semantically similar distractors and traceable to the quantized backbone rather than the output layer. Relevant because agent memory is exactly the "long, updatable, semantically dense context" regime where cheap quantization is normally assumed free.

### From Retrieved Context to Runtime Control: Adaptive Compression for Edge-based RAG
- **arXiv**: 2608.19535 ([link](https://arxiv.org/abs/2608.19535))
- **Date**: 2026-08-20
- **Category**: Optimization
- **Summary**: Profiles where retrieval-augmented generation actually spends its budget on an edge device (NVIDIA Jetson AGX Thor), finding generation dominates at roughly 90% of latency and 91% of GPU energy for medium-sized models, so compressing retrieved context is the lever that matters. Intermediate compression ratios cut GPU energy up to 53.2% and SoC energy up to 48.2% with negligible quality loss, and the paper argues the compression rate should be a runtime control driven by device telemetry and workload rather than a fixed hyperparameter. Relevant as cost/latency-side evidence that retrieval-memory budgets should be adaptive rather than statically tuned.

### LT-Mem: Volatility-Aware Spatio-Temporal Memory for Lifelong Scene Understanding
- **arXiv**: 2608.19059 ([link](https://arxiv.org/abs/2608.19059))
- **Date**: 2026-08-19
- **Category**: Optimization
- **Summary**: Treats retention as a per-object policy problem across robot sessions: a SLAM backbone registers observations, a reasoning layer decides how each memory evolves via deterministic evidence scoring and volatility (how likely an object is to move or change), and a Tri-Memory structure (Live, Delta, Meta) keeps current state without discarding history. Released with LT-VQA, a multi-session recording plus temporal QA dataset, and reported to beat baselines on all metrics while consuming an order of magnitude fewer tokens. Relevant as an explicit forgetting/consolidation strategy where the retention decision is conditioned on volatility rather than recency.

### MoNe: Modular Neural Memory for Efficient Long Context Inference
- **arXiv**: 2608.17616 ([link](https://arxiv.org/abs/2608.17616))
- **Date**: 2026-08-18
- **Category**: Optimization
- **Summary**: Bolts a lightweight fast-weight memory module onto a frozen pretrained Transformer, writing fixed-size context segments into it by test-time layer-localized gradient updates so that at query time keys and values are generated from the query tokens alone and the context is never re-read. This separates preprocessing from query cost — O(N) preprocessing, O(1) query, peak GPU memory independent of context length N — cutting compute and peak memory roughly 80% versus in-context learning at 128K tokens for 6.4% added parameters, and generalizing past the native window on RULER needle-in-a-haystack and word extraction. Relevant as the compression/retrieval-efficiency alternative to keeping long agent history in context.

### ArborMem: Navigating Interaction States with Memory Forests
- **arXiv**: 2608.17534 ([link](https://arxiv.org/abs/2608.17534))
- **Date**: 2026-08-18
- **Category**: Optimization
- **Summary**: Argues long-running assistants get memory access wrong by asking "what is relevant?" before asking "which prior interaction state does this turn resume?", and represents the conversation as a navigable forest where each branch is a locally coherent trajectory that may be interrupted and later revisited. For each input ArborMem localizes the state, restores branch-local context, and augments it with reusable cross-branch evidence, avoiding conflation of semantically similar but structurally distinct threads. Beats the strongest baselines by 3.36-10.31 points on LongMemEval, LoCoMo and BEAM 100K plus 5.0 points on its new BranchMemEval diagnostic, with the margin widening under constrained read budgets and complete queries staying under half a second.

### Cross-Model Memory Transfer via Target-Side Reader Adaptation
- **arXiv**: 2608.17050 ([link](https://arxiv.org/abs/2608.17050))
- **Date**: 2026-08-17 (v2 2026-08-19)
- **Category**: Optimization
- **Summary**: Asks whether an external memory table built for one backbone can be reused on another, isolating hashed memory as a middle ground between non-parametric retrieval and parametric adaptation and testing whether the frozen table or the target-side reader is the binding constraint. Finds learned memory content and correct addressing both matter but the transferred table only becomes useful through a reader aligned to the target model; a dual-layer four-branch reader reaches an average 38.8 on QA benchmarks, substantially closing the same-model/cross-model gap. Relevant because it makes a memory store a portable artifact rather than a per-model rebuild cost.

### Cost Scales with Change, Not Corpus Size: Incrementally Maintaining an Evolving Semantic Substrate
- **arXiv**: 2608.16621 ([link](https://arxiv.org/abs/2608.16621))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Compiles corpus semantics once at ingestion into a compact queryable substrate and then maintains it incrementally instead of reconstructing meaning per query, using incremental low-rank updates rather than full SVD. Maintenance cost is shown to scale with the amount of change rather than corpus size — 33.7x cheaper per update and 23.8x cheaper overall on their test case, within floating-point tolerance of the rebuilt substrate — and a Procrustes alignment absorbs an embedding-model swap by re-embedding only about 10% of documents. Relevant to the write-side economics of a retrieval memory whose contents keep changing.

### What Does Context Compression Cost an Agent? Interaction Costs Unrevealed by Task-Completion Metrics
- **arXiv**: 2608.16370 ([link](https://arxiv.org/abs/2608.16370))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: Shows the standard way of evaluating context compression hides its actual price: under a controlled protocol across three models, two environments and varying compression severity, task completion stays statistically flat while retrieval calls climb sharply, because dropped state has to be reacquired. For GPT-5.5 at 5x compression, completion moves 80% to 85% (p = 1.0) while retrieval goes from 21.0 to 63.9 calls (p = .002). Relevant as a direct caution to the compression literature — completion-only benchmarks score a lossy memory policy as free when it is in fact paying in interaction cost.

### Remember Smarter: Visual History Compressor and Hyperbolic Experience Space for Robotic Memory
- **arXiv**: 2608.15269 ([link](https://arxiv.org/abs/2608.15269))
- **Date**: 2026-08-15
- **Category**: Optimization
- **Summary**: Gives a vision-language-action policy both recent observations and past successful experience without growing the context window, via a visual branch that compresses multi-view patch histories with bidirectional spatial and causal temporal Mamba and an experience branch that stores successful states in hyperbolic space, asynchronously converting retrieved experience into geodesic prompt tokens so retrieval never blocks action inference. Integrated with pi0 it lifts LIBERO-Plus from 53.6% to 70.6%, with real-world gains on tasks designed to test memory retention and experience reuse. Relevant as a compression-plus-retrieval design for embodied long-horizon memory under a hard context budget.

### Weighted Memory Tree: Remembering What Matters for Long-Horizon LLM Agents
- **arXiv**: 2608.20631 ([link](https://arxiv.org/abs/2608.20631))
- **Date**: 2026-08-21
- **Category**: Optimization
- **Summary**: Organizes an agent's execution history as a task/subtask/action hierarchy and attaches a dynamic retention score to every element, updated by event-based writes and selection-based decay so low-utility content is suppressed rather than accumulated. On GAIA-Text across several backbones this gains roughly 10 accuracy points over linear memory while cutting token usage by about a third, and a corrupted-memory experiment shows the retention scoring also limits how far unreliable entries propagate. Relevant as a retention-policy result: the paper's claim is that selective maintenance, not exhaustive storage, is what makes long-horizon memory pay.

### ForeDreamer: A Self-Evolving Dual-Agent Memory Architecture for Future Event Prediction
- **arXiv**: 2608.20920 ([link](https://arxiv.org/abs/2608.20920))
- **Date**: 2026-08-21
- **Category**: Optimization
- **Summary**: Splits agent memory along a lifetime boundary — question-scoped factual memory built from open-web evidence for the current forecast, versus experiential memory that persists across episodes — and assigns a dedicated subagent to convert raw search results into the factual store while the primary agent searches and predicts. Experiential memory then evolves along two tracks, one improving forecasting decisions and one improving how factual memory is constructed, closing the loop between what is remembered and how it is written. Evaluated on Prophet Arena and FutureX and accepted to EMNLP 2026 Findings; relevant as a concrete architecture for separating volatile evidence from durable experience.

### DreamBench-SWE: A Multi-Session Memory-Hygiene Benchmark for Software Agents
- **arXiv**: 2608.20664 ([link](https://arxiv.org/abs/2608.20664))
- **Date**: 2026-08-21
- **Category**: Optimization
- **Summary**: Benchmarks whether a software agent actually carries forward what an earlier session established, using executable hidden oracles so a later task can only pass if the right facts survived the session boundary. The audit run separates conditions cleanly — no external memory 11.7%, verbatim event logging 45.6%, one hosted memory configuration 53.9% — while the initial run found no meaningful difference between two hybrid configurations. Notably careful about what it does not show: no ordering among memory-bearing approaches, no cross-product generality, and no claim that external memory always beats verbatim logging, which makes it useful as a measurement instrument for multi-session retention rather than a leaderboard.

### Dual-Cache Latent Space Communication between Heterogeneous Language Models
- **arXiv**: 2608.20617 ([link](https://arxiv.org/abs/2608.20617))
- **Date**: 2026-08-20
- **Category**: Optimization
- **Summary**: Treats inter-agent knowledge sharing as a KV-cache translation problem rather than a text-passing one: XKV pools information from both models' caches via learned-query attention and builds a joint cross-layer memory by self-attention, handling models that differ in depth, KV-head count, head dimension and tokenizer while leaving both frozen. Gains 4.6 EM and 4.2 F1 over the prior best on ROPES with 76% fewer parameters, translating a cache in 5.8 ms versus 59.9 ms (10.3x), and running end-to-end 26% faster than LCF-X and 6.8x faster than communicating in text. Relevant as the cost/latency case for keeping multi-agent memory in latent form instead of serializing it back to tokens.

### Token Optimization and Context Window Management in Multi-Agent AI Workflows
- **arXiv**: 2608.17188 ([link](https://arxiv.org/abs/2608.17188))
- **Date**: 2026-08-17
- **Category**: Optimization
- **Summary**: An engineering-layer account of what actually reduces token cost and latency in deployed multi-agent workflows, given as six patterns: context stratification, fetch-once/process-locally, schema-contracted prompts, token-aware fallback chains, semantic caching, and inter-agent communication compression — together cutting cold-load latency from 3.5-10.5 minutes to 61-116 seconds at an estimated 60-70% token reduction. A separate controlled study over 2,420 trials and 11 model configurations finds context composition is not monotone in relevance: adding low-relevance items alongside high-relevance ones improved accuracy by +0.077 over high-relevance-only. Relevant as a caution against retrieval policies that maximize precision, plus a reusable pattern set for the retrieval-cost side of agent memory.

### Mem++: Non-Destructive Memory for Long-Term Organizational LLM Agents
- **arXiv**: 2610.02002 ([link](https://arxiv.org/abs/2610.02002))
- **Date**: 2026-10-01
- **Category**: Optimization
- **Summary**: Instead of compressing documents at write time, Mem++ stores every organizational document whole with its date and author and defers extraction to read time, retrieving only documents dated up to the time a question asks about and fusing lexical and semantic rankings. Outperforms existing memory systems on organizational benchmarks. Relevant as a counterpoint to lossy write-time consolidation: cheap non-destructive writes plus temporally filtered retrieval.

### MemFit: Efficient Long-Term Agentic Memory
- **arXiv**: 2610.00872 ([link](https://arxiv.org/abs/2610.00872))
- **Date**: 2026-10-01
- **Category**: Optimization
- **Summary**: Removes the LLM from the memory write path: each conversational turn is stored verbatim in an append-only store with near-instantaneous LLM-free insertion, indexed by segment summaries, and retrieved with an LLM-free multi-path strategy combining lexical and semantic signals with cross-encoder reranking over caption-augmented episodes (text and multimodal). Reports state-of-the-art results on three benchmarks with much lower memory-construction overhead. Relevant as a direct attack on the cost and latency of LLM-driven memory consolidation.

### Heavy-Tailed Memory Traces in Long-Horizon Language Agents
- **arXiv**: 2610.00010 ([link](https://arxiv.org/abs/2610.00010))
- **Date**: 2026-07-09 (as listed on the abs page)
- **Category**: Optimization
- **Summary**: Shows that retrieval from an agent's external memory concentrates on a small core of frequently used states while rare states form a long tail, with the shape depending on policy type, and proposes the Core-Tail World Model (CTWM) memory controller that splits budget between core and tail states, yielding a 5.9% prompt-token reduction and 13.6% lower tail prediction error. Relevant as a retrieval-distribution signal usable for token-efficient memory budgeting.

### Remember by Asking: Retrieval-Induced Memory Evolution for LLM Agents
- **arXiv**: 2609.34438 ([link](https://arxiv.org/abs/2609.34438))
- **Date**: 2026-09-28
- **Category**: Optimization
- **Summary**: RIME builds long-term memory by having the agent ask generic self-questions, retrieve focused dialogue evidence, and fold it with local context and prior memories into an evolving memory bank, rather than compressing interactions in a single pass. At inference, when the compressed memory is insufficient, it pulls back source dialogue context to recover omitted details without reprocessing full histories. Relevant as a compression scheme with a targeted recovery path for lossy memory.

### The Epistemics of Agent Memory: Measuring, and Governing, the Consolidation Decision in Long-Horizon LLM Agents
- **arXiv**: 2609.33013 ([link](https://arxiv.org/abs/2609.33013))
- **Date**: 2026-09-26
- **Category**: Optimization
- **Summary**: A four-phase study of the consolidation decision — what to keep, compress, abstract into skills/rules, or forget — moving from measuring retention to learning when and at what abstraction level to promote experience under a token budget (reported +22.7% task success at 7x compression), then adding governance for poison-resistance and auditability. Also finds consolidation-quality metrics do not reliably predict transfer accuracy. Relevant as a budgeted consolidation/forgetting policy with security governance attached.

### Memory Control Signals Emerge Before Action in Long Horizon Agents
- **arXiv**: 2609.27286 ([link](https://arxiv.org/abs/2609.27286))
- **Date**: 2026-09-23
- **Category**: Optimization
- **Summary**: Finds that agents' internal representations already encode compression and recall needs before they act, and uses this in PaMER, which combines state-guided compression with evidence retrieval to substantially cut context consumption while maintaining task performance across benchmarks. Relevant as a way to trigger memory compression and recall from internal signals instead of fixed heuristics.

### Retrieval-Driven Memory Reconsolidation for Long-Term LLM Agents
- **arXiv**: 2609.16053 ([link](https://arxiv.org/abs/2609.16053))
- **Date**: 2026-09-13
- **Category**: Optimization
- **Summary**: REALM models long-term agent memory as a lifecycle: memories are organized into a cognitive graph and continually reorganized using retrieval feedback, inspired by reconsolidation in neuroscience, improving results on memory-intensive benchmarks. Relevant as a retrieval-feedback consolidation policy for long-horizon memory management.

### Compact-Memory LLM Agents via Online Max-Member Clustering and Atom-Aware Packing
- **arXiv**: 2609.04915 ([link](https://arxiv.org/abs/2609.04915))
- **Date**: 2026-09-04
- **Category**: Optimization
- **Summary**: RSM-full combines cosine-gated max-member merging of memories with grouped, atom-aware context packing to keep long-horizon agent memory compact, reaching 83% of full-context quality at 32% of the token cost under a 4k budget on AMA-Bench and RealMem and outperforming comparable streaming-clustered baselines. Relevant as an online memory-compression method with explicit quality/token trade-offs.

### The Compaction Cliff in Long-Running AI Agent Memory
- **arXiv**: 2608.22752 ([link](https://arxiv.org/abs/2608.22752))
- **Date**: 2026-08-24
- **Category**: Optimization
- **Summary**: Shows that repeated context compaction in long-running agents silently drops critical knowledge — only 10% of safety rules survive five compaction rounds — and proposes Knowledge Triage, three operators that classify knowledge types and route each through its own retention policy, substantially improving preservation and behavioral compliance across medical, retail and airline domains. Relevant as a type-aware forgetting policy for memory compaction.

### LAM: Efficient Lossy Agent Memory Framework With A Retrieval-Score Error Bound
- **arXiv**: 2609.32256 ([link](https://arxiv.org/abs/2609.32256))
- **Date**: 2026-09-26
- **Category**: Optimization
- **Summary**: Replaces LLM-based summarization with a deterministic deduplication rule that carries a substitution bound on retrieval-score perturbation, plus a memory manager that preserves cached prompt prefixes; removes 22.47% of observation tokens while retaining 99.984% of measured evidence. Relevant as a provably bounded, LLM-free memory-compression method.

### MemForest: Efficient Agent Memory Management via EventTree Partitioning and Progressive Merging
- **arXiv**: 2609.08273 ([link](https://arxiv.org/abs/2609.08273))
- **Date**: 2026-09-08
- **Category**: Optimization
- **Summary**: Partitions agent history into event-centric units and progressively merges redundant nodes along maximum spanning trees, retaining 97.1% of original performance while compressing 50% of memory, with 1.89x-2.24x retrieval speedups in unimodal and multimodal settings. Relevant as a structured compression scheme trading little accuracy for smaller memory and faster retrieval.

### Agentsensus: Consensus-Compressed Shared Memory for Multi-Agent Story Worlds
- **arXiv**: 2609.32297 ([link](https://arxiv.org/abs/2609.32297))
- **Date**: 2026-09-26
- **Category**: Optimization
- **Summary**: In multi-agent simulations, merges records of the same event observed by several agents into a single record owned by all witnesses, yielding 22-44% fewer memory entries than the closest baseline across four narrative settings. Relevant as deduplication-based compression of shared multi-agent memory.

### Just-In-Time Agent Memory with Runtime Agentic Research
- **arXiv**: 2609.34385 ([link](https://arxiv.org/abs/2609.34385))
- **Date**: 2026-09-28
- **Category**: Optimization
- **Summary**: JAM keeps complete raw histories in a hierarchical page store with compact navigational summaries and defers memory construction to query time, where a trained Researcher iteratively retrieves and integrates evidence. Outperforms ahead-of-time memory systems while being substantially more efficient than prior trained agentic-memory approaches. Relevant as a lazy-construction strategy for long-horizon memory cost.

### Just-in-Time Memory: Learning to Curate Task-Adaptive Memory for LLM Agents
- **arXiv**: 2609.27334 ([link](https://arxiv.org/abs/2609.27334))
- **Date**: 2026-09-23
- **Category**: Optimization
- **Summary**: JitMem moves memory curation from write time to read time, synthesizing task-adaptive summaries from raw trajectories when a query arrives and training the curator directly on task success; reports gains of 16.2, 16.3 and 3.9 points on three benchmarks, with even untrained curation beating learned write-time methods. Relevant as a long-horizon memory-management policy that avoids lossy upfront consolidation.

### Memory Consolidation Flattens the Temporal Shape of User Facts
- **arXiv**: 2609.36457 ([link](https://arxiv.org/abs/2609.36457))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: Introduces the LAPSE benchmark and shows that memory writers in systems such as mem0, Graphiti and Letta strip aspectual cues during consolidation (e.g. "I am driving" becomes "drives"), which misleads downstream readers about whether facts are still current. Relevant as a documented failure mode of consolidation strategies in long-term agent memory.

### Stashbird: Efficient Speaker-Indexed Memory for Conversational Agents
- **arXiv**: 2609.34242 ([link](https://arxiv.org/abs/2609.34242))
- **Date**: 2026-09-28
- **Category**: Optimization
- **Summary**: Organizes conversational memory into episodic records, semantic relations and community summaries linked by explicit provenance with incremental updates, using 76.4x fewer ingestion prompt tokens than Graphiti and 8.1x fewer retrieval prompt tokens than a reproduced Hindsight baseline on LoCoMo at competitive accuracy. Relevant as a cost-efficient memory construction and retrieval design.

### Mnemon: Raw Records, Fast Judgments, Slow Thoughts
- **arXiv**: 2609.36059 ([link](https://arxiv.org/abs/2609.36059))
- **Date**: 2026-09-28
- **Category**: Optimization
- **Summary**: Splits memory work into fast record judgments by a small decision model and slow search, answering and background consolidation by an LLM, reaching 91.7% on LoCoMo with minimal context while cost grows only 1.11x as history scales from 100K to 10M tokens. Relevant as a dual-process design for scalable, low-cost long-horizon memory.

### Decoupling Memory from Context: Structured Memory for Token-Efficient Test-Time Continual Learning
- **arXiv**: 2610.02687 ([link](https://arxiv.org/abs/2610.02687))
- **Date**: 2026-10-02
- **Category**: Optimization
- **Summary**: GraphMemory accumulates, refines and links reusable strategies in a graph and retrieves only the relevant subgraph per query, keeping retrieved memory size constant as examples accumulate instead of appending to context. Matches baseline performance with roughly 81-85% fewer memory-construction tokens. Relevant as a token-efficient memory structure for continual-learning agents.

### Continual Graph Memory for Mathematical Research Agents
- **arXiv**: 2610.02945 ([link](https://arxiv.org/abs/2610.02945))
- **Date**: 2026-10-02
- **Category**: Optimization
- **Summary**: Ansatz organizes facts, plans and counterexamples from long research trajectories into a unified graph with dependency-aware retrieval, an evidence-sensitive curator that distills lessons, and scoped recall to avoid uncritical reuse; it closes all ten First Proof Second Batch problems and several open problems. Relevant as a long-horizon memory management and consolidation design for research agents.

### DyadMem: A Long-Term Memory Benchmark of How Agents Work with Users
- **arXiv**: 2610.03020 ([link](https://arxiv.org/abs/2610.03020))
- **Date**: 2026-10-02
- **Category**: Optimization
- **Summary**: A benchmark of 3,065 episodes, 50,961 sessions and 61,210 QA instances on relationship-specific user memory, with the URAM framework for user-conditioned agent memory. Across 20 models, performance drops sharply when agents must capture and retrieve details themselves, and frontier models show incomplete recall and unsafe deletion. Relevant for evaluating long-term memory management and forgetting behavior.

### APDMem: Agent-Controlled Progressive Disclosure for Query-Adaptive Long-Term Memory
- **arXiv**: 2610.02472 ([link](https://arxiv.org/abs/2610.02472))
- **Date**: 2026-10-01
- **Category**: Optimization
- **Summary**: Organizes conversation history into four levels (thematic summaries, personalized facts, turn notes, raw messages) and lets a controller descend only as deep as each query needs, reaching strong LongMemEval results while accessing only 8% of conversations. Relevant as a cost-fidelity trade-off mechanism for long-term memory retrieval.

### SEDIMA: Cross-Run Hierarchical Insight Memory for Evolutionary Search Agents
- **arXiv**: 2610.02361 ([link](https://arxiv.org/abs/2610.02361))
- **Date**: 2026-10-01
- **Category**: Optimization
- **Summary**: Distills raw traces of LLM-driven evolutionary search into natural-language insights, clusters them hierarchically by semantic similarity, and retrieves them in later runs, improving AlgoTune by 5.5% and ALE-Bench LITE by 6.6% and needing 32.3% fewer iterations on OpenEvolve. Relevant as cross-run memory consolidation that cuts redundant exploration cost.

### Beyond Memory: Harnessing Long-Horizon Agents with Explicit Belief States
- **arXiv**: 2610.01415 ([link](https://arxiv.org/abs/2610.01415))
- **Date**: 2026-10-01
- **Category**: Optimization
- **Summary**: PoS maintains an explicit belief state of current world estimates and unresolved objectives, checks its consistency, and detects and recovers from "belief trapping", outperforming baselines on four benchmarks with three backbones. Relevant as a long-horizon context-management alternative to plain history retention and compression.

### Madeleine: Learning Involuntary Recall for Conversational Memory from Simulated Lives
- **arXiv**: 2610.01118 ([link](https://arxiv.org/abs/2610.01118))
- **Date**: 2026-10-01
- **Category**: Optimization
- **Summary**: Trains an encoder offline on data from an LLM life simulator to surface contextually relevant memories without on-demand LLM reasoning; it matches HyperMem (52.9 on LoCoMo-Plus) with zero LLM calls and about 1/21 of the context tokens, and lifts HyperMem to 66.6 and T-Mem by 26.2 points when combined. Relevant as a low-cost learned retrieval method for conversational memory.

### What Should an Agent Remember? Disentangling Retention from Retrieval in Bounded-Memory Evaluation
- **arXiv**: 2610.00366 ([link](https://arxiv.org/abs/2610.00366))
- **Date**: 2026-09-30
- **Category**: Optimization
- **Summary**: Separates retention (what to keep) from selection (what to surface) in a 300-episode bounded-memory benchmark, showing that most of a 68.7-point apparent gap comes from access differences and that all 319 failures under bounded recency come from eviction, not ranking. Recommends reporting retention and selection metrics separately. Relevant to evaluating forgetting and retention policies.

### Persistent Context Graphs for Efficient Memory Compaction in LLM Agents
- **arXiv**: 2609.40118 ([link](https://arxiv.org/abs/2609.40118))
- **Date**: 2026-09-30
- **Category**: Optimization
- **Summary**: ReCAP stores attention-derived importance scores and dependency links in a lightweight persistent context graph and selects relevant history per request without extra model inference, cutting compaction and restoration latency by about 95% versus summarization and halving historical context on code benchmarks while improving accuracy by 19.8-41.2 points over full history. Relevant as an inference-free memory compaction method.

### MemCodex: Self-Programming Hierarchical Memory for Language Agents
- **arXiv**: 2609.39765 ([link](https://arxiv.org/abs/2609.39765))
- **Date**: 2026-09-30
- **Category**: Optimization
- **Summary**: Evolves the programs governing construction, indexing, retrieval and routing of each layer of a hierarchical memory (summaries, relational knowledge, skills, latent memory) and traverses from general to specific until evidence suffices, giving 10.1% relative task-success gains, 3.4x fewer context tokens and 2.1x faster inference. Relevant as adaptive, cost-efficient memory organization.

### RefCon: Iterative Refinement and Contrastive Memory Extraction for Context-Evolving Agent
- **arXiv**: 2609.39143 ([link](https://arxiv.org/abs/2609.39143))
- **Date**: 2026-09-30
- **Category**: Optimization
- **Summary**: Improves test-time memory extraction from long interactions by combining sequential self-refinement with parallel self-contrast, gaining 21.6% on ACE and 16.6% on ReMe (35.5% on ReasoningBank with the DivCon variant) while keeping efficiency favorable. Relevant as a memory construction and consolidation technique for self-evolving agents.

### TAGGRAPH: Tag-Augmented Graphs for Graph Retrieval of Agent Persistent Histories
- **arXiv**: 2609.38353 ([link](https://arxiv.org/abs/2609.38353))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: A controlled comparison of graph traversal, AdaptiveGraph, BM25 and OpenClaw retrieval over shared 5W-extracted conversational memories; on LongMemEval-S, BM25 (0.867 MRR) beats AdaptiveGraph (0.844), and extraction quality and vocabulary normalization drive many graph failures. Relevant as evidence on when graph retrieval pays off for agent memory.

### When Should Agents Check External State? Budgeting Observations for Stored Intentions
- **arXiv**: 2609.37125 ([link](https://arxiv.org/abs/2609.37125))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: BudgetPM learns when an agent should verify stored prospective-memory intentions under an observation budget, with static and sequential policies that keep 99.9-100% quality using 42-54% fewer observations and outperform adapted Mem0 and PMA. Relevant as cost reduction for maintaining agent memory consistency with the world.

### Traverse: Learning When to Remember, Reset, and Redirect for Long-Horizon Web Search
- **arXiv**: 2609.37082 ([link](https://arxiv.org/abs/2609.37082))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: Gives a search agent a Seal Memory tool for active context management across criterion-definition, search and verification phases, and fixes a training pathology ("Seal Collapse") by training only the post-management segment; the 35B model scores 72.83 on BrowseComp. Relevant as learned long-horizon context and memory management.

### UpliftMem: Learning Set-Level Uplift for Agent Memory Retrieval
- **arXiv**: 2609.36805 ([link](https://arxiv.org/abs/2609.36805))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: Scores memory sets by their execution uplift over a no-memory executor, choosing which alternatives to probe during training with an EVSI criterion and then using a shared scorer with no test-time probing; it beats baselines on ALFWorld, WebShop and BigCodeBench. Relevant as a feedback-efficient way to learn which memories to retrieve.

### ReMem: Rethinking Perception and Memory in Long-Context Recommendation Agents
- **arXiv**: 2609.37311 ([link](https://arxiv.org/abs/2609.37311))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: A recommendation agent that uses chunk-wise sequential memory updates to process arbitrarily long user histories with bounded context and linear inference cost, trained with a multi-memory GRPO variant, improving three tasks by 5.16% on average. Relevant as a bounded-context memory mechanism for long histories.

### How Can Recommendation Feedback Evolve Agent Memory?
- **arXiv**: 2609.37544 ([link](https://arxiv.org/abs/2609.37544))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: TIDE treats memory as a capacity-constrained population of experiences that undergo reinforcement, crossover, mutation or eviction based on credit from delayed recommendation feedback, gaining 7.75 points offline and improving live A/B metrics. Relevant as a capacity-bounded retention and forgetting policy for agent memory.

### AMU: Admission and Memory Update for Personalized Conversations
- **arXiv**: 2609.36976 ([link](https://arxiv.org/abs/2609.36976))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: Uses small language models to control memory writes at admission time, deciding whether new information is stored, merged with existing entries or discarded as transient, duplicate or outdated, yielding cleaner and more retrievable personalized memory. Relevant as a write-time admission and update policy for long-term memory.

### EpiCon: Collective Agent Learning through Co-Evolving Multimodal Memory
- **arXiv**: 2609.37923 ([link](https://arxiv.org/abs/2609.37923))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: A shared multimodal memory for multiple agents managed by two 2B models (a memory controller and a tree self-organizer) that consolidate lessons hierarchically, improving hosts by 1.7-4.9 points and cutting memory-operation time by 67-74% versus backbone-sized memory models. Relevant as efficient consolidation of shared multi-agent memory.

### Zengram-Lite: An In-Browser Agentic-Memory Framework - Semantic Knowledge, Session Tracking, and Token-Budgeted Context
- **arXiv**: 2610.00042 ([link](https://arxiv.org/abs/2610.00042))
- **Date**: 2026-09-03
- **Category**: Optimization
- **Summary**: A roughly 2.95 MB WebAssembly memory framework with a knowledge tier (vector and full-text search, fact confidence and supersession), a session-tracking tier, and a context-assembly tier that builds a token-budgeted prompt with fingerprints for prompt reuse. Relevant as a lightweight, budget-aware memory runtime for client-side agents.

### MemPilot: Orchestrating On-Demand Multimodal Memory Curation for LLM Agents
- **arXiv**: 2610.06830 ([link](https://arxiv.org/abs/2610.06830))
- **Date**: 2026-10-05
- **Category**: Optimization
- **Summary**: Uses reinforcement learning to decide at runtime whether to retrieve pre-built memory or curate fresh query-specific summaries from raw multimodal history, under configurable performance-cost-latency preferences, evaluated on five benchmarks. Relevant as cost/latency-aware memory curation for agents.

### PACMI: Provenance-Aware Cascading Memory Invalidation for Long-Term LLM Agents
- **arXiv**: 2610.05732 ([link](https://arxiv.org/abs/2610.05732))
- **Date**: 2026-10-05
- **Category**: Optimization
- **Summary**: Tracks dependencies between memory records in a provenance graph and cascades validity changes when new evidence arrives, invalidating outdated derived memories while keeping historical records, and outperforms baselines on a new 100-case diagnostic benchmark across five domains. Relevant as a principled update/forgetting policy for long-term agent memory.

### AECG: Asymmetric Experience Consolidation and Governance In Multi-Agent Systems
- **arXiv**: 2610.05176 ([link](https://arxiv.org/abs/2610.05176))
- **Date**: 2026-10-04
- **Category**: Optimization
- **Summary**: Turns multi-agent memory management into a dynamic reliability-governance loop that detects degraded experience via confidence-aware assessment and applies targeted interventions to curb harmful knowledge reuse, improving results across several benchmarks. Relevant as consolidation and governance of shared multi-agent experience memory.

### Memory Canonicalization: A Framework and Benchmark for Cross-Model Drift in Persistent LLM Memory
- **arXiv**: 2610.05124 ([link](https://arxiv.org/abs/2610.05124))
- **Date**: 2026-10-04
- **Category**: Optimization
- **Summary**: Rewrites stored memories at write time into disambiguated canonical forms with explicit emotional valence so that different downstream LLMs interpret the same memory consistently, and introduces a benchmark for cross-model semantic and emotional drift (results described as exploratory). Relevant as write-time memory normalization for persistent memory shared across models.

### MemTrace: State-Consistent Memory for Long-Horizon Coding Agents
- **arXiv**: 2610.04838 ([link](https://arxiv.org/abs/2610.04838))
- **Date**: 2026-10-04
- **Category**: Optimization
- **Summary**: Stores coding-agent execution history as immutable traces anchored to code elements in a dependency graph, validates evidence against the current repository state before reuse, and retrieves selectively, yielding large gains on long-horizon coding benchmarks. Relevant as long-horizon memory management with staleness checks.

### Knowing the Store: What a Memory Backend Must Write Down Before an Agent Can Read It
- **arXiv**: 2610.04794 ([link](https://arxiv.org/abs/2610.04794))
- **Date**: 2026-10-03
- **Category**: Optimization
- **Summary**: Benchmarks five LLMs against a cosine-similarity baseline on synthetic memory stores with varying metadata to determine what a backend must expose for agents to judge record validity, finding models rarely beat simple lookup on short attribute lists but stronger models gain on much longer ones. Relevant to memory backend schema design and retrieval efficiency.

### When Evidence Changes: Evaluating Memory Repair and Re-reading in Language-Model Agents
- **arXiv**: 2610.03902 ([link](https://arxiv.org/abs/2610.03902))
- **Date**: 2026-10-02
- **Category**: Optimization
- **Summary**: Compares repairing stored memories against re-reading current sources when supporting documents are revoked or replaced, finding local repair saves tokens on short records but full re-reading with source filtering is most efficient end to end once revision costs are counted. Relevant as a cost analysis of memory update strategies.

### Authority Before Utility: Non-Compensatory Control for Persistent LLM Memory
- **arXiv**: 2609.37474 ([link](https://arxiv.org/abs/2609.37474))
- **Date**: 2026-09-26
- **Category**: Optimization
- **Summary**: Addresses memories that stay useful but become inadmissible after updates or deletions, arguing retrieval must enforce authority before utility and showing rank-normalized compensation is a stronger, scale-invariant comparator than fixed penalties, with experiments on Qwen3-8B improving exclusion of outdated memories. Relevant as a forgetting/deletion policy for persistent memory.

### When to Remember, When to Abstain: Category-Conditioned Retention for Reliable Agent Memory
- **arXiv**: 2610.07100 ([link](https://arxiv.org/abs/2610.07100))
- **Date**: 2026-10-05
- **Category**: Optimization
- **Summary**: Replaces a single global confidence threshold for memory writes with category-specific thresholds by assertion type, applying stricter standards to value and belief assertions. Reduces unreliable retentions while keeping better coverage than uniform thresholds. Relevant as a memory write/retention policy.

### AMBER: Training Long-Horizon Web Agents through Append-Only Memory
- **arXiv**: 2610.07118 ([link](https://arxiv.org/abs/2610.07118))
- **Date**: 2026-10-05
- **Category**: Optimization
- **Summary**: Trains web agents with an append-only memory rule that guarantees retention of facts and corrective feedback by construction, avoiding full execution history in context. Outperforms overwrite-based memory on WebArena Lite and matches baselines needing costlier supervised data. Relevant to long-horizon memory management.

### Understanding and Mitigating Inference-Time Overreliance Using Agentic Memory
- **arXiv**: 2610.07311 ([link](https://arxiv.org/abs/2610.07311))
- **Date**: 2026-10-05
- **Category**: Optimization
- **Summary**: Identifies that agents over-rely on retrieved memories that only partially overlap with the current task, distorting inference, and proposes MEMTRIM, a training-free method that removes repeated or conflicting evidence while keeping useful memory-specific information. Relevant to memory retrieval quality and reuse control.

### MemCo: Memory-Centric Collaboration for Generalizing LLM Agents to Unseen Environments
- **arXiv**: 2610.07376 ([link](https://arxiv.org/abs/2610.07376))
- **Date**: 2026-10-05
- **Category**: Optimization
- **Summary**: Maintains complementary local (environment-specific) and global (transferable workflow) memory spaces so agents generalize to unseen environments, outperforming isolated or fully shared memory designs on interactive decision-making tasks. Relevant to memory organization for agents.

### AgentMemGate: Addressing Speculation Contamination in Conversational Assistant Memory
- **arXiv**: 2610.07707 ([link](https://arxiv.org/abs/2610.07707))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Addresses assistants storing unconfirmed plans as facts in multi-session memory and introduces a write-time gate that separates speculation from confirmed events, with conditional promotion once plans materialize. Improves memory accuracy across benchmarks. Relevant as a memory write/consolidation policy.

### PERSIST: Who-What-When Memory Across Sessions for Full-Duplex Spoken Dialogue
- **arXiv**: 2610.07725 ([link](https://arxiv.org/abs/2610.07725))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Builds a cross-session, multi-speaker memory system for voice assistants that tracks who, what, and when, and cuts retrieval latency from about 578ms to 7ms by reusing existing representations; also releases the SpokenTrace benchmark. Relevant to latency-efficient long-term conversational agent memory.

### Persistent Memory in Multi-Agent LLM Inference: What It Costs, What It Buys, and When You Can Tell
- **arXiv**: 2610.07782 ([link](https://arxiv.org/abs/2610.07782))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Measures a persistent reasoning-trace memory tier in a three-tier multi-agent architecture, finding it adds KV-cache overhead without accuracy gains on single-question benchmarks, explains why such ablations can yield false positives, and proposes detection procedures. Relevant as a cost/benefit analysis of agent memory.

### ReFold: Training-Free Reversible Inter-Turn Context Folding for Long-Horizon Agents
- **arXiv**: 2610.07863 ([link](https://arxiv.org/abs/2610.07863))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Adds a training-free rendering layer that folds redundant inter-turn content into stubs and short notes while keeping the full history recoverable, giving up to 2.5x token reduction and halving per-session KV-cache memory without performance loss. Relevant to agent context compression.

### DAEDALUS: Bootstrapping Agent Memory from Self-Generated Tasks
- **arXiv**: 2610.08048 ([link](https://arxiv.org/abs/2610.08048))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Pairs an explorer and solver agent to generate practice tasks and derive validated operational heuristics without training data or oracles, consolidating them into a reusable memory bank that improves success rates by up to 15.9 points. Relevant to experience-memory construction and consolidation.

### MINDSET: Energy-based Schema Evolution for Long Conversational Agent Memory
- **arXiv**: 2610.08586 ([link](https://arxiv.org/abs/2610.08586))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Stores conversations as immutable episodes organized into versioned schemas via minimum-energy state transitions, outperforming five competing memory frameworks on long-conversation benchmarks. Relevant to long-term memory organization and consolidation.

### Does an Agent's History Tell You When Compaction Will Hurt? A Modest, Bounded Effect on the TRACE Paired-Replay Corpus
- **arXiv**: 2610.08722 ([link](https://arxiv.org/abs/2610.08722))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Tests whether an agent's prior behavior predicts when context compaction (summarization) will degrade performance, finding only weak signals, with the best interpretable trigger offering modest gains over random. Relevant to deciding when to compress agent memory.

### Memory Depth and Reconstructed Context Width: A Controlled Evaluation of Hierarchical Retrieval
- **arXiv**: 2610.08300 ([link](https://arxiv.org/abs/2610.08300))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Controlled study on EverMemBench showing that widening reconstructed context from 1K to 4K tokens improves accuracy by 10-18 points while deeper memory hierarchies give no consistent benefit. Relevant to retrieval design for long-term conversational memory.

### Stateless Language Agents: Scaling Long-Horizon Automated Research
- **arXiv**: 2610.07625 ([link](https://arxiv.org/abs/2610.07625))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Moves research state (candidate solutions and measured outcomes) out of agent conversations into a harness that supplies fresh, role-specific context per call, outperforming competing frameworks with far fewer tokens at budgets up to one billion tokens. Relevant to long-horizon memory management and token cost reduction.

### Principles that Guide, Actions that Inform: Agent Evolution via Knowledge Abstraction
- **arXiv**: 2610.06964 ([link](https://arxiv.org/abs/2610.06964))
- **Date**: 2026-10-03
- **Category**: Optimization
- **Summary**: Proposes SAGA, which converts trajectories into episodic descriptions, reusable procedures, and principles with applicability conditions in a hierarchical memory that is continuously refined by new experience. Relevant to experience-memory abstraction and consolidation.

### EPGM: Execution Provenance for Budgeted Agent Memory Retrieval
- **arXiv**: 2609.25913 ([link](https://arxiv.org/abs/2609.25913))
- **Date**: 2026-09-22 (v2 2026-10-06)
- **Category**: Optimization
- **Summary**: Builds source-aligned provenance units over tool interactions and refines dense retrieval scores with a graph, improving evidence recovery for queries spanning multiple execution events under strict token budgets. Relevant to budgeted agent memory retrieval efficiency.

### SubtleMemory: A Benchmark for Fine-Grained Relational Memory Discrimination in Long-Horizon AI Agents
- **arXiv**: 2606.05761 ([link](https://arxiv.org/abs/2606.05761))
- **Date**: 2026-06-04 (v3 2026-10-05)
- **Category**: Optimization
- **Summary**: Benchmark testing whether agents can distinguish and use interrelated memories that complement, contradict, or diverge across contexts over long interactions, finding significant weaknesses in existing memory systems. Relevant to evaluating long-horizon memory management.

### Stale, Misattributed, or Late: Where Personal Memory Fails Before Generation
- **arXiv**: 2610.10265 ([link](https://arxiv.org/abs/2610.10265))
- **Date**: 2026-10-07
- **Category**: Optimization
- **Summary**: Argues personal agent memory should be evaluated before generation, separating stored-state validity, identity resolution, abstention, and serving latency. Shows temporal validity is mainly a property of memory construction (without update resolution, 70.3% of prompts expose a superseded value), slot assignment of revisions is the harder problem, and prompt prefill dominates turn-level latency.

### Relevance Is Not Sufficiency: What Actually Closes the Evidence Gap in Long-Term Memory QA
- **arXiv**: 2610.09348 ([link](https://arxiv.org/abs/2610.09348))
- **Date**: 2026-10-07
- **Category**: Optimization
- **Summary**: Reframes agent memory retrieval as building a jointly sufficient memory set rather than ranking individually relevant records. Budgeted Flat Reconstruction (BFR) uses Formal Concept Analysis to select a compact covering subset, then iteratively retrieves unseen records within a budget, raising LongMemEval-S judged accuracy from 72.4% to 82.2%.

### Beyond Corrected Memory: Execution Consistency in Multi-Agent Systems
- **arXiv**: 2610.08101 ([link](https://arxiv.org/abs/2610.08101))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Shows that identical shared-memory records in multi-agent systems can correspond to both compliant and violating executions (82.4% of opposite-label pairs indistinguishable without execution evidence), and proposes the CAVERT diagnosis and recovery framework. Argues agent-memory interfaces should retain execution evidence such as receipts and action dependencies.

### Decide Before You Look: Learning Which Retrieved Memories Deserve Pixels
- **arXiv**: 2610.07984 ([link](https://arxiv.org/abs/2610.07984))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: PixelTriage is a post-retrieval plug-in that predicts which retrieved image memories actually need full pixels versus text proxies in multimodal assistant memory. Uses only 11-23% of visual tokens without significant accuracy loss and answers up to 2.9x faster than opening all images.

### DSV-Mem: Evaluating Multimodal Memory in Professional Workflows for MLLM Agents
- **arXiv**: 2610.08102 ([link](https://arxiv.org/abs/2610.08102))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Benchmark of 1,000 questions testing whether multimodal agents track evolving professional artifacts across current, past, derived state, change history, and conflict/refusal. The best of 27 model and memory-method configurations scores below 45%; the number of governing updates, not context length, drives difficulty, and state-aware memory designs outperform generic memory management.

### FOCUS: Training-Free Decision-Preserving Context Compression for LLM Agents
- **arXiv**: 2609.37590 ([link](https://arxiv.org/abs/2609.37590))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: Test-time, training-free context compression for long-running agents that preserves the past interactions causally influencing future decisions, and works on closed-API models. Cuts peak context by up to 48% while improving task success by up to 8.9 points over uncompressed runs across tool-calling, QA, web, and dialogue benchmarks.

### Memadapter: Counterfactual Adaptation Against Memory-induced Sycophancy
- **arXiv**: 2610.05162 ([link](https://arxiv.org/abs/2610.05162))
- **Date**: 2026-10-04
- **Category**: Optimization
- **Summary**: Argues that even accurate long-term memories can induce sycophancy and that the same memory deserves different weight in different contexts. MemAdapter calibrates each retrieved memory's influence via counterfactual induction, context-aware reflection, and evidence-based reasoning, improving memory reliability across three benchmarks.

### Use and Disuse: Intent-Structured Experience Consolidation for Memory and Learning in LLM Agents
- **arXiv**: 2610.12124 ([link](https://arxiv.org/abs/2610.12124))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: Hippocam, a layered memory system that organizes agent work into nested intents, keeps active context focused on the current goal, and compresses finished intents into key outcomes and state. Rarely used experiences are progressively consolidated into more abstract forms while originals are preserved for detail recovery.

### Event-Centric Memory with Query-Aware Graph Augmentation for Long-Term Conversational Agents
- **arXiv**: 2610.11920 ([link](https://arxiv.org/abs/2610.11920))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: QGMem segments dialogue history into event units merged into evolving state-tracking traces, then retrieves and reranks a compact working set arranged as a local graph fed to the LLM as a graph token alongside text. Reports gains across six long-term memory benchmarks.

### MemTrial: Learning When to Trust Memory in LLM Portfolio Agents
- **arXiv**: 2610.11732 ([link](https://arxiv.org/abs/2610.11732))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: Addresses experience misattribution in memory-augmented portfolio agents by comparing decision drafts with and without each retrieved experience under identical market conditions to estimate its contribution. A hierarchical Bayesian model acts on those estimates only once they predict unseen dates, otherwise falling back to a conservative baseline.

### DeltaReplay: Task-Relative Memory Reuse for Mobile GUI Agents
- **arXiv**: 2610.11707 ([link](https://arxiv.org/abs/2610.11707))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: Stores past trajectories as paths in a graph of app screens and actions and decides per step whether to follow a recorded action, adapt its parameters, or defer to the base agent. Improves task success by up to 10.3 points on AndroidWorld and 25.0 on SPA-Bench by reusing imperfectly matching memories safely.

### From Retrieval to Reconstruction: Constructing Evolvable Cognitive Memory for Long-Term Dialogue
- **arXiv**: 2610.11314 ([link](https://arxiv.org/abs/2610.11314))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: CogMem builds a Person-Event-Concept-Claim-Fact graph that incrementally converts dialogue into source-aware records, consolidates them, and retrieves via rule-based graph operators guided by LLM intent parsing. Strong results on LoCoMo and LongMemEval, especially for multi-hop, temporal, and knowledge-update questions.

### REMORY: Learning Residual Memory for Context Compaction
- **arXiv**: 2610.11287 ([link](https://arxiv.org/abs/2610.11287))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: Learns a small set of residual tokens appended after a context summary so a frozen LLM approximates its behavior with the full history, recovering details lost by summarization-based compaction. Improves source attribution on SummHay and reduces repeated tool calls and errors on long-horizon agent benchmarks.

### MemoWM: How World Models Change What Agents Need to Remember
- **arXiv**: 2610.10778 ([link](https://arxiv.org/abs/2610.10778))
- **Date**: 2026-10-07
- **Category**: Optimization
- **Summary**: Frames what to remember as conditional on a world model that predicts and reconstructs omitted details, so only information whose downstream value exceeds the model's predictions is stored. Reaches 42.42% average accuracy across five agent-memory benchmarks while cutting per-experience storage by 53.9% versus MIRIX.

### ExperienceIndex: Artifact-Grounded Memory
- **arXiv**: 2610.10091 ([link](https://arxiv.org/abs/2610.10091))
- **Date**: 2026-10-07
- **Category**: Optimization
- **Summary**: A lightweight middleware layer storing summaries of each document's role in past tasks and of document-pair relationships over shared corpora (legal cases, scientific papers). Helps agents find all relevant documents for new tasks, improving accuracy and reducing cost, with transfer across tasks and from stronger to weaker models.

### HGP: An On-Device Personalized Agent Memory via Hybrid Graph Storage
- **arXiv**: 2610.10071 ([link](https://arxiv.org/abs/2610.10071))
- **Date**: 2026-10-07
- **Category**: Optimization
- **Summary**: Stores episodic, semantic, and procedural memories as graphs plus a working-memory state trajectory, with a lightweight classifier routing personalized memories to reduce large-model calls for on-device deployment. Reports an S-score of 35.58 on PAL-Set, about seven points above the strongest baseline.

### Learning Situation-Conditioned Thinking Policies for Long-Term LLM Agents
- **arXiv**: 2610.09590 ([link](https://arxiv.org/abs/2610.09590))
- **Date**: 2026-10-07
- **Category**: Optimization
- **Summary**: Converts accumulated reasoning experience into a lightweight policy predicting what the agent should think about in its current situation, periodically consolidating recurring cross-episode patterns into new thinking knowledge instead of letting historical memory grow unbounded. Reports much lower per-query processing time at 30,000 historical situations.

### Whose Memory Is It? Scope-Aware Commit Rules for Long-Term LLM Memory
- **arXiv**: 2610.09008 ([link](https://arxiv.org/abs/2610.09008))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Shows that persistent memory often stores only final conclusions, letting speculative branches or other speakers' claims resurface later as facts. CASK is a commit rule that preserves the world, branch, or speaker scope of each statement so only shared facts enter long-term memory.

### The Optimization Landscape of Learning Compacted Context Models
- **arXiv**: 2610.05885 ([link](https://arxiv.org/abs/2610.05885))
- **Date**: 2026-10-05
- **Category**: Optimization
- **Summary**: Studies why learning a compact set of KV vectors that mimics a full KV cache for a frozen model is hard, finding a brittle, flat loss landscape. A heavily simplified Perceiver-based architecture matches a full Perceiver for continuous context compaction in agents that accumulate observations, beating baselines across finance, legal, Gutenberg, and code tasks.

### Memory Type Varies: Empowering LLM Agents for Long-Term Memory with Diverse Strategies
- **arXiv**: 2610.11573 ([link](https://arxiv.org/abs/2610.11573))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: Argues that a single retrieval strategy has a bounded expected precision over multi-type memory corpora, and introduces the TriMEM dataset with memory-type annotations. MemoType uses a learned router to classify memories and queries and apply type-specific retrieval, improving Recall@1 by up to 16.18% on three datasets.

### Gated Memory: Admission-Controlled Memory Formation for Conversational AI
- **arXiv**: 2610.11270 ([link](https://arxiv.org/abs/2610.11270))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: Targets the write stage of long-term conversational memory, adding an admission gate that judges each candidate fact against the full message before extraction, followed by enrichment that tags provenance, scope, time, and privacy constraints. Improves LLM-judge accuracy on LoCoMo-10 with retrieval and generation held fixed, showing memory formation quality matters.

### VideoEvolve: Co-Evolving Memory and Retrieval for Long Video Understanding
- **arXiv**: 2610.10183 ([link](https://arxiv.org/abs/2610.10183))
- **Date**: 2026-10-07
- **Category**: Optimization
- **Summary**: Starts from a coarse low-frame-rate memory and trains a Memory Evolver (selective memory additions) and a Retrieval Evolver in alternating rounds of agentic RL, with feedback that identifies whether memory or retrieval is the bottleneck. Addresses the fixed-memory limitation of memory-based long-video agents.

### Test-Time Adaptation of Reasoning Strategies with Bayesian Nonparametric Memory
- **arXiv**: 2610.06516 ([link](https://arxiv.org/abs/2610.06516))
- **Date**: 2026-10-05
- **Category**: Optimization
- **Summary**: Organizes a growing cheatsheet of reasoning behaviors with a hierarchical Dirichlet process mixture over behavior embeddings, retrieving via the posterior predictive and updating sufficient statistics online with new components for novel behaviors. The self-reorganizing memory beats existing memory modules on AIME'25, Omni-MATH, and PhysReason, including cold start.

### VideoTapestry: Query-Adaptive Memory Refinement for Multi-Agent Long-Video Understanding
- **arXiv**: 2610.06672 ([link](https://arxiv.org/abs/2610.06672))
- **Date**: 2026-10-05
- **Category**: Optimization
- **Summary**: Training-free multi-agent framework that refines a prebuilt three-level video memory (narrative, event, relational evidence) coarse-to-fine per query, with one agent per level, then merges refinements into a query-adaptive memory. Improves over direct GPT-5.5 inference by 7-17% across LVBench, LongVideoBench, Video-MME, and EgoSchema.

### StateWise: Diagnosing and Repairing Persistent Operational State Before Agent Actions
- **arXiv**: 2610.05241 ([link](https://arxiv.org/abs/2610.05241))
- **Date**: 2026-10-04
- **Category**: Optimization
- **Summary**: Addresses stale stored records that coding agents reuse across actions by identifying the most decision-relevant records, validating them, and repairing them with tracked history before replanning. Reaches 93.3% correctness versus 38.7% for the baseline on 150 corrupted-state cases, with no unsafe actions.

### SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles
- **arXiv**: 2610.09832 ([link](https://arxiv.org/abs/2610.09832))
- **Date**: 2026-10-07
- **Category**: Optimization
- **Summary**: Treats an agent's skill library as memory and manages it with fitness-based lifecycle states (trial, active, stable, retired), retiring low-fitness skills before SFT and continuing selective retirement, stabilization, and LLM-guided mutation during RL. The forgetting/consolidation policy keeps the library compact while improving results by up to 7.8% relative on interactive agent benchmarks (NeurIPS 2026). Also releases the SkillFurnace dataset.

### Towards In-Parameter Memory Augmentation for Large Language Models
- **arXiv**: 2610.08630 ([link](https://arxiv.org/abs/2610.08630))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: Survey of in-parameter memory for LLMs and LLM-based agents. It covers storing post-deployment knowledge, user preferences, and interaction experience in parameters or adapters injected at inference time, as an alternative to spending context capacity on in-context memory. Methods are organized by placement (embedding, attention, FFN, hybrid) and acquisition time (offline vs. online), and open issues such as interference and safety are discussed.

### Test-Time Agent Evolution for Long-Horizon Legal Reasoning
- **arXiv**: 2610.08138 ([link](https://arxiv.org/abs/2610.08138))
- **Date**: 2026-10-06
- **Category**: Optimization
- **Summary**: A training-free test-time adaptation method for multi-role legal agents. Its Test-Time Memory Evolution component retrieves past-case experience, adapts it to the current case, and consolidates it for later decisions, alongside Rubric-Aligned Collaboration for cross-role coordination. It reports consistent gains over reasoning and agent baselines on J1-EVAL and LegalWorld across five backbones at reasonable cost.

### Beyond the Final Embedding: Retrieving Memories from Token-Level Evidence
- **arXiv**: 2610.13277 ([link](https://arxiv.org/abs/2610.13277))
- **Date**: 2026-10-09
- **Category**: Optimization
- **Summary**: Improves long-term memory retrieval by matching individual query tokens to tokens in candidate memories, reusing the token representations the embedding model already computes, and combining these scores with whole-memory similarity. It needs no extra training; an optional low-rank query adapter can be trained while stored memory representations stay frozen. It reports retrieval gains on eight benchmarks that carry over to higher QA accuracy on long-term memory benchmarks.

### Temporal Evidence Forests for Long-Horizon Multi-Party Conversational Memory
- **arXiv**: 2610.12874 ([link](https://arxiv.org/abs/2610.12874))
- **Date**: 2026-10-09
- **Category**: Optimization
- **Summary**: T-Mem is a long-term memory framework for multi-party conversations that uses temporal clustering to recover overlooked evidence. It models state transitions in a temporal evidence forest, compresses low-information spans, and serializes the forest for answer generation. It outperforms competing memory frameworks on two long-term multi-party memory benchmarks.

### Recurrent Harness for Agentic Continual Learning
- **arXiv**: 2610.12668 ([link](https://arxiv.org/abs/2610.12668))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: ReHarness adds backward revision to an agent's textual memory/reflection store under a strictly online streaming protocol: after each instance, the trajectory is used to revise the reflections retrieved for it. This corrects overgeneralized or outdated experience under distribution shift. It beats memory-, reflection-, and prompt-optimization baselines on three continual-learning benchmarks.

### What Should Embodied Agents Remember? Benchmarking and Evaluating Memory Modality for Embodied Agents
- **arXiv**: 2610.12561 ([link](https://arxiv.org/abs/2610.12561))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: MeMoREval is a 53-task benchmark that measures both task success and the inference cost of building and using memory in embodied (VLM) agents. Agents observe events first and later answer requests from stored memory alone. Storing raw frames beats storing generated descriptions at lower write-time cost, and frames plus scene graphs score best overall, which informs memory-format and retention design.

### Test-Time Memory Construction
- **arXiv**: 2610.13348 ([link](https://arxiv.org/abs/2610.13348))
- **Date**: 2026-10-09
- **Category**: Optimization
- **Summary**: T²Mem defers memory construction to inference time: offline it stores only lightweight episode metadata linked to raw interactions, and the LLM assembles query-specific memory while reasoning. This avoids the cost and rigidity of building memory before any query arrives. It beats strong baselines on LoCoMo and LongMemEval across several backbones while substantially reducing construction overhead.

### Chronos Enables Code Agents to Reason over Software Evolution
- **arXiv**: 2610.11578 ([link](https://arxiv.org/abs/2610.11578))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: Chronos gives code agents a test-time memory of codebase history by distilling merged pull requests into structured experience cards linked by a typed graph. Related changes are retrieved by semantic search plus multi-hop graph expansion, and the same memory guides both patch generation and patch selection. It raises SWE-Agent's mean resolution rate on SWE-Bench Verified from 69.2% to 72.9%.

### FlowState: Execution State as Memory for Long-Horizon LLM Agents
- **arXiv**: 2609.34565 ([link](https://arxiv.org/abs/2609.34565))
- **Date**: 2026-09-28 (v2: 2026-10-08)
- **Category**: Optimization
- **Summary**: Sidesteps the full-history vs. lossy-compression tradeoff by treating execution state as memory: typed state nodes, their relations, and references to raw tool outputs. Incremental State Update keeps the state current and Progressive State Access reveals past details on demand. Against a full-context baseline on the same model, it raises success on MemoryArena and tau3-Bench while cutting total token use by about 41-43%.

### MemCalib: Benchmarking and Optimizing Memory Use in LLM Agents
- **arXiv**: 2609.24259 ([link](https://arxiv.org/abs/2609.24259))
- **Date**: 2026-09-21 (v3: 2026-10-08)
- **Category**: Optimization
- **Summary**: Argues retrieved memory only helps if the LLM weighs each memory appropriately, and introduces a benchmark built on realistic memory-system scenarios showing open and closed frontier models systematically over-use or under-use memory. Proposes MemCalib-RL, a credit-assignment method that separates over-use and under-use signals and localizes them to response tokens, which performs best overall and generalizes to external benchmarks.

### MemTrace: Tracing and Attributing Errors in Large Language Model Memory Systems
- **arXiv**: 2605.28732 ([link](https://arxiv.org/abs/2605.28732))
- **Date**: 2026-05-27 (v4: 2026-10-08)
- **Category**: Optimization
- **Summary**: Defines error tracing and attribution in LLM memory systems as a new problem, converting memory pipelines into executable information-flow graphs and building MemTraceBench from Long-Context, RAG, Mem0, and EverMemOS systems. An automatic method traces operation subgraphs to find root causes, revealing systematic failures from information loss and retrieval mismatch. Feeding attributions into prompt optimization improves end-task performance by up to 7.62 points.

### Kernel-Managed Shared Memory for System-Wide Personalization
- **arXiv**: 2609.10144 ([link](https://arxiv.org/abs/2609.10144))
- **Date**: 2026-09-09 (v2: 2026-09-30)
- **Category**: Optimization
- **Summary**: Moves memory management from individual agents into the agent-system kernel, which governs how memories written by specialized agents are retrieved, privacy-filtered, and injected into prompts. On AIOS across GPT-4o, Llama-3.1-8B, and Qwen-2.5-7B, it improves personalization over an unmanaged memory backend and standard RAG injection, roughly matching full unfiltered context with much shorter prompts and 15-61% lower end-to-end latency.

### Will My Assistant Remember My Allergy? What Personal LLM Assistants Forget When Conversation Memory Is Compressed
- **arXiv**: 2609.05767 ([link](https://arxiv.org/abs/2609.05767))
- **Date**: 2026-09-04
- **Category**: Optimization
- **Summary**: Shows standard benchmarks overstate conversation-memory eviction policies because they compress prompts that already contain the future question. When the question is hidden until after compression, a casually mentioned allergy survives only 0-1% of the time versus 97% under full memory. Concludes that compressed caches are not persistent storage and that safety-critical facts need a separate auditable episodic store.

### Memory Echo in Single-Agent Long-Term Memory: Lifecycle Evaluation and Provenance-Guided Mitigation
- **arXiv**: 2610.17763 ([link](https://arxiv.org/abs/2610.17763))
- **Date**: 2026-10-13
- **Category**: Optimization
- **Summary**: Identifies memory echo, where a single source gains outsized retrieval exposure by being repeatedly retrieved and written back to long-term memory, and introduces MEchoBench to measure its emergence, persistence, and effect on answers. The Family-Provenance-Authority framework keeps one record per source family and gates stale records on verified corrections, raising accuracy from 0.825 to 0.920 (DeepSeek V4 Flash) and cutting decision contamination from 0.106 to 0.030.

### Many Steps into One: Reasoning Contraction and the Limits of Safe Memory Reuse for LLM Agents
- **arXiv**: 2610.17544 ([link](https://arxiv.org/abs/2610.17544))
- **Date**: 2026-10-13
- **Category**: Optimization
- **Summary**: Formalizes reasoning contraction, where thought templates, skill libraries, and caches replace many reasoning steps with one but keep answering from stale results after facts change. Counter-based memories (ExpeL/ACE-style) give 7-13.5x more stale answers than certified memories on edited multi-hop facts and 35-73x on verified code tasks; the paper derives a certification load bounding how much reasoning a safe memory can skip and proposes likelihood-ratio-weighted certification.

### Reliable Memory from Unstable Growth: Curating Self-Written Agent Playbooks with Randomized Experiments
- **arXiv**: 2610.18427 ([link](https://arxiv.org/abs/2610.18427))
- **Date**: 2026-10-13
- **Category**: Optimization
- **Summary**: Shows that self-curated agent playbooks (ACE, Dynamic Cheatsheet) are unstable, sometimes scoring up to 69.6 points below no playbook. Randomized Block Curation randomly includes or excludes lesson blocks on practice tasks to estimate each block's causal effect and keeps the helpful ones, averaging 66.9 success versus 55.5 for the whole playbook and 53.8 for agent self-judgment.

### Learning How to Remember: Memory Modality Selection for GUI Agents
- **arXiv**: 2610.17928 ([link](https://arxiv.org/abs/2610.17928))
- **Date**: 2026-10-13
- **Category**: Optimization
- **Summary**: Finds that the best format for retrieved past experience in memory-augmented GUI agents depends on the interaction step, and proposes SwitchMem, which routes between textual and visual memory at each step. It outperforms static-modality memory baselines on three GUI benchmarks.

### Keep Your Receipts: Trustworthy Cleanup of Agent-Built Knowledge Graphs
- **arXiv**: 2610.17719 ([link](https://arxiv.org/abs/2610.17719))
- **Date**: 2026-10-13
- **Category**: Optimization
- **Summary**: Addresses deletion in agent knowledge-graph memory when sources are retracted or revoked: deleting only directly extracted facts barely reduces contaminated queries, and rebuilding is unstable. PolyGraph has the constructor emit per-artifact evidence receipts so cleanup becomes model-free set operations, cutting contaminated queries to 0.4-0.8% while retaining 99.8-100% of ideal recall.

### Recall What Is Missing: Composing Evidence from Long-Term Agent Memory
- **arXiv**: 2610.15642 ([link](https://arxiv.org/abs/2610.15642))
- **Date**: 2026-10-11
- **Category**: Optimization
- **Summary**: Reframes the memory read phase under a fixed context budget as query-conditioned evidence composition, valuing each memory by what it adds beyond those already selected. The training-free MemPursuit uses the residual of a sparse convex query reconstruction over existing embeddings, improving LoCoMo accuracy by 7.2 points at Top-10 with 32.9x faster median reranking than BGE-v2-m3.

### VitaBench: Memory Lifecycles Beyond Retrieval
- **arXiv**: 2610.14731 ([link](https://arxiv.org/abs/2610.14731))
- **Date**: 2026-10-10
- **Category**: Optimization
- **Summary**: Benchmarks memory lifecycle decisions (keep exact, compress, consolidate, or delete) made before future use is known, using repeated memory reviews and full-horizon counterfactual evaluation. Over half of states change their preferred action between short and full horizons, and a learned delayed lifecycle policy reaches 101.5 joint utility versus 83.4 for the best fixed strategy.

### SEPM: Self-Evolving Procedural Memory Grounded in Task Graphs for Multi-Agent Collaboration
- **arXiv**: 2610.14515 ([link](https://arxiv.org/abs/2610.14515))
- **Date**: 2026-10-10
- **Category**: Optimization
- **Summary**: Uses task dependency graphs as a shared representation for multi-agent coordination (via a structured blackboard) and for procedural memory, distilling verified actions into reusable procedures that are created, refined, and retired under success and cost utility. It achieves the top score in all six ALFWorld/WebArena/OfficeBench settings under AutoGen and DyLAN, with gains up to 29.85 points over no added memory.

### MemCode: Discrete Semantic Representations for Long-Term Agent Memory
- **arXiv**: 2610.19472 ([link](https://arxiv.org/abs/2610.19472))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Rewrites dialogue into self-contained memory units mapped onto a learnable discrete codebook, and uses code co-occurrence as a retrieval path alongside vector search. It reports the best overall accuracy on LongMemEval-S and LoCoMo while building per-dialogue memory several times faster than LightMem and far faster than A-MEM and MemoryOS.

### Beyond Retrieval: Evidence Access and Event Aggregation in Agent Memory
- **arXiv**: 2610.19474 ([link](https://arxiv.org/abs/2610.19474))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Argues that questions about an agent's past often require aggregating many events, which similarity retrieval alone cannot do. It adds a reusable event ledger and deterministic aggregation on top of source-preserving trajectory memory, raising Qwen3-32B exact match from 35.2% to 49.0% on aggregation questions (about +1.3 points on full AMA-Bench).

### Memorizing Who, Knowing How: Benchmarking Personal and Procedural Memory for Persistent Assistants
- **arXiv**: 2610.20022 ([link](https://arxiv.org/abs/2610.20022))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Introduces PraxisMemBench, where personal (user) memory and procedural (how-to) memory co-evolve across sessions, and shows that managing them separately degrades over time on relation-dependent tasks. The proposed PraxisMem memory manager, trained with joint-state supervision and RL, reaches 40.78% session success vs. 20.60% for Claude Code's native memory.

### STRATA: Self-Maintaining Structured Experience Graphs for Self-Evolving Language Agents
- **arXiv**: 2610.19386 ([link](https://arxiv.org/abs/2610.19386))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Replaces flat, never-pruned experience pools with a layered graph of skills, workflows, and generalized frameworks, using contrast edges to block negative transfer from look-alike experiences and pressure-triggered garbage collection for forgetting. It achieves the best average across four interactive benchmarks with lower latency and fewer environment steps (ScienceWorld 78.7 to 96.7).

### EGCForest: Structured Agent Memory Organization for Enterprise Group Chats
- **arXiv**: 2610.19836 ([link](https://arxiv.org/abs/2610.19836))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Organizes enterprise group-chat logs into three linked hierarchical forests (by channel, speaker, and deliverable) as agent memory, addressing limits of flat retrieval and summary-based memory. It outperforms RAG and memory-system baselines on three enterprise-chat benchmarks (up to +20.85 accuracy over MemOS) while keeping online retrieval efficient.

### MemDuet: Learning Dual-Process Memory for Long-Context Reasoning
- **arXiv**: 2610.19928 ([link](https://arxiv.org/abs/2610.19928))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: A recurrent memory agent in which a small model quickly selects evidence from context chunks and a large model verifies and rewrites the running memory. Trained in three stages, it delivers a 9.74x average end-to-end speedup and 73.91% fewer output tokens than RL-MemAgent on RULER-HQA, LongBench v2, and 2WikiMultiHopQA.

### Maximising Transparency in Context Compaction Improves Retention of Facts and Commitments for Lightweight Coding Agents
- **arXiv**: 2610.20116 ([link](https://arxiv.org/abs/2610.20116))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Proposes transparent-compact, a deterministic context-compaction method for the Pi coding agent that preserves user/assistant prose verbatim and explicitly marks what was removed. This improves lightweight models' retention of facts and commitments across compaction, a key working-memory management problem for long-running agents.

### Seeing, Maintaining, and Learning: The Evolution of Multimodal Agent Memory
- **arXiv**: 2610.19366 ([link](https://arxiv.org/abs/2610.19366))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Survey that frames multimodal agent memory along two axes, how memory is formed/represented and how it is managed as experience accumulates. It classifies memory management into fixed, rule-driven dynamic, and self-evolving levels and distills design principles for long-horizon, lifelong agents.

### EvoWeave: Composing Reusable Agent Experience through Operation Level Graphs
- **arXiv**: 2610.19381 ([link](https://arxiv.org/abs/2610.19381))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: An experience-memory framework storing abstract states as nodes and reusable operations as directed edges annotated with I/O contracts, provenance, and capability references. A planner decomposes tasks into dependency graphs, and retrieval plus bounded search composes relevant experience fragments instead of reusing whole trajectories.

### XferAgent: Cross-Agent Experience Transfer for Self-Improving LLM Agents
- **arXiv**: 2610.19581 ([link](https://arxiv.org/abs/2610.19581))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Lets heterogeneous LLM agents reuse each other's experience via local and shared experience graphs, merging compatible contributions and rejecting likely-unreliable merges. It addresses how shared multi-agent memory should be consolidated and selected per task.

### New Model, Old Habits: Behavior Transfer under Model Swapping in Multi-Session LLM Agents
- **arXiv**: 2610.19712 ([link](https://arxiv.org/abs/2610.19712))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Shows that when a multi-session agent swaps its backbone LLM and carries over raw history, the new model inherits the previous model's reasoning and action habits, an effect much weaker with summarized history. Proposes DASH, a history-summarization method that preserves strong-model behavior while limiting weak-to-strong transfer across repeated swaps.

### Scaling Discovery Requires Forgetting
- **arXiv**: 2610.20563 ([link](https://arxiv.org/abs/2610.20563))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Finds that LLM research agents plateau as accumulated history fixates them on earlier work, regardless of running longer, in parallel, or with shared candidates. Periodically wiping search state and restarting from the best candidate (a deliberate forgetting policy) gives up to 15% gains over parallel agents and 39% over a single agent.

### HEM-Med: A Hierarchical Agentic Memory Framework for Safe Multi-Center Medication Recommendation
- **arXiv**: 2610.20191 ([link](https://arxiv.org/abs/2610.20191))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Splits agent memory into shared cross-hospital experience memory and hospital-specific residual memory so low-resource centers can benefit from large ones, with safety-aware medication set generation checking drug interactions and formulary feasibility. Relevant as a hierarchical memory-sharing design for multi-site agents (it does not address memory privacy).

### MemComposer: Learning to Assemble Memories for LLM Agents via Reinforcement Learning
- **arXiv**: 2610.21091 ([link](https://arxiv.org/abs/2610.21091))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: Argues that semantic-similarity retrieval does not guarantee useful memories and trains a composer that decides which memories to include, how many, and in what order, using GRPO-based Experience Policy Optimization with task-success rewards. Beats the strongest baseline on three tau^2-bench domains while using fewer memory tokens.

### All-in-One Memory: Process-Rewarded Reinforcement Learning for Memory Agents
- **arXiv**: 2610.21147 ([link](https://arxiv.org/abs/2610.21147))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: AiO-Mem treats retrieval, memory writing, and stopping as steps over a shared evidence state and optimizes a single policy with a process reward model and PA-DAPO, rather than tuning retrieval and writing separately. Outperforms static memory systems and RL-trained memory agents on long-context benchmarks.

### MemScope: Evolving Agent Memory Architectures through Localized Code Repair
- **arXiv**: 2610.21170 ([link](https://arxiv.org/abs/2610.21170))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: A Patch Agent reads execution traces, runtime memory state, and memory-architecture code to make small in-place fixes instead of wholesale rewrites driven by coarse feedback. Improves accuracy on GAIA, xBench, and ALFWorld with a median code change of 4.4%.

### Prune the Summary, Not the History: Source-Judged Compaction for Long-Horizon Agents
- **arXiv**: 2610.20927 ([link](https://arxiv.org/abs/2610.20927))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Finds that most failed long-horizon runs trace back to compaction-summary entries with no support in environment output. A training-free, non-generative judge removes unsupported summary entries, improving cross-run reliability by 2.1-8.9% on AppWorld and OfficeBench without extra tokens.

### Same Context, Different Agents: A Behavioral Study of Semantic Layers, Orchestration and Compaction in Data Agents
- **arXiv**: 2610.20959 ([link](https://arxiv.org/abs/2610.20959))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Studies semantic layers, multi-agent orchestration, and history compaction alone and combined across 7 LLMs and 1,514 long tasks. Each method helps only the agent behavior type it complements (investigators, premature answerers, early quitters), can hurt others, and combinations yield less than the sum of their effects.

### From Long Context to Selective Memory:A Survey of Memory-Centric Compression for Large Language Models
- **arXiv**: 2610.21165 ([link](https://arxiv.org/abs/2610.21165))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: Surveys long-context handling as inference-time memory management, separating memory that participates in computation from external memory that can be retrieved, updated, or discarded, and models these as an information lifecycle under a cost budget. Relevant as a framing for compression, eviction, and forgetting choices in memory systems.

### Rethinking the Role of Tool Graph Memory in Multi-Turn Tool Use
- **arXiv**: 2610.21571 ([link](https://arxiv.org/abs/2610.21571))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: Across 9 models and 2 benchmarks, tool graph memory rarely significantly beats baselines while costing over twice the LLM calls, its guidance is often wrong, and random guidance retains most of the benefit. Storing the same experience as textual insights works better at almost no extra cost.

### Reliable Knowledge Acquisition for Continual Learning Agents
- **arXiv**: 2610.21739 ([link](https://arxiv.org/abs/2610.21739))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: Finds that 12-33% of entries stored by representative agent memory systems hurt later performance when reused. RIKA extracts multi-level knowledge and uses source evidence and later experience to gate what enters the agent's context.

### TEM: Temporal State Tracking Memory for Large Language Model Agents
- **arXiv**: 2610.21900 ([link](https://arxiv.org/abs/2610.21900))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: A training-free memory that stores facts as source-linked versioned records, retrieves relevant versions in source order, and labels historical values so agents can answer questions about changing information. Uses fewer tokens than session-aware RAG and beats it on LoCoMo under a fixed evidence budget.

### Hy-Memory-30B-A3B: Attributed Reinforcement Learning for Long-Term Memory Writing
- **arXiv**: 2610.22196 ([link](https://arxiv.org/abs/2610.22196))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: A compact long-term memory writer trained on Mem0, MemOS, and Hy-Memory write formats via self-distillation plus RL that rewards how well stored memory supports later answers. Ranks first in four setups including unseen EverMemOS, with a 55.49% macro average.

### Beyond Downstream QA: Rethinking How We Evaluate Agent Memory
- **arXiv**: 2610.22209 ([link](https://arxiv.org/abs/2610.22209))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: Argues QA-accuracy benchmarks conflate memory errors with retrieval and generation errors, and introduces FEB-30, 30 fact-evolution trajectories with deterministic ground truth for inspecting memory stores directly. On a representative system intrinsic and extrinsic scores differ by about 16 points, and memory operations are classified correctly only 20% of the time.

### MetaShare: Failure-Aware Collective Self-Improvement for Open-Ended Agents
- **arXiv**: 2610.21887 ([link](https://arxiv.org/abs/2610.21887))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: Maintains a shared store of successful and failed agent modifications with their performance deltas, retrieved across lineages before each generation so agents reuse effective strategies and avoid known dead ends. Matches or beats DGM-Hyperagents across five domains and reaches its best agent in 1.7-2.9x fewer iterations.

### EvolvingBrain: An Adaptive Skill System for Multi-modal Agents Self-Evolution in Open Worlds
- **arXiv**: 2610.20786 ([link](https://arxiv.org/abs/2610.20786))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Builds domain-, plan-, and action-level skills from past trajectories, condensing long interactions into structured memory that guides runtime skill selection. Reports higher success on VAB-Minecraft and DiscoveryWorld; relevant as experience-memory consolidation for multimodal agents.

### Suggested Is Not Superseded: A Pre-Registered Evaluation of a System-One Model as a Memory-Retirement Gate
- **arXiv**: 2610.15710 ([link](https://arxiv.org/abs/2610.15710))
- **Date**: 2026-10-11
- **Category**: Optimization
- **Summary**: Studies when long-term assistant memory should retire a stored claim, using a three-way contract (superseded / needs confirmation / compatible) over 500 labeled pairs. A binary gate retires 39.2% of merely-suggested changes too early, and the three-way gate cuts that to 15.5% at a 15.3-point detection cost. The authors recommend routing suggested changes to pending evidence rather than deleting them on a similarity score.

### Learning Personalized Memory Gating from Delayed One-Sided Feedback
- **arXiv**: 2610.23812 ([link](https://arxiv.org/abs/2610.23812))
- **Date**: 2026-10-16
- **Category**: Optimization
- **Summary**: Frames deciding which extracted facts an agent keeps in a budgeted memory store as online learning with delayed feedback that is only observed for retained items. Warm-Start UCB starts from offline data and adapts per user, with lower regret bounds and better results than baselines across memory budgets and history lengths.

### GLOBE: Evolving Structured Agentic Memory for E-commerce Product Optimization in Generative Search
- **arXiv**: 2610.23709 ([link](https://arxiv.org/abs/2610.23709))
- **Date**: 2026-10-16
- **Category**: Optimization
- **Summary**: Stores product-optimization knowledge as an evolving handbook of field-scoped behaviors, updated by a Reflector from ranking feedback and maintained by Moderator/Curator roles plus a deactivation step for redundant or harmful entries. Structured, curated memory beats monolithic prompt optimization and transfers to unseen categories.

### RL-Guided Temporal Localization for Dual-Channel Retrieval in Long-Horizon Agent Memory
- **arXiv**: 2610.23598 ([link](https://arxiv.org/abs/2610.23598))
- **Date**: 2026-10-16
- **Category**: Optimization
- **Summary**: TIDER trains a 1.7B RL locator to predict the time windows that hold evidence, fuses this temporal channel with semantic retrieval, and reranks by window proximity. It reaches 61.52% on LifeBench and 78.96% on LoCoMo, gains of 8.82 and 3.66 points.

### From Memory Hits to Answerable Evidence: Query-Conditioned Memory Compilation for Long-Term Agent Memory
- **arXiv**: 2610.23313 ([link](https://arxiv.org/abs/2610.23313))
- **Date**: 2026-10-16
- **Category**: Optimization
- **Summary**: MemCompile separates finding relevant memories from assembling the evidence the reader sees, compiling retrieved fragments into a bounded, answer-ready context instead of passing redundant or incomplete hits. It reports 80.52% judge accuracy on LoCoMo and strong LongMemEval-S results.

### Beyond Marginal Influence: Interaction-Aware Memory Selection for LLM Agents
- **arXiv**: 2610.23266 ([link](https://arxiv.org/abs/2610.23266))
- **Date**: 2026-10-16
- **Category**: Optimization
- **Summary**: Shows that ranking memories by relevance or single-record influence misses small sufficient subsets when evidence is redundant or only works jointly. Introduces JointCoreBench and JointCore, which tests groups before singletons and finds minimum-cost sufficient sets with fewer evaluations than singleton deletion.

### Multimodal Filesystem Memory For Long-Horizon Embodied Agents
- **arXiv**: 2610.22686 ([link](https://arxiv.org/abs/2610.22686))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: MFM separates episodic, spatial, semantic/procedural, and working memory for long-horizon foundation-model agents, linking searchable text records back to the original multimodal episodes so agents can retrieve experience and re-check raw observations.

### From Relevant Memories to Sufficient Evidence: Rethinking Memory Utilization in LLM Agents
- **arXiv**: 2610.22668 ([link](https://arxiv.org/abs/2610.22668))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: Argues that relevant retrieved memories are not enough when key facts are scattered or abstracted. QEMem builds query-specific evidence sets via multi-granularity retrieval, source-referenced evidence cards, and targeted refinement, reaching 91.43% judge accuracy on LoCoMo.

### When to Forget: Risk-Controlled Context Adaptation for Long-Horizon Agents
- **arXiv**: 2610.22897 ([link](https://arxiv.org/abs/2610.22897))
- **Date**: 2026-10-16
- **Category**: Optimization
- **Summary**: RECAP decides whether a long-horizon agent should keep, shorten, or drop each history block, using controlled comparisons, an edit predictor, and a certification step that limits harmful or useless edits. On Hunyuan-A13B it edits about 43% of checkpoints while matching full-history success (about 91.9%) and trimming prompt cost.

### Darwin-Claw: Environment-Adaptive Experience Consolidation for Recursively Self-Evolving Agents
- **arXiv**: 2610.23574 ([link](https://arxiv.org/abs/2610.23574))
- **Date**: 2026-10-16
- **Category**: Optimization
- **Summary**: Replaces raw interaction-log memory with a hierarchical experience-consolidation system that attributes errors and distills episodic experience into operational skills and lasting memory via updated prototype vectors. It reports gains on WildClawBench.

### ECHOES: Seeing Beyond the Current Image via Recursive History Compression and Privileged On-Policy Distillation
- **arXiv**: 2610.22408 ([link](https://arxiv.org/abs/2610.22408))
- **Date**: 2026-10-14
- **Category**: Optimization
- **Summary**: Compresses a GUI agent's screenshot history into a recursively updated textual state, trained by distillation from a privileged teacher that sees multiple images. The deployed agent no longer needs to keep historical screenshots.

### ProPerAgent: Toward Memory-Driven Proactive Assistance
- **arXiv**: 2610.22671 ([link](https://arxiv.org/abs/2610.22671))
- **Date**: 2026-10-15
- **Category**: Optimization
- **Summary**: Introduces ProPerMem, which pairs egocentric video with year-long personal memories, and ProPerAgent, which retrieves from a graph-organized memory store and gates which memories are worth surfacing. A lightweight RL stage reduces early or repeated interventions.

### MARS: Memory-Aware Routing for Session-Level LLM Assistants
- **arXiv**: 2610.23583 ([link](https://arxiv.org/abs/2610.23583))
- **Date**: 2026-10-16
- **Category**: Optimization
- **Summary**: Jointly decides which prior session context an assistant sees and which model answers each turn. On RealMem it keeps about 98% of full-context GPT-4o QA performance at roughly 15% of the generation API cost, controller overhead included.

### BetaMem: Learning to Remember a Changing World for Embodied Agents
- **arXiv**: 2610.26554 ([link](https://arxiv.org/abs/2610.26554))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: Builds traceable six-layer long-term memory for embodied agents, governed by a dual-level write contract and trained with SFT and RL to write accurate records. Leads listed memory methods on M3-Bench-robot, LoCoMo, OpenEQA, and EgoLifeQA while cutting output tokens per stored action.

### Remembering Has a Price: Learning Memory Worth under Resource Constraints
- **arXiv**: 2610.26453 ([link](https://arxiv.org/abs/2610.26453))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: Finds that under tight generation, interaction, and memory budgets, existing lifelong-agent memory methods can do no better than plain retrieval or no memory. TokenWorth learns query-conditioned memory value online from sparse execution feedback and uses it for retrieval and bounded memory management, giving the best success rate with the fewest output tokens on LifelongAgentBench.

### MemDerive: A Diagnostic Benchmark for Agent Memory over Evolving Data
- **arXiv**: 2610.25373 ([link](https://arxiv.org/abs/2610.25373))
- **Date**: 2026-10-18
- **Category**: Optimization
- **Summary**: Benchmark testing whether long-running agents can derive current task state from many changing records, with gold derivations for diagnosis. Four memory systems trail BM25 on derived state, mainly because they fail to retrieve intermediate facts they already store and rarely update conclusions after implied changes.

### MemBubble: Benchmarking How Agent Memory Shapes LLM Response Diversity
- **arXiv**: 2610.25127 ([link](https://arxiv.org/abs/2610.25127))
- **Date**: 2026-10-18
- **Category**: Optimization
- **Summary**: A 1,000-item benchmark built from real-conversation user preferences that measures whether agent memory narrows response diversity. Across models and memory mechanisms, entropy drops about 35% on average versus supplying full interaction history, exposing a cost of memory compression.

### Memory as Belief: Bayesian Evolution of Memory for Self-Evolving LLM Agents
- **arXiv**: 2610.25119 ([link](https://arxiv.org/abs/2610.25119))
- **Date**: 2026-10-18
- **Category**: Optimization
- **Summary**: BEAM treats the value of each stored memory as a context-dependent belief updated from execution feedback, rather than a fixed historical success rate. Improves memory use and continual self-evolution on reasoning and code-generation benchmarks.

### HABIT-Bench: Evaluating Habit Induction from Longitudinal Weak Evidence in Agent Memory
- **arXiv**: 2610.24520 ([link](https://arxiv.org/abs/2610.24520))
- **Date**: 2026-10-17
- **Category**: Optimization
- **Summary**: Tests whether agent memory systems can infer user habits from weak, scattered evidence over hundreds of synthetic sessions and apply them correctly, including exceptions, habit changes, and declined suggestions. The best of eight memory methods reaches only about 33.6% macro accuracy, even with annotated evidence provided.

### MemPrice: Online Memory Allocation via Adaptive Pricing for Long-Horizon Agents
- **arXiv**: 2610.24955 ([link](https://arxiv.org/abs/2610.24955))
- **Date**: 2026-10-18
- **Category**: Optimization
- **Summary**: Treats the context window as a scarce resource and decides which memories a long-horizon agent keeps, how much context each gets, and at what level of detail. An adaptive price keeps detailed memories only when their expected value justifies the space they use.

### Memories That Outlive Their Reasons: Dependency-Tethered Memory for Tool-Using LLM Agents
- **arXiv**: 2610.25123 ([link](https://arxiv.org/abs/2610.25123))
- **Date**: 2026-10-18
- **Category**: Optimization
- **Summary**: Stored verification verdicts can stay valid in agent memory after an upstream dependency (e.g., a signing key) is revoked. Tether records each verdict's dependencies at write time and withdraws unsupported verdicts at read time, cutting unsafe publications to 0.3% with 37% fewer verification calls.

### Do Conversational Agents Need Explicit Memory? A Controlled Comparison with Raw-History Retrieval
- **arXiv**: 2610.24671 ([link](https://arxiv.org/abs/2610.24671))
- **Date**: 2026-10-17
- **Category**: Optimization
- **Summary**: Compares six recent explicit memory systems with raw-history RAG on LongMemEval-S and BEAM-100K. Explicit memory gives only narrow gains for some question types and tight context budgets, with no consistent advantage over strong raw-history baselines despite higher construction cost.

### Bud ContextCompact 2.0: Context Compaction for Agent Success and Accuracy with Small Language Models and Constrained Context Windows
- **arXiv**: 2610.25516 ([link](https://arxiv.org/abs/2610.25516))
- **Date**: 2026-10-18
- **Category**: Optimization
- **Summary**: A runtime feature that summarizes older agent turns so small models can keep working within tight context windows. Improves recall and SWE-bench Verified resolve rates on long sessions, though gains depend on trigger timing and are partly offset by summarization latency.

### Editing as Language: Teaching LLM Agents a Grammar for Native Context Editing
- **arXiv**: 2610.25550 ([link](https://arxiv.org/abs/2610.25550))
- **Date**: 2026-10-18
- **Category**: Optimization
- **Summary**: Teaches agents a special-token grammar for editing their own context during generation. On four long-horizon software and terminal benchmarks, it raises task success by 4.5-5.6 points while cutting token usage by 15-36%.

### Are Self-Evolving Agents Continual Learners?
- **arXiv**: 2610.25858 ([link](https://arxiv.org/abs/2610.25858))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: Evaluates agents that rewrite prompts, memory, and skills (ReasoningBank, GEPA, Meta-Harness) on four drifting task streams from BIRD, BFCL, and ScienceWorld. They gain plasticity but lose stability, as self-edits interfere across tasks and memory retrieval pulls in irrelevant or conflicting experiences.

### Procedural Memory for Language Agents: A Neurosymbolic Perspective on Explicit Goal Structure
- **arXiv**: 2610.25996 ([link](https://arxiv.org/abs/2610.25996))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: Position paper arguing that LLM agents struggle on long multi-step tasks partly for lack of inspectable procedural memory, separate from semantic and episodic memory. Proposes Goal-Oriented Graphs of goals and prerequisites as that memory and discusses building them and combining them with neural reasoning.

### Hippo: Training-Free Agent Self-Evolution via Hippocampal Replay
- **arXiv**: 2610.24453 ([link](https://arxiv.org/abs/2610.24453))
- **Date**: 2026-10-17
- **Category**: Optimization
- **Summary**: A training-free memory framework that compares multiple attempts at a task to extract reusable decisions with their applicability conditions, then merges overlapping and resolves conflicting memories. Gains on SWE-bench Verified, WebArena, and Mind2Web while retaining far fewer experiences than naive accumulation.

### CoMem: Learning to Anticipate Failures from Retrieved Experience
- **arXiv**: 2610.25790 ([link](https://arxiv.org/abs/2610.25790))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: Instead of placing retrieved past cases and learned parametric memory side by side, feeds retrieved experience into the learned memory during training and inference so it produces retrieval-conditioned failure hypotheses. Strong results across two backbones on five math, code, and multi-hop QA benchmarks.

### ReTTT: Reflection-Driven Test-Time Training via Experience-Based Parametric Memory
- **arXiv**: 2610.23942 ([link](https://arxiv.org/abs/2610.23942))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: Agents store reflection lessons in explicit memory and consolidate them into an episode-local LoRA adapter with the backbone frozen. Beats trajectory-based test-time training in all six ALFWorld, ScienceWorld, and SWE-bench Lite settings, by up to 12.14 points.

### LVMH: A Meta-Optimization Harness for Long-Video Agent Memory
- **arXiv**: 2610.23904 ([link](https://arxiv.org/abs/2610.23904))
- **Date**: 2026-09-29
- **Category**: Optimization
- **Summary**: A multi-agent harness that searches memory-policy code for long-video agents as a multi-objective problem, with safeguards against self-certification and overfitting. The discovered SEEM policy relies mainly on structured text memory and consults frames selectively, generalizing to unseen benchmarks at much lower token and latency cost.

### Latent Multimodal Memory Reasoning
- **arXiv**: 2610.23890 ([link](https://arxiv.org/abs/2610.23890))
- **Date**: 2026-09-28
- **Category**: Optimization
- **Summary**: LMMR organizes long-term multimodal memory for personalized agents in a latent space, mapping text and visual features into a shared sparse-autoencoder concept space to build turn-level memory graphs fed back into generation. Outperforms baselines on Mem-Gallery and MemEye.

### SPEM: Structure-Aware Procedural Memory for Efficient Skill Use in LLM Agents
- **arXiv**: 2610.26995 ([link](https://arxiv.org/abs/2610.26995))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: A procedural memory that stores atomic skills alongside reusable skill compositions mined from successful runs, reusing proven composition templates when applicable and otherwise selecting skills with a state- and structure-aware GNN. Improves success while cutting token and runtime cost on ALFWorld and SkillsBench.

### Magnolia: A Persistent-Memory Agent Framework for Computational Chemistry
- **arXiv**: 2610.27230 ([link](https://arxiv.org/abs/2610.27230))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: An LLM agent for docking, molecular dynamics, and quantum chemistry workflows with a three-tier memory that consolidates session observations into validated cross-project rules. In four case studies, memory-enabled runs pass reproducibility checks that memory-free runs fail (e.g., 10/10 vs. 1-4/10 docking-configuration checks).

### M-Plan: Comprehensive Planning For LLM Agents with Memory Arrangement
- **arXiv**: 2610.27032 ([link](https://arxiv.org/abs/2610.27032))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: A closed-loop multi-agent framework combining long-term and short-term memory that supplies agents with task milestones, insights, and on-demand hints, then stores refined task knowledge for reuse. Reports better accuracy and efficiency than baselines on ALFWorld, WebShop, and PDDL.

### REM: What to Store, When to Recall, What to Forget in Experience Memory for Coding Agents
- **arXiv**: 2610.27377 ([link](https://arxiv.org/abs/2610.27377))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: An experience-memory framework for coding agents that decides storage, recall timing, and forgetting from within the agent's reasoning-and-action loop. On repository-level bug-fixing benchmarks it retrieves related trajectories more accurately and modestly improves resolution at lower cost, arguing that memory governance matters more than retrieval accuracy.

### ProMemAgent: Long-Horizon Proactive Assistance with Context-Aware Prospective Memory from Sensory Perceptions
- **arXiv**: 2610.27400 ([link](https://arxiv.org/abs/2610.27400))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: A proactive agent that builds prospective memory from egocentric video and audio to assist with tasks due hours or days later. Releases CPMBench (1,000 instances, eight categories), where ProMemAgent achieves the strongest memory retrieval and long-horizon assistance.

### More Memory, Worse Agents: Error Reproduction and Anti-Persistence in LLM Agents
- **arXiv**: 2610.27406 ([link](https://arxiv.org/abs/2610.27406))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: Shows that agents storing distilled rules, summaries, or skills can regenerate their own errors through cycles of abstraction and re-abstraction. Anti-Persistence keeps raw trajectories and outcomes but synthesizes task-specific guidance on demand and discards it after use, yielding higher held-out success at the lowest average LLM-call cost.

### MemDev-Bench: Does Memory Help Code Agents? Benchmarking Memory Systems over Real Repository Histories
- **arXiv**: 2610.27524 ([link](https://arxiv.org/abs/2610.27524))
- **Date**: 2026-10-20
- **Category**: Optimization
- **Summary**: A benchmark of ~4,900 historical tasks tied to 555 base tasks in evolving real repositories, labeled by relevance, for testing memory systems in coding agents. Memory helps localization and editing but can cause failures via unverified reuse, and raw trajectories reduce steps more than compressed memory.

### DuplexLedger: Benchmarking Transactional Memory in Full-Duplex Speech Agents
- **arXiv**: 2610.27581 ([link](https://arxiv.org/abs/2610.27581))
- **Date**: 2026-10-20
- **Category**: Optimization
- **Summary**: A bilingual benchmark of 1,094 persistent full-duplex speech-agent sessions with labels for what to store, revise, or ignore. Tested models reach only ~2% final-state fact coverage; the proposed ACT-Mem add-on raises latest-value accuracy from ~4% to 8.7% at some cost to interruption handling.

### When Does Experience Memory Help Closed-Loop LLM Driving Agents? A Controlled Evaluation with Resampled Warmup Pools, Token-Matched Fillers, and Audited Baselines
- **arXiv**: 2610.27714 ([link](https://arxiv.org/abs/2610.27714))
- **Date**: 2026-10-20
- **Category**: Optimization
- **Summary**: A controlled HighwayEnv evaluation with ten resampled warmup pools and token-matched filler controls. Reported experience-memory gains depend mostly on which warmup pool is drawn, no retrieval design beats the filler controls, and baseline quality can reverse conclusions.

### Evaluating Context Compaction on the Questions That Come Later
- **arXiv**: 2610.27301 ([link](https://arxiv.org/abs/2610.27301))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: Tests whether question-driven context compaction for LLM agents still serves later questions, comparing methods against random sentence deletion at equal token budgets on four corpora and recorded agent trajectories. Question-targeted selection generally does no better than random on later questions; LLMLingua-2 helps in some settings, and rankings vary across tasks.

### LAMB: Latent Multi-Hypothesis Beliefs for Long-Horizon Large Language Agents
- **arXiv**: 2610.26955 ([link](https://arxiv.org/abs/2610.26955))
- **Date**: 2026-10-18
- **Category**: Optimization
- **Summary**: A recurrent framework that keeps interaction evidence and competing hypotheses about unobserved state as latent representations instead of natural-language memory, avoiding information loss from repeated compression. Matches or beats PABU on ALFWorld, BabyAI, ScienceWorld, and Crafter (+6.0 ALFWorld SR@30, +22.0 ScienceWorld).

### Memory as Code: Declarative Retrieval over Codified Long-Term Memory
- **arXiv**: 2610.27700 ([link](https://arxiv.org/abs/2610.27700))
- **Date**: 2026-10-20
- **Category**: Optimization
- **Summary**: MaC organizes agent long-term memory into a three-layer executable structure and compiles queries into programs that process stored facts declaratively rather than by relevance selection. Improves LLM-judged accuracy by up to ~15.9% on LoCoMo and LongMemEval while substantially reducing token usage.

### Cache Engineering for Agents
- **arXiv**: 2610.28577 ([link](https://arxiv.org/abs/2610.28577))
- **Date**: 2026-10-20
- **Category**: Optimization
- **Summary**: Lets LLM agents manage their active KV cache directly (excluding entries from attention, adjusting positional encodings) without editing history or re-prefilling retained context. The AKV serving engine exposes a stateless interface while handling cache reuse and eviction, and a tool-response rolling-drop policy improves scores at lower cost.

### Industrial ReMEmbR: Scaling Spatiotemporal Memory to Robot Fleets
- **arXiv**: 2610.28624 ([link](https://arxiv.org/abs/2610.28624))
- **Date**: 2026-10-20
- **Category**: Optimization
- **Summary**: Extends NVIDIA's ReMEmbR into a shared spatiotemporal memory for warehouse robot fleets that agents query by content, position, and time. Generates scene descriptions only on demand to cut server compute, and encodes video on-device so raw frames never leave the robot.

### What Survives When Activation Steering Is Used as Memory
- **arXiv**: 2610.14958 ([link](https://arxiv.org/abs/2610.14958))
- **Date**: 2026-10-10 (v2 revised 2026-10-19)
- **Category**: Optimization
- **Summary**: Tests activation steering vectors as a training-free memory for facts and user preferences in a frozen LLM. On Qwen3.5 models the memory rarely disturbs unrelated responses, but stored facts are seldom recalled and preferences can flip polarity depending on the reference vector used at storage time.

### MemT-1.0: Towards Memory-Native Evolution
- **arXiv**: 2610.26825 ([link](https://arxiv.org/abs/2610.26825))
- **Date**: 2026-10-19 (v2 revised 2026-10-20)
- **Category**: Optimization
- **Summary**: A family of foundation models that build memory into their own computation instead of relying on external retrieval, combining token-level memory updates with a Mixture-of-Storage design to scale capacity. The Nano and Flash variants are competitive with retrieval-augmented methods while largely retaining general abilities.

### SpatialBrain: Spatial Intelligence Growing from Experience
- **arXiv**: 2610.29317 ([link](https://arxiv.org/abs/2610.29317))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: Keeps a vision-language backbone frozen and grows spatial-reasoning ability through memory: a 3DFusionMemory of queryable spatial relations, a reusable spatial skill library, and experience about when to use them, with completed trajectories condensed into process records and consolidated between task blocks. Beats direct answering on four of five spatial benchmarks and ties on the fifth.

### Memory-Centric Continual Learning for AI Agents
- **arXiv**: 2610.29357 ([link](https://arxiv.org/abs/2610.29357))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: Argues agent memory should be judged by whether it improves future actions rather than by fact recall, and proposes MCCL: a taxonomy of memory by storage, form, and management, a two-loop lifecycle where memory updates inside and management policies are refined from task feedback outside, an evaluation protocol for retention, adaptation, and transfer, and a scaling framework over experience, storage, and compute.

### MOSAIC: An Omni-Modal Benchmark for Long-Term Memory and Cross-Modal Reasoning in Conversational Agents
- **arXiv**: 2610.29249 ([link](https://arxiv.org/abs/2610.29249))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: A 923-question benchmark over 11-24-session persona conversations spanning text, image, video, and audio, with a matched protocol that varies only how information is represented, retrieved, and delivered to locate where memory pipelines fail. Finds modality-dependent information loss, reading errors even with correct evidence, and poor abstention.

### Uni-Mem: Learning a Long-Horizon Agentic Memory Manager with Unified Online Policy Optimization
- **arXiv**: 2610.29671 ([link](https://arxiv.org/abs/2610.29671))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: Trains a single agent memory manager for both memory construction and retrieval end-to-end with online RL, using Stage-Decoupled GRPO for per-stage learning signals and Event-Wise Credit Assignment to route rewards to the responsible memory operations. Outperforms the strongest prior RL-based memory method on LoCoMo and LongMemEval.

### MemoryTax: The Bitter Lesson of Agent Memory
- **arXiv**: 2610.29823 ([link](https://arxiv.org/abs/2610.29823))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: Compares designed memory systems such as Mem0 and Zep against coding agents that search raw conversation history, tracking cost per run. Designed memory mainly compensates for weaker models, can cost more to build than a full-context run, and caps a stronger model at what a weaker one stored; the best cost-accuracy point (99% on a LoCoMo conversation) came from an agent searching raw history at under half the full-context cost.

### Remembering Through Change: Provenance-Preserving Hypergraph Memory for Multimodal Agents
- **arXiv**: 2610.29995 ([link](https://arxiv.org/abs/2610.29995))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: MHG-Mem is a multimodal hypergraph long-term memory that links persistent entities, their evolving states across sessions, and the source visual evidence, avoiding both lossy image-to-text compression and unlinked raw observations. Paired with hypergraph-based agentic search, it gains 8.20-9.98% over the strongest baseline on three benchmarks.

### PreCoMem: Predictive Cognitive Memory for Self-Evolving Long-Term Dialogue Agents
- **arXiv**: 2610.29467 ([link](https://arxiv.org/abs/2610.29467))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: A predictive-coding memory update policy that stores user facts as confidence-weighted beliefs and gates each turn by an Effective Surprisal signal into reinforcing, storing as a low-confidence hypothesis, or softly decaying contradicted facts, separating noise from real belief drift. Reports state-of-the-art results on LoCoMo, LongMemEval-S, and PersonaMem-v2 and introduces the DiMoBench belief-drift benchmark.

### DiaLong: Benchmarking Reminiscence in Long-Context Dialogues
- **arXiv**: 2610.25463 ([link](https://arxiv.org/abs/2610.25463))
- **Date**: 2026-10-18 (v2 revised 2026-10-20)
- **Category**: Optimization
- **Summary**: A benchmark of 100 human-written, LLM-extended conversations longer than prior datasets, scored by a 40-statement fact-recall task per dialogue. Both current LLMs and proposed memory-enhancement methods recall poorly, indicating long-dialogue memory remains an open problem.

### Why Bother Me Again? Benchmarking Personal Agent Memory for Interaction Preferences
- **arXiv**: 2610.30485 ([link](https://arxiv.org/abs/2610.30485))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: MemPABench is an interactive environment that tests whether personal agents remember how users want to be assisted, such as when to ask for clarification or confirmation and when to act independently. Across four memory systems and four LLM backbones, retrieval-based memory does no better than having no memory, and file-based memory applies preferences too broadly and adapts poorly when preferences change.

### Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought
- **arXiv**: 2610.30755 ([link](https://arxiv.org/abs/2610.30755))
- **Date**: 2026-10-22
- **Category**: Optimization
- **Summary**: Raw-RAG, a baseline that runs dense retrieval and reranking over unprocessed conversation history, beats the strongest agentic memory system it is compared with in six of seven benchmark-model settings. The authors attribute this to better evidence coverage and argue that transformed memory stores lose information that raw history keeps.

### The Value of Memory in Language Agents
- **arXiv**: 2610.31303 ([link](https://arxiv.org/abs/2610.31303))
- **Date**: 2026-10-22
- **Category**: Optimization
- **Summary**: A decision-theoretic framework that tracks memory's value, measured as avoided task loss, from raw history through stored state and use to the cost of recovering or revising it. Simulations and LoCoMo diagnostics separate failures caused by lost information, misapplied evidence, and flawed evaluation.

### Subgoal-aware Memory Graph for GUI Agent
- **arXiv**: 2610.31307 ([link](https://arxiv.org/abs/2610.31307))
- **Date**: 2026-10-22
- **Category**: Optimization
- **Summary**: Condenses past GUI-agent runs into subgoal-level memory units, which are coarser than single actions and finer than whole trajectories. The units are stored as graph nodes that can be merged or extended and are retrieved by the current screen. Raises success rate by 11.11% over the baseline on SPA-Bench.

### Muffin - A Shared Memory Buffer for Asynchronous AI Agents
- **arXiv**: 2610.31355 ([link](https://arxiv.org/abs/2610.31355))
- **Date**: 2026-10-22
- **Category**: Optimization
- **Summary**: An asynchronous multi-agent framework in which agents post interim findings to a shared memory buffer and keep their internal reasoning private. It is more accurate than multi-agent debate and uses about 77% fewer tokens.

### ColaBench: Evaluating Memory-Guided Knowledge Acquisition in Personal Agents
- **arXiv**: 2610.30989 ([link](https://arxiv.org/abs/2610.30989))
- **Date**: 2026-10-22
- **Category**: Optimization
- **Summary**: A synthetic benchmark of 349 tasks, 10 user profiles, and 13,033 documents that tests whether personal agents use long-term interaction memory to retrieve the right knowledge. The proposed MemKB links state summaries to documents and reaches 86.25% accuracy. Unsupported personal assumptions and misapplied rules remain the main sources of error.

### MemPlan: Memory-Conditioned PDDL Planning for Partially Observable Text Environments
- **arXiv**: 2610.30379 ([link](https://arxiv.org/abs/2610.30379))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: Uses LLMs only to translate between text and symbolic PDDL planning, guided by a graph memory of plausible hypotheses and a negative memory of hypotheses that feedback has refuted. Beats language-only and PDDL-aware baselines on TextWorld, ALFWorld, and Robotouille, and uses far fewer online tokens than ReAct-style planners.

### Externalise the Memory: A Pre-Registered Study of Where an Embodied Agent's Experience Should Live
- **arXiv**: 2610.30478 ([link](https://arxiv.org/abs/2610.30478))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: Compares distilling a memory-augmented VLM teacher's experience into LoRA student weights against keeping it in an external retrieval buffer of lessons. Attaching the buffer to fixed student weights gives a +34 pp gain, while distilling memory into weights does no significantly better than an action-only control.

### Memory-Aware Reward Modeling: Learning Human Preferences for LLM Memory Use
- **arXiv**: 2610.31272 ([link](https://arxiv.org/abs/2610.31272))
- **Date**: 2026-10-22
- **Category**: Optimization
- **Summary**: About 1,000 pairwise judgments from 87 users on their own ChatGPT queries and memories show that users do not consistently prefer responses that draw on memory, while automatic judges strongly favor them. A reward model trained on the human judgments predicts preferences with 72.8% accuracy and can guide when memory should be used.

### When Is a Memory Safe Enough to Act On? Action-Conditioned Verification for Long-Lived Agents
- **arXiv**: 2610.31446 ([link](https://arxiv.org/abs/2610.31446))
- **Date**: 2026-10-22
- **Category**: Optimization
- **Summary**: Treats re-checking the memories behind a planned action as a sequential stopping problem: proceed, verify, or abstain, depending on the action's risk and the cost of checking. The proposed AMV-Guard gate picks verification checks by expected value of information, so stale memories are not acted on in high-stakes actions.

### ProactEgoMem: Benchmarking Proactive Memory in Streaming Egocentric Video
- **arXiv**: 2610.30089 ([link](https://arxiv.org/abs/2610.30089))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: A benchmark for agents that must proactively capture and update memory from streaming egocentric video, covering information capture, object-state tracking, and location tracking. At the Intervention Level the agent maintains memory itself through tool calls, and a QA split scores the memory it builds. Even the strongest proprietary and streaming models fail to build memory that is both timely and accurate.

### ActionRAG: Evidence-Refining Graph Diffusion for Long-Term Memory in LLM Agents
- **arXiv**: 2610.32752 ([link](https://arxiv.org/abs/2610.32752))
- **Date**: 2026-10-23
- **Category**: Optimization
- **Summary**: A graph-based long-term memory for LLM agents that fixes two failure points in memory pipelines: indexing errors that split or merge entities (addressed with label reconciliation and tiered entity resolution) and retrieval that treats initial similarity scores as final (addressed with query-time graph diffusion that refines triple scores while protecting direct evidence). Reports 55.1 average accuracy on MemoryAgentBench, 5.4 points above the strongest retrieval baseline, with low per-query cost and latency on consumer hardware.

### Agentic Memory Management Is the Next Frontier of Information Retrieval
- **arXiv**: 2610.32464 ([link](https://arxiv.org/abs/2610.32464))
- **Date**: 2026-10-23
- **Category**: Optimization
- **Summary**: Position paper arguing that agent memory management (how memory is structured, stored, searched, retrieved, and used) is a natural extension of IR research. Proposes a system-level framework and a taxonomy of memory objects as constants, functions, and operators with distinct retrieval semantics, and a research agenda covering benchmarks, memory-utility measurement, and optimization that combines parametric and non-parametric updates.

### 4DMemory: Benchmarking Long-Horizon Spatiotemporal Memory with Harness-Augmented Agents
- **arXiv**: 2610.32332 ([link](https://arxiv.org/abs/2610.32332))
- **Date**: 2026-10-23
- **Category**: Optimization
- **Summary**: Introduces LongVideo (about 900 hours of video, 5,000+ reviewed questions) and 4DMemoryBench for long-horizon spatiotemporal memory, plus a 4DMemory Harness combining skills, 22+ tool models, and a model-specific RAG memory. Across 13 models, standalone foundation models struggle at long horizons while the harness improves each by over 50%, showing the value of external memory for long-horizon agents.

### Lifelong Context Adaptation through Bidirectional Memory-Skill Learning
- **arXiv**: 2610.32295 ([link](https://arxiv.org/abs/2610.32295))
- **Date**: 2026-10-23
- **Category**: Optimization
- **Summary**: MemCryst lets a frozen LLM learn memory and skills jointly: recurring episodes in memory create and revise skills, and skill-guided interactions produce new memories. Task outcomes adjust each served record's retrieval likelihood without rewriting its content. Leads 7 of 10 comparisons across embodied, long-document, conversation, math, and code settings; on ALFWorld joint serving reaches 63.17% vs. 59.83% memory-only.

### SPECMEM: Accelerating Agentic Tool Calling via Live Memory Management
- **arXiv**: 2610.31840 ([link](https://arxiv.org/abs/2610.31840))
- **Date**: 2026-10-22
- **Category**: Optimization
- **Summary**: Uses a live, cross-session memory of a user's past verified tool calls as drafts for speculative decoding, with bounded per-user stores, LRU eviction, and deferral of irreversible calls until verification. Keeps acceptance stable where a frozen store decays (27% more accepted tokens, up to 1.74x wall-clock speedup); per-user scoping also closes a measured cross-user leakage channel.

### Can Test-Time Memory Evolution Outperform Test-Time Training for Scientific Discovery?
- **arXiv**: 2610.32046 ([link](https://arxiv.org/abs/2610.32046))
- **Date**: 2026-10-23
- **Category**: Optimization
- **Summary**: Proposes Test-Time Memory Evolution (TTME), which updates an external memory of distilled experience instead of model weights during discovery. In a controlled comparison it outperforms test-time training on all five math tasks while cutting FLOPs by 82.8-84.6% and runtime by 47.7-58.4%, making external memory a cheaper adaptation route for agents.

### Compact-Bench: Measuring What Context Compaction Costs Long-Horizon Coding Agents
- **arXiv**: 2610.31710 ([link](https://arxiv.org/abs/2610.31710))
- **Date**: 2026-10-22
- **Category**: Optimization
- **Summary**: Isolates the effect of a single compaction by pairing full-history and summary-only continuations from the same repository state, across 35 SWE-bench repairs, 146 agentic sessions, and 106 production compaction chains. Across 14 summarizer backbones, compaction breaks 5-64% of full-history successes, and LLM summaries keep at most 16.0% of recurring details vs. 79.1% for mechanical extraction, showing compaction must preserve task progress, not just relevant information.

### Benchmarks Are Surprisingly Compaction-Friendly
- **arXiv**: 2610.31778 ([link](https://arxiv.org/abs/2610.31778))
- **Date**: 2026-10-22
- **Category**: Optimization
- **Summary**: Compares five compaction strategies with three frontier models in a fixed OpenCode scaffold on PaperBench, ProgramBench, and PostTrainBench. No method beats default self-summarization and more aggressive discarding costs up to 20 points, while compaction silently drops task constraints (about a third of anti-cheating rules after the first summary; how-to-work instructions dropped about 6x more often than specs in real sessions). Argues benchmarks understate compaction loss because progress is saved on disk.

### AlphaMemo: Structured Search-Process Memory for Self-Evolving Alpha Mining Agents
- **arXiv**: 2606.20625 ([link](https://arxiv.org/abs/2606.20625))
- **Date**: 2026-05-26 (v2 revised 2026-10-22)
- **Category**: Optimization
- **Summary**: Instead of storing final factors or full trajectories, a self-evolving alpha-mining agent records which edit motifs (extracted from AST diffs) work or fail under specific parent contexts, with confidence-gated residual memory over a search-ledger prior and asymmetric veto of high-confidence failure patterns. Improves out-of-sample performance and discovery efficiency under a fixed budget on CSI 500 and S&P 500. Catch-up entry via the 2026-10-22 revision.

### Contextual Memory Virtualisation: DAG-Based State Management and Structurally Lossless Trimming for LLM Agents
- **arXiv**: 2602.22402 ([link](https://arxiv.org/abs/2602.22402))
- **Date**: 2026-02-25 (v2 revised 2026-10-22)
- **Category**: Optimization
- **Summary**: Models an agent session's accumulated context as version-controlled state in a DAG with snapshot, branch, and trim operations, borrowing from OS virtual memory to reuse context across parallel sessions. A three-pass trimming algorithm keeps user/assistant messages intact while removing tool-output and metadata bloat, cutting tokens by 20% on average (up to 86%) and staying economical under prompt caching. Catch-up entry via the 2026-10-22 revision.

### PolyMemDB: A Polyglot Database System for AI Memory Management
- **arXiv**: 2608.25577 ([link](https://arxiv.org/abs/2608.25577))
- **Date**: 2026-08-26 (v2 revised 2026-10-22)
- **Category**: Optimization
- **Summary**: A long-term memory store for personal AI agents with a polyglot architecture (graph, vector, probabilistic, and spatial-temporal memory) to avoid fragmenting multi-dimensional data, plus a probabilistic inference engine that combines temporal decay with semiring aggregation to resolve long-term factual conflicts and record fine-grained provenance. Catch-up entry via the 2026-10-22 revision.

### The Hidden Costs of Forgetting: A Study of Trajectory Deletion in Software Engineering Agents
- **arXiv**: 2610.35496 ([link](https://arxiv.org/abs/2610.35496))
- **Date**: 2026-10-26
- **Category**: Optimization
- **Summary**: Evaluates 42 trajectory-reduction (forgetting) configurations varying how, where, how much, and when older-turn content is deleted, over 9,400 runs of two agents on SWE-bench Verified. Large deletions (even all reasoning text) preserve effectiveness only if delayed, agents often re-fetch deleted content, and while flat pricing shows savings in 26 of 42 settings, a caching-aware cost model shows none because trimming breaks the cached prefix.

### MarkovSim: an LLM Agent Harness with Bounded Context for Long-Horizon Computational Simulation
- **arXiv**: 2610.35349 ([link](https://arxiv.org/abs/2610.35349))
- **Date**: 2026-10-26
- **Category**: Optimization
- **Summary**: Stores a long simulation workflow's record in schema-defined memory and rebuilds a compact progress summary at finite-state-machine transitions as the agent's context, keeping context bounded regardless of workflow length. On six finite element analysis benchmarks it succeeds in 16 of 18 runs and self-corrects solver and physics faults.

### Learning to Remember: Advances in Memory Mechanisms for Large Language Models
- **arXiv**: 2610.35089 ([link](https://arxiv.org/abs/2610.35089))
- **Date**: 2026-10-26
- **Category**: Optimization
- **Summary**: A survey organizing LLM and agent memory research by memory life cycle, storage substrate, and system role, covering nonparametric memory, parametric memory (activations, caches, modules, weights), and memory for agent evolution, with evaluation as a cross-cutting component. Aims to guide persistent, adaptive, auditable, and safely updatable memory-augmented agents.

### Adaptive Memory Index Evolution for Agents
- **arXiv**: 2610.34977 ([link](https://arxiv.org/abs/2610.34977))
- **Date**: 2026-10-26
- **Category**: Optimization
- **Summary**: AMIE is a plug-in layer that updates per-memory access state from deployment retrievals without changing stored content or retraining the host memory system; even a zero-call retrieval-frequency policy matches semantic keep/suppress policies in several settings. Trained AMIE improves downstream F1/accuracy in all 15 comparisons across five hosts and three benchmarks (+0.70 to +3.37 points, up to 25% relative).

### BehaviorMem: Building and Evaluating User Memory from Real-World E-Commerce Behavior Streams
- **arXiv**: 2610.34790 ([link](https://arxiv.org/abs/2610.34790))
- **Date**: 2026-10-26
- **Category**: Optimization
- **Summary**: Introduces BehaviorMemBench from over three years of real e-commerce logs (1,194 users, 17,462 behavioral batches) and BehaviorMem, which stores explicit behavioral facts and inferred user traits in long- and short-term scopes. It outperforms other agentic memory methods on both remembering and inference, though rankings differ between the two and statistical baselines remain competitive.

### The Right Fact, the Wrong Decision: SciValidityBench for Scientific Agent Memory
- **arXiv**: 2610.34767 ([link](https://arxiv.org/abs/2610.34767))
- **Date**: 2026-10-26
- **Category**: Optimization
- **Summary**: Argues agent-memory benchmarks test retrieval but not whether a retrieved result is valid to act on, and introduces SciValidityBench (64 TaskSpecs, five validity modules, six domains) plus SciStateForge, which compiles experimental histories into explicit decision-governing state. Compiled state improves valid decisions by 9.2-18.8 points over a generic Event Graph across four model families, while retrieval alone does not.

### Agent Memory as Recommendation: Recommender-System Design for Long-Term Memory of LLM Agents
- **arXiv**: 2610.34673 ([link](https://arxiv.org/abs/2610.34673))
- **Date**: 2026-10-26
- **Category**: Optimization
- **Summary**: Casts memory selection as budgeted slate recommendation; AgentMemRec uses recommender-system components with no LLM calls during selection or writing. Beats A-Mem, HippoRAG 2, DynamicRAG, and T-Mem by 10-31 accuracy points on LongMemEval, matches a 64-call LLM reranker at 3.2x lower serving cost, and beats Mem0 and Zep on LoCoMo.

### Memory Tax: Dissecting the Net Value of Agent Memory
- **arXiv**: 2610.34073 ([link](https://arxiv.org/abs/2610.34073))
- **Date**: 2026-10-25
- **Category**: Optimization
- **Summary**: A large-scale evaluation finding many dedicated agent memory systems underperform naive RAG over raw history, and a decomposition of memory's net value into a memory benefit and a "memory tax" incurred when memory processing removes or obscures evidence. Examines the system- and evaluation-side sources of this tax.

### CoEvolve: Counterfactual-Guided Co-Evolution of Memory and Collaboration in Multi-Agent Systems
- **arXiv**: 2610.33539 ([link](https://arxiv.org/abs/2610.33539))
- **Date**: 2026-10-24
- **Category**: Optimization
- **Summary**: Represents reusable collaboration patterns in LLM multi-agent systems as skills linked to supporting memories, and contrasts original and counterfactual trajectories to jointly update the skill library, skill memory, and executor memories so memory and collaboration evolve in step. Reports the best overall results on ALFWorld and WebShop among evaluated baselines.

### ConMem: Counterfactual Multi-Scenario Probing for Resolving LLM Memory Misalignment
- **arXiv**: 2610.33432 ([link](https://arxiv.org/abs/2610.33432))
- **Date**: 2026-10-24
- **Category**: Optimization
- **Summary**: Introduces MemAlign (1,079 curated memory cases from multi-session conversations) and ConMem, which treats retention decisions as counterfactual causal inference probing task execution, irrelevant-input invariance, and risk-sensitive (including privacy-sensitive) boundaries. Reaches 75.16% accuracy and 65.31% Macro-F1, reducing over-retention without hurting personalization.

### FlexA-Mem: Budget-Adaptive Agentic Memory for LLM Agents
- **arXiv**: 2610.33274 ([link](https://arxiv.org/abs/2610.33274))
- **Date**: 2026-10-23
- **Category**: Optimization
- **Summary**: Stores each history unit once in an immutable store and renders a fresh compact memory per call under a token budget without extra LLM calls. Beats the next-best method by 11.5% on AppWorld challenge tasks at a 4k budget and A-Mem with summaries by 12.2% on 147 held-out tasks, and matches a keyword retriever on LongMemEval and LoCoMo where LLM-written memories fall behind at tight budgets.

### Navigating Epistemic Parity in LLM Agents: A Benchmark for Cross-Source Conflict Resolution Between Memory and Procedural Skills
- **arXiv**: 2610.33128 ([link](https://arxiv.org/abs/2610.33128))
- **Date**: 2026-10-23
- **Category**: Optimization
- **Summary**: A 52-scenario benchmark of conflicts between episodic memory and procedural skill files (factual, format, procedural, permission). Across 1,383 runs on three open-weight models neither source wins consistently, a "skill takes precedence" directive still leaves 3-10% non-compliance, and 89% of runs silently adjudicate without disclosing the contradiction.

### Parametric Session States Recover Retrieval Intent without Replaying History
- **arXiv**: 2610.33047 ([link](https://arxiv.org/abs/2610.33047))
- **Date**: 2026-10-17
- **Category**: Optimization
- **Summary**: Proposes Parametric Session State, a reusable session-memory layer for long-running assistants that tracks what to search for (project, entity, version terms set many turns earlier) while factual knowledge stays external. Avoids reprocessing the full history as long-context models do or relying on explicit textual memory as conversational rewriting does.

### Lessons from Luck: Do LLM-Written Lessons Carry Chance into an Agent's Next Decision?
- **arXiv**: 2610.33029 ([link](https://arxiv.org/abs/2610.33029))
- **Date**: 2026-10-12
- **Category**: Optimization
- **Summary**: Tests whether a single ReasoningBank-style lesson memory written after a chance outcome biases a fresh session's next decision, across 256 synthetic two-tool worlds. After a chance failure of the reliable tool, readers given that lesson pick the worse tool 11.6% of the time versus 0.4% in controls, and mitigating instructions reduce but do not reliably remove the effect, a caution for memory consolidation in self-improving agents.

### Intuition with Evidence: Adaptive Dual Memory for Multimodal Agents
- **arXiv**: 2610.33019 ([link](https://arxiv.org/abs/2610.33019))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: Pairs a model-native latent memory used as an intuitive prior with a multi-indexed episodic memory for exact evidence reconstruction, routed per query by a training-free router using Jensen-Shannon divergence sensitivity and confidence proxies. Reports state-of-the-art results on multimodal benchmarks, +4.67% over vanilla episodic memory.

### SLICE-Mem: Salience-Gated Lightweight Information Curation for Efficient LLM Agent Memory
- **arXiv**: 2610.33015 ([link](https://arxiv.org/abs/2610.33015))
- **Date**: 2026-10-08
- **Category**: Optimization
- **Summary**: Uses a small salience classifier to admit user turns and a dependency-parsing extractor to write short memory entries, with no generative LLM calls online and cross-entry merging done offline. Roughly matches MemOS on Memora Weekly (46.60 vs. 46.68 FAMA) and trails slightly on LongMemEval-S (56.8% vs. 59.3%) while cutting LLM token usage by 92.4% and 99.5%.

### Rare, Relevant, and Still Wrong: How Memory Fails LLM Group Decisions
- **arXiv**: 2610.37624 ([link](https://arxiv.org/abs/2610.37624))
- **Date**: 2026-10-27
- **Category**: Optimization
- **Summary**: Studies how to compress a multi-agent LLM discussion into a short memory for a final decision-maker, comparing rarest-first and relevance-based fact selection on the 480-task CrossProfile benchmark. Both heuristics fail predictably (relevance keeps on-topic misleading facts; rarest-first is near random), the decider shows a social-proof bias toward multiply-attributed facts, and removing attribution tags raises accuracy by 13-24 points.

### ETAMem: Decoupling and Aligning Heterogeneous Memory for Long-Term Conversational Agents
- **arXiv**: 2610.37443 ([link](https://arxiv.org/abs/2610.37443))
- **Date**: 2026-10-27
- **Category**: Optimization
- **Summary**: Splits conversation history into atomic, emotion-flagged units organized into incrementally updated event, affect, and time views, and allocates a query-specific retrieval budget across views with an entropy-based method. Reports 12.46% and 7.96% relative accuracy gains on LoCoMo and LongMemEval-S with competitive token efficiency.

### Spine: Compiling Subtask Trees into Structured Context for Long-Horizon Coding Agents
- **arXiv**: 2610.37224 ([link](https://arxiv.org/abs/2610.37224))
- **Date**: 2026-10-27
- **Category**: Optimization
- **Summary**: Records declared subtask scopes in a persistent SpineTree and compiles it into context before each model call, keeping details of unfinished subtasks while collapsing completed ones into their results and preserving prefix-cache reuse. Integrated into Codex, it reports an 11.8% higher SWE-Milestone score at 32.4% lower total cost, a structured alternative to blind history trimming for long-horizon agents.

### Proactive Memory for Event-Driven LLM Agents
- **arXiv**: 2610.36967 ([link](https://arxiv.org/abs/2610.36967))
- **Date**: 2026-10-27
- **Category**: Optimization
- **Summary**: ProactMem organizes an agent's event-stream history into recent events, source-verified temporal trajectories, and replay-validated behavioral regularities so the agent can anticipate service opportunities. Introduces the longitudinal ProactiveStream benchmark and reports 52.6% F1, a 21.4% relative gain over the strongest of five memory baselines.

### TrawMem: Reframing Agent Memory as Task-Oriented Role-Adaptive Workspaces
- **arXiv**: 2610.36918 ([link](https://arxiv.org/abs/2610.36918))
- **Date**: 2026-10-27
- **Category**: Optimization
- **Summary**: Argues query relevance alone misses how memories help a task, and organizes interaction histories into local threads with assigned roles, jointly selecting complementary memories into task-oriented workspaces. Gains 2.23-3.14 macro-F1 on LoCoMo and MemGallery over representative memory systems and beats SimpleMem while using about 5-13% fewer context tokens.

### Remembering Is Not Enough: Refining Memories and Learning When to Use Them in Multi-Agent Systems
- **arXiv**: 2610.36652 ([link](https://arxiv.org/abs/2610.36652))
- **Date**: 2026-10-27
- **Category**: Optimization
- **Summary**: DiscernMem is a training-free framework for multi-agent systems that refines memories via with/without-memory counterfactual team runs (repairing faulty rules without regressing earlier tasks) and learns per role when to apply or withhold each memory from its usage history. Achieves the best average scores on AutoGen, CAMEL, and MacNet across four benchmarks with Qwen3-4B.

### When Retrieval Is Not Enough: Obsolete Facts in Agent Memory
- **arXiv**: 2610.36308 ([link](https://arxiv.org/abs/2610.36308))
- **Date**: 2026-10-26
- **Category**: Optimization
- **Summary**: Disentangles retrieval from answer generation on MemoryAgentBench FactConsolidation and finds accuracy falls as retrieved evidence grows even when the newest fact is retrieved; most errors arise when an outdated version of the fact is also present. Controlled swaps show an obsolete competing fact harms more than unrelated evidence of the same size, motivating explicit update/forgetting handling in agent memory.

### Stratum: Repository Memory for Coding Agents Beyond the Context Window
- **arXiv**: 2610.36153 ([link](https://arxiv.org/abs/2610.36153))
- **Date**: 2026-10-26
- **Category**: Optimization
- **Summary**: Frames cross-session forgetting in coding agents as a memory-architecture rather than context-length problem and proposes a tiered repository-resident memory accessed through page-safe tools that report what was returned, what remains, and its cost (1.7 ms median retrieval over one million nodes). Fresh agents inheriting memory found the root-cause file in 21/24 trials vs. 6/24 for retrieval-only, at 4.5x lower median token cost.

### EMMA: Structured Episodic Memory for Multi-Agent Workflow Synthesis
- **arXiv**: 2610.35966 ([link](https://arxiv.org/abs/2610.35966))
- **Date**: 2026-10-25
- **Category**: Optimization
- **Summary**: Treats a multi-agent system's configuration (memory-routing controller, specialist prompts, per-step procedural skills) as structured episodic memory, with a reflector that scopes each diagnosed failure to one bounded, guarded edit. Beats ACE, GEPA, EvoMAS, and ADAS on KramaBench, AppWorld, and BBEH (up to +32.5%) while using 17-38% fewer training executions.

### MemSteer: Turning User Histories into Supervision for Agent Memory Optimization
- **arXiv**: 2610.39276 ([link](https://arxiv.org/abs/2610.39276))
- **Date**: 2026-10-29
- **Category**: Optimization
- **Summary**: Generates evidence-backed question-answer supervision from unlabeled user histories (with checks such as source auditing) and uses it in MemSteer-Opt to tune an agent's memory storage, retrieval, and context construction without updating model weights. Reports gains on ATM-Bench and RHELM.

### SkillMem: Compact External Skill Memory for Latent Multi-Agent Reasoning
- **arXiv**: 2610.37935 ([link](https://arxiv.org/abs/2610.37935))
- **Date**: 2026-10-27
- **Category**: Optimization
- **Summary**: Stores each reusable skill as a small external latent memory, read through a role-aware reader by different agents in latent multi-agent reasoning and trained by distilling the effect of textual skills with a frozen backbone. Avoids repeated processing of textual skills, giving up to 4.23x end-to-end inference speedup and over 38x storage reduction for a 100-skill library.

### Let Them Sleep: Recursive Self-Pruning Memory for Long-Horizon LLM Agents
- **arXiv**: 2610.25561 ([link](https://arxiv.org/abs/2610.25561))
- **Date**: 2026-10-18
- **Category**: Optimization
- **Summary**: Proposes RSPM, a consolidation/forgetting policy that periodically clusters recent failures into short rules, deletes the raw episodes, lets unreinforced rules decay, and promotes rules that recur across contexts. Improves results on three tasks while cutting retry loops by about 93% and stored entries by about 30%.

### PACE-Mem: Prefix-Aware Complementary Evidence for Multimodal Agents
- **arXiv**: 2610.24378 ([link](https://arxiv.org/abs/2610.24378))
- **Date**: 2026-10-17
- **Category**: Optimization
- **Summary**: A training-free, plug-in retrieval method for clip-based multimodal agent memory that selects evidence by balancing query relevance against redundancy with already-chosen items and sets retrieval depth adaptively from where relevance scores drop off. Improves QA accuracy by about 1.6% over Adaptive-k at similar retrieval depth.

### CALM: Conflict-Aware Lifecycle Memory Governance for Long-Horizon Language Agents
- **arXiv**: 2610.38573 ([link](https://arxiv.org/abs/2610.38573))
- **Date**: 2026-10-28
- **Category**: Optimization
- **Summary**: Separates persistent memory storage from query-time admission: records become evidence-grounded memory cells whose validity and lifecycle states are updated from support, conflict, and dependency signals, and a training-free or learned gate selects temporally applicable evidence per query. Reports the best overall accuracy on LongMemEval-S and LoCoMo, suppresses erroneous memories, and shows that retaining superseded records helps earlier-state reasoning.

### Long-Term Agent Memory through Complementary Curation and Consolidation
- **arXiv**: 2610.39790 ([link](https://arxiv.org/abs/2610.39790))
- **Date**: 2026-10-29
- **Category**: Optimization
- **Summary**: Pairs episodic memories with structured relational memories for long-running conversational agents and adds a consolidation step to keep the memory store efficient. Finds the two memory types complementary, reaching 90.2% on LoCoMo and 85.5% on LongMemEval-S, ahead of recent memory frameworks.

### MUSE: Multi-Level Memory with Selective Runtime Injection for Scientific Coding Agents
- **arXiv**: 2610.38332 ([link](https://arxiv.org/abs/2610.38332))
- **Date**: 2026-10-28
- **Category**: Optimization
- **Summary**: Builds global, approach-level, and implementation-level memory from past trajectories of scientific coding agents, retrieving implementation memory from the agent's current activity and using an LLM gate to decide whether to inject a past lesson or nothing. Beats retrieval and memory baselines on four benchmarks (numerical solving, kernel optimization, scientific software repair), with ablations supporting both the multi-level structure and the gated injection.

### What Should a Navigator Remember? Spatiotemporal Memory for Zero-Shot Vision-Language Navigation
- **arXiv**: 2610.38318 ([link](https://arxiv.org/abs/2610.38318))
- **Date**: 2026-10-28
- **Category**: Optimization
- **Summary**: Studies what an 8B-scale LLM/VLM navigation agent should retain, keeping task-progress memory, a compressed pose-tied observation history, and accumulated geometry that an observer model writes and a reasoner model reads. Tops Qwen3-based zero-shot baselines on R2R-CE val-unseen, and removing temporal memory more than doubles average path length (16.9 m to 39.1 m).

### SimpleMem: Efficient Lifelong Memory for LLM Agents
- **arXiv**: 2601.02553 ([link](https://arxiv.org/abs/2601.02553))
- **Date**: 2026-01-05
- **Category**: Optimization
- **Summary**: A three-stage lifelong memory pipeline that compresses raw interaction history into compact indexed memory units, consolidates overlapping context to reduce redundancy, and estimates query needs to retrieve only a targeted amount of context. Reports a 26.4% average F1 gain on LoCoMo and up to 30x lower inference-time token use than baselines (ICLR 2026).

### Routed Continual Learning
- **arXiv**: 2610.38796 ([link](https://arxiv.org/abs/2610.38796))
- **Date**: 2026-10-28
- **Category**: Optimization
- **Summary**: Instead of one costly global trajectory history or a single lossy compressed memory, clusters past agent trajectories and keeps each cluster's state in a memory system chosen from a fixed library, with an LLM router picking or creating a cluster before each run and a Context Memory Adapter linking memory to the agent loop. On mixed CL-Bench and tau3-Bench streams it improves normalized reward over a global in-context history while cutting estimated API cost by 65-72%.

### HEDGE: Gated Hypergraph Memory for Scalable Multi-Agent Debate
- **arXiv**: 2610.38902 ([link](https://arxiv.org/abs/2610.38902))
- **Date**: 2026-10-28
- **Category**: Optimization
- **Summary**: Stores multi-agent debate history as a semantic hypergraph whose hyperedges group related claims across agents, and trains a selection module (SFT plus RL) to store, back up, or discard each memory candidate. Beats single-agent, multi-agent, and memory baselines across seven benchmarks (+5.0 points over the strongest multi-agent system) while reducing memory usage by 48% and debate rounds by 34%.

### Don't Lose the Thread: Empowering Long-Horizon LLM Agents with Cognitive Resource Self-Allocation
- **arXiv**: 2610.40350 ([link](https://arxiv.org/abs/2610.40350))
- **Date**: 2026-10-29
- **Category**: Optimization
- **Summary**: CORAL gives agents a callable working-memory management toolset to checkpoint progress and verified facts, then reset cluttered context into a fresh episode, with multi-episode agentic RL training the checkpointing behavior. An 8B model reaches 42.8% on GAIA using 6-7x fewer input tokens than ReAct, and the method transfers to multi-hop QA and BrowseComp.

### The Price of Scale in Proactive Memory Recall
- **arXiv**: 2610.34507 ([link](https://arxiv.org/abs/2610.34507))
- **Date**: 2026-10-25 (v2 2026-10-29)
- **Category**: Optimization
- **Summary**: Frames deciding when a long-lived assistant should volunteer a stored memory as a multiple-testing problem whose false-alarm rate grows with memory-store size, and proposes a cue-swap conformal gate with a finite-sample false-alarm guarantee. On LongMemEval it keeps false alarms low at the hit rate of a label-tuned threshold, at about 50 ms per decision on one CPU thread.

### In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents
- **arXiv**: 2610.41291 ([link](https://arxiv.org/abs/2610.41291))
- **Date**: 2026-10-30
- **Category**: Optimization
- **Summary**: Proposes ASTC, a training-free method that condenses a long-horizon agent's growing interaction history into soft tokens, using the recurrent dynamics of hybrid Gated DeltaNet-attention layers to detect already-absorbed information while keeping exact details as hard tokens. Matches or beats the uncompressed agent with up to about 51% fewer end-to-end attention pairs, while trained external compressors need 15-104x more attention pairs per successful task.

### KEEPER: Learning Control-Sufficient Textual Memory for Long-Horizon LLM Agents
- **arXiv**: 2610.41482 ([link](https://arxiv.org/abs/2610.41482))
- **Date**: 2026-10-30
- **Category**: Optimization
- **Summary**: Shows that recursively updated textual memory in long-horizon agents propagates earlier mistakes into later updates, a self-consistency bias toward retaining stored incorrect claims. Proposes learning control-sufficient memory and evaluating error persistence and retention of valid information alongside task success.

### Context as Infrastructure: Knowledge Compilation for Retrieval in Agentic Systems with Harnesses
- **arXiv**: 2610.41172 ([link](https://arxiv.org/abs/2610.41172))
- **Date**: 2026-10-30
- **Category**: Optimization
- **Summary**: Finds that simple BM25/grep agentic search harnesses already reach high accuracy on BrowseComp-Plus and FRAMES but waste context through repeated queries and rereads. Proposes knowledge compilation, where LLMs pre-enrich documents with navigation trees, entity graphs, and wikis, cutting query tokens when evidence is sufficient; implemented in open-source RAGFlow.

### M*: Every Task Deserves Its Own Memory Harness
- **arXiv**: 2604.11811 ([link](https://arxiv.org/abs/2604.11811))
- **Date**: 2026-04-10 (v3 2026-10-30)
- **Category**: Optimization
- **Summary**: Automatically discovers task-specific memory programs for LLM agents via reflective code evolution that jointly optimizes the schema, logic, and instructions of an executable Python memory harness. Outperforms fixed memory baselines on conversation, embodied planning, and specialized reasoning tasks, with evolved programs adopting different processing mechanisms per domain.

### MEMIG: Self-evolving Memory Construction for Antibody Optimization
- **arXiv**: 2610.41245 ([link](https://arxiv.org/abs/2610.41245))
- **Date**: 2026-10-30
- **Category**: Optimization
- **Summary**: Argues that self-evolving LLM agent memory for biomolecule optimization should store measured outcomes in structured, indexable form instead of free-text rewrites. MEMIG indexes insights with domain-grounded identifiers, accumulates oracle-measured effects, and tracks epistasis between interventions, improving most in silico antibody optimization settings.

### A State Change Is Local, Its Consequences Are Not: Dependency-Aware State Revision for Long-Term Agent Memory
- **arXiv**: 2611.02912 ([link](https://arxiv.org/abs/2611.02912))
- **Date**: 2026-11-02
- **Category**: Optimization
- **Summary**: Observes that agent memory systems correct contradicted facts but leave the beliefs, plans, and actions derived from them in place. StateGraph builds a state dependency graph from interaction histories and uses counterfactual checks to invalidate a dependent state only when it loses all independent support, keeping long-term memory consistent as the world changes.

### Agent Memory as Rate-Limited Filtering: Explicit State Outlasts Long Context Beyond a Reader-Dependent Horizon
- **arXiv**: 2611.02361 ([link](https://arxiv.org/abs/2611.02361))
- **Date**: 2026-11-02
- **Category**: Optimization
- **Summary**: Frames agent memory as recursive filtering and shows that open models reading full access-log histories drop to near-chance accuracy at 256 events, whereas models given a compact current state stay at 96-98%. An explicit per-event update filter reaches 80-89%, arguing that compact explicit state outperforms long context and retrieval beyond a reader-dependent horizon.

### Top-k Retrieval Leaves Memory Value Undetermined
- **arXiv**: 2611.03289 ([link](https://arxiv.org/abs/2611.03289))
- **Date**: 2026-11-02
- **Category**: Optimization
- **Summary**: Proves that an agent's retrieval log (which memories were used and whether the episode succeeded) cannot identify each memory's contribution under top-k retrieval, undermining keep/merge/evict decisions. Introduces LEDGER, which estimates the identifiable Shapley values, flags the rest as undetermined, and adjusts retrieval so future logs identify more memory values, evaluated on HotpotQA and LoCoMo.

### Who Schedules Agent Memory? A Sidecar Approach to Long-Horizon Tasks
- **arXiv**: 2611.00779 ([link](https://arxiv.org/abs/2611.00779))
- **Date**: 2026-10-31
- **Category**: Optimization
- **Summary**: Argues that the timing of memory retrieval adds latency and workload to the main agent, and proposes MemSidecar, which decouples memory scheduling from task execution via event-triggered Hooks or a Foresight agent that anticipates queries and pre-caches results. Reports 41.23%/44.34% on MCP-Persona with lower execution cost and latency.

### Memorix: Managing Memory Selections for AI Agents
- **arXiv**: 2611.00060 ([link](https://arxiv.org/abs/2611.00060))
- **Date**: 2026-10-13
- **Category**: Optimization
- **Summary**: Argues that what an agent should read is largely determined by the project, so memory selection can be precomputed and reused; uses an immutable versioned store, Views separating selection from composition, and Quests/Profiles that keep views current. Reports up to 1.5x higher resolve rates on SWE-ContextBench, up to 100x lower amortized cost, and up to 38x faster builds.

### MEMENTO: Learning Context Management for Long Context Processing Agents
- **arXiv**: 2611.00244 ([link](https://arxiv.org/abs/2611.00244))
- **Date**: 2026-10-30
- **Category**: Optimization
- **Summary**: Trains a Qwen3-8B agent to condense its history into self-written notes, first via hindsight-generated note trajectories and then RL rewarding correctness, note quality, and calibration. On book-level QA up to 2.5M tokens it raises accuracy from 36.9% to 67.8% while keeping context under 20K tokens, at a fraction of the cost of larger agents.

### Evolving Memory, Learning to Meta-Control: Test-Time Adaptation for Experience-augmented LLM Agents
- **arXiv**: 2611.01747 ([link](https://arxiv.org/abs/2611.01747))
- **Date**: 2026-11-01
- **Category**: Optimization
- **Summary**: Proposes OMCE, which updates an experience memory from task feedback and learns a contextual-bandit meta-controller choosing how to apply experience (DIRECT, EPISODE, GUIDE, DISTILL). Reports up to 20.5-point gains in first-attempt success and 5.7-62.5x lower per-task token use versus ACE.

### KITE: Retrieval as a Decision Procedure for Long-Term Conversational Memory
- **arXiv**: 2610.41521 ([link](https://arxiv.org/abs/2610.41521))
- **Date**: 2026-10-30
- **Category**: Optimization
- **Summary**: Replaces embedding similarity search in LLM agent memory with a structured index over a controlled topic vocabulary, compiling each question into a retrieval plan plus keyword matching. Reaches 93.5% on LoCoMo and 86.0% on LongMemEval-S using about 1.6k reader-context tokens per question.

### Do agents need to sleep?
- **arXiv**: 2611.02216 ([link](https://arxiv.org/abs/2611.02216))
- **Date**: 2026-11-01
- **Category**: Optimization
- **Summary**: Position paper arguing that persistent LLM agents accumulating memory exhibit failures akin to unregulated learning in brains (degraded recall, stored errors). Maps a selectionist theory of sleep onto memory-store operations and predicts that selective consolidation and forgetting will outperform alternatives as stores grow.

### Scalaris: A Scalable Enterprise Memory Architecture for Conversational AI Assistants
- **arXiv**: 2611.02612 ([link](https://arxiv.org/abs/2611.02612))
- **Date**: 2026-11-02
- **Category**: Optimization
- **Summary**: Enterprise memory architecture combining long- and short-term memory with separate storage/retrieval pipelines for user messages and assistant replies, pulling in only query-relevant assistant content to keep the answer model's context small. With Qwen3-32B it reports 92.2% on LongMemEval-S and 90.77% on LoCoMo while supplying roughly 10x fewer context tokens than Hindsight.

### Chain on Demand: Deferred Evidence Organization for Long-Term Conversational Memory
- **arXiv**: 2611.02480 ([link](https://arxiv.org/abs/2611.02480))
- **Date**: 2026-11-02
- **Category**: Optimization
- **Summary**: Instead of pre-building summaries/graphs, defers evidence organization to query time: builds a query-specific evidence chain from a broad candidate pool by balancing relevance, lexical diversity, and coverage, then restores same-session neighborhoods without modifying memory. Uses the limited evidence budget more efficiently, reaching 82.2% on non-adversarial LoCoMo and 86.6% on LongMemEval-S.

### EvoMemState: Evolving Memory State for Personal Agents
- **arXiv**: 2611.03743 ([link](https://arxiv.org/abs/2611.03743))
- **Date**: 2026-11-02
- **Category**: Optimization
- **Summary**: Augments persistent fact memory for personal agents with relational states (tracking how facts update, constrain, or conflict as memory evolves) and an RL-generated request-specific reasoning state. Built via ontology-guided induction, it improves retrieval completeness and response accuracy over existing memory systems.

### What Is This Memory Useful For? Measuring Task-Conditioned Utility in Long-Term Agent Memory
- **arXiv**: 2611.03930 ([link](https://arxiv.org/abs/2611.03930))
- **Date**: 2026-11-02
- **Category**: Optimization
- **Summary**: Measures the utility of stored agent memories relative to specific future tasks rather than a single importance score; answer-bearing memories yield +0.33 mean reward on LongMemEval-V2 recall tasks, with raw memories beating summaries and structured records, but no gain on coding benchmarks. Releases paired utility/cost measurements and argues memory compression should be judged by preserved task utility alongside cost.

### WASP-Mem: Let Agent Organize Procedural Memory. Human Spend Effort on Diagnosis
- **arXiv**: 2611.04003 ([link](https://arxiv.org/abs/2611.04003))
- **Date**: 2026-11-02
- **Category**: Optimization
- **Summary**: Consolidates agent execution traces and feedback into persistent, interlinked procedural-memory wiki pages, improving TheAgentCompany checkpoint pass rates by 4.6-6.1% over the best baseline while using 57-61% less storage. Finds rigid human schemas and strict deduplication hurt, while human diagnosis of failed traces beats repeated self-judgment.

### Why Pay for Long Reasoning When Rewrite Do Trick? Causal Effects of Reasoning History Compaction on Future Generation and Agent Cost
- **arXiv**: 2611.03852 ([link](https://arxiv.org/abs/2611.03852))
- **Date**: 2026-11-02
- **Category**: Optimization
- **Summary**: Studies training-free compaction where open-weight models rewrite their earlier reasoning into condensed state summaries before tool results arrive. Compaction usually shortens subsequent reasoning and can lower software-agent cost, but quality and wall-clock effects depend on the model and compressor, so compaction should be tailored per model and evaluated on both efficiency and retained capability.

### MDSKILL: Learning to Internalize Skill Memory through Multi-View Distillation for Efficient Dynamic Agent Self-Evolution
- **arXiv**: 2611.05313 ([link](https://arxiv.org/abs/2611.05313))
- **Date**: 2026-11-03
- **Category**: Optimization
- **Summary**: Addresses noisy, redundant, or conflicting self-generated skill memories by splitting them into grounding, planning, and execution views, selecting high-quality skills with dynamic metrics, and distilling them into a single policy so the memory is internalized rather than prompted. Outperforms prior methods by up to 7.1% on ALFWorld and 8.1% on WebShop without extra compute or stronger teachers.

### Route to Remember: Adaptive Memory Selection for LLM Agents
- **arXiv**: 2611.05636 ([link](https://arxiv.org/abs/2611.05636))
- **Date**: 2026-11-03
- **Category**: Optimization
- **Summary**: Argues that text-based agent memory grows more expensive per query as history accumulates, and makes parametric "weight memory" competitive for long-term factual recall via on-policy self-distillation plus a router that chooses between weight and text memory. On HaluMem it matches or beats strong text-memory baselines while reading fewer tokens per query.

### FlyHash for LLM Agent Memory: An Empirical Validation and a New Application
- **arXiv**: 2611.05791 ([link](https://arxiv.org/abs/2611.05791))
- **Date**: 2026-11-04
- **Category**: Optimization
- **Summary**: Applies FlyHash, a fruit-fly-olfaction-inspired sparse hashing scheme, to LLM agent memory retrieval and finds it preserves neighbor structure better than SimHash at equal bit budgets, including on agent-memory relevance labels. However, it yields no practical memory or latency savings over HNSW, giving a useful negative result for bio-inspired retrieval indexing.

### Towards Robust Long-Lived Agents: Benchmarking Experience Lifecycles in Evolving Environments
- **arXiv**: 2611.05450 ([link](https://arxiv.org/abs/2611.05450))
- **Date**: 2026-11-03
- **Category**: Optimization
- **Summary**: Introduces ReScopeBench, 18 interactive environments for studying how agents acquire, reuse, and revise stored experience, separating environment-structure knowledge from reusable rules and constraints. Across 20 models, stored experience helps, but agents struggle to revise it when environments change, highlighting experience update/forgetting as a key gap in long-horizon memory management.

### Reglos: A Self-Evolving Personal Memory Agent with Recursive Self-Improvement
- **arXiv**: 2611.06049 ([link](https://arxiv.org/abs/2611.06049))
- **Date**: 2026-11-04
- **Category**: Optimization
- **Summary**: A training-free personal memory agent that updates each user's memory after every conversation, superseding outdated preferences and dropping facts that no longer apply. Its memory harness self-improves through a loop where a coding agent proposes changes from failure traces and a critic from a different model family filters out benchmark-gaming edits.

### SUMONE: A Simple and Efficient Summarizer for Plug-and-Play Agent Memory
- **arXiv**: 2611.06445 ([link](https://arxiv.org/abs/2611.06445))
- **Date**: 2026-11-04
- **Category**: Optimization
- **Summary**: Trains a standalone summarizer with GRPO to compress long agent interaction histories, rewarding how well a frozen reconstructor recovers masked trajectory content from the summary plus a length penalty, so no reference summaries or downstream rollouts are needed. Cuts estimated inference cost by about 75-78% on DeepSearchQA and SWE-bench Verified with only a 0.04 absolute performance drop, and transfers across models and harnesses without retraining.

### Tools Need Not Speak in Text: Latent Context Compression for Agents
- **arXiv**: 2611.06500 ([link](https://arxiv.org/abs/2611.06500))
- **Date**: 2026-11-04
- **Category**: Optimization
- **Summary**: Proposes Coca-Cola, which compresses raw tool outputs into latent tokens injected directly into the agent's input embedding space, trained to retain information needed for the next action. On web-search QA benchmarks it reduces token use by roughly 70-89% and runtime by 24-56% while improving task performance.

### SpecCompact: Accelerating LLM Agent Context Compaction with Slot-Parallel Semantic Speculative Verification
- **arXiv**: 2611.06876 ([link](https://arxiv.org/abs/2611.06876))
- **Date**: 2026-11-04
- **Category**: Optimization
- **Summary**: Speeds up agent history compaction by having a small fine-tuned drafter generate structured summary slots in parallel, which a larger target model verifies and corrects semantically. Achieves 2.04-5.63x faster compaction than Hermes-style summarization.

### Twists and Turns: A Graph-Based Benchmark and Framework for Long-Term Memory in Exploration Tasks
- **arXiv**: 2611.06414 ([link](https://arxiv.org/abs/2611.06414))
- **Date**: 2026-11-04
- **Category**: Optimization
- **Summary**: Argues that long-running trial-and-error work (research, software development) produces branching graphs of attempts and revisions that recall-focused memory benchmarks miss, and releases LExMem (224 dialogues, 2,018 QA instances). Proposes LExGraph, which incrementally organizes dialogues into linked memory nodes and retrieves evidence via hybrid retrieval with neighbor expansion.

### Enhancing Local and Global Structure in Compressed AI Agent Memory
- **arXiv**: 2611.08341 ([link](https://arxiv.org/abs/2611.08341))
- **Date**: 2026-11-05
- **Category**: Optimization
- **Summary**: Argues that compressed agent memory stores must preserve global structure (distant items stay distant) for consolidation, deletion, and comparison, not just nearest-neighbor fidelity, and shows popular binary codes reassign about 10% of passages to different themes. Proposes locality-aware quantization (LAQ), a hinge objective on OPQ codebooks that keeps storage size and search behavior while improving global fidelity in all 52 held-out runs and scaling to a million passages.

### Persistent Retrieval for Conversational Agents: A Study of Retrieval Efficiency
- **arXiv**: 2611.07899 ([link](https://arxiv.org/abs/2611.07899))
- **Date**: 2026-11-05
- **Category**: Optimization
- **Summary**: Compares skill-based retrieval, a non-persistent retrieval subagent, and a persistent retrieval subagent that keeps retrieval history across turns and returns evidence directly to the main agent. On multi-turn enterprise QA the persistent design cut agent-model tokens by 43.3% and API cost by 45.0% versus skill-based retrieval, characterizing the cost/latency trade-offs of maintaining retrieval state.

### MedGraph: Maintaining Patient State with Graph Memory for Long-Term Medical Dialogue
- **arXiv**: 2611.08433 ([link](https://arxiv.org/abs/2611.08433))
- **Date**: 2026-11-05
- **Category**: Optimization
- **Summary**: Diagnoses outdated state, cross-person fact contamination, and missing safety facts as recurring failures of long-term memory in LLM medical assistants, and proposes a graph memory of dated, person-attributed fact chains read as of the queried time plus a safety-fact profile. Outperforms the best of five memory baselines by over 10 points on MedMemoryBench while remaining efficient to build and query.

### QRAE: Query-Relevant Attention Entropy for Context Compression in DeepSearch Agents
- **arXiv**: 2611.07976 ([link](https://arxiv.org/abs/2611.07976))
- **Date**: 2026-11-05
- **Category**: Optimization
- **Summary**: Online context compression for DeepSearch agents that uses sparse evidence-assessment attention heads to decide which retrieved chunks persist in context, with a whitelist for high-scoring chunks and a cache for uncertain ones, requiring no extra generation pass. Reports +2.35 points task success with about 30% lower latency and 45% fewer tokens.

### CORE: Coarse-to-Fine Search with Context Management for Deep Research
- **arXiv**: 2611.07859 ([link](https://arxiv.org/abs/2611.07859))
- **Date**: 2026-11-05
- **Category**: Optimization
- **Summary**: Training-free deep-research harness that extracts only the most relevant snippet from each retrieved passage via late-interaction token scores and manages agent context by expanding around already-seen sources and filtering repeated snippets. Achieves state-of-the-art accuracy and evidence recall on corpora up to 553M documents while keeping long-horizon context lean.

### Axis-LoRA: Probing and Adapting Embedding Models for Personal-Memory Retrieval
- **arXiv**: 2611.07820 ([link](https://arxiv.org/abs/2611.07820))
- **Date**: 2026-11-05
- **Category**: Optimization
- **Summary**: Finds that frozen dense embedders barely distinguish personal memories by time, place, person, or event, and proposes Axis-LoRA, four gated LoRA branches trained on a small axis-counterfactual set. Improves memory retrieval R@10 by about 1.3-1.6 points on LongMemEval, ATM-Bench, and LoCoMo with a small fraction of trainable parameters.

### StreamMemBench: Streaming Evaluation of Agent Memory for Future-Oriented Assistance
- **arXiv**: 2606.14571 ([link](https://arxiv.org/abs/2606.14571))
- **Date**: 2026-06-12 (v3 revised 2026-11-05)
- **Category**: Optimization
- **Summary**: Streaming benchmark for personal-agent memory built from EgoLife egocentric streams, using two-step task sequences that test whether agents use stored evidence and then reuse feedback and interaction experience in follow-up tasks. Evaluating eight memory systems on two backbones shows that current systems often fail to use observed evidence or to turn feedback into reliable later behavior, even when the evidence is stored.

### MEMOIR: A Training-Free Memory Lifecycle for Long-Horizon LLM Agents
- **arXiv**: 2611.07631 ([link](https://arxiv.org/abs/2611.07631))
- **Date**: 2026-11-05
- **Category**: Optimization
- **Summary**: Training-free memory lifecycle that combines judge-gated consolidation (screening merges so answer-relevant evidence survives compression) with retrospective attribution that updates retrieval priority after each query, plus a UCB-style bonus for under-exposed memories. On LoCoMo it raises evidence recall@5 by 11.92 points over cosine retrieval and shrinks the store with no observed evidence loss in audited merges, adding no LLM call on the online write path.

### FSFM: A Biologically-Inspired Framework for Selective Forgetting of Agent Memory
- **arXiv**: 2604.20300 ([link](https://arxiv.org/abs/2604.20300))
- **Date**: 2026-04-22 (v2 revised 2026-04-23)
- **Category**: Optimization
- **Summary**: Proposes selective forgetting for LLM agent memory, inspired by hippocampal consolidation and the Ebbinghaus curve, with a taxonomy of passive decay, active deletion, safety-triggered, and adaptive reinforcement-based mechanisms. Controlled experiments report an 8.49% gain in access efficiency and a 29.2% signal-to-noise improvement, and the safety-triggered path also removes malicious or privacy-sensitive memories.

### ENGRAM: From Agent Experience to Weights through Verified Consolidation
- **arXiv**: 2611.09472 ([link](https://arxiv.org/abs/2611.09472))
- **Date**: 2026-11-06
- **Category**: Optimization
- **Summary**: Consolidates LLM agent experience into model weights via a demonstration-aware skill gate and trace-based student training, then releases external episodic records from retrieval only after held-out probes verify the updated model without retrieval matches the base model with retrieval. Verified release substantially shrinks the retrievable memory footprint while staying near retain-all performance, beats immediate and random release, and reduces input tokens and model calls.

### How Much Conversation History Does an AI Agent Need?
- **arXiv**: 2611.09662 ([link](https://arxiv.org/abs/2611.09662))
- **Date**: 2026-11-06
- **Category**: Optimization
- **Summary**: Measures the trade-off between retained conversational history and reader-token cost on 1,100 BEAM questions, sweeping five fixed passage budgets with retrieval and reader held constant. Scores rise with budget but with diminishing returns per token, abstention sometimes improves at smaller budgets, and retaining only user messages lets Qwen match full state for direct requirements but not for references to earlier offers, informing memory budget selection for agents.

### MIRIX-2.0: Multi-Agent Memory System
- **arXiv**: 2611.12068 ([link](https://arxiv.org/abs/2611.12068))
- **Date**: 2026-11-09
- **Category**: Optimization
- **Summary**: Multi-agent memory system with six typed memory agents that keep complete records, a provenance hypergraph, and budgeted retrieval, plus an off-write-path AutoDream component that merges duplicates and distills task sessions into skills. Requires no fine-tuning and reports top scores on four of five QA benchmarks (91.4% LoCoMo, 72.6% LongMemEval-S) and the best procedural-memory success on ALFWorld, WebShop, and MetaClaw-Bench, targeting the cost of searching ever-growing memory stores without lossy consolidation.

### Can LLM Agents Organize Their Own Memory?
- **arXiv**: 2611.11929 ([link](https://arxiv.org/abs/2611.11929))
- **Date**: 2026-11-09
- **Category**: Optimization
- **Summary**: SoMem stores agent memory as linked documents and lets the agent itself decide what to summarize, how to group information, and when to revise topics, with each summary linked back to its source interactions and a runtime that validates updates and derives temporal, relational, and recency views. Beats the strongest baseline by 2.66, 3.10, and 2.00 points on LoCoMo, BEAM-100K, and LongMemEval-S, and the built memory is reusable across models.

### HiVe-Mem: Interleaving Horizontal Memory Expansion and Vertical Evidence Composition for Multimodal Agents
- **arXiv**: 2611.12872 ([link](https://arxiv.org/abs/2611.12872))
- **Date**: 2026-11-09
- **Category**: Optimization
- **Summary**: Multimodal agent memory that expands semantically retrieved seed memories through a relational graph of textual and visual anchors, and uses a lightweight trainable selector to pick a query-adapted subset of evidence forms (summaries, captions, visual views, raw images, interaction history) per memory. Improves accuracy on three multimodal memory benchmarks while cutting token consumption by about 90% versus the most efficient multimodal baselines.

### Coding Agent Memory Post-Training II: Unlocking the Memory Potential of Pre-trained File Operations for Long-Horizon Tasks via On-Policy Distillation
- **arXiv**: 2611.14009 ([link](https://arxiv.org/abs/2611.14009))
- **Date**: 2026-11-10
- **Category**: Optimization
- **Summary**: Trains agents whose histories exceed the context window to manage memory through pre-trained Bash file operations in a persistent workspace rather than bespoke memory tools, introducing five agentic-RL environments (CAMG-II) and a single policy (CAMP-II) trained with asynchronous on-policy distillation. CAMP-II achieves 2.97x the gain of the strongest distillation baseline and transfers to Terminal-Bench 2.1 and SWE-Bench Pro V2.

### Personalized Memory Rubrics: Learning What to Remember per User via Rubric-Guided Credit Assignment
- **arXiv**: 2611.14017 ([link](https://arxiv.org/abs/2611.14017))
- **Date**: 2026-11-10
- **Category**: Optimization
- **Summary**: Learns per-user memory add/modify/discard policies for long-horizon personalized agents by converting terminal QA feedback into per-step, per-user credit via universal and per-user rubric layers and token-level rubric-guided credit assignment. The rubric and memory policy co-evolve during training, adding no inference overhead, and outperform memory-augmented baselines on four benchmarks.

### Don't Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents
- **arXiv**: 2611.14320 ([link](https://arxiv.org/abs/2611.14320))
- **Date**: 2026-11-10
- **Category**: Optimization
- **Summary**: Identifies memory-induced degradation, where agents fail tasks they could solve without memory because condensed lessons are wrong or misapplied, and proposes WikiTrace, which links each lesson to a success/failure rationale and the raw trajectory so the agent can verify and correct suspicious lessons before acting. Outperforms existing memory methods and an unlinked-lesson baseline across five agentic benchmarks.

### When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents
- **arXiv**: 2611.14326 ([link](https://arxiv.org/abs/2611.14326))
- **Date**: 2026-11-10
- **Category**: Optimization
- **Summary**: Gates memory writes in self-evolving agents by treating each candidate lesson as a hypothesis (precondition, behavior change, expected effect, verifier) tested in a temporary state on transfer, falsification, and archived-regression probes before being committed, refined, or rejected. Reports strong results on web, app, tool-use, and long-term memory benchmarks with fewer harmful committed updates and less regression damage.

### Activation-Guided Graph Retrieval for Cognitive Memory Reconstruction in Language Model Systems
- **arXiv**: 2611.13127 ([link](https://arxiv.org/abs/2611.13127))
- **Date**: 2026-11-09
- **Category**: Optimization
- **Summary**: Architecture preprint arguing that long-lived LLM systems need activation-conditioned memory availability rather than relevance-only retrieval: request and goal cues seed an authorized memory graph, activation and fan attenuation bound the traversal, and retrieved entities emit new cues to reconstruct a typed evidence graph before generation. Provides cost estimates, ablation and failure conditions, and an evaluation protocol, but no benchmark measurements.

### CoReMem: Cost-Internalizing Memory for Successive Coding Tasks with Prospective Valuation
- **arXiv**: 2611.17316 ([link](https://arxiv.org/abs/2611.17316))
- **Date**: 2026-11-12
- **Category**: Optimization
- **Summary**: Memory framework for coding agents working through successive tasks on an evolving repository that weighs each memory segment's prospective value (estimated via with/without-segment runs on the next task) against its storage and retrieval cost, yielding compact memory anchored on repository locations and executable checks. On ChainSWE a 27B actor's resolve rate rises from 21.0% to 25.7% with 17% fewer steps and 11% fewer total tokens than the memory-free baseline.

### Discovering Effective Agent Memory Designs through Program Evolution
- **arXiv**: 2611.17068 ([link](https://arxiv.org/abs/2611.17068))
- **Date**: 2026-11-12
- **Category**: Optimization
- **Summary**: Introduces MAPE, which evolves complete agent memory programs from minimal seeds through a standardized lifecycle interface and a diagnosis-proposal loop. On LoCoMo and LongMemEval it reports up to 12% absolute accuracy gains over hand-designed memory systems at 35% of the serving cost, and shows that adding cost to the search objective shifts computation from LLM-based memory construction to selective query-time processing.

### HeMeR: Heterogeneous Memory Reconciliation for Embodied Agents via Structured KV Reuse
- **arXiv**: 2611.16487 ([link](https://arxiv.org/abs/2611.16487))
- **Date**: 2026-11-12
- **Category**: Optimization
- **Summary**: Inference framework for embodied agents with declarative, procedural, and working memory that tracks memory-content changes between decisions, preserves KV states for unchanged memory, and recomputes only the KV states affected by memory updates. Evaluated on ALFWorld, Habitat, and real robots, it reaches 83.20% task success while cutting per-step inference time from 2.94 s to 1.87 s versus MemRL.

### MemCredit: From Relevance to Utility for Decision-Time Memory in Long-Horizon Web Agents
- **arXiv**: 2611.15600 ([link](https://arxiv.org/abs/2611.15600))
- **Date**: 2026-11-11
- **Category**: Optimization
- **Summary**: Selects memories for long-horizon agents by estimated decision utility rather than semantic relevance: counterfactual tests measure each memory's contribution, a lightweight estimator learns to predict it, and at inference predicted utility chooses which similarity-retrieved candidates fit a fixed token budget. Reaches 86.57 SR@50 on ALFWorld with a 500-token memory budget versus 65.67 for BM25, and finds memory utility is sparse, state-dependent, and poorly predicted by relevance.

### DISCERN: Preserve at Write, Resolve at Read for Persistent LLM-Agent Memory
- **arXiv**: 2611.15729 ([link](https://arxiv.org/abs/2611.15729))
- **Date**: 2026-11-11
- **Category**: Optimization
- **Summary**: Argues persistent agent memory is a resolution rather than retrieval problem and replaces merge/overwrite update policies with an additive bi-temporal provenance graph that never merges similarly named entities or deletes superseded values; an agentic read-time loop resolves entity identity, currency, and abstention via four gated actions. Reports best abstention calibration on the new ENT-310 benchmark (F1 0.924 vs. at most 0.802) and a small lead on LoCoMo.

### When Agents Need to Consolidate Memories: What RRR Consolidation Explains, and What It Does Not Explain, in Conversation ESAA
- **arXiv**: 2611.15644 ([link](https://arxiv.org/abs/2611.15644))
- **Date**: 2026-11-11
- **Category**: Optimization
- **Summary**: Proposes Memory-TCG, a ringing/resonance/renormalization-inspired consolidation layer for cross-session conversational agent memory, and studies decision recall under output token budgets (0.44 at 1,024 tokens vs. 0.06 for chronological retrieval, full recall at 4,096). Shows conflict detection is fragile under tight budgets and that reserving budget for conflicts trades off against decision recall; framed as an exploratory engineering analysis on synthetic fixtures.

### AstroMemBench: A Benchmark for Memory Systems in Embodied Spacecraft Agents
- **arXiv**: 2611.16590 ([link](https://arxiv.org/abs/2611.16590))
- **Date**: 2026-11-12
- **Category**: Optimization
- **Summary**: Introduces a long-horizon memory benchmark for embodied spacecraft agents (16 memory subchallenges, 2,240 instances across planetary, on-orbit, and deep-space tasks) scored on task completion, safety, and resource use under limited power and compute. Comparing Mem0, Chain-of-Memory, LightMem, and RAG, it finds no clear same-session advantage for dedicated memory systems over RAG, but Mem0 outperforms RAG by 12.25 points after a session restart, with gains concentrated in instruction retention and result reuse rather than ongoing state tracking.

### MIGRO: A Decoupled and Portable Long-Term Memory System for Language Models
- **arXiv**: 2611.15315 ([link](https://arxiv.org/abs/2611.15315))
- **Date**: 2026-11-11
- **Category**: Optimization
- **Summary**: Proposes MIGRO, a model-decoupled long-term memory system that preserves historical evidence exactly, organizes it loosely, and defers retrieval selection until query time ("asymmetric fidelity with deferred selectivity"), using a shared semantic index, host-specific adapters for each model's tokenizer, and reversible encoding to shrink archival storage. Reports higher LoCoMo quality than the strongest baseline with far less private memory, retains most quality after handoff to a new model, and uses less storage than the most compact baseline on million-token BEAM histories.

### When Should LLM Agents Forget? Memory Filtering Under Query-Critical Resolver Errors
- **arXiv**: 2611.17338 ([link](https://arxiv.org/abs/2611.17338))
- **Date**: 2026-08-30 (announced 2026-11-16)
- **Category**: Optimization
- **Summary**: Studies forgetting policies that hard-delete facts a resolver labels as stale, showing gains of about +0.19 to +0.23 with perfect resolution flip to losses of about -0.18 at low resolver reliability, and that wrongly deleting query-critical facts hurts more than retaining stale ones. Argues deletion should be treated as cost-sensitive: validate drop risk on matched data with a deployment-matched gate, or default to retention when validation is unavailable.

### Jetriever: Shifting Agent Memory Retrieval from Similarity to Utility
- **arXiv**: 2611.21478 ([link](https://arxiv.org/abs/2611.21478))
- **Date**: 2026-11-16
- **Category**: Optimization
- **Summary**: Ranks each stored agent memory by a decision score for its usefulness to the current question rather than by semantic similarity. On InMind's 125 indirect-query tasks it places the gold exchange first in 84.8% of cases (vs. 1.6% for BM25 and 0.0% for MiniLM), scores 55.4% vs. 44.3% for ReFind on a MemoryAgentBench sample, and costs roughly USD 0.008-0.031 per question.

### StaleBench: Isolating Stale Retrieval in Agent Memory, and Pricing the Fix
- **arXiv**: 2611.19752 ([link](https://arxiv.org/abs/2611.19752))
- **Date**: 2026-11-15
- **Category**: Optimization
- **Summary**: Benchmark of 892 real time-varying facts (currency labels from Wikidata via TempLAMA) showing that standard retrieval metrics can rank agent memory update policies backwards, and proposing Contamination@5, which ranks them correctly. Finds that entity resolution on write and query paths recovers most freshness lost when the lexical anchor is removed, and that Mem0, Graphiti, LangMem, and ERASE each handle superseded facts differently.

### LEDGER: Auditable Agent Memory Under Change
- **arXiv**: 2611.20927 ([link](https://arxiv.org/abs/2611.20927))
- **Date**: 2026-11-16
- **Category**: Optimization
- **Summary**: Agent memory in which an LLM proposes facts but explicit rules decide currency, source trust, and deletion, with each fact carrying provenance and validity interval; LEDGER+EP adds episodic search over raw turns that is also purged on forget requests. Reaches about 91-94% vs. 82-83% for full-history replay on a synthetic coding-agent workload and matches full replay on a LongMemEval subset using about 1% of the context.

### Instant Weight-Space Consolidation for Long-Term Memory in LLMs
- **arXiv**: 2611.20759 ([link](https://arxiv.org/abs/2611.20759))
- **Date**: 2026-11-16
- **Category**: Optimization
- **Summary**: Proposes CLAM, where a recurrent hypernetwork compiles session activations into a low-rank adapter in a single forward pass (no gradient steps or LLM generation calls), paired with an episodic buffer for verbatim detail and a fixed-size gated latent state carried across sessions. On LoCoMo and LongMemEval-S with 2-7B models it beats agentic and gradient-based memory baselines while cutting memory build time 3-151x versus extraction systems.

### Read Boundaries in Agent Memory: Consistency, Completeness, and Repair
- **arXiv**: 2611.19264 ([link](https://arxiv.org/abs/2611.19264))
- **Date**: 2026-11-14
- **Category**: Optimization
- **Summary**: Shows that agent-memory services assembling evidence over multiple reads can pair assertions with source content from different revisions when updates interleave, and evaluates read/write locking, optimistic epoch validation, and snapshot isolation in Cognee and Hindsight. Quantifies the latency trade-offs (e.g., epoch validation lowers update p95 but raises recall p95; Hindsight recall p95 rises from 19 to 29 ms) and recovery behavior after failed incremental updates. Accepted to IEEE CCWC 2027.

### MemDoctor: Stage-wise Error Attribution and Repair for MLLM Agent Memory
- **arXiv**: 2611.21019 ([link](https://arxiv.org/abs/2611.21019))
- **Date**: 2026-11-16
- **Category**: Optimization
- **Summary**: Decomposes multimodal agent memory into Write, Update, Retrieve, and Answer stages with nine error types, finding most failures originate before answering and injected errors persist when no other record holds the correct fact. MemDoctor lets the memory-building MLLM trace needed facts backward, accept only evidence-grounded diagnoses, and repair the faulty stage; a 4B backbone beats 8B baselines on Mem-Gallery and MemLens and the loop also improves MuRAG and A-Mem.

### When Facts Change, Which Decisions Break? Dependency-Aware Context Graphs for Agents
- **arXiv**: 2611.19859 ([link](https://arxiv.org/abs/2611.19859))
- **Date**: 2026-11-15
- **Category**: Optimization
- **Summary**: Studies dependency graphs extracted from agent read traces to selectively repair only decisions affected by a changed fact, compared against full recomputation, rolling summary memory, and lexical retrieval on 120 workflows. Trace-derived graphs reduce review load and cost but omitted supports can hurt plan correctness; argues selective memory repair must be judged on both executable correctness and total processing cost.

### AdMem: Expectation-Grounded Procedural Memory for Long-Horizon Task-Solving Agents
- **arXiv**: 2611.20605 ([link](https://arxiv.org/abs/2611.20605))
- **Date**: 2026-11-16
- **Category**: Optimization
- **Summary**: Observes that accumulated workflow memory underperforms a memoryless ReAct agent in seven of eight AgentBoard domains, and fixes this with per-action credit assignment (actor states an expected outcome, a critic writes a rewarded procedural entry) plus a noisy-OR utility score that drives retrieval, eviction, and merging as a forgetting/consolidation policy. Solves 441 of 707 tasks vs. 388 for ReAct and 312 for the workflow-induction baseline.

### EvoDisco: Strategy Discovery for Evolving Agent Memory
- **arXiv**: 2611.22102 ([link](https://arxiv.org/abs/2611.22102))
- **Date**: 2026-11-17
- **Category**: Optimization
- **Summary**: Treats memory evolution as strategy discovery: a learnable policy reads the current memory and recent task history and selects one of four semantic operators (Abstract, Refine, Bridge, Reframe) that compress, split, link, or reorganize memories, trained with a two-level fitness that rewards retrieval-quality gains and penalizes memory complexity. Outperforms MemP and MemRL on ALFWorld, WebShop, and LifelongAgentBench, with up to +17.9 points over MemRL on ALFWorld.

### RegimeCouncil: Paired-Evidence Routing For Memory Conflict Governance In LLM Agents
- **arXiv**: 2611.22113 ([link](https://arxiv.org/abs/2611.22113))
- **Date**: 2026-11-17
- **Category**: Optimization
- **Summary**: Formalizes memory conflict governance (how far negative feedback about an outdated stored fact should propagate) and proposes a lightweight training-free router that switches between a per-fact local advisor and a pooled global advisor only when global pooling shows sustained utility advantage. Beats the better fixed policy by 5.2-7.3 points on disagreement cases across LongMemEval, TempLAMA, and TAQA with Qwen3-30B-A3B and GPT-4o.

### RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn't
- **arXiv**: 2611.22179 ([link](https://arxiv.org/abs/2611.22179))
- **Date**: 2026-11-17
- **Category**: Optimization
- **Summary**: Shows a minimal RAG-based block-summary memory (BRIDGE) matches prior state of the art on LongMemEval-S and BEAM and beats the best baseline on EverMemBench, arguing extra primitives (extraction, supersession, reflection, graph synthesis) add little on current benchmarks. Five adversarial probes requiring application of remembered rules reveal no single architecture wins, motivating evaluation of what memory enables an agent to do rather than what it retrieves.

### LMMR: Learned Multigranular Memory Retrieval for Small Language Model Agents
- **arXiv**: 2611.22425 ([link](https://arxiv.org/abs/2611.22425))
- **Date**: 2026-11-17
- **Category**: Optimization
- **Summary**: Learned retrieval for context-limited small-model agents that chooses both which source to read and at what granularity (paragraph vs. sentence fragment), using a marginal-contribution reranker and a token-budgeted selector. Under a 400-token budget a frozen 2B reader beats query expansion by 2.1-4.6 F1 on HotpotQA, 2WikiMultihopQA, and MuSiQue while cutting memory input by 23-27%, and outperforms a coarse retriever plus LLMLingua-2 compression.

### LMLineage: Content Lineage and Context Governance for LLM Agents
- **arXiv**: 2611.22511 ([link](https://arxiv.org/abs/2611.22511))
- **Date**: 2026-11-17
- **Category**: Optimization
- **Summary**: Out-of-band system that attributes each output sentence of an agent to supporting input passages with calibrated confidence, without white-box access or extra inference passes, and uses this lineage for concept-drift micro compaction that compacts only input documents the agent has stopped referencing while preserving user instructions. Attribution takes about 1 s per turn, stays stable to 40 turns, and drift detection produced no false compactions.

### Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents
- **arXiv**: 2611.22245 ([link](https://arxiv.org/abs/2611.22245))
- **Date**: 2026-11-17
- **Category**: Optimization
- **Summary**: Introduces a benchmark and evidence-flow profiler for multi-agent systems where workers with separate contexts gather evidence for a lead agent, using controlled factual conflicts in document-review tasks. Delegation raises retrieval of both conflicting claims (about 50% to 69%) but lowers conflict detection (16% to 13%) because workers report both claims for only 35% of retrieved pairs, identifying worker-to-lead memory handoffs as the key loss point.

### Resolution as Attention for Efficient Agent Memory Perception
- **arXiv**: 2611.24422 ([link](https://arxiv.org/abs/2611.24422))
- **Date**: 2026-11-18
- **Category**: Optimization
- **Summary**: Proposes Resolution as Attention (RAA), which renders an agent's past interactions as images and adjusts each one's resolution per step according to its relevance to the next decision, using a lightweight teacher-guided relevance estimator. Cuts token consumption by over 50% without hurting task performance across tasks and backbones, and plugs into existing memory management methods for further savings.

### ARISE: Practical Self-Evolving Memory for Accurate and Cost-Efficient Enterprise Agents
- **arXiv**: 2611.23588 ([link](https://arxiv.org/abs/2611.23588))
- **Date**: 2026-11-17
- **Category**: Optimization
- **Summary**: Presents a memory architecture in which enterprise agents attribute their own failures, store corrections as retrievable micro memory, and consolidate them into macro rules that are accepted only if held-out accuracy rises, without changing weights, tools, or workflows. Gains 10.9 pp on SOP-Bench and 5.8 pp on tau^2-bench (outperforming GEPA) while using 4.0% fewer model calls and 5.2% fewer output tokens.

### MemoSync: Co-Managing Developer-Agent Metamemory Across Contexts
- **arXiv**: 2611.24165 ([link](https://arxiv.org/abs/2611.24165))
- **Date**: 2026-11-18
- **Category**: Optimization
- **Summary**: Addresses the opacity of what AI coding agents store, retrieve, and apply across sessions with a co-management system where the agent proposes memory candidates and reports which items it uses, and the developer reviews, edits, and scopes them. A between-subjects study (N=132) shows higher task performance and developer-agent memory alignment with no increase in perceived workload, plus a week-long deployment with nine developers.

### MemFolder: Structure-Guided Memory Folding for Efficient Agent Memory Management
- **arXiv**: 2611.26427 ([link](https://arxiv.org/abs/2611.26427))
- **Date**: 2026-11-19
- **Category**: Optimization
- **Summary**: Targets the storage, retrieval, and generation cost of ever-growing external agent memory by sequentially reducing record count (RecordFolder, which consolidates records into fewer retrieval units using cross-record structure) and context length (ContextFolder, which encodes records into compact text with verification feedback). On Mem0, RecordFolder retains 99.0% of original average performance across three text benchmarks with 50% fewer records, beating the strongest baseline by 1.9 pp in retention.

### How Much Should an Agent Remember? Deployment Lessons from Self-Distilled Memory for LLM Agents
- **arXiv**: 2611.26361 ([link](https://arxiv.org/abs/2611.26361))
- **Date**: 2026-11-19
- **Category**: Optimization
- **Summary**: Mines one to three lessons per episode from agent trajectories, consolidates them into guidelines, and studies how much of that memory to inject at inference; the central finding is that the right memory budget is model-dependent. DeepSeek-V3.2 benefits from its full 191-guideline set (+9.5 task completion), while gpt-oss-120b improves from 39.9% to 51.2% with all guidelines but peaks at 55.4% with a selected subset of about 29 (accepted to IAAI 2027).

### Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents
- **arXiv**: 2611.25123 ([link](https://arxiv.org/abs/2611.25123))
- **Date**: 2026-11-18
- **Category**: Optimization
- **Summary**: Proposes GrepMem, an append-only plain-text log of the full agent history plus a regex search tool, with no embeddings, index, or extraction model, and trains Qwen3.5-9B with RL under five context-management strategies. GrepMem reaches 95-97% accuracy on ContextBench versus at most 21% for lossy baselines and beats SUPO's summarization by 8.8 pp on BCP-Multi, arguing that lossless cheap storage plus search can replace lossy compression.

### HabitusMem: Belief Memory over Evolving User Preferences for LLM Agents
- **arXiv**: 2611.25855 ([link](https://arxiv.org/abs/2611.25855))
- **Date**: 2026-11-19
- **Category**: Optimization
- **Summary**: Reframes long-term agent memory as the assistant's revisable belief about a user's latent, changing preference state, implemented as a trained memory writer that states these beliefs as text records for a frozen agent. Achieves the best results among compared memory systems on PersonaMem-v2 and VitaBench 2.0 across two agent families, addressing how memory should be updated rather than merely accumulated as preferences evolve.

### STARK: Moving towards Personalized Agents That Truly Learn and Remember
- **arXiv**: 2611.25705 ([link](https://arxiv.org/abs/2611.25705))
- **Date**: 2026-11-19
- **Category**: Optimization
- **Summary**: Introduces a dual-graph memory architecture with an Episodic Graph of linked interaction episodes and an Insight Graph of LLM-extracted behavioral signals, where events act as edges between insights, plus cross-user transfer for cold-start users. Improves over prior state of the art by 1.48 judge score on LongMemEval information extraction and 0.93 on LoCoMo open-domain questions, and gains 3 ROUGE-L on LongLaMP at 5% graph sparsity.

### MemMend: A Selective Revision Framework for Memory Question Answering
- **arXiv**: 2611.25721 ([link](https://arxiv.org/abs/2611.25721))
- **Date**: 2026-11-19
- **Category**: Optimization
- **Summary**: Proposes a modular selective-revision layer for long-term memory QA that routes only potentially incomplete answers to an editor, which applies bounded exact-text replacements accepted only when grounded in resolvable source coordinates, avoiding extra semantic-verification calls. On LoCoMo it beats a verified revision chain (67.17 F1, 88.35 Judge) while using 62.37% fewer revision calls, and as a drop-in it lifts native PropMem, Mem0, and SimpleMem answers by up to 6.44 F1, offering a reusable quality-cost operating point for agent memory systems.

### OpenKAGE: Open-Ended Lifelong Learning in the Open World via Knowledge-Sharing Agent-Group Evolution
- **arXiv**: 2611.24302 ([link](https://arxiv.org/abs/2611.24302))
- **Date**: 2026-11-18
- **Category**: Optimization
- **Summary**: Introduces an agent-group framework with a two-layer knowledge store (a memory layer for situated memories and an experience layer for transferable experience and skills with applicability conditions) and a sharing mechanism that semantically consolidates textual experience into an evolving shared knowledge graph while sharing executable skills verbatim. In Minecraft it sustains open-ended exploration across agent groups, and the accumulated memory transfers to new groups on a different backbone model, addressing multi-agent memory consolidation for long-horizon lifelong learning.

### Contexture: Runtime Context Eviction for High-Throughput Agent Serving
- **arXiv**: 2611.26980 ([link](https://arxiv.org/abs/2611.26980))
- **Date**: 2026-11-20
- **Category**: Optimization
- **Summary**: Observes that agents resend ever-growing execution histories in which 64% of final-history tokens are superseded by later tool operations, and decouples the harness's full history from the model's execution context so superseded content is evicted at runtime without extra model calls or training. Improves throughput under SLO by 20-73% over the best baseline and cuts GPU energy per session by up to 11% with a mean +1.4-point accuracy change, addressing working-memory/context management cost for long-horizon agents.

### DMC-5: Dual-Model Collaboration with Cache-aware Context Compression for Long-horizon Agents
- **arXiv**: 2611.30412 ([link](https://arxiv.org/abs/2611.30412))
- **Date**: 2026-11-23
- **Category**: Optimization
- **Summary**: Splits long-horizon agent work between a general compression model that integrates the full trajectory (kept as an append-only canonical view so its prefix stays cacheable) and a specialized agent model that acts on a compact decision view, with integrity-aware memory abstractions (YAMATO) to keep execution-critical tool information through lossy compression. On AppWorld, OfficeBench, and multi-objective QA it cuts agent input by 38.5-57.0% and end-to-end cost by 14.5-28.0% with 78-85% compressor cache hits, while improving task performance by 1.0-5.8%.

### Engram: Multi-Stage Memory for Agentic Tuning of Heterogeneous Models
- **arXiv**: 2611.28356 ([link](https://arxiv.org/abs/2611.28356))
- **Date**: 2026-11-20
- **Category**: Optimization
- **Summary**: Cross-session memory for LLM agents that tune neural networks, linking past trial outcomes with their hypotheses and rationale and checking whether the evidence applies to the current model; an online agent injects lessons at three decision points while an offline agent distills validated lessons between sessions. On two ads models it matches a no-memory 32-trial result with 47% fewer trials, showing memory consolidation as a direct cost reduction for long-horizon agent workflows.

### HyperHarness: Learning to Generate Personalized Agent Harnesses from User Histories
- **arXiv**: 2611.29062 ([link](https://arxiv.org/abs/2611.29062))
- **Date**: 2026-11-21
- **Category**: Optimization
- **Summary**: Learns a shared history-to-harness generator that writes executable, user-specific memory retrieval and answer-guidance code from a user's history in a single pass, avoiding costly per-user harness search. Across PersonaMem v3, Mem-PAL, and MemoryCD it ranks first in seven of nine settings and cuts answer-time tokens by 90.32% relative to long-context prompting.

### ContextFact: Remembering Facts in Context for Long-Term Conversational Agents
- **arXiv**: 2611.29155 ([link](https://arxiv.org/abs/2611.29155))
- **Date**: 2026-11-22
- **Category**: Optimization
- **Summary**: Studies how memory-construction and retrieval-unit boundaries affect answerability, then links context-preserving fact memories with source-grounded entity representations and uses entity-linked expansion at query time. Reaches 86.49% on LoCoMo and 91.00% on LongMemEval-S while using only 21% of the evidence tokens of the strongest baseline, improving memory retrieval efficiency.

### Evaluating Memanto on DolphinBench for AI Agents
- **arXiv**: 2611.28231 ([link](https://arxiv.org/abs/2611.28231))
- **Date**: 2026-11-20
- **Category**: Optimization
- **Summary**: Evaluates Memanto, a memory agent that ranks memories with an information-theoretic relevance score, on DolphinBench's 600 workplace tasks where the memory need is implicit in tool calls. Completes 83.83% of tasks (versus 70.67% for the best reported Mem0 setup) at the lowest total cost ($10.86 vs. $61.48) and shortest median latency (15.32 s), showing that the memory system drives both task completion and its cost.

### Leto: Utility-Centric Agent Memory
- **arXiv**: 2611.33005 ([link](https://arxiv.org/abs/2611.33005))
- **Date**: 2026-11-24
- **Category**: Optimization
- **Summary**: Reframes agent memory as a prediction problem optimized for future utility rather than fidelity to the past: memory indexing keeps conversation details reachable via their sources, memory replay anticipates the context a request needs, and a utility loop uses response outcomes to refine future memory selection. Beats the strongest of six memory systems by 16.3 points on PrefEval and leads MemoryArena, while matching raw-history retrieval on long-context understanding with fewer served context tokens.

### SAG-Mem-1.0 Technical Report
- **arXiv**: 2611.33124 ([link](https://arxiv.org/abs/2611.33124))
- **Date**: 2026-11-24
- **Category**: Optimization
- **Summary**: Conversational memory framework that stores complete dialogue messages in non-overlapping chunks with a lexical index (no LLM-based extraction or summarization at construction time) and finds complementary evidence via BM25 plus evidence-guided lexical query expansion. Scores 83.08 on LoCoMo and 80.20 on LongMemEval (+7.20 over the best baseline), and its Lite variant has lower operational cost than full context and all memory baselines with low query latency.

### RECAP: Training Long-horizon LLM Agents with Context Compaction
- **arXiv**: 2611.31258 ([link](https://arxiv.org/abs/2611.31258))
- **Date**: 2026-10-19
- **Category**: Optimization
- **Summary**: RL framework that jointly learns context compaction (replacing interaction history with summaries under a limited context budget) and the agent policy, using a behavior-distortion objective that measures divergence between the agent's behavior under compressed vs. original history; its gradient yields a distortion-based summary reward plus self-distillation for post-compaction actions. Improves Qwen3.5-4B by 4.6% on BrowseComp-plus and 4.3% on SWE-bench Verified over task-reward-only RL.

### CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks
- **arXiv**: 2611.25673 ([link](https://arxiv.org/abs/2611.25673))
- **Date**: 2026-11-19
- **Category**: Optimization
- **Summary**: Benchmark that inserts compaction boundaries into successful agent trajectories (BrowseComp, SWE-bench, an internal CompanyBench), compresses the preceding working context with the model under test at controlled retention ratios, and measures downstream task completion. Finds compaction remains highly lossy even for frontier models, with failures stemming both from omitted information and distorted task state (e.g. unresolved issues rewritten as conclusions).

### KV-LTM: Persistent Per-Session KV Caches as Long-Term Memory for Personal Assistants
- **arXiv**: 2611.21998 ([link](https://arxiv.org/abs/2611.21998))
- **Date**: 2026-11-16
- **Category**: Optimization
- **Summary**: Proposes a long-term memory tier for personal assistants that stores each session's raw text plus its KV cache under a fixed reader model, answering by restoring cached sessions instead of relying on lossy derivation/selection, with text as memory of record and the cache as a recompute-free prefill accelerator. Specifies retention budgets and read path, analytically sizes storage (~0.34-3.6 TB per user-year vs. ~49 MB of text) and per-query cost, and defines an evaluation protocol for the storage-vs-recompute trade-off.

### Rethinking Agent Trajectory Compression: A Workflow-Aware Perspective
- **arXiv**: 2611.08865 ([link](https://arxiv.org/abs/2611.08865))
- **Date**: 2026-11-06
- **Category**: Optimization
- **Summary**: Proposes WAAC, which compresses long-horizon agent trajectories by extracting reusable workflow compression experience from successful past trajectories and combining it with online backward dependency analysis to decide what each piece of history must retain. Reaches 87.6 on PinchBench and 19.0% perfect completion on Odysseys while cutting execution cost by 19.7% and 29.1% versus the strongest baselines.

### MGMem: An Efficient, Deterministic, and Provenance-Preserving Framework for Long-Horizon Agent Memory
- **arXiv**: 2611.33174 ([link](https://arxiv.org/abs/2611.33174))
- **Date**: 2026-10-21
- **Category**: Optimization
- **Summary**: Replaces the costly, non-deterministic generative-LLM indexing step of long-horizon agent memory (summaries, facts, knowledge graphs; thousands of generative calls per build) with a deterministic discriminative-parser pipeline that organizes recurring cross-session mentions into an incidence graph, resolves question mentions with a subject-conditioned three-stage resolver, and returns raw dialogue episodes to preserve provenance. Outperforms matched-protocol baselines on LoCoMo with zero generative indexing calls and stays competitive on LongMemEval-S.

### Semantic Density Does Not Predict Agent-Memory Collapse
- **arXiv**: 2611.33184 ([link](https://arxiv.org/abs/2611.33184))
- **Date**: 2026-10-28
- **Category**: Optimization
- **Summary**: Pre-registered study of whether memory-store statistics (mean pairwise cosine similarity plus 13 geometry, retrieval, and graph statistics) give early warning of accuracy decline in persistent agent memory, across 805 snapshots from 13 memory methods on ALFWorld, AppWorld, ScienceWorld, WebShop, and ARC-AGI. Finds no statistic reliably predicts collapse (classifiers falsely flag 56.9% of stable checkpoints on PropWorld runs up to 5,000 tasks), while size-limited stores stay stable and the only failure came from unbounded whole-store prompting exceeding input capacity, informing memory-capacity and growth management.

### Failure Broadens, Success Sharpens: Continual Adaptation of Tool-Use Agents Across Diverse Tasks with Dual-Polarity Memory
- **arXiv**: 2611.33612 ([link](https://arxiv.org/abs/2611.33612))
- **Date**: 2026-11-25
- **Category**: Optimization
- **Summary**: Proposes DualPM, a retrieval-free procedural memory workflow that generates memories from both local successes and failures within each trajectory and periodically consolidates them under a fixed memory capacity to prevent memory explosion over long multi-domain tool-use task streams. Shows failure memory broadens coverage while success memory streamlines execution, with cross-domain generalization and portability on EvoMemBench (NeurIPS 2026 workshop).

### Procedure Inference as Memory: Learning Recruiter Decision Procedures from OKF-Structured Episodes in Multi-Session Hiring Assistants
- **arXiv**: 2611.34576 ([link](https://arxiv.org/abs/2611.34576))
- **Date**: 2026-11-25
- **Category**: Optimization
- **Summary**: Introduces Open Knowledge Format (OKF)-indexed episodic memory that retrieves related events through their lineage, plus Procedure Memory that learns reusable decision procedures from episodes via prompted reflection or RL, for multi-session assistants. OKF retrieval beats full-history context and conversation search while using 69% fewer context tokens, Procedure Memory cuts conversational turns by up to 39%, and on PersonaMem-v2 it reaches 50.2% accuracy versus 48.6% for full history with 90.5% fewer reader input tokens.

### FlashMEM: Bridging Agent Memory and Efficient LLM Inference
- **arXiv**: 2612.11982 ([link](https://arxiv.org/abs/2612.11982))
- **Date**: 2026-12-07
- **Category**: Optimization
- **Summary**: Co-designs agent memory with LLM serving by reusing KV caches for text segments that recur under changing prompt compositions, so memory is built lightly and evidence is accessed on demand. Reports 10.9%/33.1%/62.3% performance gains with 93.4%/91.1%/83.2% inference cost reductions on LoCoMo/LME-S/HaluMem, 30.2% lower time-to-first-token than state-of-the-art PIC methods, and 84.6% less persistent KV storage than RAG with PIC.

### Living, Governed Agent Memory in PostgreSQL (post-graph-rag) - Continuous-Time Decaying Signals, Concept Overlays, and Self-Auditing Ontologies
- **arXiv**: 2612.14093 ([link](https://arxiv.org/abs/2612.14093))
- **Date**: 2026-12-08
- **Category**: Optimization
- **Summary**: Adds three lifecycle layers inside a single PostgreSQL database for long-lived agent memory: continuous-time half-life decay signals, concept overlays with self-auditing ontologies, and UPDATE-only tombstoning in place of destructive deletes. Reaches 97.44% on LongMemEval knowledge-update instances and sustains 14.62 QPS with 0.0% leakage under six-partition retrieval, addressing forgetting and stale-source management.

### Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory
- **arXiv**: 2612.21580 ([link](https://arxiv.org/abs/2612.21580))
- **Date**: 2026-12-14
- **Category**: Optimization
- **Summary**: Stores raw memory regions at zero LLM cost and constructs structured memory just in time when a query triggers them, keeping the result for reuse; a prefix-aligned pipeline reuses the answering KV cache for construction, removing it from the end-to-end critical path. Substantially lowers construction cost and response latency for on-device agents while maintaining accuracy across six datasets (AAAI 2027).

### AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory
- **arXiv**: 2612.33038 ([link](https://arxiv.org/abs/2612.33038))
- **Date**: 2026-12-20
- **Category**: Optimization
- **Summary**: Benchmark isolating deletion granularity (fact, event, or association) from forgetting policy, separating target removal from collateral loss of valid memories across natural streams, synthetic worlds, and audits of Graphiti, MemMachine, and Mem0. Finds granularity shifts outcomes more than policy choice, summary compaction causes retrieval loss, and an explicit update rule helps Mem0 retain untouched facts.

### Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents
- **arXiv**: 2612.34056 ([link](https://arxiv.org/abs/2612.34056))
- **Date**: 2026-12-21
- **Category**: Optimization
- **Summary**: Memory compression framework that fuses overlapping text into memory units, assigns ambiguous memories to a bounded number of clusters, and integrates clusters while preserving cross-topic and temporal structure, with a Structural Fidelity Score and adaptive retrieval. Beats the strongest baseline by up to 6.95 BLEU on LoCoMo and 7.60 points accuracy on LongMemEval-S (AAAI 2027).

### RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory
- **arXiv**: 2612.34253 ([link](https://arxiv.org/abs/2612.34253))
- **Date**: 2026-12-21
- **Category**: Optimization
- **Summary**: Attachable retrieval module that incrementally builds reusable key-to-session access paths and, at inference, generates a Boolean selection program ranked by logical distance and key specificity, fused with native memory retrieval, for queries needing every in-scope item. Improves retrieval accuracy, evidence coverage, and answer quality on three benchmarks with three memory systems while being far more efficient than full-scan retrieval.

### Engram: Verified Shared Memory and Cost-Accounted Reuse for AI Agents
- **arXiv**: 2612.41935 ([link](https://arxiv.org/abs/2612.41935))
- **Date**: 2026-12-25
- **Category**: Optimization
- **Summary**: Shared memory and finding-matching layer for tool-using agents that accounts for retrieval, reread, and context-carry cost of every reuse. In a SQL Server engineering-agent deployment, 33 cost-complete runs logged 12,692.6 net credits saved (2.2% of counterfactual cost) though only nine runs were individually net-positive, and a controlled two-agent run reached 11.5% net savings, giving a candid measure of memory-reuse economics.

### SPECTRA: Structured Pointer Evidence Compilation over Trajectories for Long-Horizon Agentic Memory
- **arXiv**: 2612.44151 ([link](https://arxiv.org/abs/2612.44151))
- **Date**: 2026-12-28
- **Category**: Optimization
- **Summary**: Pairs an offline three-layer structural and state-diff trajectory store with a budget-conditioned navigator that compiles verbatim trajectory spans online, avoiding the structure loss of flat retrieval and the omissions of prose rewriting. Consistently beats retrieval, abstractive, graph, and summary-controller memories and cuts matched-stack query latency by over 5x.

### Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments
- **arXiv**: 2611.37136 ([link](https://arxiv.org/abs/2611.37136))
- **Date**: 2026-11-27
- **Category**: Optimization
- **Summary**: Introduces R²-MobileMemory, an executable benchmark of 513 tasks across ten year-long bilingual mobile worlds that separates persistent memory from current app state to test when agents should recall, recheck, or combine both. Memory and app search are complementary (Qwen3.8-Max success rises from 29.2% to 56.3% when combined), simple dense retrieval matches far costlier LLM-based memory backends, and the best backends recover only about half of required historical records.

### One View Does Not Fit All: Adaptive Memory Transformation Routing for LLM Agents
- **arXiv**: 2612.10320 ([link](https://arxiv.org/abs/2612.10320))
- **Date**: 2026-12-07
- **Category**: Optimization
- **Summary**: Observes that memory transformations (consolidation, augmentation, relational structuring) each help some queries and hurt others, and proposes MemRx, a router that picks among raw and transformed memory views per query via probe-conditioned routing and dual-level utility supervision, running a single LLM call on the selected view. Gains up to 1.85 average F1 over the strongest fixed transformation on LoCoMo, also evaluated on PerLTQA (v2 revised 2026-12-28 with a new title).

### SOLM: Self-Organizing Lattice Memory for LLM Agents
- **arXiv**: 2612.34169 ([link](https://arxiv.org/abs/2612.34169))
- **Date**: 2026-12-21
- **Category**: Optimization
- **Summary**: Targets the LLM-call cost of memory construction in A-Mem/MemTree/Zep-style systems by building memory structure from embeddings alone (zero LLM calls during structuring), with cross-branch "weak links" to counter aggregation dilution. Reaches 76.0% on LongMemEval-S, a 13.8% relative gain over a flat similarity baseline.

### Which Memories Should a Dialogue Agent Use? Utility-Based Access to Long-Term Memory
- **arXiv**: 2612.43628 ([link](https://arxiv.org/abs/2612.43628))
- **Date**: 2026-12-27
- **Category**: Optimization
- **Summary**: Proposes GATE, a training-free inference-time policy that ranks candidate memories by Persistence, Benefit, and Cost rather than pure embedding similarity. Improves LLM-judge scores by 10.95 and 2.6 points on LoCoMo and LongMemEval over a same-store similarity baseline, and by 16.4 points on A-Mem's candidate pool without retraining (accepted at EACL 2027).

### InfiniSense: Delivering the Visual Evidence a Question Names in Long-Term Multimodal Memory
- **arXiv**: 2612.44183 ([link](https://arxiv.org/abs/2612.44183))
- **Date**: 2026-12-28
- **Category**: Optimization
- **Summary**: Builds a long-term multimodal agent memory that treats stored images as addressable evidence under a calibrated token budget, with a Locator subagent mapping named items to stored images and a Zoomer subagent cropping the needed region. Scores 89.0 exact match and 79.8 judged accuracy on MemEye, 7.5 and 7.2 points above the best of eight baselines.

### Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting
- **arXiv**: 2612.44150 ([link](https://arxiv.org/abs/2612.44150))
- **Date**: 2026-12-28
- **Category**: Optimization
- **Summary**: Introduces MEMFORGET, a benchmark for selective forgetting in personalized agents covering temporal updating, revoked preferences, user-driven privacy erasure, value-aware discrimination, and localized targeted forgetting. Across six long-term memory agents and five full-context LLMs, no system satisfies all constraints and agents achieve only 2-15% target forgetting, with privacy-erasure accuracy differing by up to 52 points between direct and indirect probes.

### The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems
- **arXiv**: 2612.46553 ([link](https://arxiv.org/abs/2612.46553))
- **Date**: 2026-12-29
- **Category**: Optimization
- **Summary**: Studies what a declared schema must provide for write-time reconciliation in a key-value agent memory layer (Vayl) using three real extractors over 22,266 calls. Declaring slots by name alone is worse than no schema for lists, while adding aliases and marking list slots cuts lost valid items to 0-1.7%, so schemas must state multiplicity, not only names.

### SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory
- **arXiv**: 2612.47959 ([link](https://arxiv.org/abs/2612.47959))
- **Date**: 2026-12-30
- **Category**: Optimization
- **Summary**: Builds semantic and structural conversational memory from shared learned sparse representations without any LLM calls, retrieving evidence under a budget. Beats state-of-the-art memory methods on LoCoMo and BEAM 100K (+9.4% evidence recall, +5.3% answer quality on average), matches them on LongMemEval, and constructs memory 150-3,600x faster than LLM-based methods.

### MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization
- **arXiv**: 2611.37442 ([link](https://arxiv.org/abs/2611.37442))
- **Date**: 2026-11-27
- **Category**: Optimization
- **Summary**: Builds "Memory Tabs", semantically coherent chunks of raw interaction history each with a short retrieval index, by solving a combinatorial optimization with a 154M-parameter dual-pointer network and no LLM calls. Reports the best QA accuracy, MRR, and nDCG on LoCoMo and LongMemEval-S among compared baselines at lower construction cost.

### OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory
- **arXiv**: 2611.41580 ([link](https://arxiv.org/abs/2611.41580))
- **Date**: 2026-11-30
- **Category**: Optimization
- **Summary**: A benchmark of multi-session dialogues interleaving images, audio, and video (6,655 QAs, 128K-1M token contexts) with LLM-judged retrieval metrics that put RAG and memory systems on one scale. Evaluates 13 pipelines and seven full-context models, finding that converting media to captions beats indexing raw media in every method supporting both.

### Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge
- **arXiv**: 2612.03541 ([link](https://arxiv.org/abs/2612.03541))
- **Date**: 2026-12-02
- **Category**: Optimization
- **Summary**: Represents conversational knowledge as fact-level schema units in a memory graph built turn by turn, with hybrid lexical-semantic linking, LLM-based conflict verification, and multi-source retrieval. Reports effectiveness on LoCoMo and LongMemEval for structured, evolving long-term memory.

### DUNE: Keeping Derived Memories Consistent with Changing Facts
- **arXiv**: 2612.03740 ([link](https://arxiv.org/abs/2612.03740))
- **Date**: 2026-12-02
- **Category**: Optimization
- **Summary**: Defines "derived memories" (conclusions that depend on stored facts), introduces DRM-bench (3,200 two-session scenarios), and proposes DUNE, which propagates source-fact updates over an evidence dependency graph. Reaches 84.8% source-update and 73.6% derived-update accuracy, targeting stale conclusions in long-horizon memory maintenance.

### LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents
- **arXiv**: 2612.04831 ([link](https://arxiv.org/abs/2612.04831))
- **Date**: 2026-12-03
- **Category**: Optimization
- **Summary**: A single-binary Rust memory system whose write path uses no LLM and no learned embeddings, storing turns in an encrypted append-only log with explicit supersedes chains for conflicts. Reports 95.40% on LongMemEval-S, 92.86% on LoCoMo Cat 1-4, and 71.22% on BEAM 1M/10M subsets at minimal write cost.

### Mem-∞: Test-time Evolving Memory Embedding Models
- **arXiv**: 2612.05129 ([link](https://arxiv.org/abs/2612.05129))
- **Date**: 2026-12-03
- **Category**: Optimization
- **Summary**: Proposes Mem-∞-1B/4B memory embedding models whose learned updater accumulates experience into an evolving state that reshapes the generator via low-rank coupling. Reports 95.0% on LoCoMo with naive RAG, 77.0% on BEAM-1M with agentic RAG, and 87.8% HaluMem-Medium correctness combined with EverOS.

### Equip, Don't Replace: Query-Time Memory Organisation with Retrieval as a Tool
- **arXiv**: 2612.09750 ([link](https://arxiv.org/abs/2612.09750))
- **Date**: 2026-12-06
- **Category**: Optimization
- **Summary**: Proposes REMMI, an agent that organizes relevant personal memory (photos, videos, emails) into events at question time and calls a hybrid retriever as a tool alongside its own search. On ATM-Bench Hard it raises multi-evidence QS from 32.8 to 49.8 and cuts tokens per QS point by about 30% (NeurIPS 2026 workshop).

### Setting, Topic, Target, and Goal: Modeling Contextual Applicability for Preference Memory Retrieval in LLM Agents
- **arXiv**: 2612.10557 ([link](https://arxiv.org/abs/2612.10557))
- **Date**: 2026-12-07
- **Category**: Optimization
- **Summary**: Models when a stored user preference applies along setting, topic, target, and goal dimensions to gate preference-memory retrieval. On 756 CUPID instances, scene-guided retrieval reaches 60.24% precision and 56.78% F1 (+20.62 and +7.59 pp over raw memory) with the lowest cross-context mismatch rate (3.97%), at some recall cost.

### GuardMem: A Risk-Aware Gated Long-Term Memory System for IoT Edge Agents
- **arXiv**: 2612.12439 ([link](https://arxiv.org/abs/2612.12439))
- **Date**: 2026-12-08
- **Category**: Optimization
- **Summary**: A long-term memory system for small quantized LMs on IoT edge hubs using immutable raw logs, a bi-temporal state table, and state commits gated by calibrated first-token log-probability margins, with chunked prefill so foreground queries preempt background memory work. Beats lossy baselines on LongMemEval-S with Jetson AGX Orin foreground TTFT P95 of 637.1 ms (54.5-82.7% lower than blocking baselines).

### Guarding Memory Validity: Learning Joint Schema and Content Maintenance for Trustworthy Self-Evolving Agents
- **arXiv**: 2612.12580 ([link](https://arxiv.org/abs/2612.12580))
- **Date**: 2026-12-08
- **Category**: Optimization
- **Summary**: Proposes SOMem, which jointly maintains memory schemas and versioned content under one policy in a three-tier memory hierarchy, trained with Schema-Conditioned Policy Optimization (SCOPO) that scores intermediate memory states. Reports the largest gains on contradiction resolution, summarization, and selective memory access.

### Multi-Granular Tree Memory: Preserving Temporal Locality for Long-Term Conversational Agents
- **arXiv**: 2612.14626 ([link](https://arxiv.org/abs/2612.14626))
- **Date**: 2026-12-09
- **Category**: Optimization
- **Summary**: Proposes MGTM, a two-level memory that splits the interaction stream into adjacent write units producing a parent summary and atomic child facts, retrieved via summary hits plus dense and BM25 search. Leads LLM-judge scores on textual and visual memory benchmarks while using at most 22.3% of the write-stage generative tokens of comparably accurate baselines.

### OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision
- **arXiv**: 2612.14993 ([link](https://arxiv.org/abs/2612.14993))
- **Date**: 2026-12-09
- **Category**: Optimization
- **Summary**: Reformulates personalized memory construction as chunk-wise on-policy self-distillation with token-level supervision from a privileged constructor combining forward consistency analysis (create/update) and backward utility forecasting, plus online student replay for state drift. Claims to outperform retrieval-based methods and existing memory systems.

### SwiftMem: Towards Lightweight and Efficient Memory for LLM Agents
- **arXiv**: 2612.15525 ([link](https://arxiv.org/abs/2612.15525))
- **Date**: 2026-08-26 (as listed on the abstract page)
- **Category**: Optimization
- **Summary**: A token-efficient agent memory built on plain text files and three memory tools, with memory probing to guide retrieval decisions, tag-based query enhancement, and Adaptive Memory Subset Selection. Improves memory performance on two benchmarks while cutting token consumption by up to half versus existing tool-based memory systems.

### Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents
- **arXiv**: 2612.18117 ([link](https://arxiv.org/abs/2612.18117))
- **Date**: 2026-12-11
- **Category**: Optimization
- **Summary**: A multimodal agent-memory benchmark (1,865 images, 85 PDFs, 314 videos; 1,163 trajectories, 1,269 QA pairs) spanning 11 retrieval, reasoning, and management tasks. Systems reach complete evidence in 70.0% of cases on average but answer only 40.7% of those correctly (AAAI-27).

### MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management
- **arXiv**: 2612.29028 ([link](https://arxiv.org/abs/2612.29028))
- **Date**: 2026-12-17
- **Category**: Optimization
- **Summary**: Frames memory management as instance-conditioned policy routing: a learnable router picks a structured skill (writing, conflict, retrieval, fusion, answer policies) over a shared memory pipeline, trained from teacher demonstrations then GRPO. Reaches 0.450 macro-average on MemoryAgentBench, 17.5 pp above the strongest reproduced baseline.

### IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory
- **arXiv**: 2612.30095 ([link](https://arxiv.org/abs/2612.30095))
- **Date**: 2026-12-18
- **Category**: Optimization
- **Summary**: Argues the bottleneck in conversational memory is dense cosine retrieval and replaces it with an IDF-weighted inverted index (Token Profile Table) needing no retrieval training, no indexing LLM calls, and no query-time GPU, backed by a length-robust exact-match margin proof. Beats the strongest prior memory system on LoCoMo and LongMemEval by up to +15.8 Recall@3 and +3.9 QA-F1.

### MemDelta: Learning Long-Term Parametric Memory for LLM Agents through Selective Delta-Rule Updates
- **arXiv**: 2612.32931 ([link](https://arxiv.org/abs/2612.32931))
- **Date**: 2026-12-20
- **Category**: Optimization
- **Summary**: A recurrent parametric memory that compresses session history into a fixed-size state decoded into a low-rank adapter, using projection subtraction along learned directions and a selective write gate. With Qwen3-8B on PERMA, PersonaMem-v2, and PrefEval it reaches 70.63% macro accuracy, 6.24 and 18.34 pp above the best parametric and textual baselines.

### T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory
- **arXiv**: 2612.34037 ([link](https://arxiv.org/abs/2612.34037))
- **Date**: 2026-12-21
- **Category**: Optimization
- **Summary**: Maintains version chains recording whether a new fact confirms, coexists with, or supersedes an earlier one, and combines structured slot constraints with semantic retrieval plus a confidence signal so superseded facts are not returned. Reports up to 6.3% (LoCoMo) and 18.9% (LongMemEval-S) relative gains over the strongest baselines (AAAI 2027).

### TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval
- **arXiv**: 2612.36145 ([link](https://arxiv.org/abs/2612.36145))
- **Date**: 2026-12-22
- **Category**: Optimization
- **Summary**: Preserves source interactions and indexes them with hierarchical Who/What/When/Where/Why/Extra tags so candidate admission, ranking, and context packing are explicit and inspectable. Reaches 84.62% QA accuracy on 325 LongMemEval-S-cleaned questions versus 76.62% (BM25), 74.46% (dense), and 81.85% (hybrid).

### BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory
- **arXiv**: 2612.36217 ([link](https://arxiv.org/abs/2612.36217))
- **Date**: 2026-12-22
- **Category**: Optimization
- **Summary**: A memory layer that detects cross-topic conflicts at write time, independent of queries: an LLM compares each new fact to linked facts and deterministic code retires the loser and logs the decision. Detects 30/30 planted conflicts, answers 93.3% of contested questions, and scores 82% on a public long-conversation benchmark.

### Long-Term Memory as a Database Workload: Foundations, Systems, and Research Frontiers
- **arXiv**: 2612.36815 ([link](https://arxiv.org/abs/2612.36815))
- **Date**: 2026-12-22
- **Category**: Optimization
- **Summary**: A tutorial (ICDE 2027) framing long-term memory for LLM agents as a polyglot database workload across five paradigms (knowledge graph, multi-model, spatiotemporal, probabilistic, streaming) and six memory tasks including consolidation, compression, forgetting, and retrieval.

### When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments
- **arXiv**: 2612.38409 ([link](https://arxiv.org/abs/2612.38409))
- **Date**: 2026-12-23
- **Category**: Optimization
- **Summary**: Shows that a calibrated external memory card silently misleads agents under local environment drift, dropping accuracy on changed targets to 0/48 on both RuleArena panels across four model families. Proposes clause-bound triggers, scoped updates, and cards with explicit preconditions for selective memory adaptation.

### Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss
- **arXiv**: 2612.41406 ([link](https://arxiv.org/abs/2612.41406))
- **Date**: 2026-12-24
- **Category**: Optimization
- **Summary**: A "last-place" memory rule for coding agents: memory is used only after memory-free attempts fail, injecting one stored record into a clean context and keeping it only if tests pass, with a prepaid loss budget bounding harm. On MBPP+ the last attempt nets +0.461 solved functions per failure, and a budget of 5 caps maximum net loss at 4.0 versus 30.8 without one.

### Memory Self-Play: Self-Evolving Memory Agents That Learn from Raw Conversations Alone
- **arXiv**: 2612.43997 ([link](https://arxiv.org/abs/2612.43997))
- **Date**: 2026-12-27
- **Category**: Optimization
- **Summary**: Proposes MemSP, where one LM plays a writer managing a token-budgeted memory, a proposer generating questions from raw conversation, and a solver answering from memory alone, all trained jointly with RL without external QA supervision. Reports substantial gains across model sizes and families with transfer to unseen benchmarks.

### LGMem: Lightweight Graph Memory for Long-Term Conversational Agents
- **arXiv**: 2612.48131 ([link](https://arxiv.org/abs/2612.48131))
- **Date**: 2026-12-30
- **Category**: Optimization
- **Summary**: Builds graph memory via lightweight entity and keyword extraction with no LLM calls, plus reflection-guided iterative retrieval. Improves LongMemEval-S QA by 2.5% relative while cutting memory construction and access tokens by 97.95%, and gains 8.4-13.3% on BEAM with 28.2-84.5% fewer tokens (ICLR 2027).

### Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts
- **arXiv**: 2612.48925 ([link](https://arxiv.org/abs/2612.48925))
- **Date**: 2026-12-30
- **Category**: Optimization
- **Summary**: Formulates memory retention as admit/evict decisions under a fixed budget and proposes SAVOR, a slate-aware policy scoring all B+1 possible removals, trained with one-step hindsight supervision. Closes 37.8-59.4% of the random-to-oracle gap on LoCoMo, PersonaMem-v2, and PerLTQA while deciding in 8-12 ms on CPU.

### Decision instability beyond retrieval metrics in consolidated agent memory
- **arXiv**: 2612.49782 ([link](https://arxiv.org/abs/2612.49782))
- **Date**: 2026-12-31
- **Category**: Optimization
- **Summary**: Shows that memory consolidation can leave retrieval success (Hit@3 87.06%) and accuracy nearly unchanged while still changing individual downstream decisions, with cross-condition disagreement 5.24 points above same-memory disagreement. Argues consolidation strategies must be evaluated at the decision level.

### LaMR: Latent Memory for Long-Horizon Recommendation Agents
- **arXiv**: 2612.50101 ([link](https://arxiv.org/abs/2612.50101))
- **Date**: 2026-12-31
- **Category**: Optimization
- **Summary**: Keeps each user's agent memory as a fixed-size LLM-side hidden state written, updated, and read without text decoding, using a semantic-collaborative codebook and recurrent updates. Reports up to 2.4x higher HitRate@1 at up to 1,247x lower steady-state serving cost than text-memory agents on three InstructRec benchmarks.

### What Aggregate Accuracy Hides in Multimodal Agent Memory
- **arXiv**: 2612.50504 ([link](https://arxiv.org/abs/2612.50504))
- **Date**: 2026-12-31
- **Category**: Optimization
- **Summary**: Introduces MM-MemAudit, an intervention framework varying cutoffs, budgets, and image loads across 11 memory systems and four benchmarks. Retrieving images only when text-only answers abstain beats text-only and always-image retrieval by 2.8 and 1.7 points, and 69-83% of errors persist even with ground-truth state histories.

### COAT: Co-Optimizing Agent Trajectory Retrieval
- **arXiv**: 2612.50514 ([link](https://arxiv.org/abs/2612.50514))
- **Date**: 2026-12-31
- **Category**: Optimization
- **Summary**: A multi-objective optimizer that jointly searches query plans and configurations for retrieving past agent trajectories across vector, graph, and relational stores via Gaussian-process search, reusing exploration history at runtime. Reaches 1.37-5.09x the quality of a no-memory agent with up to 64.2% fewer tokens and 60.3% lower latency than six experience-memory baselines.

### SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents
- **arXiv**: 2612.51000 ([link](https://arxiv.org/abs/2612.51000))
- **Date**: 2026-12-31
- **Category**: Optimization
- **Summary**: A long-term agent memory that binds each unit's text and native media (image, audio, video) in a first-level hyperedge and nests units into episode hyperedges, consolidating repeats without deletion and without extra LLM calls. Achieves the best average on nine text, multimodal, and omni-modal benchmarks against 13 memory baselines, by 9.5 points over the strongest.
