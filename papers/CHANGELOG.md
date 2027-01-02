# Changelog

Log of paper additions from each scheduled run. Newest first.

---

## 2027-01-02

33 new papers (2 Security, 31 Optimization).

**Security**
- Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory (2612.21492)
- Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses (2612.41397)

**Optimization**
- MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization (2611.37442)
- OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory (2611.41580)
- Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge (2612.03541)
- DUNE: Keeping Derived Memories Consistent with Changing Facts (2612.03740)
- LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents (2612.04831)
- Mem-∞: Test-time Evolving Memory Embedding Models (2612.05129)
- Equip, Don't Replace: Query-Time Memory Organisation with Retrieval as a Tool (2612.09750)
- Setting, Topic, Target, and Goal: Modeling Contextual Applicability for Preference Memory Retrieval in LLM Agents (2612.10557)
- GuardMem: A Risk-Aware Gated Long-Term Memory System for IoT Edge Agents (2612.12439)
- Guarding Memory Validity: Learning Joint Schema and Content Maintenance for Trustworthy Self-Evolving Agents (2612.12580)
- Multi-Granular Tree Memory: Preserving Temporal Locality for Long-Term Conversational Agents (2612.14626)
- OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision (2612.14993)
- SwiftMem: Towards Lightweight and Efficient Memory for LLM Agents (2612.15525)
- Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents (2612.18117)
- MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management (2612.29028)
- IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory (2612.30095)
- MemDelta: Learning Long-Term Parametric Memory for LLM Agents through Selective Delta-Rule Updates (2612.32931)
- T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory (2612.34037)
- TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval (2612.36145)
- BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory (2612.36217)
- Long-Term Memory as a Database Workload: Foundations, Systems, and Research Frontiers (2612.36815)
- When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments (2612.38409)
- Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss (2612.41406)
- Memory Self-Play: Self-Evolving Memory Agents That Learn from Raw Conversations Alone (2612.43997)
- LGMem: Lightweight Graph Memory for Long-Term Conversational Agents (2612.48131)
- Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts (2612.48925)
- Decision instability beyond retrieval metrics in consolidated agent memory (2612.49782)
- LaMR: Latent Memory for Long-Horizon Recommendation Agents (2612.50101)
- What Aggregate Accuracy Hides in Multimodal Agent Memory (2612.50504)
- COAT: Co-Optimizing Agent Trajectory Retrieval (2612.50514)
- SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents (2612.51000)

Source: arXiv search sorted by announcement date ("agent memory", "agentic memory", "memory poisoning agent",
"long-term memory" agent, memory LLM agents; 50 results each). All 33 verified on their abstract pages. Ten are
from 2612.48xxx-2612.51xxx (Dec 30-31); the other 23 are backfill from the Nov 28 - Dec 30 gap that the 2026-12-31
run covered only partially. SwiftMem (2612.15525) lists an Aug 2026 v1 date on its page despite its 2612 ID; recorded
as shown. Skipped as off-scope or borderline: XTwin (2612.50241; agent runtime governance), Pesto (2612.42852; latent
reasoning state, WIP), Lossless Is Not a Benchmark Score (2612.25039; plugin storage audit), LangState (2612.21429;
correction-retention eval), QMemBench (2612.33267; e-commerce benchmark), Lambda Meta Genesis (2612.40671;
self-programming framework), Experience Mirage (2612.45911; financial domain), TrustContrast (2612.50113),
EviMap (2612.48915), FLEET (2612.48281), and KV-cache/serving papers (2612.49771, 2612.45137, 2612.44916,
2612.47674).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), same failure as every attempt since 2026-11-09. Check credentials in
~/.config/agentic-paper-search/email.env.

## 2027-01-01

12 new papers (4 Security, 8 Optimization).

**Security**
- Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory (2612.40465)
- TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory (2612.45072)
- MemResidue: Measuring Risk Propagation in Evolving Agent Memory (2612.47006)
- Multi-Hop Memory Propagation Attacks in Multi-Agent Systems (2612.47304)

**Optimization**
- Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments (2611.37136)
- One View Does Not Fit All: Adaptive Memory Transformation Routing for LLM Agents (2612.10320)
- SOLM: Self-Organizing Lattice Memory for LLM Agents (2612.34169)
- Which Memories Should a Dialogue Agent Use? Utility-Based Access to Long-Term Memory (2612.43628)
- InfiniSense: Delivering the Visual Evidence a Question Names in Long-Term Multimodal Memory (2612.44183)
- Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting (2612.44150)
- The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems (2612.46553)
- SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory (2612.47959)

Source: arXiv search sorted by announcement date ("agent memory", "agentic memory", "memory poisoning",
"long-term memory" agent, "memory injection", memory LLM agents compression, "memory management" LLM agent).
All 12 verified on their abstract pages. Four were missed by the 2026-12-31 run's truncated result pages
(2612.40465, 2612.34169, 2612.10320 v2, 2611.37136 v2). Skipped as off-scope: Placement, Not Variance (2612.47747;
multi-agent contagion graph, memory only incidental), MemGist (2612.45943; model-internal memory tokens / KV cache),
CAMP (2612.47318; GPU memory for multi-agent model compression), SKIM (2612.39037; embodied robot context
selection), Bounded Memory Injection for VLA models (2612.46477), CineLong (2612.48799) and MICAR-bench
(2612.48363) (the last three judged off-scope from title only; abstracts not fetched).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), same failure as every attempt since 2026-11-09. Check credentials in
~/.config/agentic-paper-search/email.env.

## 2026-12-31

20 new papers (12 Security, 8 Optimization).

**Security**
- Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models (2611.36401)
- Asynchronous Agentic Poisoning (2612.06851)
- Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents (2612.07857)
- One Bad Apple Spoils the Bunch: Tracing and Repairing Stealthily Poisoned Memory in LLM Agents (2612.13381)
- MemCtrl: Do users have control over their agent's memory? (2612.16892)
- Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems (2612.28144)
- Learning to Resist Poisoned Memories: An Empirical Analysis (2612.30670)
- Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents (2612.39085)
- SQCAD: Lifecycle-Aware Authorization for Scope-Qualified Persistent Memory in Long-Term Agents (2612.40302)
- Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory (2612.40629)
- Decomposing the Residue of Deletion Requests in Agent Memory (2612.41075)
- MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory (2612.46914)

**Optimization**
- FlashMEM: Bridging Agent Memory and Efficient LLM Inference (2612.11982)
- Living, Governed Agent Memory in PostgreSQL (post-graph-rag) (2612.14093)
- Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory (2612.21580)
- AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory (2612.33038)
- Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents (2612.34056)
- RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory (2612.34253)
- Engram: Verified Shared Memory and Cost-Accounted Reuse for AI Agents (2612.41935)
- SPECTRA: Structured Pointer Evidence Compilation over Trajectories for Long-Horizon Agentic Memory (2612.44151)

Source: arXiv search sorted by announcement date ("agent memory", "agentic memory", "memory poisoning"). No daily
run was recorded between 2026-11-28 and 2026-12-30, so this run covered the backlog since 2026-11-26 rather than only
the last 3 days. All 20 were verified on their abstract pages. Coverage of the gap is partial: only three queries
were run, and each result page was truncated at about 40 of 50 entries. Skipped as off-scope or borderline:
StreamEvolve (2612.46088; video agent capability), Zeta (2612.45476; database engine), QCover (2612.44536; KB
completion), ProvGauge (2612.43880; evaluation auditing), BranchMem (2612.35121) and SnapWeave (2612.30388) (DB/VM
paging infrastructure), ADMIT (2612.18217; answer reliability), Self-Persisting Prompt Injection (2612.36131;
KV-cache staleness, not agent memory), MASRange (2612.45723; cross-agent attacks in general), Merge Without Measure
(2612.15556), CertMem (2612.24625), BoRSI (2612.24958), and several benchmark/HCI/domain papers.

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), same failure as every attempt since 2026-11-09. Check credentials in
~/.config/agentic-paper-search/email.env.

## 2026-11-27

4 new papers (0 Security, 4 Optimization).

**Optimization**
- MGMem: An Efficient, Deterministic, and Provenance-Preserving Framework for Long-Horizon Agent Memory (2611.33174)
- Semantic Density Does Not Predict Agent-Memory Collapse (2611.33184)
- Failure Broadens, Success Sharpens: Continual Adaptation of Tool-Use Agents Across Diverse Tasks with Dual-Polarity Memory (2611.33612)
- Procedure Inference as Memory: Learning Recruiter Decision Procedures from OKF-Structured Episodes in Multi-Session Hiring Assistants (2611.34576)

Source: arXiv search sorted by announcement date ("agent memory", "agentic memory", "memory poisoning", "long-term
memory LLM", "memory injection agent", "context compression agent", "RAG poisoning", "conversational memory", "memory
privacy agent", "memory extraction attack LLM", "experience memory agent", "memory retrieval agents", "memory
consolidation forgetting LLM", "memory multi-agent LLM", "persistent memory attack"). All four verified on their
abstract pages (2611.33174 and 2611.33184 carry October 2026 submission dates despite 2611 IDs, as shown on arXiv).
No new on-topic Security papers found. Skipped as off-scope or borderline: TASK Memory (2611.34762; use-time memory
hallucination/reliability, no efficiency or security angle), MetaDecomp (2611.33822; procedural memory for task
decomposition, capability-focused), BRAG (2611.31656; general Bayesian RAG retrieval), EATS (2611.33897), Agentic
LongLive (2611.34907), MMotion (2611.33819), Read Before You Use (2611.33687) (domain/multimodal memory capability),
Routing and Cache Retention (2611.34584; KV-cache serving infrastructure), PROVE (2611.34215; multi-agent collusion,
not memory).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), eighteenth consecutive failed attempt (2026-11-09 through 11-27; no email attempted on 11-23).
Check credentials in ~/.config/agentic-paper-search/email.env.

## 2026-11-26

8 new papers (2 Security, 6 Optimization).

**Security**
- When Successful Collaboration Becomes an Attack Surface: Insider Memory Poisoning in Multi-Agent Systems (2611.31307)
- DoppelVet: Comparative Safety Verification for Self-Evolving Agents (2611.29306)

**Optimization**
- Leto: Utility-Centric Agent Memory (2611.33005)
- SAG-Mem-1.0 Technical Report (2611.33124)
- RECAP: Training Long-horizon LLM Agents with Context Compaction (2611.31258)
- CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks (2611.25673)
- KV-LTM: Persistent Per-Session KV Caches as Long-Term Memory for Personal Assistants (2611.21998)
- Rethinking Agent Trajectory Compression: A Workflow-Aware Perspective (2611.08865)

Source: arXiv search sorted by announcement date ("agent memory", "agentic memory", "memory poisoning", "long-term
memory LLM", "memory injection agent", "memory compression agent", "conversational memory", "RAG poisoning", "context
compression agents", "memory privacy agent", "memory multi-agent LLM", "experience memory agent", "memory retrieval
agents", "memory forgetting consolidation LLM"). All eight verified on their abstract pages. Skipped as off-scope or
borderline: EON query obfuscation (2611.31344; embedding-guardrail evasion in dense retrieval generally, memory retrieval
only one of several targets), LoomKV (2611.32954; KV-cache serving infrastructure), CoverMem (2611.32119), XMind
(2611.32209), RoboLiveMem (2611.30047) (embodied/driving memory; judged from title only), RePrism (2611.32545) and
TimeTravelContainer (2611.32255) (agent serving/sandbox infrastructure; judged from title only).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), seventeenth consecutive failed attempt (2026-11-09 through 11-26; no email attempted on 11-23).
Check credentials in ~/.config/agentic-paper-search/email.env.

## 2026-11-25

6 new papers (1 Security, 5 Optimization).

**Security**
- FORGETMENOT: Auditing Memory Driven Privacy Risks in Commercial AI Agents (2611.29804)

**Optimization**
- DMC-5: Dual-Model Collaboration with Cache-aware Context Compression for Long-horizon Agents (2611.30412)
- Engram: Multi-Stage Memory for Agentic Tuning of Heterogeneous Models (2611.28356)
- HyperHarness: Learning to Generate Personalized Agent Harnesses from User Histories (2611.29062)
- ContextFact: Remembering Facts in Context for Long-Term Conversational Agents (2611.29155)
- Evaluating Memanto on DolphinBench for AI Agents (2611.28231)

Source: arXiv search sorted by announcement date ("agent memory", "agentic memory", "memory LLM agents", "memory
poisoning", "long-term memory LLM", "memory injection", "memory compression agent", "conversational memory", "memory
privacy agent", "memory multi-agent LLM", "RAG poisoning", "experience memory agent", "memory retrieval agents",
"context compression agents", "persistent memory agent attack", "memory forgetting consolidation LLM"). All six verified
on their abstract pages. Skipped as off-scope or borderline: MMMem (2611.30287; multimodal experience consolidation
framed as accuracy, no efficiency or security angle), Composing Distilled Memory and Retrieval Policies (2611.30230;
capability/transfer study), Grounding Collaborative Agents in Group Cognition (2611.29036; group-briefing benchmark),
PULSE (2611.28374; project-state benchmark), RecallWorld (2611.28666), SuperNav-1.5 (2611.29912) and Self-Upgrading
Embodied Agents (2611.31117) (embodied/video memory capability; judged from title only), Aggron (2611.26435) and TripleKV (2611.25112) (already
skipped previously as KV-cache serving infrastructure).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), sixteenth consecutive failed attempt (2026-11-09 through 11-25; no email attempted on 11-23).
Check credentials in ~/.config/agentic-paper-search/email.env.

## 2026-11-24

3 new papers (2 Security, 1 Optimization).

**Security**
- Epistemic Guard: Out-of-Process MCP Receipt Proxying, Post-Turn Prose Supervision, and Provenance-Gated Memory for Tool-Using Autonomous Agents (2611.27095)
- Privacy Protection in Self-Evolving Personal Agents: Persistent Memory and Cross-Carrier Transfer (2611.26983)

**Optimization**
- Contexture: Runtime Context Eviction for High-Throughput Agent Serving (2611.26980)

Source: arXiv search sorted by announcement date ("agent memory", "agentic memory", "memory LLM agents", "memory
poisoning", "long-term memory LLM", "RAG poisoning", "conversational memory", "memory injection", "memory compression
agent", "experience memory agent", "memory privacy agent", "memory retrieval agents", "memory multi-agent LLM") plus
web search. Monday's announcement (submissions of 2026-11-19/20) is now listed. All three verified on their abstract
pages. Skipped as off-scope or borderline: SNOOP / Actions Speak Louder than Words (2611.27046; web-behavior covert
channel, memory only one leaked context source), LightRAG regulation poisoning thesis (2611.27460; static RAG corpus
poisoning), Mem-X (2611.27166), NavTTT (2611.27219) and VMSA (2611.27381) (embodied/video memory capability, no
efficiency or security angle), AstronautBench (2611.26910; self-improvement benchmark), System-One RSI (2611.26007;
"muscle memory" metaphor), RAG KB word-substitution poisoning detection (2611.27410; static knowledge-base poisoning, judged from title only).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), fifteenth consecutive failed attempt (2026-11-09 through 11-24; no email attempted on 11-23).
Check credentials in ~/.config/agentic-paper-search/email.env.

---

## 2026-11-23 [Conference scan]

No new conference papers found.

Venues checked:
- **IEEE S&P 2027**: the accepted-papers page (direct fetch OK) still has only an empty
  "Accepted Papers" heading and no cycle sections.
- **USENIX Security '27**: the conference page (direct fetch OK, no 403) links only to the Call for
  Papers and "Submitting ML Work" and has no program or accepted-papers link. Cycle 1 notification is
  2026-12-03; accepted papers are not expected to be published before mid-January 2027.
- A web search found no agent-memory papers claiming acceptance at either 2027 venue. The only venue
  hit, "GraphRAG under Fire" (IEEE S&P 2026), was already triaged as out of scope in earlier scans
  (static retrieval-corpus poisoning, not agent memory).
- **USENIX Security '26 / IEEE S&P 2026**: both programs are final and earlier scans covered them fully,
  so they were not re-read.

Both venues were reachable, and no venue was skipped because a fetch failed.

---

## 2026-11-23

No new papers found.

Source: arXiv search sorted by announcement date ("agent memory", "agentic memory", "memory poisoning", "long-term
memory LLM", "RAG poisoning", "conversational memory", "memory LLM agents") plus web search. The newest listed
submissions were still dated 2026-11-19 (Monday's announcement not yet out); every on-topic candidate from
2026-11-18/19 is already in seen_ids.json or was triaged as out of scope in earlier runs. Older relevant papers
surfaced by web search (ACON 2510.00615, Memex 2603.04257) were left out as well outside the recency window.

---

## 2026-11-22

2 new papers (0 Security, 2 Optimization).

**Optimization**
- MemMend: A Selective Revision Framework for Memory Question Answering (2611.25721)
- OpenKAGE: Open-Ended Lifelong Learning in the Open World via Knowledge-Sharing Agent-Group Evolution (2611.24302)

Source: arXiv search sorted by announcement date ("agent memory", "agentic memory", "memory poisoning", "long-term
memory LLM", "RAG poisoning", "memory LLM agents", "conversational memory", "memory injection", "memory privacy
agent", "memory compression agent", "experience memory agent", "memory retrieval agents"). No submissions newer than
2026-11-19 were listed yet (weekend). Both candidates verified on their abstract pages; they were missed by the
previous run. Skipped as off-scope or borderline: GuardAgent (2611.22274; memory used as a detector component, not a
memory-security study), LaFlash (2611.22746; flash hardware), ShelfKV (2611.23769; VLM KV cache), MEM-STRESS
(2611.23691; HCI field study), Safe Personal RSI (2611.23651; self-update gating), KnowledgeClaw (2611.24294; knowledge
base construction).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), fourteenth consecutive day (2026-11-09 through 11-22). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-21

6 new papers (1 Security, 5 Optimization).

**Security**
- DriftGuard: Online Memory-Drift Detection via Causal Attribution for LLM Agents (2611.25583)

**Optimization**
- MemFolder: Structure-Guided Memory Folding for Efficient Agent Memory Management (2611.26427)
- How Much Should an Agent Remember? Deployment Lessons from Self-Distilled Memory for LLM Agents (2611.26361)
- Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents (2611.25123)
- HabitusMem: Belief Memory over Evolving User Preferences for LLM Agents (2611.25855)
- STARK: Moving towards Personalized Agents That Truly Learn and Remember (2611.25705)

Source: arXiv search sorted by announcement date ("agent memory", "agentic memory", "long-term memory LLM",
"memory poisoning", "memory injection agent", "RAG poisoning", "agent memory privacy", "memory LLM agents
compression", "memory retrieval agents", "conversational memory LLM", "memory multi-agent LLM", "prompt injection
persistent memory"). All candidates verified on their abstract pages (submitted 2026-11-18/19). Skipped as off-scope
or borderline: Aggron (2611.26435) and TripleKV (2611.25112) (KV-cache serving), ChronoDossier (2611.25407; offline
persona-state benchmark, memory acquisition out of scope), EvoMem (2611.25889; long-video understanding), EgoWitness
(2611.25849; egocentric spatial memory benchmark), SpatialMem (2611.25925), Held While Waiting (2611.26480; runtime
session reservation), TideCache (2611.26619), Attacks and Defenses in Decentralized MAS (2611.25056; no memory
angle), BiSpace (2611.25861; model editing).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), thirteenth consecutive day (2026-11-09 through 11-21). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-20

5 new papers (2 Security, 3 Optimization).

**Security**
- Weighing the Envelope: Component Weight and Arbitration in Envelope-Layer Defenses for a Single LLM Agent (2611.23844)
- Securing and Auditing Long-Horizon LLM Agents: State-Transfer Auditing and Controls in the Agent Harness (2611.23346)

**Optimization**
- Resolution as Attention for Efficient Agent Memory Perception (2611.24422)
- ARISE: Practical Self-Evolving Memory for Accurate and Cost-Efficient Enterprise Agents (2611.23588)
- MemoSync: Co-Managing Developer-Agent Metamemory Across Contexts (2611.24165)

Source: arXiv search sorted by announcement date ("agent memory", "memory LLM agents", "long-term memory LLM",
"agentic memory", "memory poisoning", "memory injection agent", "RAG poisoning", "agent memory privacy"). All
candidates verified on their abstract pages (submitted 2026-11-17/18). Skipped as off-scope or borderline: Beyond
Episodic Recall / EvoNav (2611.22321; robot navigation memory, not LLM agents), OpenKAGE (2611.24302; Minecraft
agent-group evolution), Perception into Imagination (2611.22294; world-model memory), Think Once, Act Fast
(2611.22432; harness self-improvement), Space-X (2611.24004), GateWatch (2611.24619; probe memory footprint).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), twelfth consecutive day (2026-11-09 through 11-20). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-19

7 new papers (1 Security, 6 Optimization).

**Security**
- Surfacing Disagreement Beats Resolving It: A Gated Ablation Study of Provenance-Weighted Memory for Multi-Agent Debate (2611.22461)

**Optimization**
- EvoDisco: Strategy Discovery for Evolving Agent Memory (2611.22102)
- RegimeCouncil: Paired-Evidence Routing For Memory Conflict Governance In LLM Agents (2611.22113)
- RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn't (2611.22179)
- LMMR: Learned Multigranular Memory Retrieval for Small Language Model Agents (2611.22425)
- LMLineage: Content Lineage and Context Governance for LLM Agents (2611.22511)
- Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents (2611.22245)

Source: arXiv search sorted by announcement date ("agent memory", "memory LLM agents", "agent memory attack",
"RAG poisoning", "long-term memory LLM", memory + poisoning/injection/privacy). All candidates verified on their
abstract pages (submitted 2026-11-17). Skipped as off-scope or borderline: What Moves a LoCoMo Score? (2611.19199;
benchmark-scoring methodology rather than a memory method), GuardAgent (2611.22274; memory used as a tool for
recommendation-attack detection, not memory security), LaFlash (2611.22746; storage hardware), PhysScope (2611.23010;
visual reasoning), Transfer Once, Ask Locally (2611.23085; on-device audio-visual QA).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), eleventh consecutive day (2026-11-09 through 11-19). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-18

10 new papers (2 Security, 8 Optimization).

**Security**
- HEAMS: Holistic Evaluation of Agent Memory Systems (2611.20144)
- Evaluating Authorization and Trust Boundaries in Agentic Orchestration Frameworks (2611.21259)

**Optimization**
- Jetriever: Shifting Agent Memory Retrieval from Similarity to Utility (2611.21478)
- StaleBench: Isolating Stale Retrieval in Agent Memory, and Pricing the Fix (2611.19752)
- LEDGER: Auditable Agent Memory Under Change (2611.20927)
- Instant Weight-Space Consolidation for Long-Term Memory in LLMs (2611.20759)
- Read Boundaries in Agent Memory: Consistency, Completeness, and Repair (2611.19264)
- MemDoctor: Stage-wise Error Attribution and Repair for MLLM Agent Memory (2611.21019)
- When Facts Change, Which Decisions Break? Dependency-Aware Context Graphs for Agents (2611.19859)
- AdMem: Expectation-Grounded Procedural Memory for Long-Horizon Task-Solving Agents (2611.20605)

Source: arXiv full-text search sorted by announcement date ("agentic memory", "memory poisoning", "long-term memory"
LLM, memory + privacy/leakage/injection, "memory" + "LLM agents", RAG poisoning). All candidates verified on their
abstract pages (submitted 2026-11-14 to 11-16). Skipped as off-scope or borderline: Experience Rot (2611.20922; stale
experience after tool changes, no memory security/efficiency method), A Matrix with Steps (2611.20230; not explicitly
LLM-based), Security of Deep Research Agents (2611.20045; not memory-specific), Lost in the Hallway (2611.21485;
embodied spatial memory benchmark), Physics-Indexed Specialist Memory (2611.21598; catastrophic forgetting in models).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), tenth consecutive day (2026-11-09 through 11-18). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-17

2 new papers (1 Security, 1 Optimization).

**Security**
- Forget the Lineage: Forward-Secure, Lineage-Complete Cryptographic Erasure for LLM-Agent Memory (2611.18133)

**Optimization**
- When Should LLM Agents Forget? Memory Filtering Under Query-Critical Resolver Errors (2611.17338)

Source: arXiv full-text search sorted by announcement date ("agent memory", "agentic memory", "memory poisoning",
"long-term memory LLM", "retrieval-augmented generation poisoning") plus the cs.AI new-submissions listing (Monday
2026-11-16). Both candidates verified on their abstract pages; 2611.17338 was submitted 2026-08-30 but first announced
2026-11-16. Skipped as off-scope or borderline: Can Agents Keep Up with Time? (2611.17806; temporal reasoning over dated
records, not memory management), RAG-FGO (2611.17788; query-rewriting prompt optimization), StreamEmbed (2611.18516;
screenshot embedding indexing), Agent-as-a-Judge (2611.18067; evaluator survey).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), ninth consecutive day (2026-11-09 through 11-17). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-16 [Conference scan]

No new conference papers found.

Venues checked:
- **IEEE S&P 2027**: the accepted-papers page (direct fetch OK) still has only an empty
  "Accepted Papers" heading and no cycle sections.
- **USENIX Security '27**: the conference page (direct fetch OK this week, no 403) links only to the
  Call for Papers and has no program or accepted-papers link. A guessed
  `.../usenixsecurity27/summer-accepted-papers` URL returned 404. Per the CFP, Cycle 1 authors are
  notified 2026-12-03 and Cycle 1 accepted papers are published after the 2027-01-14 final-paper
  deadline, so no USENIX '27 list is expected before mid-January 2027.
- A web search found no agent-memory papers claiming acceptance at either 2027 venue.
- **USENIX Security '26 / IEEE S&P 2026**: both programs are final and earlier scans covered them fully,
  so they were not re-read.

Both venues were reachable, and no venue was skipped because a fetch failed.

---

## 2026-11-16

1 new paper (0 Security, 1 Optimization).

**Optimization**
- MIGRO: A Decoupled and Portable Long-Term Memory System for Language Models (2611.15315)

Source: arXiv full-text search sorted by announcement date ("agent memory", "memory poisoning", "retrieval-augmented
generation poisoning", "long-term memory LLM") plus the cs.AI new-submissions listing. No new arXiv announcements since
the 2026-11-15 run (cs.AI listing still dated Friday 2026-11-13); MIGRO was a missed 2026-11-11 submission found via the
cs.AI listing, verified on its abstract page. Skipped as off-scope: Prior-as-Skill (2611.15766; VLM skill step-order
prior robustness), TimeOmni-Live (2611.09502; time-series understanding).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), eighth consecutive day (2026-11-09 through 11-16). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-15

1 new paper (0 Security, 1 Optimization).

**Optimization**
- AstroMemBench: A Benchmark for Memory Systems in Embodied Spacecraft Agents (2611.16590)

Source: arXiv full-text search sorted by announcement date ("agent memory", "agentic memory", "memory poisoning",
"long-term memory LLM", "retrieval-augmented generation poisoning", "memory privacy agent") plus a web search. No new
arXiv announcements since the 2026-11-14 run (weekend); newest submissions are still dated 2026-11-12. Candidate
verified on its abstract page. Skipped as off-scope or borderline: Does a Self-Learning Migration Agent Learn?
(2611.16143; evaluation-methodology audit of experience memory, no security/optimization contribution), Reducing
Batch Makespan for LLM Agent Workloads (2611.16661; inference scheduling, not agent memory), HyperPage (2611.16149;
disk-resident vector index layout), EM-TRACE (2611.15655; affective episodic recall diagnosis), SHARP (2611.14220;
POI prediction).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), seventh consecutive day (2026-11-09 through 11-15). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-14

6 new papers (0 Security, 6 Optimization).

**Optimization**
- CoReMem: Cost-Internalizing Memory for Successive Coding Tasks with Prospective Valuation (2611.17316)
- Discovering Effective Agent Memory Designs through Program Evolution (2611.17068)
- HeMeR: Heterogeneous Memory Reconciliation for Embodied Agents via Structured KV Reuse (2611.16487)
- MemCredit: From Relevance to Utility for Decision-Time Memory in Long-Horizon Web Agents (2611.15600)
- DISCERN: Preserve at Write, Resolve at Read for Persistent LLM-Agent Memory (2611.15729)
- When Agents Need to Consolidate Memories: What RRR Consolidation Explains, and What It Does Not Explain, in Conversation ESAA (2611.15644)

Source: arXiv full-text search sorted by announcement date ("agent memory", "agentic memory", "memory poisoning",
"memory injection agent", "long-term memory LLM", "memory LLM agent privacy", "memory compression agents",
"retrieval-augmented generation poisoning", "RAG privacy leakage") plus a web search. Each candidate verified on its
abstract page. No new on-topic Security papers surfaced. Skipped as off-scope or borderline: Evidence-Governed
Evolution (2611.16378; statistical adoption gating of self-updates, not adversarial), MindMem (2611.16223; retrieval
quality for character dialogue, no efficiency/security angle), Recompute or Restore? (2611.15126; NPU KV serving),
Tideway (2611.14848; MoE hardware memory tiering), Private Dense Retrieval (2608.25735; v1 Aug 2026, not agent memory).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), sixth consecutive day (2026-11-09 through 11-14). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-13

3 new papers (2 Security, 1 Optimization).

**Security**
- Isolation Is Not Confidentiality: Security Boundaries of Geometric Access Control in RAG (2611.14061)
- MIRAGE: Misleading Retrieval-Augmented Generation via Black-box and Query-agnostic Poisoning Attacks (2512.08289, v5 revised 2026-11-10)

**Optimization**
- Activation-Guided Graph Retrieval for Cognitive Memory Reconstruction in Language Model Systems (2611.13127)

Source: arXiv full-text search sorted by announcement date ("agent memory", "memory poisoning agent", "agentic memory",
"long-term memory LLM agents", "memory LLM agent privacy", "memory compression LLM agents", "memory retrieval agent
long-horizon", "retrieval-augmented generation poisoning"), the cs.AI/cs.CR/cs.CL /new listings (dated 2026-11-11;
pages too long to read in full, so coverage is partial), plus a web search. Each candidate verified on its abstract
page. Skipped as off-scope or borderline: StealthyPoison (2611.12155; third-party skill-registry poisoning without
persistence), Synapse-Control (2611.13615; runtime advice control, memory peripheral), OpticalRAG (2611.13675; RAG
token compression, not agent memory), SELD (2611.12903; context-compression evaluation).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), fifth consecutive day (2026-11-09 through 11-13). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-12

8 new papers (2 Security, 6 Optimization).

**Security**
- Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction (2611.10439)
- On Private Knowledge Retrieval and Private Inference for secure multi-agent systems (2611.13696)

**Optimization**
- Can LLM Agents Organize Their Own Memory? (2611.11929)
- HiVe-Mem: Interleaving Horizontal Memory Expansion and Vertical Evidence Composition for Multimodal Agents (2611.12872)
- Coding Agent Memory Post-Training II: Unlocking the Memory Potential of Pre-trained File Operations for Long-Horizon Tasks via On-Policy Distillation (2611.14009)
- Personalized Memory Rubrics: Learning What to Remember per User via Rubric-Guided Credit Assignment (2611.14017)
- Don't Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents (2611.14320)
- When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents (2611.14326)

Source: arXiv full-text search sorted by announcement date ("agent memory", "memory poisoning agent",
"long-term memory LLM agents", "agent memory compression", "agent memory privacy") plus a web search. Each
candidate verified on its abstract page. Skipped as off-scope or borderline: TreeAgent (2611.13946; long structured
document processing, not agent memory), BioMem (2611.13426; domain evaluation of memory systems), Unprompted
coordination through shared memory (2611.12412; coordination behavior study).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), fourth consecutive day (2026-11-09 through 11-12). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-11

2 new papers (1 Security, 1 Optimization).

**Security**
- When Experience Becomes a Backdoor: Poisoning Self-Evolving LLM Agents via Failure-Aware Task Optimization (2611.10542)

**Optimization**
- MIRIX-2.0: Multi-Agent Memory System (2611.12068)

Source: arXiv full-text search sorted by announcement date ("agent memory", "memory poisoning agent",
"long-term memory LLM agents", "agent memory privacy leakage", "memory LLM agent efficient retrieval compression",
"agent memory forgetting consolidation", "agent context compression long-horizon memory", "persistent memory
injection LLM agent") plus a web search. Each candidate verified on its abstract page. Skipped as off-scope or
borderline: Correct Answers from Insufficient Histories (2611.11840; memory-evaluation methodology, not
security/efficiency), Agents of Chaos SoK (2611.10843; broad agentic-attack survey, not memory-specific), Peer Memory
Changes Who LLM Agents Consult (2611.09990; consultation behavior, no efficiency/security angle).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), third consecutive day (2026-11-09, 11-10, 11-11). Check credentials in
~/.config/agentic-paper-search/email.env.

---

## 2026-11-10

3 new papers (1 Security, 2 Optimization).

**Security**
- MemoryDojo: Benchmarking Poisoning Through LLM Agent Memory (2611.09721)

**Optimization**
- ENGRAM: From Agent Experience to Weights through Verified Consolidation (2611.09472)
- How Much Conversation History Does an AI Agent Need? (2611.09662)

Source: arXiv full-text search sorted by announcement date ("agent memory", "memory poisoning agent",
"long-term memory agent", "agent memory privacy leakage", "memory LLM agents retrieval compression") plus a web
search. Each candidate verified on its abstract page. Skipped as off-scope or borderline: Memory-Aware Multi-Agent
CRS (2611.08718; memory used for recommendation, not efficiency/security), Relic and Gumi (2611.08504; companion-agent
governance design with a two-participant pilot), Decision Context (2611.08644; correction-to-rule injection),
TwinHash (2611.09254; serving-level output/KV reuse, not agent memory), Encoding Memory in World Models (2611.09625;
model-based RL, not LLM agents).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH (SMTPServerDisconnected: Connection
unexpectedly closed), same failure as 2026-11-09. Check credentials in ~/.config/agentic-paper-search/email.env.

---

## 2026-11-09 [Conference scan]

No new conference papers found.

Venues checked:
- **IEEE S&P 2027**: the accepted-papers page (direct fetch OK) still has only an empty
  "Accepted Papers" heading and no cycle sections.
- **USENIX Security '27**: the conference page (read via the r.jina.ai proxy) links only to the
  Call for Papers and has no program or accepted-papers link. A guessed
  `.../usenixsecurity27/fall-accepted-papers` URL returned 404.
- A web search found no agent-memory papers claiming acceptance at either 2027 venue.
- **USENIX Security '26 / IEEE S&P 2026**: both programs are final and earlier scans covered them fully,
  so they were not re-read.

Both venues were reachable, and no venue was skipped because a fetch failed.

---

## 2026-11-09

2 new papers (0 Security, 2 Optimization).

**Optimization**
- MEMOIR: A Training-Free Memory Lifecycle for Long-Horizon LLM Agents (2611.07631)
- FSFM: A Biologically-Inspired Framework for Selective Forgetting of Agent Memory (2604.20300; older paper, previously missed)

Source: Monday listing not yet announced at scan time (/new pages still show 2026-11-06); used arXiv full-text
search sorted by announcement date ("agent memory", "memory poisoning agent") plus a web search. Each candidate
verified on its abstract page. Skipped as off-scope or borderline: Meta^2 (2611.05139; harness evolution, memory
tangential), PARC (2611.02601; on-device pruning with partial KV context reuse), Drift No More (2611.04315;
hidden-state steering), CogniLife (2611.04483; marketplace knowledge distillation, memory unevaluated),
PACE (2610.01349; tool capability enforcement, not memory).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH
(SMTPServerDisconnected: Connection unexpectedly closed), fifth consecutive day (since 2026-11-05).

---

## 2026-11-08

1 new paper (0 Security, 1 Optimization).

**Optimization**
- StreamMemBench: Streaming Evaluation of Agent Memory for Future-Oriented Assistance (2606.14571; v3 revised 2026-11-05)

Source: weekend, no new arXiv announcement; re-scanned the remaining (previously truncated) portions of the
2026-11-06 /new listings (cs.AI, cs.CL, cs.CR, cs.MA) plus a web search; arXiv API returned 429. Each candidate
verified on its abstract page. Skipped as off-scope or borderline: MCPHallu (2611.07689; MCP hallucination
benchmark, memory only one subtype), Recursive Self-Improvement for Role-Playing Dialogue (2611.07469; persona
quality), Cultural Adaptation within Repeated Social Interactions (2611.08334; memory secondary), EvoDesign
(2604.09568; diagram generation), How Do AI Agents Waste Your Money? (2611.07238; token waste, not memory).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH
(SMTPServerDisconnected: Connection unexpectedly closed), fourth consecutive day (since 2026-11-05).

---

## 2026-11-07

8 new papers (2 Security, 6 Optimization).

**Security**
- The Memory Trap: Language Agents Overgeneralize from Benign Interactions (2611.07554)
- Decision Models as Retrieval Gates Against Injection and Pollution (2611.08325)

**Optimization**
- Enhancing Local and Global Structure in Compressed AI Agent Memory (2611.08341)
- Persistent Retrieval for Conversational Agents: A Study of Retrieval Efficiency (2611.07899)
- MedGraph: Maintaining Patient State with Graph Memory for Long-Term Medical Dialogue (2611.08433)
- QRAE: Query-Relevant Attention Entropy for Context Compression in DeepSearch Agents (2611.07976)
- CORE: Coarse-to-Fine Search with Context Management for Deep Research (2611.07859)
- Axis-LoRA: Probing and Adapting Embedding Models for Personal-Memory Retrieval (2611.07820)

Source: 2026-11-06 /new listings (cs.AI, cs.CL, cs.CR, cs.MA, cs.LG; partially truncated) with each candidate
verified on its abstract page; arXiv API returned 503/429. Skipped as off-scope or borderline: PersonaAgent
(2611.08094; payment fraud classifier, not LLM agent), Evolver (2611.07595; skill reuse, not memory-focused),
Signed but Not Safe (2611.07483; transient handoff integrity, no memory), ZeroRAG (2611.07928; decentralized RAG
routing), Octopus (2611.06956) and LowRAM (2611.07025) (KV-cache sharing/compression).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH
(SMTPServerDisconnected: Connection unexpectedly closed), third consecutive day (also 2026-11-05, 2026-11-06).

---

## 2026-11-06

10 new papers (2 Security, 8 Optimization).

**Security**
- Signed but Steerable: Measuring and Closing the Text-Vector Integrity Gap in Offline Retrieval-Augmented Generation (2611.06498)
- When Do Summaries Become Instructions? Unsupported Policy in LLM Agents' Self-Written Handoff Summaries (2611.06545)

**Optimization**
- Route to Remember: Adaptive Memory Selection for LLM Agents (2611.05636)
- FlyHash for LLM Agent Memory: An Empirical Validation and a New Application (2611.05791)
- Towards Robust Long-Lived Agents: Benchmarking Experience Lifecycles in Evolving Environments (2611.05450)
- Reglos: A Self-Evolving Personal Memory Agent with Recursive Self-Improvement (2611.06049)
- SUMONE: A Simple and Efficient Summarizer for Plug-and-Play Agent Memory (2611.06445)
- Tools Need Not Speak in Text: Latent Context Compression for Agents (2611.06500)
- SpecCompact: Accelerating LLM Agent Context Compaction with Slot-Parallel Semantic Speculative Verification (2611.06876)
- Twists and Turns: A Graph-Based Benchmark and Framework for Long-Term Memory in Exploration Tasks (2611.06414)

Source: 2026-11-05 /new listings (cs.AI, cs.CL, cs.CR, cs.MA, cs.LG; partially truncated) plus arXiv abstract
search. Skipped as off-scope or borderline: Prospective Memory for Proactive LLM Agents (2611.05731; proactivity,
no security/efficiency focus), Robocasa-Mem (2611.06475; robot manipulation), Shared Organizational Cortex
(2611.05753; knowledge architecture position), Context compression vs. refusal alignment (2611.06380; not agent
memory), EchoKV (2611.05903) and KVGuard (2611.06138) (KV-cache serving), Signed, Sealed, Leaked (2611.06585; MCP
tool exfiltration, not memory).

Note: summary email NOT sent; scripts/send_email.py failed at SMTP AUTH
(SMTPServerDisconnected: Connection unexpectedly closed), same failure as 2026-11-05.

---

## 2026-11-05

9 new papers (2 Security, 7 Optimization).

**Security**
- Reliability Stress Testing of RAG Retrieval under Query-Relevant Corpus Poisoning (2611.04264)
- IAMRAGBENCH: Benchmarking Authorization Expansions in LLM-Generated AWS IAM Policies under RAG Poisoning (2611.03431)

**Optimization**
- Scalaris: A Scalable Enterprise Memory Architecture for Conversational AI Assistants (2611.02612)
- Chain on Demand: Deferred Evidence Organization for Long-Term Conversational Memory (2611.02480)
- EvoMemState: Evolving Memory State for Personal Agents (2611.03743)
- What Is This Memory Useful For? Measuring Task-Conditioned Utility in Long-Term Agent Memory (2611.03930)
- WASP-Mem: Let Agent Organize Procedural Memory. Human Spend Effort on Diagnosis (2611.04003)
- Why Pay for Long Reasoning When Rewrite Do Trick? Causal Effects of Reasoning History Compaction on Future Generation and Agent Cost (2611.03852)
- MDSKILL: Learning to Internalize Skill Memory through Multi-View Distillation for Efficient Dynamic Agent Self-Evolution (2611.05313)

Source: 2026-11-04 /new listings (cs.AI, cs.CL, cs.CR, cs.MA, cs.LG; partially truncated) plus arXiv abstract
search. Skipped as off-scope or borderline: Voluntary Servitude (2611.04393; agent manipulation, retrieval only a
test vector), The Web Doesn't Sit Still (2611.03754; search-agent injection, not memory), GroupAssistBench
(2611.04867) (evaluation without security/optimization focus), MemRole (2611.01778; role-play reasoning),
EvoGroup (2611.03868; harness self-evolution), ResMem (2611.00450; RAG-to-parametric distillation, not agentic),
Speech-LLM history interference (2611.05124).

Note: summary email NOT sent; scripts/send_email.py failed twice at SMTP AUTH
(SMTPServerDisconnected: Connection unexpectedly closed).

---

## 2026-11-04

10 new papers (1 Security, 9 Optimization).

**Security**
- MemHarmBench: Evaluating Cross-Session Prompt Injection in Memory-Persistent AI Agents (2611.01700)

**Optimization**
- A State Change Is Local, Its Consequences Are Not: Dependency-Aware State Revision for Long-Term Agent Memory (2611.02912)
- Agent Memory as Rate-Limited Filtering: Explicit State Outlasts Long Context Beyond a Reader-Dependent Horizon (2611.02361)
- Top-k Retrieval Leaves Memory Value Undetermined (2611.03289)
- Who Schedules Agent Memory? A Sidecar Approach to Long-Horizon Tasks (2611.00779)
- Memorix: Managing Memory Selections for AI Agents (2611.00060; submitted 2026-10-13, announced 2026-11-03)
- MEMENTO: Learning Context Management for Long Context Processing Agents (2611.00244)
- Evolving Memory, Learning to Meta-Control: Test-Time Adaptation for Experience-augmented LLM Agents (2611.01747)
- KITE: Retrieval as a Decision Procedure for Long-Term Conversational Memory (2610.41521)
- Do agents need to sleep? (2611.02216)

Source: 2026-11-03 /new listings (cs.AI, cs.CL, cs.CR, cs.MA, partial cs.LG) plus arXiv abstract search
(arXiv API returned HTTP 429). Skipped as off-scope or borderline: StateFence (2611.02605; task-state
protection, memory only a named injection vector), TenonAgent (2611.00051; host RAM, not agent memory),
MemUse (2611.01718) and MemU-Bench (2611.00191) (evaluation without security/optimization focus),
TrackMem (2611.02001; domain-specific belief tracking), KV-cache serving papers (2611.00391, 2611.02543).

---

## 2026-11-03

8 new papers (3 Security, 5 Optimization).

**Security**
- Accept Changes, Reject Attacks: Robust Memory Management for LLM Agents (2610.41056)
- Prevented is Not Protected: What Attack Success Rate Hides about RAG (2610.40742)
- Language Models Show Conformity Bias in RAG: When the Majority Endorses a Poisoned Claim (2610.41012)

**Optimization**
- In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents (2610.41291)
- KEEPER: Learning Control-Sufficient Textual Memory for Long-Horizon LLM Agents (2610.41482)
- Context as Infrastructure: Knowledge Compilation for Retrieval in Agentic Systems with Harnesses (2610.41172)
- M*: Every Task Deserves Its Own Memory Harness (2604.11811; v1 2026-04-10, revised 2026-10-30)
- MEMIG: Self-evolving Memory Construction for Antibody Optimization (2610.41245)

Source: 2026-11-02 /new listings for cs.AI, cs.CL, cs.CR, cs.MA, and the first portion of cs.LG, plus web search.
Skipped as off-scope or borderline: embodied-memory survey not specific to LLM agents (2610.41688),
RL knowledge-graph memory without LLMs (2607.18368), RoboArchitect (memory secondary), EvoMemBench
and P-ContextBench (benchmarks without a security/optimization focus).

---

## 2026-11-02 [Conference scan]

No new conference papers found.

Venues checked:
- **IEEE S&P 2027**: the accepted-papers page (direct fetch OK) still has only an empty
  "Accepted Papers" heading and no cycle sections.
- **USENIX Security '27**: the conference page (read via the r.jina.ai proxy) links only to the
  Call for Papers and has no program or accepted-papers link. A guessed
  `.../usenixsecurity27/fall-accepted-papers` URL returned 404.
- A web search found no agent-memory papers claiming acceptance at either 2027 venue.
- **USENIX Security '26 / IEEE S&P 2026**: both programs are final and earlier scans covered them fully,
  so they were not re-read.

Both venues were reachable, and no venue was skipped because a fetch failed.

---

## 2026-11-02

6 new papers (2 Security, 4 Optimization).

**Security**
- Judging Before Propagation: Task-Graph Contextual Integrity for Multi-Agent Privacy (2610.39532)
- Appreciation Teaches Unauthorized Execution: Self-Evolution Degrades the Robustness of Personal Agents to Indirect Prompt Injection (2610.39122)

**Optimization**
- Routed Continual Learning (2610.38796)
- HEDGE: Gated Hypergraph Memory for Scalable Multi-Agent Debate (2610.38902)
- Don't Lose the Thread: Empowering Long-Horizon LLM Agents with Cognitive Resource Self-Allocation (2610.40350)
- The Price of Scale in Proactive Memory Recall (2610.34507; v1 2026-10-25, revised 2026-10-29)

Source: full 2026-10-30 /new listings for cs.AI, cs.CR, cs.MA, and the remainder of cs.CL (completing the previous
run's partial coverage), plus web search. arXiv API returned HTTP 429 again; the Monday listing was not yet published.
All entries verified against their abstract pages.
Skipped as off-topic or memory only peripheral: 2610.37738 (jailbreak via skill Markdown loaded as system prompt, not
memory), 2610.39781 (social re-entry evaluation, memory one factor), 2610.39180 (embodied experience transfer, no LLM
framing in abstract), 2610.37779 (latent KV-state communication, not long-term memory), 2610.39840 (continual learning
knowledge poisoning in model weights), 2608.25489 (parametric KG memory, not agents), 2603.07670 and 2604.01707
(general memory surveys, older).
The summary email failed again: the SMTP server closed the connection during AUTH, the fourteenth run in a row since
2026-10-19. Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-11-01

5 new papers (0 Security, 5 Optimization).

**Optimization**
- CALM: Conflict-Aware Lifecycle Memory Governance for Long-Horizon Language Agents (2610.38573)
- Long-Term Agent Memory through Complementary Curation and Consolidation (2610.39790)
- MUSE: Multi-Level Memory with Selective Runtime Injection for Scientific Coding Agents (2610.38332)
- What Should a Navigator Remember? Spatiotemporal Memory for Zero-Shot Vision-Language Navigation (2610.38318)
- SimpleMem: Efficient Lifelong Memory for LLM Agents (2601.02553; older, found via web search and not previously tracked)

Source: arXiv API search sorted by submission date (newest entries 2026-10-29; a second query returned HTTP 429),
the full 2026-10-30 cs.AI /new listing and cs.CR /new listing, the first part of cs.CL /new, plus web search. No
new listings since Friday (weekend). All entries verified against their abstract pages.
Skipped as off-topic or memory only peripheral: 2610.40545 (value-indexed memory tested on MiniGrid RL, not LLM
agents), 2610.40482 (financial memory graph, no LLM agent framing), 2610.38744 (embodied planner with minor memory
module), 2610.37826 (multi-hop RAG QA-answer cache), 2610.39714 (molecular discovery agent, memory peripheral),
2610.38869 (multi-agent belief-update auditing), 2610.38126 (on-device/cloud context leakage, no persistent memory),
2609.18526 (consumer LLM serving confidentiality, not agents), 2610.39812 (video world model memory), 2610.38577
(continual learning for image classification).
The summary email failed again: the SMTP server closed the connection during AUTH, the thirteenth run in a row since
2026-10-19. Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-31

7 new papers (3 Security, 4 Optimization).

**Security**
- Is it my preference? Role Grounding Attack against Agent's Memory via Social Interaction (2610.38209)
- Security Impact of Coding Agent's Memory Files (2610.38521)
- Sticky Collusion: Persistence of LLM Agent Collusion after Incentive Removal and Partner Replacement (2610.39660)

**Optimization**
- MemSteer: Turning User Histories into Supervision for Agent Memory Optimization (2610.39276)
- SkillMem: Compact External Skill Memory for Latent Multi-Agent Reasoning (2610.37935)
- Let Them Sleep: Recursive Self-Pruning Memory for Long-Horizon LLM Agents (2610.25561)
- PACE-Mem: Prefix-Aware Complementary Evidence for Multimodal Agents (2610.24378)

Source: arXiv API search sorted by submission date, plus the 2026-10-30 cs.AI/cs.CR/cs.CL /new listings (each only
partially read because of page size). All entries verified against their abstract pages.
Skipped as off-topic or memory only peripheral: 2610.39781 (agent re-entry into dormant threads, evaluation of
behavior), 2610.39122 (self-evolving agents vs. indirect prompt injection; no persistent memory described),
2610.37738 (jailbreaks via skill Markdown files framed as config, not memory), 2610.39532 (multi-agent privacy
information flow; memory only motivating), 2610.38210 (generic LLM KV compression, not agents), 2610.34251 (robot VLA
memory). A second filtered arXiv API query returned HTTP 429 and was not completed.
The summary email failed again: the SMTP server closed the connection during AUTH, the twelfth run in a row since
2026-10-19. Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-30

1 new paper (1 Security, 0 Optimization).

**Security**
- When Compression Becomes an Attack Surface: Black-Box Attacks on Prompt-Compressed LLM Agents (2510.22963)

Source: arXiv's newest announcement is still 2026-10-28, and every on-topic paper in it was already recorded, so this run
found nothing newer than 2610.37624. The one addition is an older paper (v1 2025-10, v4 2026-06) that a web search surfaced;
it was verified against its abstract page. Searches for "agent memory", "memory poisoning", "retrieval-augmented generation
attack", and "long-term memory conversational", plus the cs.AI/cs.CR/cs.CL /new listings, turned up no other unrecorded
on-topic papers. Several further arXiv searches (context compression, memory privacy, memory extraction, context
management) returned HTTP 429 and were not completed.
Skipped as general surveys without a security/optimization focus: 2512.13564, 2603.07670, 2602.05665, 2602.06052.
The summary email failed again: the SMTP server closed the connection during AUTH, the eleventh run in a row since
2026-10-19. Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-29

12 new papers (3 Security, 9 Optimization).

**Security**
- The Envelope Layer: An Underestimated Surface of LLM Agent Defense (2610.37415)
- From Voiceprints to User Entities: Online Speaker-Memory Construction for Multi-User Spoken Agents (2610.36713)
- Factual Yet One-Sided: Stance Poisoning and Evidence Balancing in Retrieval-Augmented Generation (2610.34294)

**Optimization**
- Rare, Relevant, and Still Wrong: How Memory Fails LLM Group Decisions (2610.37624)
- ETAMem: Decoupling and Aligning Heterogeneous Memory for Long-Term Conversational Agents (2610.37443)
- Spine: Compiling Subtask Trees into Structured Context for Long-Horizon Coding Agents (2610.37224)
- Proactive Memory for Event-Driven LLM Agents (2610.36967)
- TrawMem: Reframing Agent Memory as Task-Oriented Role-Adaptive Workspaces (2610.36918)
- Remembering Is Not Enough: Refining Memories and Learning When to Use Them in Multi-Agent Systems (2610.36652)
- When Retrieval Is Not Enough: Obsolete Facts in Agent Memory (2610.36308)
- Stratum: Repository Memory for Coding Agents Beyond the Context Window (2610.36153)
- EMMA: Structured Episodic Memory for Multi-Agent Workflow Synthesis (2610.35966)

Source: arXiv abstract searches sorted by announcement date for "agent memory", "long-term memory LLM", "memory injection
agent", "retrieval-augmented generation attack", "context compression agent", and "memory privacy LLM agent". Each candidate
was verified against its abstract page. "memory poisoning" and "RAG poisoning" searches timed out, but the RAG-attack search
covered the same recent poisoning papers.
Skipped as peripheral: 2610.37203 (legged-robot spatial memory); 2610.36355 (WAKMan, KV-cache serving manager);
2610.36264 (agent inbox coordination); 2610.36826 (rubric/harness co-evolution); 2610.36544 (restart monitors).
The summary email failed again: the SMTP server closed the connection during AUTH, the tenth run in a row since 2026-10-19.
Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-28

20 new papers (4 Security, 16 Optimization).

**Security**
- Logic Hijacking of RAG: Single-Document Poisoning via Local Optimization (2610.34829)
- GuardRAG: A Post-Retrieval Defense against Poisoning Attacks in Retrieval-Augmented Generation (2610.35071)
- Ranking Is Not Deciding: Benchmark Shortcuts and Operating-Point Collapse in Query-Time RAG Poisoning Defenses (2610.33849)
- False Belief Dissemination, Persistence and Mitigation in Multi-Agent Social Networks Through the Lens of the Mandela Effect (2610.33026)

**Optimization**
- The Hidden Costs of Forgetting: A Study of Trajectory Deletion in Software Engineering Agents (2610.35496)
- MarkovSim: an LLM Agent Harness with Bounded Context for Long-Horizon Computational Simulation (2610.35349)
- Learning to Remember: Advances in Memory Mechanisms for Large Language Models (2610.35089)
- Adaptive Memory Index Evolution for Agents (2610.34977)
- BehaviorMem: Building and Evaluating User Memory from Real-World E-Commerce Behavior Streams (2610.34790)
- The Right Fact, the Wrong Decision: SciValidityBench for Scientific Agent Memory (2610.34767)
- Agent Memory as Recommendation: Recommender-System Design for Long-Term Memory of LLM Agents (2610.34673)
- Memory Tax: Dissecting the Net Value of Agent Memory (2610.34073)
- CoEvolve: Counterfactual-Guided Co-Evolution of Memory and Collaboration in Multi-Agent Systems (2610.33539)
- ConMem: Counterfactual Multi-Scenario Probing for Resolving LLM Memory Misalignment (2610.33432)
- FlexA-Mem: Budget-Adaptive Agentic Memory for LLM Agents (2610.33274)
- Navigating Epistemic Parity in LLM Agents: A Benchmark for Cross-Source Conflict Resolution Between Memory and Procedural Skills (2610.33128)
- Parametric Session States Recover Retrieval Intent without Replaying History (2610.33047)
- Lessons from Luck: Do LLM-Written Lessons Carry Chance into an Agent's Next Decision? (2610.33029)
- Intuition with Evidence: Adaptive Dual Memory for Multimodal Agents (2610.33019)
- SLICE-Mem: Salience-Gated Lightweight Information Curation for Efficient LLM Agent Memory (2610.33015)

Source: the Tuesday 27 October cs.AI/cs.CL/cs.CR listings (first portion of each page only; pages were truncated), plus arXiv
abstract searches for "agent memory", "memory poisoning", "long-term memory LLM", and "context compression agents" sorted by
announcement date. A "memory privacy agents" search hit HTTP 429, so privacy coverage may be partial.
Skipped as peripheral: 2610.35066 (MemVLN), 2610.33487 (ReSight) and 2610.33158 (GEMS), all embodied/spatial memory without a
clear LLM-agent framing; 2610.34724 (HaMo) and 2610.34043 (KEEL), experience/skill learning rather than memory systems;
2610.34500 (CaliMem, data-curation agent); 2610.34967 (Rivet, repository context packing); 2610.35451 (OpenClaw security
study, memory mentioned only in passing); 2610.33020 (latent-state sharing between model copies); 2610.33006 (general
context compression, not agents).
The summary email failed again: the SMTP server closed the connection during AUTH, the ninth run in a row since 2026-10-19.
Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-27

11 new papers (0 Security, 11 Optimization).

**Optimization**
- ActionRAG: Evidence-Refining Graph Diffusion for Long-Term Memory in LLM Agents (2610.32752)
- Agentic Memory Management Is the Next Frontier of Information Retrieval (2610.32464)
- 4DMemory: Benchmarking Long-Horizon Spatiotemporal Memory with Harness-Augmented Agents (2610.32332)
- Lifelong Context Adaptation through Bidirectional Memory-Skill Learning (2610.32295)
- SPECMEM: Accelerating Agentic Tool Calling via Live Memory Management (2610.31840)
- Can Test-Time Memory Evolution Outperform Test-Time Training for Scientific Discovery? (2610.32046)
- Compact-Bench: Measuring What Context Compaction Costs Long-Horizon Coding Agents (2610.31710)
- Benchmarks Are Surprisingly Compaction-Friendly (2610.31778)
- AlphaMemo: Structured Search-Process Memory for Self-Evolving Alpha Mining Agents (2606.20625, v2 revised 2026-10-22)
- Contextual Memory Virtualisation: DAG-Based State Management and Structurally Lossless Trimming for LLM Agents (2602.22402, v2 revised 2026-10-22)
- PolyMemDB: A Polyglot Database System for AI Memory Management (2608.25577, v2 revised 2026-10-22)

Source: the Monday 26 October cs.AI/cs.CL/cs.CR listings, plus arXiv searches for "agent memory" and "memory poisoning"
sorted by announcement date. No new security papers found (the cs.CR listing had none on memory). A search for
"memory LLM agents" was refused by the fetch tool's content filter, so coverage is partial.
Skipped as peripheral: 2610.32002 (DraMaze, script generation), 2610.32851 (enterprise RAG knowledge layer, not agent
memory), 2609.05279 (notebook inheritance in LLM teams), 2610.32128 (retrieval evidence compression for ICL, not agents),
and 2610.21245 (RAG privacy-accounting survey, skipped before).
The summary email failed again: the SMTP server closed the connection during AUTH, the eighth run in a row since 2026-10-19.
Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-26 [Conference scan]

No new conference papers found.

Venues checked:
- **IEEE S&P 2027**: the accepted-papers page (direct fetch OK) still has only an empty
  "Accepted Papers" heading and no cycle sections.
- **USENIX Security '27**: the conference page (read via the r.jina.ai proxy) links only to the
  Call for Papers and has no program or accepted-papers link. A guessed
  `.../usenixsecurity27/fall-accepted-papers` URL returned 404.
- A web search found no agent-memory papers claiming acceptance at either 2027 venue.
- **USENIX Security '26 / IEEE S&P 2026**: both programs are final and earlier scans covered them fully,
  so they were not re-read.

Both venues were reachable, and no venue was skipped because a fetch failed.

---

## 2026-10-26

1 new paper (0 Security, 1 Optimization).

**Optimization**
- ProactEgoMem: Benchmarking Proactive Memory in Streaming Egocentric Video (2610.30089)

Source: arXiv search for "agent memory" sorted by announcement date (backfill from the 21-22 Oct submissions). Monday's
listing was not out yet at run time: cs.AI/new still showed Friday 23 October, so that batch should be picked up tomorrow.
The fetch tool's content filter refused the remaining search-result pages and follow-up searches, so coverage is partial.
Skipped as peripheral: 2610.31107 (active preference acquisition for web agents, not a memory system), 2610.30688 (PPG
heart-rate correction agent), 2610.31656 (METTA meta-RL test-time adaptation), and 2610.31169 (SARIA KV-cache serving).
The summary email failed again: the SMTP server closed the connection during AUTH, the seventh run in a row since 2026-10-19.
Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-25

13 new papers (3 Security, 10 Optimization).

**Security**
- Governance-State Corruption in Long-Term Memory for LLM Agents: A Cross-Model Stress Test (2610.30698)
- AfterDeleteBench: Auditing Post-Deletion Information Persistence in LLM Agents (2610.31366)
- Protection Is Not One Event: A Survey of RAG Protection Research by Measured Endpoint (2610.30193)

**Optimization**
- Why Bother Me Again? Benchmarking Personal Agent Memory for Interaction Preferences (2610.30485)
- Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought (2610.30755)
- The Value of Memory in Language Agents (2610.31303)
- Subgoal-aware Memory Graph for GUI Agent (2610.31307)
- Muffin - A Shared Memory Buffer for Asynchronous AI Agents (2610.31355)
- ColaBench: Evaluating Memory-Guided Knowledge Acquisition in Personal Agents (2610.30989)
- MemPlan: Memory-Conditioned PDDL Planning for Partially Observable Text Environments (2610.30379)
- Externalise the Memory: A Pre-Registered Study of Where an Embodied Agent's Experience Should Live (2610.30478)
- Memory-Aware Reward Modeling: Learning Human Preferences for LLM Memory Use (2610.31272)
- When Is a Memory Safe Enough to Act On? Action-Conditioned Verification for Long-Lived Agents (2610.31446)

Source: the Friday 23 October listings for cs.AI, cs.CL, cs.CR, cs.LG, and cs.MA, read in 100K-character chunks.
cs.AI new-submission entries 46-57 could not be read because the fetch tool's content filter refused that chunk; the
other categories' cross-lists cover part of that range. The arXiv API returned HTTP 429.
Skipped as off-topic or peripheral: 2610.30418 (Agent Mosaic, document aggregation leaks, not memory), 2610.30365
(data-void web-search poisoning), 2610.30867 (SYNAPSE pooled tool-use experience), 2610.31401 (HERD continual learning),
2610.31314 (state integrity in dialogue), 2610.30557 (multi-agent investing system), 2610.30790 (knowledge-model
co-evolution), 2609.22486 (SemDN web retrieval infrastructure, v2), replacements 2604.07487 (CLEAR), 2606.06473
(MLEvolve), and 2606.30296 (ManimAgent), plus KV-cache serving papers (2610.30206, 2610.30791, 2610.30951).
The summary email failed again: the SMTP server closed the connection during AUTH, the sixth run in a row since 2026-10-19.
Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-23

12 new papers (4 Security, 8 Optimization).

**Security**
- PerMIT: Securing Persistent Memory for LLM Agents via Machine-Checked Integrity Theorems and Scalable Community Trust (2610.28987)
- Combining Long-Term Memory and LLMs Comes at a High Cost: From Prompt Injection to Persistent Compromise (2610.28810)
- Compaction Laundering: Provenance Destruction in Context-Compacting Coding Agents (2610.29869)
- SIREN (Luring LLMs onto the Rocks): PAIR-Driven Preference Manipulation in Web-RAG Recommenders (2607.21951, v4 revised 2026-10-21)

**Optimization**
- SpatialBrain: Spatial Intelligence Growing from Experience (2610.29317)
- Memory-Centric Continual Learning for AI Agents (2610.29357)
- MOSAIC: An Omni-Modal Benchmark for Long-Term Memory and Cross-Modal Reasoning in Conversational Agents (2610.29249)
- Uni-Mem: Learning a Long-Horizon Agentic Memory Manager with Unified Online Policy Optimization (2610.29671)
- MemoryTax: The Bitter Lesson of Agent Memory (2610.29823)
- Remembering Through Change: Provenance-Preserving Hypergraph Memory for Multimodal Agents (2610.29995)
- PreCoMem: Predictive Cognitive Memory for Self-Evolving Long-Term Dialogue Agents (2610.29467)
- DiaLong: Benchmarking Reminiscence in Long-Context Dialogues (2610.25463, v2 revised 2026-10-20)

Source: the Thursday 22 October listings for cs.AI, cs.CL, cs.CR, cs.LG, and cs.MA, read in 100K-character chunks.
The last 44 cs.LG replacement entries (items 336-379) could not be read because arXiv returned HTTP 429.
Skipped as off-topic or peripheral: 2610.28945 (MPPI world-model agent; experience memory is secondary), 2610.28706
(SpecEvo), 2610.28914 (D-Skill), 2610.29303 (ExpEvolve idea factors), 2610.29326 (per-turn policy filter),
2610.29223 (concept unlearning in RAG), 2605.13481 (PersonalAI 2.0, KG-RAG QA, v4), 2610.20926 (SkillNEO), 2610.30072
(chart-experience distillation), 2607.00272 (ASPIRE robot skill library), 2610.28637 (KV retention in LLM serving),
2610.22714 (First Passage Attention), 2604.24920 (SUDP secret delegation).
The summary email failed again: the SMTP server closed the connection during AUTH, the fifth day in a row (2026-10-19 to 2026-10-23).
Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-22

22 new papers (6 Security, 16 Optimization).

**Security**
- ClawMMU: Protection-Coherent Virtual Memory for Stateful LLM Agents (2610.28093)
- Disclosure Begets Disclosure: A Self-Reinforcing Privacy Loop in LLM Agents with Persistent Memory (2610.28315)
- After the Attacker Leaves: Benchmarking Carryover Attacks on LLM Agents (2610.28425)
- AutoRedClaw: Automated Red-Teaming for Claw-Style Agents (2610.27244)
- Context-Aware Prompt Injection Detection via Small Language Models in RAG Pipelines: nokast-secureRAG (2610.28364)
- Right Facts, Wrong Rule: Scope-Transfer Poisoning of Retrieval-Augmented Generation (2609.35155, v2 revised 2026-10-19)

**Optimization**
- SPEM: Structure-Aware Procedural Memory for Efficient Skill Use in LLM Agents (2610.26995)
- Magnolia: A Persistent-Memory Agent Framework for Computational Chemistry (2610.27230)
- M-Plan: Comprehensive Planning For LLM Agents with Memory Arrangement (2610.27032)
- REM: What to Store, When to Recall, What to Forget in Experience Memory for Coding Agents (2610.27377)
- ProMemAgent: Long-Horizon Proactive Assistance with Context-Aware Prospective Memory from Sensory Perceptions (2610.27400)
- More Memory, Worse Agents: Error Reproduction and Anti-Persistence in LLM Agents (2610.27406)
- MemDev-Bench: Does Memory Help Code Agents? Benchmarking Memory Systems over Real Repository Histories (2610.27524)
- DuplexLedger: Benchmarking Transactional Memory in Full-Duplex Speech Agents (2610.27581)
- When Does Experience Memory Help Closed-Loop LLM Driving Agents? (2610.27714)
- Evaluating Context Compaction on the Questions That Come Later (2610.27301)
- LAMB: Latent Multi-Hypothesis Beliefs for Long-Horizon Large Language Agents (2610.26955)
- Memory as Code: Declarative Retrieval over Codified Long-Term Memory (2610.27700)
- Cache Engineering for Agents (2610.28577)
- Industrial ReMEmbR: Scaling Spatiotemporal Memory to Robot Fleets (2610.28624)
- What Survives When Activation Steering Is Used as Memory (2610.14958, v2 revised 2026-10-19)
- MemT-1.0: Towards Memory-Native Evolution (2610.26825, v2 revised 2026-10-20)

Source: the Wednesday 21 October listings for cs.AI, cs.CL, cs.CR, cs.LG, and cs.MA, each read in 100K-character chunks.
The arXiv API returned HTTP 429. Skipped as off-topic or peripheral: 2604.05480 (vector-database black-hole
poisoning, not specific to RAG or agents), 2610.26935 (sabotage under intervention history, an AI-control study),
2610.26938 (GRaSP, geo-distributed RAG latency), 2610.27495 (experience-bank distillation for training), 2610.27035
(TEAL tool evolution), 2610.28291 (VisualEvolve skill library), 2610.27347 (legal compliance agent), 2610.27682
(clinical temporal retrieval), 2610.27438 (MLIPS sparse attention), 2610.28223 (long-context local inference).
The summary email failed again: the SMTP server closed the connection during AUTH, the fourth day in a row (2026-10-19 to 2026-10-22).
Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-21

25 new papers (7 Security, 18 Optimization).

**Security**
- Whose Credential Is It? How Owner Attribution in Agent Memory Shapes Cross-User Account Misuse (2610.25707)
- Can Agents Keep Secrets They Were Never Told? Benchmarking Latent Privacy Risks Across Sessions with MemJoin (2610.24359)
- Memory, Know Your PLACE: Governing Lifecycle State and Query-Time Eligibility in Persistent-Memory Agents (2610.25179)
- RAGLeak: Supply-Chain Privacy Backdoors in Retrieval-Augmented Generation (2610.25937)
- Consistency Is the Attack Surface: Detecting Coordinated Retrieval Poisoning with Embedding Geometry (2610.24834)
- CoSec: Benchmarking Agent Security in Communities (2609.34790, v3 revised 2026-10-19)
- Memory-Induced Tool-Drift in LLM Agents (2605.24941, v2 revised 2026-10-17)

**Optimization**
- BetaMem: Learning to Remember a Changing World for Embodied Agents (2610.26554)
- Remembering Has a Price: Learning Memory Worth under Resource Constraints (2610.26453)
- MemDerive: A Diagnostic Benchmark for Agent Memory over Evolving Data (2610.25373)
- MemBubble: Benchmarking How Agent Memory Shapes LLM Response Diversity (2610.25127)
- Memory as Belief: Bayesian Evolution of Memory for Self-Evolving LLM Agents (2610.25119)
- HABIT-Bench: Evaluating Habit Induction from Longitudinal Weak Evidence in Agent Memory (2610.24520)
- MemPrice: Online Memory Allocation via Adaptive Pricing for Long-Horizon Agents (2610.24955)
- Memories That Outlive Their Reasons: Dependency-Tethered Memory for Tool-Using LLM Agents (2610.25123)
- Do Conversational Agents Need Explicit Memory? A Controlled Comparison with Raw-History Retrieval (2610.24671)
- Bud ContextCompact 2.0: Context Compaction for Agent Success and Accuracy with Small Language Models and Constrained Context Windows (2610.25516)
- Editing as Language: Teaching LLM Agents a Grammar for Native Context Editing (2610.25550)
- Are Self-Evolving Agents Continual Learners? (2610.25858)
- Procedural Memory for Language Agents: A Neurosymbolic Perspective on Explicit Goal Structure (2610.25996)
- Hippo: Training-Free Agent Self-Evolution via Hippocampal Replay (2610.24453)
- CoMem: Learning to Anticipate Failures from Retrieved Experience (2610.25790)
- ReTTT: Reflection-Driven Test-Time Training via Experience-Based Parametric Memory (2610.23942)
- LVMH: A Meta-Optimization Harness for Long-Video Agent Memory (2610.23904)
- Latent Multimodal Memory Reasoning (2610.23890)

Source: the Tuesday 20 October listings (cs.AI, cs.CR, cs.CL, cs.MA /new, read in 100K-character chunks) plus one arXiv
API keyword query. Further API queries hit HTTP 429. The cs.LG listing and the tail of cs.CL (past about 300K characters) were not read,
so coverage may be incomplete. Skipped as off-topic or peripheral: 2610.25372 (SEAL, tool poisoning that persists
through planning context, not memory), 2610.24187 (RCMEM, external memory for small math reasoners), 2610.26503
(ScopeMem, latent prefixes for GUI agents), 2610.23892 (EMMA, long-video understanding), 2610.26836 (tool-output
evidence substitution), 2610.24630 (Selm skill library), 2610.24944 (Epi research agent), 2610.25970 (GLOBE
early-exit CoT), 2610.23939 (PeekKV serving), 2605.11442 (Mobius injection).
The summary email failed again: the SMTP server closed the connection during AUTH, the third day in a row (2026-10-19 to 2026-10-21).
Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-20

15 new papers (3 Security, 12 Optimization).

**Security**
- SAFE-Mem: Secure Agentic Memory with Fine-Grained Authority and Governance-Aware Retrieval (2610.22959)
- GRAD: Graph-Structured Antibody Defense for LLM Agents (2610.22828)
- Stealthy Poisoning Attacks via Reused KV Cache of Reasoning (2610.22873)

**Optimization**
- Learning Personalized Memory Gating from Delayed One-Sided Feedback (2610.23812)
- GLOBE: Evolving Structured Agentic Memory for E-commerce Product Optimization in Generative Search (2610.23709)
- RL-Guided Temporal Localization for Dual-Channel Retrieval in Long-Horizon Agent Memory (2610.23598)
- From Memory Hits to Answerable Evidence: Query-Conditioned Memory Compilation for Long-Term Agent Memory (2610.23313)
- Beyond Marginal Influence: Interaction-Aware Memory Selection for LLM Agents (2610.23266)
- Multimodal Filesystem Memory For Long-Horizon Embodied Agents (2610.22686)
- From Relevant Memories to Sufficient Evidence: Rethinking Memory Utilization in LLM Agents (2610.22668)
- When to Forget: Risk-Controlled Context Adaptation for Long-Horizon Agents (2610.22897)
- Darwin-Claw: Environment-Adaptive Experience Consolidation for Recursively Self-Evolving Agents (2610.23574)
- ECHOES: Seeing Beyond the Current Image via Recursive History Compression and Privileged On-Policy Distillation (2610.22408)
- ProPerAgent: Toward Memory-Driven Proactive Assistance (2610.22671)
- MARS: Memory-Aware Routing for Session-Level LLM Assistants (2610.23583)

Source: the Monday 19 October listing (cs.AI/cs.CL/cs.CR/cs.LG /new) plus an arXiv API keyword search.
The /new pages were too long to read in full and a second API query hit HTTP 429, so coverage may be
incomplete. Skipped as off-topic or peripheral: 2610.23787 (DLite, speculative decoding), 2610.23372 (IMEP,
VLA robot memory evaluation), 2610.22672 (GUI navigation map), 2610.22984 (self-evolving failure repair),
2610.23311 (SRCoT, edge RAG pipeline), 2610.22381 (continual fine-tuning relearning), 2610.09027 (VLM KV-cache
visual attack, not agent memory).
The summary email failed again: the SMTP server closed the connection during AUTH, the same failure as 2026-10-19.
Check the app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-19 [Conference scan]

No new conference papers found.

Venues checked:
- **IEEE S&P 2027**: the accepted-papers page (direct fetch OK) still has only an empty
  heading and no cycle sections, more than five weeks after the 2026-09-11 Cycle 1
  notifications. A web search turned up no agent-memory papers claiming S&P 2027 acceptance.
- **USENIX Security '27**: the conference page (read via the r.jina.ai proxy) has no
  accepted-papers link or program. Only the Cycle 2 deadlines are posted (registration
  2027-01-19, submission 2027-01-26). A guessed `.../usenixsecurity27/fall-accepted-papers`
  URL returned 404.
- **USENIX Security '26 / IEEE S&P 2026**: both programs are final and were fully covered by
  earlier scans, so they were not re-read.

Both venues were reachable, and no venue was skipped because a fetch failed.

---

## 2026-10-19

1 new paper (0 Security, 1 Optimization).

**Optimization**
- Suggested Is Not Superseded: A Pre-Registered Evaluation of a System-One Model as a Memory-Retirement Gate (2610.15710)

arXiv's Monday listing was not out yet; the latest /new page was still Friday 16 October. The arXiv API
keyword search surfaced 2610.15710 (submitted 2026-10-11), which earlier runs missed, so this run added it.
Skipped as off-topic or peripheral: 2610.21126 (RoPERelay, sparse KV-cache positional geometry for general
LLM inference), 2610.21804 (Co2In, image incremental learning), 2610.17926 (CineMem, video generation),
2610.14406 (IMPRINT, robot policy memory), 2610.07907 (Continuous Memory Machines, recurrent architecture),
2610.11561 (Workerville, organizational agent-safety benchmark).
The summary email failed: the SMTP server closed the connection during AUTH on both attempts. Check the
app password in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-18

No new papers found.

arXiv has not announced anything since the Friday 16 October listing, which the 2026-10-17 run already
processed. Weekend runs see no new listings. The arXiv API returned HTTP 429 again, so this run checked
the cs.AI and cs.CR /new pages and did web searches.
Skipped as peripheral: 2610.20902 (Neo4j exploit-chain reasoning graph for pentest agents).
Web searches turned up older on-topic papers that are not tracked: MEM1 (2506.15841), MemPO
(2603.00680) and SimpleMem (2601.02553). They are well outside the recency window, so they were not
added. Add them by hand if you want to backfill.

---

## 2026-10-17

16 new papers (3 Security, 13 Optimization).

**Security**
- MemCut: Every Secret Leaves a Trail in the Long-Term Memory of LLM Agents (2610.21405)
- Poisoning the Neighborhood: A Topology-Aware Topic-Level Attack on Large-Scale HNSW-based RAG Systems (2610.21464)
- Private Retrieval Augmented Generation via Random Projection (2610.22297)

**Optimization**
- MemComposer: Learning to Assemble Memories for LLM Agents via Reinforcement Learning (2610.21091)
- All-in-One Memory: Process-Rewarded Reinforcement Learning for Memory Agents (2610.21147)
- MemScope: Evolving Agent Memory Architectures through Localized Code Repair (2610.21170)
- Prune the Summary, Not the History: Source-Judged Compaction for Long-Horizon Agents (2610.20927)
- Same Context, Different Agents: A Behavioral Study of Semantic Layers, Orchestration and Compaction in Data Agents (2610.20959)
- From Long Context to Selective Memory:A Survey of Memory-Centric Compression for Large Language Models (2610.21165)
- Rethinking the Role of Tool Graph Memory in Multi-Turn Tool Use (2610.21571)
- Reliable Knowledge Acquisition for Continual Learning Agents (2610.21739)
- TEM: Temporal State Tracking Memory for Large Language Model Agents (2610.21900)
- Hy-Memory-30B-A3B: Attributed Reinforcement Learning for Long-Term Memory Writing (2610.22196)
- Beyond Downstream QA: Rethinking How We Evaluate Agent Memory (2610.22209)
- MetaShare: Failure-Aware Collective Self-Improvement for Open-Ended Agents (2610.21887)
- EvolvingBrain: An Adaptive Skill System for Multi-modal Agents Self-Evolution in Open Worlds (2610.20786)

Note: this run used the arXiv /new listing pages for Friday 16 October (the API returned HTTP 429).
Skipped as peripheral: 2610.20675 (AlphaDiana, agent evaluation harness), 2610.22174 (Mosaic,
multi-session RL), Memorilla (latent memory tokens for a frozen LLM, not agents; ID not verified),
2610.22273 (Librarian Agents, document workspace curation), 2610.21245 (RAG privacy-accounting
survey), 2610.22026 / 2610.22016 (multi-agent KV-cache sharing), 2610.21424 (SPRA paper
representation), 2610.21348 (FedSkillGit), 2610.22029 (EvoHeir/HeirCommit).

The summary email was not sent. SMTP login failed with `SMTPServerDisconnected: Connection
unexpectedly closed` (fifth day running); check the Gmail app password in
`~/.config/agentic-paper-search/email.env`.

---

## 2026-10-16

13 new papers (0 Security, 13 Optimization).

**Optimization**
- MemCode: Discrete Semantic Representations for Long-Term Agent Memory (2610.19472)
- Beyond Retrieval: Evidence Access and Event Aggregation in Agent Memory (2610.19474)
- Memorizing Who, Knowing How: Benchmarking Personal and Procedural Memory for Persistent Assistants (2610.20022)
- STRATA: Self-Maintaining Structured Experience Graphs for Self-Evolving Language Agents (2610.19386)
- EGCForest: Structured Agent Memory Organization for Enterprise Group Chats (2610.19836)
- MemDuet: Learning Dual-Process Memory for Long-Context Reasoning (2610.19928)
- Maximising Transparency in Context Compaction Improves Retention of Facts and Commitments for Lightweight Coding Agents (2610.20116)
- Seeing, Maintaining, and Learning: The Evolution of Multimodal Agent Memory (2610.19366)
- EvoWeave: Composing Reusable Agent Experience through Operation Level Graphs (2610.19381)
- XferAgent: Cross-Agent Experience Transfer for Self-Improving LLM Agents (2610.19581)
- New Model, Old Habits: Behavior Transfer under Model Swapping in Multi-Session LLM Agents (2610.19712)
- Scaling Discovery Requires Forgetting (2610.20563)
- HEM-Med: A Hierarchical Agentic Memory Framework for Safe Multi-Center Medication Recommendation (2610.20191)

Note: this run used the arXiv /new listing pages (search and API endpoints returned HTTP 429).
No on-topic Security papers appeared in today's cs.CR listing. Skipped as peripheral: 2610.20399
(Cortex, parametric memory), 2610.19210 (Titan-Llama, architectural neural memory), 2610.19373
(compressed-memory vectors for xRAG, not agents), 2610.19314 (PersEvalBench, evaluator benchmark),
2610.19843 (LAGO, agent library), 2610.19380 (personal skill learning), 2610.19158 (AgentCIScope,
cross-app privacy, not memory). Older papers that showed up only as revisions were not added.

The summary email was not sent. SMTP login failed with `SMTPServerDisconnected: Connection
unexpectedly closed` (fourth day running); check the Gmail app password in
`~/.config/agentic-paper-search/email.env`.

---

## 2026-10-15

15 new papers (7 Security, 8 Optimization).

**Security**
- MemForm: Benchmarking Memory Formation Poisoning in LLM Agents (2610.14431)
- Can Agents Forget When Asked? A Benchmark for Memory Unlearning in LLM Agents (2610.18052)
- Can Agents Truly Forget? Explore Machine Unlearning for LLM Agents (2610.17659)
- When Goals Leak Across Relationships: How Cached Goal Representations Shape Cross-Client Decisions (2610.17365)
- Purpose IR: Compiling User Purpose for Privacy-Preserving Agent Workflow State (2610.16414)
- EvolvAttack: Backdooring self Evolving VLM Agents (2610.15244)
- Knowing the User Is Not Knowing What We Established: Grounding Awareness in Personal Agents (2610.18684)

**Optimization**
- Memory Echo in Single-Agent Long-Term Memory: Lifecycle Evaluation and Provenance-Guided Mitigation (2610.17763)
- Many Steps into One: Reasoning Contraction and the Limits of Safe Memory Reuse for LLM Agents (2610.17544)
- Reliable Memory from Unstable Growth: Curating Self-Written Agent Playbooks with Randomized Experiments (2610.18427)
- Learning How to Remember: Memory Modality Selection for GUI Agents (2610.17928)
- Keep Your Receipts: Trustworthy Cleanup of Agent-Built Knowledge Graphs (2610.17719)
- Recall What Is Missing: Composing Evidence from Long-Term Agent Memory (2610.15642)
- VitaBench: Memory Lifecycles Beyond Retrieval (2610.14731)
- SEPM: Self-Evolving Procedural Memory Grounded in Task Graphs for Multi-Agent Collaboration (2610.14515)

Note: this run used the arXiv search pages. Skipped as peripheral: 2610.18602 (future-fact recall
in point-in-time agents, parametric rather than agent memory), 2610.14958 (activation steering as
memory), 2610.15492 (parametric skill memory via LoRA), 2610.12793 (Gamma, robotic manipulation),
plus embodied/navigation memory papers (2610.18478, 2610.17640).

The summary email was not sent. SMTP login failed with `SMTPServerDisconnected: Connection
unexpectedly closed` (third day running); check the Gmail app password in
`~/.config/agentic-paper-search/email.env`.

---

## 2026-10-14

8 new papers (1 Security, 7 Optimization).

**Security**
- Memory Injection Attacks on LLM Agents via Query-Only Interaction (2503.03704)

**Optimization**
- Test-Time Memory Construction (2610.13348)
- Chronos Enables Code Agents to Reason over Software Evolution (2610.11578)
- FlowState: Execution State as Memory for Long-Horizon LLM Agents (2609.34565)
- MemCalib: Benchmarking and Optimizing Memory Use in LLM Agents (2609.24259)
- MemTrace: Tracing and Attributing Errors in Large Language Model Memory Systems (2605.28732)
- Kernel-Managed Shared Memory for System-Wide Personalization (2609.10144)
- Will My Assistant Remember My Allergy? What Personal LLM Assistants Forget When Conversation Memory Is Compressed (2609.05767)

Note: the arXiv API returned HTTP 429 again, so this run used the arXiv search pages. FlowState,
MemCalib and MemTrace were picked up through revisions dated 2026-10-08. 2503.03704 (MINJA),
2609.10144 and 2609.05767 fall outside the 3-day window but are clearly on-topic and were
missing from the tracker. Skipped as peripheral: 2610.12932 (SEEDS, evidence admission for
search agents), 2610.08820 (KITE, KV-cache communication between agents), 2610.12789
(EvoBelief, world-model rules), 2610.13399 (RegulaTutor, learner modeling).

The summary email was not sent. SMTP login failed again with `SMTPServerDisconnected:
Connection unexpectedly closed` (second day running); check the Gmail app password in
`~/.config/agentic-paper-search/email.env`.

---

## 2026-10-13

5 new papers (1 Security, 4 Optimization).

**Security**
- Forgetting is Not Always Bad: A Neuro-Inspired Memory Repair Mechanism for Poisoned LLM Agents (2610.13267)

**Optimization**
- Beyond the Final Embedding: Retrieving Memories from Token-Level Evidence (2610.13277)
- Temporal Evidence Forests for Long-Horizon Multi-Party Conversational Memory (2610.12874)
- Recurrent Harness for Agentic Continual Learning (2610.12668)
- What Should Embodied Agents Remember? Benchmarking and Evaluating Memory Modality for Embodied Agents (2610.12561)

Note: the arXiv API returned HTTP 429 after the first query, so this run fell back to the
arXiv search pages. Skipped as peripheral or off-topic: 2610.12822 (reward hacking that
spreads through shared code and plans; memory is incidental), 2610.12793 (robot
manipulation subgoal grounding), 2610.13829 (Minecraft self-improvement benchmark),
2610.13862 (onboard robot behavior trees).

The summary email was not sent. Both attempts failed during SMTP login with
`SMTPServerDisconnected: Connection unexpectedly closed`; check the Gmail app password in
`~/.config/agentic-paper-search/email.env`.

---

## 2026-10-12 [Conference scan]

No new conference papers found.

Venues checked:
- **IEEE S&P 2027**: the official accepted-papers page (direct fetch OK) is still an empty
  heading, a month after the 2026-09-11 Cycle 1 notifications. The homepage has no program
  or acceptance news either. A web search found no papers publicly claiming S&P 2027
  acceptance on agent memory. Check again next week.
- **USENIX Security '27**: the conference page (read via the r.jina.ai proxy) has no
  accepted-papers link or program. Only the Cycle 2 deadlines (2027-01-26) are posted.
- **USENIX Security '26 / IEEE S&P 2026**: both programs are final and were fully covered by
  earlier scans, so they were not re-read.

Both venues were reachable, and no venue was skipped because a fetch failed.

---

## 2026-10-12

4 new papers (1 Security, 3 Optimization).

**Security**
- Bounded Provisional Visibility: Controlling Poisoning Exposure in Continuously Ingested RAG Vector Stores (2610.05826)

**Optimization**
- SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles (2610.09832)
- Towards In-Parameter Memory Augmentation for Large Language Models (2610.08630)
- Test-Time Agent Evolution for Long-Horizon Legal Reasoning (2610.08138)

Note: arXiv has posted nothing new since the 2026-10-09 listing (weekend), so these are
earlier-October items that previous searches missed. The arXiv API returned HTTP 429
partway through, so this run fell back to the listing and search pages. Skipped as
peripheral or off-topic: 2610.09027 (VLM KV-cache backdoor persistence, not an agent
memory store), 2610.08098 (CORSA, skill-router injection with no persistence),
2610.11794 (Memento 3, world-model rulebook rather than memory mechanics),
2610.11375 (shopping RAG personalization), 2610.07250 (D-OPCD, harness distillation
into diffusion weights), 2610.12453 (Theory-of-Mind partner modeling).

Email notification failed again: Gmail closed the connection during SMTP AUTH
(SMTPServerDisconnected); the app password likely needs regenerating.

---

## 2026-10-11

6 new papers (0 Security, 6 Optimization).

**Optimization**
- Memory Type Varies: Empowering LLM Agents for Long-Term Memory with Diverse Strategies (2610.11573)
- Gated Memory: Admission-Controlled Memory Formation for Conversational AI (2610.11270)
- VideoEvolve: Co-Evolving Memory and Retrieval for Long Video Understanding (2610.10183)
- Test-Time Adaptation of Reasoning Strategies with Bayesian Nonparametric Memory (2610.06516)
- VideoTapestry: Query-Adaptive Memory Refinement for Multi-Agent Long-Video Understanding (2610.06672)
- StateWise: Diagnosing and Repairing Persistent Operational State Before Agent Actions (2610.05241)

Note: no new arXiv announcements since the previous run (weekend); these are
earlier-October items missed by prior searches. Skipped as off-topic or
memory-peripheral: 2610.01349 (PACE, general tool-call capability enforcement),
2610.09470 (Reconsider, HCI study of companion memory use), 2610.11501 (MARI) and
2610.06050 (MATE), non-agentic recommender memory, 2610.08378 (Lachesis, KV-cache
serving infrastructure).

Email notification failed again: Gmail closed the connection during SMTP AUTH
(SMTPServerDisconnected); the app password likely needs regenerating.

---

## 2026-10-10

17 new papers (5 Security, 12 Optimization).

**Security**
- What to Admit and How to Present: Governing Persistent Memory in LLM Agents (2610.11188)
- The Price of Safety: Benign-Case Utility and Token Overhead of Memory-Poisoning Defenses in LLM Agents (2609.22818)
- MemSentry: A Framework for Detecting Persistent Memory Poisoning in Agentic AI (2609.08747)
- CAPTURE: Disentangling Preference Drift from Memory Poisoning in Personalized LLM Agents (2609.02265)
- AIM: A Privacy-Aware Interoperable Memory Framework for Multi-Agent Multi-User LLM Systems (2609.12320)

**Optimization**
- Use and Disuse: Intent-Structured Experience Consolidation for Memory and Learning in LLM Agents (2610.12124)
- Event-Centric Memory with Query-Aware Graph Augmentation for Long-Term Conversational Agents (2610.11920)
- MemTrial: Learning When to Trust Memory in LLM Portfolio Agents (2610.11732)
- DeltaReplay: Task-Relative Memory Reuse for Mobile GUI Agents (2610.11707)
- From Retrieval to Reconstruction: Constructing Evolvable Cognitive Memory for Long-Term Dialogue (2610.11314)
- REMORY: Learning Residual Memory for Context Compaction (2610.11287)
- MemoWM: How World Models Change What Agents Need to Remember (2610.10778)
- ExperienceIndex: Artifact-Grounded Memory (2610.10091)
- HGP: An On-Device Personalized Agent Memory via Hybrid Graph Storage (2610.10071)
- Learning Situation-Conditioned Thinking Policies for Long-Term LLM Agents (2610.09590)
- Whose Memory Is It? Scope-Aware Commit Rules for Long-Term LLM Memory (2610.09008)
- The Optimization Landscape of Learning Compacted Context Models (2610.05885)

Note: the four September Security papers (2609.22818, 2609.08747, 2609.02265,
2609.12320) are backlog items surfaced by an arXiv abstract search. Skipped as
off-topic or memory-peripheral: 2610.11794 (Memento 3, world-model rulebooks),
2610.08951 (ASPIRE, general prompt-injection red-teaming), 2610.08699 (nanoMuse,
memory only roadmap), 2610.07250 (D-OPCD, diffusion distillation), 2610.08630
(in-parameter memory survey for LLMs, not agents). The arXiv export API returned
HTTP 429 on the id_list query; verification used abstract pages instead.

Email notification failed again: Gmail closed the connection during SMTP AUTH
(fifth consecutive day). SMTP_USER and SMTP_APP_PASSWORD in
~/.config/agentic-paper-search/email.env likely need to be regenerated.

---

## 2026-10-09

9 new papers (2 Security, 7 Optimization).

**Security**
- BMA: Backchain Memory Attacks Create Unauthorized Control Paths in LLM Agents (2609.32186)
- Defense-in-Depth for LLMs: Evaluating Memory Gates Against Activation-Induced and Memory-Induced Sycophancy (2610.07403)

**Optimization**
- Stale, Misattributed, or Late: Where Personal Memory Fails Before Generation (2610.10265)
- Relevance Is Not Sufficiency: What Actually Closes the Evidence Gap in Long-Term Memory QA (2610.09348)
- Beyond Corrected Memory: Execution Consistency in Multi-Agent Systems (2610.08101)
- Decide Before You Look: Learning Which Retrieved Memories Deserve Pixels (2610.07984)
- DSV-Mem: Evaluating Multimodal Memory in Professional Workflows for MLLM Agents (2610.08102)
- FOCUS: Training-Free Decision-Preserving Context Compression for LLM Agents (2609.37590)
- Memadapter: Counterfactual Adaptation Against Memory-induced Sycophancy (2610.05162)

Note: 2609.32186 (BMA) and 2609.37590 (FOCUS) are from the 2026-08-25 to 2026-09-27
backlog. Skipped as off-topic: 2610.07907 (Continuous Memory Machines, a recurrent
architecture, not agent memory). The arXiv API returned HTTP 429 after two queries, so
coverage is partial.

Email notification failed again: Gmail closed the connection during SMTP AUTH
(fourth consecutive day). SMTP_USER and SMTP_APP_PASSWORD in
~/.config/agentic-paper-search/email.env likely need to be regenerated.

---

## 2026-10-08

19 new papers (3 Security, 16 Optimization).

**Security**
- SkillPoison: Progressive Skill Poisoning via Successful Experiences (2610.07645)
- Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents (2610.07258)
- The Right Memory in the Wrong Context: Verifying Retrieval Admissibility in Long-Term Agent Memory (2610.07309)

**Optimization**
- When to Remember, When to Abstain: Category-Conditioned Retention for Reliable Agent Memory (2610.07100)
- AMBER: Training Long-Horizon Web Agents through Append-Only Memory (2610.07118)
- Understanding and Mitigating Inference-Time Overreliance Using Agentic Memory (2610.07311)
- MemCo: Memory-Centric Collaboration for Generalizing LLM Agents to Unseen Environments (2610.07376)
- AgentMemGate: Addressing Speculation Contamination in Conversational Assistant Memory (2610.07707)
- PERSIST: Who-What-When Memory Across Sessions for Full-Duplex Spoken Dialogue (2610.07725)
- Persistent Memory in Multi-Agent LLM Inference: What It Costs, What It Buys, and When You Can Tell (2610.07782)
- ReFold: Training-Free Reversible Inter-Turn Context Folding for Long-Horizon Agents (2610.07863)
- DAEDALUS: Bootstrapping Agent Memory from Self-Generated Tasks (2610.08048)
- MINDSET: Energy-based Schema Evolution for Long Conversational Agent Memory (2610.08586)
- Does an Agent's History Tell You When Compaction Will Hurt? A Modest, Bounded Effect on the TRACE Paired-Replay Corpus (2610.08722)
- Memory Depth and Reconstructed Context Width: A Controlled Evaluation of Hierarchical Retrieval (2610.08300)
- Stateless Language Agents: Scaling Long-Horizon Automated Research (2610.07625)
- Principles that Guide, Actions that Inform: Agent Evolution via Knowledge Abstraction (2610.06964)
- EPGM: Execution Provenance for Budgeted Agent Memory Retrieval (2609.25913, v2)
- SubtleMemory: A Benchmark for Fine-Grained Relational Memory Discrimination in Long-Horizon AI Agents (2606.05761, v3)

Email notification failed again: Gmail closed the connection during SMTP AUTH
(third consecutive day, same as 2026-10-06/07). SMTP_USER and SMTP_APP_PASSWORD in
~/.config/agentic-paper-search/email.env likely need to be regenerated.

---

## 2026-10-07

11 new papers (3 Security, 8 Optimization).

**Security**
- StegoMemory: Agentic Memory Acts as Covert Steganographic Channel (2610.04589)
- MemLeak: Cross-User Semantic Leakage in Multi-Tenant AI Agent Memory (2610.04195)
- Self-Propagating Misalignment in LLM Agents, and Why Auditing or Disabling Memory Is Not Enough (2610.04083)

**Optimization**
- MemPilot: Orchestrating On-Demand Multimodal Memory Curation for LLM Agents (2610.06830)
- PACMI: Provenance-Aware Cascading Memory Invalidation for Long-Term LLM Agents (2610.05732)
- AECG: Asymmetric Experience Consolidation and Governance In Multi-Agent Systems (2610.05176)
- Memory Canonicalization: A Framework and Benchmark for Cross-Model Drift in Persistent LLM Memory (2610.05124)
- MemTrace: State-Consistent Memory for Long-Horizon Coding Agents (2610.04838)
- Knowing the Store: What a Memory Backend Must Write Down Before an Agent Can Read It (2610.04794)
- When Evidence Changes: Evaluating Memory Repair and Re-reading in Language-Model Agents (2610.03902)
- Authority Before Utility: Non-Compensatory Control for Persistent LLM Memory (2609.37474)

Email notification failed again: Gmail closed the connection during SMTP AUTH
(same as 2026-10-06). SMTP_USER and SMTP_APP_PASSWORD in
~/.config/agentic-paper-search/email.env likely need to be regenerated.

---

## 2026-10-06

27 new papers (7 Security, 20 Optimization).

**Security**
- ZoneClaw: Mitigating Persistent Memory Attacks by Establishing Memory-Zoning in OpenClaw-Style Computer-Use Agents (2610.00450)
- When Correct Memory Goes Wrong: Fuzzing Persistent Memory Use in LLM Agents (2609.38275)
- VirusCascade: Hijacking Collaborative Reflection in LLM-Powered Recommender Agents (2609.38270)
- Share-Borne AI Virus: Memory-Hopping Attacks Across LLM Agents (2609.35576)
- When Malicious Instructions Persist: Persistent Memory Poisoning Attack on Harness-Based Agents (2609.13889)
- InjecMEM: Memory Injection Attack on LLM Agent Memory Systems (2608.23471)
- Agent Memory Is a Surface for Endogenous Authorization Laundering (2609.01836)

**Optimization**
- Decoupling Memory from Context: Structured Memory for Token-Efficient Test-Time Continual Learning (2610.02687)
- Continual Graph Memory for Mathematical Research Agents (2610.02945)
- DyadMem: A Long-Term Memory Benchmark of How Agents Work with Users (2610.03020)
- APDMem: Agent-Controlled Progressive Disclosure for Query-Adaptive Long-Term Memory (2610.02472)
- SEDIMA: Cross-Run Hierarchical Insight Memory for Evolutionary Search Agents (2610.02361)
- Beyond Memory: Harnessing Long-Horizon Agents with Explicit Belief States (2610.01415)
- Madeleine: Learning Involuntary Recall for Conversational Memory from Simulated Lives (2610.01118)
- What Should an Agent Remember? Disentangling Retention from Retrieval in Bounded-Memory Evaluation (2610.00366)
- Persistent Context Graphs for Efficient Memory Compaction in LLM Agents (2609.40118)
- MemCodex: Self-Programming Hierarchical Memory for Language Agents (2609.39765)
- RefCon: Iterative Refinement and Contrastive Memory Extraction for Context-Evolving Agent (2609.39143)
- TAGGRAPH: Tag-Augmented Graphs for Graph Retrieval of Agent Persistent Histories (2609.38353)
- When Should Agents Check External State? Budgeting Observations for Stored Intentions (2609.37125)
- Traverse: Learning When to Remember, Reset, and Redirect for Long-Horizon Web Search (2609.37082)
- UpliftMem: Learning Set-Level Uplift for Agent Memory Retrieval (2609.36805)
- ReMem: Rethinking Perception and Memory in Long-Context Recommendation Agents (2609.37311)
- How Can Recommendation Feedback Evolve Agent Memory? (2609.37544)
- AMU: Admission and Memory Update for Personalized Conversations (2609.36976)
- EpiCon: Collective Agent Learning through Co-Evolving Multimodal Memory (2609.37923)
- Zengram-Lite: An In-Browser Agentic-Memory Framework (2610.00042)

Note: the arXiv search showed a backlog of on-topic papers from 2026-08-25 to 2026-09-27
that are still unrecorded, because the daily runs did not fire in that period. This run
added the clearly relevant Security ones from that backlog (2609.13889, 2608.23471,
2609.01836, 2609.35576). Optimization papers from the backlog were not swept, for example
2609.36130, 2609.35540, 2609.33244, 2609.33226, 2609.32584, 2609.32049, 2609.23466,
2609.05441, 2609.03201 and 2608.29606.

Email notification failed: Gmail closed the connection during SMTP AUTH, twice. Check
SMTP_USER and SMTP_APP_PASSWORD in ~/.config/agentic-paper-search/email.env.

---

## 2026-10-05 [Conference scan]

No new conference papers found.

First conference scan since 2026-08-24 (the weekly runs in between did not fire).

Venues checked:
- **USENIX Security '26**: technical-sessions program. The direct WebFetch was not tried
  because it has returned 403 on every past run, so the page was read through the r.jina.ai
  proxy. The program is final now that the conference is over. The only agent-memory papers
  in it are HijackKV, "When Memory Becomes a Vulnerability" and FragFuse, and all three are
  already in conf_seen.json. The RAG-corpus papers (BadGraph, Confundo, "Five Queries Are
  Enough", "Overcoming the Retrieval Barrier") stay excluded, as in earlier scans.
- **USENIX Security '27**: no accepted-papers list or program yet. The
  `cycle1-accepted-papers` URL returns 404, and Cycle 2 submissions are due 2027-01-26.
- **IEEE S&P 2027**: Cycle 1 notifications went out on 2026-09-11 according to the CFP,
  but the official accepted-papers page is still an empty heading. Check it again next
  week. Cycle 2 notifications are due 2027-03-05.
- **IEEE S&P 2026**: not re-read in full this week. Its list was final at the 08-24 scan,
  and the 2026 conference took place in May.

---

## 2026-10-05

11 new papers (3 Security, 8 Optimization).

**Security**
- From Attack Success to Attack Severity: Counterfactual Memory Attacks on LLM Agents (2609.34132)
- Audience-Bound Persistent Memory: Authorization Across the Memory Lifecycle (2609.36373)
- EP-Mem: Elastic Privacy Memory for Social Relationship-Aware LLM Agents (2609.35233)

**Optimization**
- LAM: Efficient Lossy Agent Memory Framework With A Retrieval-Score Error Bound (2609.32256)
- MemForest: Efficient Agent Memory Management via EventTree Partitioning and Progressive Merging (2609.08273)
- Agentsensus: Consensus-Compressed Shared Memory for Multi-Agent Story Worlds (2609.32297)
- Just-In-Time Agent Memory with Runtime Agentic Research (2609.34385)
- Just-in-Time Memory: Learning to Curate Task-Adaptive Memory for LLM Agents (2609.27334)
- Memory Consolidation Flattens the Temporal Shape of User Facts (2609.36457)
- Stashbird: Efficient Speaker-Indexed Memory for Conversational Agents (2609.34242)
- Mnemon: Raw Records, Fast Judgments, Slow Thoughts (2609.36059)

Note on the window: no new on-topic papers dated 2026-10-02 to 2026-10-05 surfaced, so this
run continues the September catch-up noted on 2026-10-04 (all 11 papers are dated Sep 8-29).
One arXiv API query succeeded before the API started returning HTTP 429, so coverage is still
partial. Each paper was checked on its arXiv abs page.

Considered but not added (verify later if needed): 2609.30813 (epistemic admission in shared
memory; framed as information quality, not an adversarial threat), 2609.39765 (MemCodex),
2609.38021, 2609.37443, 2609.32521 (MemAgent), 2609.29144, 2610.00238, 2609.27279,
2609.25913 (not verified this run; retrieval/memory-architecture papers with unclear
efficiency or security focus). Skipped as off-topic: 2610.02150, 2609.39344, 2609.37791,
2609.36577, 2609.32453 (not about LLM agent memory).

---

## 2026-10-04

14 new papers (5 Security, 9 Optimization).

**Security**
- Revoked but Still Authoritative: An Empirical Study of Revocation Enforcement in Agent-Memory Systems (2609.08258)
- Transferable End-to-End Optimization for Indirect Long-Term Memory Poisoning in LLM Agents (2609.00523)
- Understanding Stage-Wise Utility-Risk Trade-offs in LLM Agent Memory (2608.30177)
- CIPL: A Channel-Aware Framework for Recoverable Privacy Leakage in LLM Agents (2609.21686)
- BIO-MEMART: Biometric-Aware KV Cache Memory for Multi-User LLM Agents (2609.08566)

**Optimization**
- Mem++: Non-Destructive Memory for Long-Term Organizational LLM Agents (2610.02002)
- MemFit: Efficient Long-Term Agentic Memory (2610.00872)
- Heavy-Tailed Memory Traces in Long-Horizon Language Agents (2610.00010)
- Remember by Asking: Retrieval-Induced Memory Evolution for LLM Agents (2609.34438)
- The Epistemics of Agent Memory: Measuring, and Governing, the Consolidation Decision in Long-Horizon LLM Agents (2609.33013)
- Memory Control Signals Emerge Before Action in Long Horizon Agents (2609.27286)
- Retrieval-Driven Memory Reconsolidation for Long-Term LLM Agents (2609.16053)
- Compact-Memory LLM Agents via Online Max-Member Clustering and Atom-Aware Packing (2609.04915)
- The Compaction Cliff in Long-Running AI Agent Memory (2608.22752)

Note on the window: this is the first run since 2026-08-25, so there is a ~40-day gap.
This run is a partial catch-up, not a complete sweep of 2608.21xxx-2610.xxxxx. The arXiv
API and arXiv search returned timeouts/HTTP 429 throughout, so candidates came from web
search and each one was verified on its arXiv abs page. September papers from the gap are
likely under-covered. The abs page for 2610.00010 lists v1 as 9 Jul 2026, which does not
match its 2610 ID; the date is recorded as listed.

Skipped: 2609.08599 (Graph-Based Personalized Memory survey — no efficiency or security
focus), 2609.30854 (The KV Cache Is the New Memory Wall — inference serving, not agent
memory), 2609.10266 (KVShareArena — general KV reuse, not agent memory).

---

## 2026-08-25

7 new papers (2 Security, 5 Optimization).

**Security**
- Utility Under Attack: Agent Memory Poisoning and the Limits of Content Screening and Provenance Ranking (2608.21230)
- The Claws in Plain Sight: Unauthorized Context Disclosure through LLM Agent Tool Calls (2608.20658)

**Optimization**
- Weighted Memory Tree: Remembering What Matters for Long-Horizon LLM Agents (2608.20631)
- ForeDreamer: A Self-Evolving Dual-Agent Memory Architecture for Future Event Prediction (2608.20920)
- DreamBench-SWE: A Multi-Session Memory-Hygiene Benchmark for Software Agents (2608.20664)
- Dual-Cache Latent Space Communication between Heterogeneous Language Models (2608.20617)
- Token Optimization and Context Window Management in Multi-Agent AI Workflows (2608.17188)

Note on the window: the arXiv API's submittedDate index tops out at 2026-08-21
(2608.21xxx) at scan time, so nothing from 2026-08-24/25 is retrievable yet — the
additions above are the 2026-08-20/21 tail that fell after the previous run's high-water
mark (2608.20274). 2608.17188 is an older catch-up (2026-08-17) that no prior run had
surfaced; included as clearly on-topic for the retrieval-cost side of agent memory.

Skipped as previously-excluded classes or keyword collisions: 2608.20756 (Vis-Poison —
poisoning a 30k-entry multimodal RAG knowledge base; static retrieval corpus, not a
persistent agent memory store, same class as BadGraph/Confundo/GraphRAG under Fire),
2608.21095 (Trustworthy RAG — an evaluation agent detecting knowledge poisoning in the same
static-corpus setting), 2608.21126 (TraceGrant — contract-governed task-effect lifecycle
against indirect prompt injection; its own abstract disclaims memory emphasis, the governed
object is tool authority rather than a memory store), 2608.20338 (ConceptGuard — LLM
concept-unlearning benchmark, parametric knowledge not agent memory), 2608.20707 (shopping
simulation, memory-incidental), 2608.20201 (The Third Restructuring of Software Form —
already skipped 2026-08-24), 2608.20421 (LLM misconceptions taxonomy, too broad).
Re-surfaced and left out again: 2608.19197 (SPADE), 2608.19047 (Eureka), 2608.12841 (AQuA),
2608.11977 (Retry, Switch, or Abstain?), 2608.16843 (embodied-agent security survey).

---

## 2026-08-24 [Conference scan]

No new conference papers found.

Venues checked: USENIX Security '26 — technical sessions (direct WebFetch returned HTTP 403 as
usual; read via the r.jina.ai proxy) and the cycle 1 accepted-papers page (also via proxy). A
`cycle2-accepted-papers` page still 404s; cycle 2 acceptances appear only in the merged
technical-sessions program, which was read in full. IEEE S&P 2026 accepted papers (251 titles,
cycles 1 + 2 in one undivided list, direct fetch OK).

No 2027 acceptance lists exist yet: USENIX Security '27 cycle 1 submissions are due tomorrow
(2026-08-25) with notifications not expected before February 2027, and S&P 2027 cycle 1 closed
submissions on 2026-06-12 with no accepted list published.

USENIX Security '26 surfaced no new on-topic papers — its three agent-memory papers (HijackKV,
"When Memory Becomes a Vulnerability", FragFuse) are already in conf_seen.json. IEEE S&P 2026
likewise: "Recovering and Rehosting Mobile Local LLM Conversations and Contexts via Memory
Forensics" was added by the 2026-08-17 conference scan.

Borderline candidates re-considered and again excluded as RAG knowledge-base security rather
than agent memory: BadGraph, Confundo, "Five Queries Are Enough", "Overcoming the Retrieval
Barrier" (all USENIX Sec '26), "GraphRAG under Fire" and "Who Taught the Lie?" (both S&P 2026).
Also excluded again: "Towards Automating Data Access Permissions in AI Agents" (S&P 2026) —
verified against its arXiv preprint (2511.17959) as ML-based prediction of user permission
decisions for agent data access, with no memory component. Agent-adjacent but not memory:
MUZZLE, AttriGuard, "When AIOps Become 'AI Oops'" (USENIX Sec '26), "Investigating the Impact
of Dark Patterns on LLM-Based Web Agents", WebCloak (S&P 2026).

Both venues reachable this week; nothing was skipped for fetch failure.

---

## 2026-08-24

10 new papers (2 Security, 8 Optimization).

The front edge has still not moved: a control query (any cs paper, abstract term "the",
submitted 2026-08-21 to 08-26) returns zero results, so arXiv has announced nothing submitted
after 2026-08-20 — the same empty window the 08-23 run reported, now confirmed on a Monday
rather than over the weekend. All ten additions are therefore back-fill from the 08-15 to
08-20 batches, found by widening the query vocabulary rather than the date range: title-field
"memory" over 08-13..08-21 (94 hits) and an abstract sweep pairing agent with
long-horizon/context-compression/retrieval-augmented/forgetting (80 hits) surfaced entries the
previous runs' agent-memory phrasing never returned. Nine of the ten are 08-15..08-20; the
tenth (2605.29237) is a May paper whose v2 landed 2026-08-15.

Security:
- CompoSkill: Compositional Skill Chain Attacks from Individually Scanner-Passing LLM Agent Skills (2608.16246)
- Evolving Skill-Structured Attack Memory Enhances LLM Jailbreaking (2605.29237)

Optimization:
- From Retrieved Context to Runtime Control: Adaptive Compression for Edge-based RAG (2608.19535)
- LT-Mem: Volatility-Aware Spatio-Temporal Memory for Lifelong Scene Understanding (2608.19059)
- MoNe: Modular Neural Memory for Efficient Long Context Inference (2608.17616)
- ArborMem: Navigating Interaction States with Memory Forests (2608.17534)
- Cross-Model Memory Transfer via Target-Side Reader Adaptation (2608.17050)
- Cost Scales with Change, Not Corpus Size: Incrementally Maintaining an Evolving Semantic Substrate (2608.16621)
- What Does Context Compression Cost an Agent? (2608.16370)
- Remember Smarter: Visual History Compressor and Hyperbolic Experience Space for Robotic Memory (2608.15269)

Judgment calls: CompoSkill (2608.16246) and MemoAttack (2605.29237) are both skill-store rather
than episodic-memory papers, kept because installed skills are the persistent procedural memory
the agent actually reads back — on the precedent of HyperSkill (2608.16114) and Optimal Skill
Selection (2608.19993) on the optimization side, and because MemoAttack's lifecycle
probation/retirement machinery is a forgetting policy in service of an attack. LT-Mem
(2608.19059, cs.RO) and Remember Smarter (2608.15269, cs.RO) are embodied rather than LLM-agent
systems, kept on the EgoCITE (2608.12627) / StreamSoccer (2608.19723) precedent because both
turn on an explicit retention or compression policy under a fixed budget. MoNe (2608.17616) is
an architectural memory module rather than an agent memory store, kept because its claim is
squarely cost/latency (O(1) query, ~80% compute and peak-memory reduction at 128K) in the same
regime as the KV-cache compression work already tracked, e.g. CommitKV (2608.07855).

Skipped as off-topic or keyword collisions: 2608.17826 (Bounded-State Restoration —
hierarchical KV-cache serving infrastructure, cs.DC, same class as the previously skipped
FlashPrefill V2), 2608.17007 (SkillEffect — "memory-bounded" here means process RAM bounds at
tool dispatch, not an agent memory store), 2608.16844 (Proteus — memory-capacity scheduling
inside linear-attention architectures, a quality result with no efficiency claim), 2608.18009
(MemTree3D — single-session 3D scene indexing for frame selection, no retention policy across
sessions), 2608.15573 (velocity-aware selective memory for autonomous driving), 2608.14986
(GaussMemory — 3D Gaussian scene representation), 2608.13923 (OpenBelief-Nav), 2608.18640
(SAM2Dual — video object segmentation memory), 2608.13689 / 2608.13696 (OS and GPU memory
systems), 2604.17810 (memory-centric *power* allocation). Already-skipped IDs re-surfaced and
left out again: 2608.18637 (PILOT), 2608.17310 (Agentic ESOpt), 2608.15242 (LongRCA),
2608.16843 (embodied-agent security survey), 2604.12616 (MemJack).

Verification note: every added ID was confirmed against its arXiv abstract page (title, date,
categories, abstract). `export.arxiv.org/api` again returned HTTP 429 after the first two
queries, so the sweep ran on the `arxiv.org/search/advanced` UI with explicit submitted-date
ranges.

---

## 2026-08-23

5 new papers (1 Security, 4 Optimization).

A weekend run with no fresh front edge: arXiv has announced nothing submitted after
2026-08-20 (a date-range query for 2026-08-21 to 08-24 returns zero results, since 08-22/08-23
fall on the weekend). All five additions therefore come from re-sweeping the 2026-08-20
submission batch — which the 08-22 run saw only partly — plus one 08-17 catch-up. 2608.20202
and 2608.19993 are genuine 08-20 misses that the previous run's queries never returned;
2608.17153 (2026-08-17) was never surfaced by the agent-memory queries because it is
cs.CL-only and frames itself as RAG safety rather than memory.

Security:
- Towards Safer RAG: Only Agents Capable of System 2 Thinking may Access Untrusted Documents (2608.17153)

Optimization:
- MemTrapBench: Benchmarking Cognitive Traps in LLM Memory Use (2608.20202)
- Optimal Skill Selection for LLM Agents with Provable Bicriteria Guarantees (2608.19993)
- StreamSoccer: Event-Driven Memory for Streaming Soccer Commentary (2608.19723)
- Compress and Forget: bitsandbytes Quantization Amplifies Proactive Interference in LLMs (2608.18578)

Judgment calls: StreamSoccer (2608.19723) is a video-commentary system, kept because its
fixed-budget active memory plus historical consolidation and its flat per-minute RTF over
match history are long-horizon memory-management results, on the precedent of EgoCITE
(2608.12627) and PMMC (2608.00962). Compress and Forget (2608.18578) is a weight-quantization
study rather than a memory system, kept because it quantifies a compression/retrieval
trade-off in the updatable-context regime, on the precedent of 2608.06953 (epistemic stance
under memory compression) and 2608.07622 (controlled memory interference). Safer RAG
(2608.17153) concerns the retrieval-to-context boundary, not a persistent store, but that
boundary is the memory write channel the poisoning literature already tracks.

Skipped as off-topic or keyword collisions: 2608.18041 (Language Has Two Parameters —
"semantic poisoning" is a speculative risk framing in a narrative-semantics position paper,
no agent-memory system or evaluation), 2608.20317 (BrowseComp-Plus relocated onto ClimbMix —
search-benchmark corpus construction), 2608.19758 (FlashPrefill V2 — generic block-sparse
prefill kernel for long-context serving, not agent memory), 2608.19888 (lifelong expert pools
— "O(log t) memory" is a streaming-statistics bound), 2608.15242 (LongRCA — failure
attribution), 2608.19842 / 2608.19800 / 2608.17310 (GPU-memory-efficiency training work).
Already-skipped IDs re-surfaced and left out again: 2608.19197 (SPADE), 2608.19047 (Eureka),
2608.18637 (PILOT), 2604.12616 (MemJack), 2608.16843 (embodied-agent security survey).

Verification note: every added ID was confirmed against its arXiv abstract page.
`export.arxiv.org/api` returned HTTP 429 on all queries after the first two, so the sweep ran
on the `arxiv.org/search/advanced` UI with explicit submitted-date ranges, which also
confirmed the empty 08-21+ window.

---

## 2026-08-22

8 new papers (1 Security, 7 Optimization).

The 2026-08-20 batch the previous run flagged as not-yet-announced is now partly visible
(2608.195xx-2608.197xx plus the first 2608.20xxx entries), and it supplies six of the eight
additions. Two are catch-ups: 2608.19013 (Harness Continual Learning, 2026-08-19) is the
paper the 08-21 run could not record because its search summarizer returned a bad ID
(2608.18013, which resolves to an unrelated condensed-matter paper) — the real ID is
confirmed here against the abstract page. 2608.06503 (2026-08-06) is a genuine two-week
miss rather than a filtered paper.

Security:
- Inadvertent Context Leakage in Language Models (2608.19857)

Optimization:
- Beyond Memory Majority: Latent-Source Reasoning for Multi-Agent Memory Arbitration (2608.19701)
- ReCache: Efficient KV Cache Reuse and Compression for Tool-Augmented LLM Agents (2608.19662)
- Can Agent Memory Systems Track Evolving State? (2608.19652)
- Remember, Verify, or Ask? Cross-Family Evaluation of Memory Commitment in LLM Agents (2608.19564)
- Break It Down, Pass It On: Cross-Task Skill Transfer in LLM Agents (2608.20274)
- Harness Continual Learning: Continual Adaptation Beyond Model Parameters (2608.19013)
- Toward Reliable Context Compression for Long-Horizon Agents: An Empirical Study of Execution Instability (2608.06503)

Skipped as off-topic or keyword collisions: 2608.20201 (The Third Restructuring of Software
Form — position paper on Software 3.0 architecture; "generalized database for persistent
state" is not an agent-memory contribution), 2608.19621 (LifeMem — a real agent memory
architecture, but aimed at social-simulation fidelity and within-group heterogeneity, so it
serves neither the security nor the optimization axis), 2608.19842 (SAPO — agentic RL policy
optimization), 2608.19779 (quantum world-model alignment), 2608.19699 (bio-robot design
multi-agent system), 2608.17774 / 2608.17592 / 2608.17584 (edge/DMPC/humanoid, "memory" in
the hardware or LSTM sense).

Verification note: every added ID was confirmed by fetching its arXiv abstract page. One
discrepancy resolved: the arxiv.org search UI listed 2608.19564 as submitted 19 Aug 2026
while its abstract page reads "[Submitted on 20 Aug 2026]"; the abstract page was taken as
authoritative. arXiv's export API returned HTTP 429 after the first two queries, so the rest
of the run used the arxiv.org search UI, which served equivalent coverage.

Deferred, not added: several clearly on-topic papers surfaced well outside the window and
were left for a future decision rather than backfilled here — 2607.02911 (CoACT,
action-preserving observation compression for coding agents), 2606.28434 (SWE-MeM),
2606.18406 (CoreMem), 2606.16285 (HiMPO), 2606.10616 (Learning What to Remember),
2606.06448 (Agent Memory: Characterization and System Implications), 2601.01885 (Agentic
Memory). None are in seen_ids.json.

---

## 2026-08-21

7 new papers (1 Security, 6 Optimization).

Thin day at the front of the window: only the 2026-08-19 announcement batch was new
(2608.186xx-2608.192xx), and most of it is off-topic. Four additions are catch-ups rather
than fresh submissions — 2608.16630 (2026-08-17), 2608.14621 (AutoMem, submitted
2026-07-14 but only announced in August, so it never surfaced in a July run), and
2607.17619 (2026-07-20, ISSTA 2026, cs.CR-only listing which is why the agent-memory
queries missed it). Nothing dated 2026-08-20 or 08-21 is announced yet.

Security:
- Insecure Coding Preferences in Long-Term Memory: Security Risks for LLM-based Code Generation (2607.17619)

Optimization:
- MemFuse: Multi-Source Memory Fusion from Fragmented Observations (2608.18704)
- Towards Reversible Forgetting: Managing Obsolete Knowledge in Continual Enterprise AI Agents (2608.18177)
- AutoMem: A Text-Gradient Recursive Self-Improvement Framework for Automated Memory Architectures Search (2608.14621)
- rEDMRec: Distilling Large Language Model Reasoning into an Editable Experience Memory for Recommendation (2608.18952)
- The Working Set of a Coding Agent: Coherence Debt in Repository-Scale Tasks (2608.16630)
- Adaptive Memory and Reflection Multi-Agent System for Medical Question Answering (2608.19029)

Skipped as off-topic or keyword collisions: 2608.19197 (SPADE — "environment memory" is
generated RL training environments), 2608.19047 (Eureka — token compression via
orchestration/memoization for math discovery, not a memory system), 2608.18677 (Sanyu
Studio — art-history narrative agents), 2608.18638 (workshop report), 2608.18637 (PILOT —
Memory Curator is 1 of 3 roles in an A/B-testing agent, evaluated on transaction metrics),
2608.18423 (FM-Bench — long-horizon management benchmark; self-managed memory failure is a
single incidental finding), 2608.16417 (D2-ScaleAgent — "working memory" is an evidence
bank for multimodal doc RAG), 2608.16402 (policy algebra where memory is 1 of 9 constraint
dimensions, same reason 2608.16843 was skipped), 2608.18104 (self-evolving agent survey,
memory one component), 2608.15193 (Valhalla — scientific knowledge-base governance).

Verification note: the arXiv search summarizer returned 2608.18013 as "Harness Continual
Learning"; fetching that abstract page gave an unrelated condensed-matter paper on MoWS2
optoelectronic synapses. The ID was bad, so nothing was recorded for it. arXiv's export API
also returned HTTP 429 for the first query batch — the run switched to the arxiv.org search
UI, which served the same coverage.

---

## 2026-08-20

12 new papers (4 Security, 8 Optimization).

The 2026-08-18 batch the previous run flagged as not-yet-announced is now visible, and
it supplies most of this run: 2608.176xx-2608.180xx. Four additions fall outside the
3-day window but were genuinely missed rather than filtered — 2608.16178 and 2608.17053
(2026-08-17), 2608.13662 (2026-08-13), 2608.11967 (2026-08-12) — plus one substantially
expanded v3 (2606.03895, v1 2026-06-02, v3 2026-08-18, 21KB to 54KB).

Security:
- GraphWake: Group Polarization via Memory-Mediated Polarization Cascade in LLM-Agent Communities (2608.17665)
- Authorization Before Context: A Model-Neutral Audience Boundary Against Cross-Audience Memory Leakage in Agentic Systems (2608.17148)
- Auditing Self-Evolution in Financial Agents: Capability Gains, Security Drift, and Execution-Interface Mismatch (2608.17684)
- Agent libOS: A Runtime Substrate for Capability-Controlled Self-Evolving LLM Agents (2606.03895, v3)

Optimization:
- CABLE: Extending the Reach of Memory Retrieval via Complementary Antecedent-Based Linking and Expansion (2608.17911)
- D²ACCI: A Dual-Loop Diagnostic Protocol for Evidence-Preserving Agent Memory (2608.17756)
- On the Fragility of Self-Improving Agents: Variance, Task Order, and Underspecification (2608.18066)
- Explicit State Elicitation Is Not Enough: A Controlled Audit of Memory-Policy Classification (2608.17247)
- Memory Is Communication: The Frontier Between Remembering and Signaling (2608.17053)
- Agent-Native Telemetry: Verifiable State-Delta Evidence for Autonomous Operations (2608.16178)
- Ontology-Grounded Project Memory for Coding Agents (2608.13662)
- LoongReflect: Boosting Long-Horizon Reflection in Search Agents via Global Perspective Distillation (2608.11967)

Skipped as off-topic or keyword collisions: 2608.17007 (SkillEffect — "memory-bounded"
refers to process RAM limits on generated tool code, not agent memory), 2604.12616v2
(MemJack — memory used as an attack *tool* for VLM jailbreaks, agent memory is not the
target), 2608.16843 (embodied-agent security survey where memory is 1 of 12 attack
surfaces and only noted as underexplored), 2608.16944 (KV-cache scheduling theory).

---

## 2026-08-19

11 new papers (2 Security, 9 Optimization).

Almost all land in the 2026-08-15 to 2026-08-17 submission window; arXiv had not yet
announced the 2026-08-18 batch at scan time, so the next run should re-check IDs above
2608.169xx. `export.arxiv.org/api` again returned HTTP 429 and then timed out on two
category-scoped queries; the successful queries plus `arxiv.org/abs` verification pages
carried the scan.

**Security**
- Proof-of-Execution Memory: Defending LLM Agents Against Forged-Reasoning Attacks by Verifying What Actually Happened — 2608.16032
- What to Remember, What to Reveal: Privacy-Aware Memory for Conversational Agents — 2608.16551

**Optimization**
- MELD: A Protocol for Merging Knowledge Across Distributed Agentic Memories — 2608.16357
- QUMem: Personalized Memory for Query-Conditioned User-State Inference in LLM Agents — 2608.16168
- HyperSkill: Self-Evolving LLM Agents via Hypergraph-Structured Skill Memory — 2608.16114
- FTA-Mem: Fact-Time-Affect Anchored Memory for Low-Density Long-Term Dialogue — 2608.16303
- HyMem: Hierarchical Context Management for Long-Horizon Agents via Information Isolation — 2608.15703
- Mental Model Management: An Operator-Based Framework for LLM Memory — 2608.15451
- Harness the Memory: A Holistic Evaluation of Memory Substrates in Memory Agents — 2608.15008
- LENS: In-Context Search via Latent Evidence Exploration over Dynamic Raw Documents — 2608.16185
- Don't Drop the BATON: Long-Horizon Robot Manipulation via Agentic Subtask Exploration and Transition-aware Memory — 2608.16889

Judgment calls: LENS (2608.16185) and BATON (2608.16889) are borderline — neither is a
persistent-memory system in the usual sense. LENS is kept on the precedent of 2608.12888
(agent-controlled raw search as an alternative to structured memory); BATON is kept because
its subtask-solution bank and transition handoff are doing agent-memory work, and it is
benchmarked on RoboMemArena. Excluded as keyword collisions or out-of-scope: Proteus
(2608.16844, long-context model architecture), GaussMemory (2608.14986, 3D scene
representation), EgoMonth (2608.13113, video benchmark).

---

## 2026-08-18

10 new papers (0 Security, 10 Optimization).

All ten sit in the 2026-08-11 to 2026-08-14 submission window and were missed by prior runs
because `export.arxiv.org/api` rate-limited (HTTP 429/503) partway through this scan; the
`arxiv.org/search` UI was used as the fallback listing source and surfaced a batch of IDs
(2608.14xxx, 2608.136xx) the API queries never returned.

**Optimization**
- Handover of In-Context Learning State Across Session Boundaries — 2608.14528
- Demystifying Agent Skills: Why They Work-Until They Don't — 2608.14036
- When Personal Memory Has No Single Answer: Evaluating LLM Agents under Irreducible Conflict — 2608.13921
- MemoryLake on MemoryArena: A Matched Study of Agent Memory Backends — 2608.13883
- Ontology-Grounded Project Memory for Coding Agents — 2608.13662
- Evaluating Agentic Learning Harness Capabilities Without Labels via the Scaling Hypothesis — 2608.13608
- MobileMem: Learning from a Year of Mobile Experiences — 2608.13606
- TIEM: Temporal Integration of Hypergraph Evidence and Skill Memory for Event-Driven Financial Forecasting — 2608.13024
- GeoForge: Non-Parametric Self-Evolving Agents for Earth-Observation Reasoning — 2608.10494
- Persistent Recursive Worlds Enable Autonomous Software Evolution — 2608.10450

**Security**: none. Dedicated sweeps on memory poisoning and on memory privacy/leakage returned
only IDs already in `seen_ids.json`; nothing new was announced in the window.

Candidates considered and excluded:
- Agentao: A Governed Local-First Runtime for Tool-Using LLM Agents (2608.13574) — general agent
  runtime governance; memory is one subsystem among many rather than the subject.
- Toward Metacognitive One-Shot Indirect Prompt Injection / SAVOR (2608.08795) — the persistent
  "strategy memory" is the attacker's, not the victim agent's, so it is prompt-injection work
  rather than agent-memory security.
- DreamFly (2608.12308) — "causal memory" is a neural latent temporal encoding, not a stored and
  retrieved agent memory.
- AQuA (2608.12841), On Understanding, Identifying, and Mitigating Vulnerabilities in Agentic LLMs
  (2608.10530) — off-topic or too broad to be agent-memory papers.

---

## 2026-08-17 [Conference scan]

1 new paper (1 Security, 0 Optimization).

Venues checked: USENIX Security '26 technical sessions (direct WebFetch returned HTTP 403 as
usual; read via the r.jina.ai proxy) and IEEE S&P 2026 accepted papers (cycle 1 + cycle 2,
direct fetch OK). No USENIX Security '27 or S&P 2027 acceptance lists exist yet — USENIX '27
cycle 1 submissions are not due until 2026-08-25.

**Security**
- Recovering and Rehosting Mobile Local LLM Conversations and Contexts via Memory Forensics — IEEE S&P 2026

USENIX Security '26 surfaced no new on-topic papers: its three agent-memory papers (HijackKV,
"When Memory Becomes a Vulnerability", FragFuse) are already recorded in conf_seen.json.

Borderline candidates considered and excluded as RAG knowledge-base security rather than agent
memory, consistent with what the daily scan has tracked to date: BadGraph (USENIX Sec '26),
Confundo (USENIX Sec '26), "Overcoming the Retrieval Barrier" (USENIX Sec '26), "GraphRAG under
Fire" (S&P 2026), "Who Taught the Lie?" (S&P 2026). Also excluded: "Towards Automating Data
Access Permissions in AI Agents" (S&P 2026) — agent permission prediction, not memory.

---

## 2026-08-17

4 new papers (1 Security, 3 Optimization).

arXiv's index still tops out at 13 Aug submissions (17 Aug is a Monday; the 14 Aug
announcement batch remains the newest available), so for the second run in a row there
is no fresh daily stream to scan. This run's yield is therefore 7-12 Aug material the
preceding runs did not surface, including two older submissions newly announced or
revised on 12 Aug.

**Security**
- SynChain: Inducing Computer-Use Agent Systems to Construct Their Own Attack Chains — 2608.06862

**Optimization**
- OpRAG: A Resource-Deterministic Runtime for GPU-Backed Multi-Stage RAG Workflows — 2608.08340
- SDAM: Structure-Difference-Aware Memory Evolution for Complex Text-to-SQL — 2608.12338
- memorywire: A Vendor-Neutral Wire Format for Agent Memory Operations — 2606.01138

**Reviewed and excluded:**
- *The Horizon Gap: Planning, Memory, Execution, Training, and Evaluation for Long-Horizon LLM Agents* (2608.06663) — surveys 1,547 papers with memory as one of six lifecycle phases; the contribution is a general long-horizon agent survey, not a memory one.
- *On Understanding, Identifying, and Mitigating Vulnerabilities in Agentic Large Language Models* (2608.10530) — four-layer vulnerability taxonomy over 85 papers; persistent memory appears only as a listed agent capability, not as a vulnerability category.
- *Consolidator: Learning Persistent Routed Memory Across Context Boundaries* (2608.11701) — short-term to long-term consolidation, but at the sequence-model level on a synthetic modulo-10 task with a 29.95M model; no agent. Same reason StreamTTT (2608.13416), StreamFlow (2608.10949), and the Mamba hierarchical-memory work (2608.02347) are out.
- *SPECTRA: Pushing the KV Cache Beyond the 2-Bit Cliff via Spectral Transform Coding* (2608.07915) — generic KV-cache quantization with no agent or memory-system framing, unlike CommitKV (2608.07855) which is scoped to multi-turn agents.
- *TELLME: Test-Enhanced Learning for Language Model Enrichment* (2608.11788) — "long-term memory retention" here means retention after domain-adaptation training, not an agent memory store.
- *AQuA* (2608.12841) and *Retry, Switch, or Abstain?* (2608.11977) — re-surfaced yet again; already excluded on 2026-08-15 and 2026-08-14 respectively.

---

## 2026-08-16

8 new papers (2 Security, 6 Optimization).

arXiv's search index and listings top out at 13 Aug submissions today (16 Aug is a
Sunday; the 14 Aug announcement batch was the newest available), so this run's yield
is 12-13 Aug papers the 2026-08-15 run did not surface, plus two older submissions
newly announced on 12 Aug.

**Security**
- Practice Makes Unsafe: Skill Misevolution in Self-Improving LLM Agents — 2608.12851
- AI Guardrail Survival under Single-Cycle Agentic Self-Summarization — 2608.11392

**Optimization**
- Beyond Retrieval: Query-Conditioned Reuse of Long-Horizon Agent Trajectories — 2608.12847
- Spatial Memory Agent: Experience-Grounded Procedure Memory for Spatial Intelligence — 2608.12743
- MindMemOS: A Portable and Self-Evolving Memory Operating Layer for AI Agents — 2608.12428
- FluctlightDB: A Memory Model of Data for AI Agents — 2608.12365
- MaSRead: Content-Addressed Reading of Replicated Latent Stores — 2608.11218
- Enhancing Virtual Agents through SLMs and Edge-Computing: An Exploratory Evaluation of Think and Memory Processes — 2608.13420

**Reviewed and excluded:**
- *Beyond Handcrafted Security: Towards Self-Evolving Defense for LLM Agents* (2608.12977) — self-evolving runtime defense for agents, but the harness-level formulation covers interventions generally; memory is not the object of defense.
- *TIEM: Temporal Integration of Hypergraph Evidence and Skill Memory for Event-Driven Financial Forecasting* (2608.13024) — has a case-based skill memory, but the contribution is a contamination-resistant financial forecasting pipeline and its FinPURE benchmark.
- *AQuA: Recursively Self-Improving Quantitative Trading Research Agents* (2608.12841) — re-surfaced this run; already excluded on 2026-08-15 for the same reason.
- *Retry, Switch, or Abstain?* (2608.11977) — re-surfaced again; already excluded on 2026-08-14.

---

## 2026-08-15

8 new papers (1 Security, 7 Optimization).

**Security**
- Governed Persistent Memory: Source-Bound State Semantics and Fail-Closed Release for Long-Horizon Agents — 2608.12476

**Optimization**
- RippleMem: From Isolated Retrieval to Associative Recollection for Long-Term Agent Memory — 2608.13334
- LycheeMemory V2: Efficient Long-Term Memory for LLM Agents via Semantic Segment-Level Consolidation — 2608.12990
- When Your Agent Opens the Chat App: Agent-Controlled Search over Raw Chat Logs Rivals Structured Memory — 2608.12888
- ERSkill: Evolving for Skill-Guided Adaptive Memory Retrieval — 2608.12720
- EgoCITE: Context-Augmented Indexing and Time-Aware Retrieval for Long-Horizon Egocentric Memory — 2608.12627
- LLMs Are Not Good Strategists, Yet Memory-Enhanced Agency Boosts Reasoning — 2608.12626
- ε-MemEvo: Adaptive Cross-Task Memory Transfer for LLM Program Evolution — 2608.12522

**Reviewed and excluded:**
- *AQuA: Recursively Self-Improving Quantitative Trading Research Agents* (2608.12841) — retains validated evidence across research iterations, but the paper explicitly states its two systems share no agents, memories, or research state; the contribution is recursive self-improvement in quant research, not a memory architecture.
- *Interpreting Language Model Hidden States at Scale* (2608.10260) — OmniLens can detect multi-hop memory injection as one application, but the contribution is a general activation-lens toolkit, not agent-memory security.
- *Retry, Switch, or Abstain?* (2608.11977) — re-surfaced in this run's search; already excluded on 2026-08-14 for the same reason (Bayesian Tool Memory is secondary to the BENCH2ROBUST failure-injection harness).

---

## 2026-08-14

8 new papers (2 Security, 6 Optimization).

**Security**
- When Agents Talk: Honeytokens under Shared Memory — 2608.11436
- Beyond Memory: A Transactional Continuity Kernel for Long-Lived AI Agents — 2608.11632

**Optimization**
- Total Recall at What Cost? Benchmarking the Serving Cost of Agentic Memory Systems — 2608.11879
- The Sleeping Agent: What Gist-Based Context Compression Loses and Why — 2608.11775
- Towards a Formal Definition of Agent Memory: Basis, Span, Optimality, and the Sequential Memory Problem — 2608.11654
- EvoGraph-Mem: Failure-Aware Editable Graph Memory for Long-Term Language Agents — 2608.11248 (submitted 2026-08-03, announced later)
- Harnessing agent memory to build lifelong AI partners for materials scientists — 2608.11224 (submitted 2026-07-25, announced later)
- MemPrism: Task-Conditioned Relational Memory Views for Long-Horizon Agents — 2608.06745 (backfill, submitted 2026-08-07)

**Reviewed and excluded:**
- *LoongReflect: Boosting Long-Horizon Reflection in Search Agents via Global Perspective Distillation* (2608.11967) — frames reflection as memory-control over a reversible trajectory tree, but the contribution is a reflection/backtrack policy learned via distillation plus outcome RL, not memory management.
- *Retry, Switch, or Abstain?* (2608.11977) — Bayesian Tool Memory is one of two secondary recovery strategies; the contribution is BENCH2ROBUST, a controlled tool-failure injection harness.
- *On Understanding, Identifying, and Mitigating Vulnerabilities in Agentic Large Language Models* (2608.10530) — four-layer agent security literature review; persistent memory is listed as one capability, not the subject.
- *Mobility, Memory, and Network Structure in Agent-Based Models of Convention Tipping* (2608.07810) — keyword collision confirmed by fetch: bounded recall in social-simulation agents, no LLM involved. A search-result summary had misattributed this ID to CommitKV (already tracked separately).

**Note:** frontier reached 2608.12308 (submitted 2026-08-12); no 2026-08-13 or later submissions were indexed at scan time. The arXiv API returned HTTP 429/503 throughout this run, so sweeps went through the arXiv HTML search interface instead; every included paper was verified against its own abstract page.

---

## 2026-08-13

12 new papers (4 Security, 8 Optimization).

**Security**
- Persistent Semantic Entities in Tool-Augmented LLM Systems — 2608.07952
- Mitigating Over-Personalization in LLMs via Structured Memory — 2608.08300
- MAP-Graph: Provenance-Aware Shared Memory for Multi-Agent Workflows — 2608.10509
- From Faulty Memories to Corrected Actions: Dependency-Guided Rollback Repair for Memory-Augmented Agents — 2608.10502

**Optimization**
- From Test-Time Scaling to Reusable Memory: Measuring Crystallization in Text-to-SQL — 2608.07213
- TEPA: Revoking Stale Memories for Conflict-Robust Language Agents — 2608.07429 (v2 2026-08-10)
- LatticeMind: A Conflict-Aware Memory Primitive for Multi-Agent Systems — 2608.08236
- TRACE-Memory: Public-Conditioned Retrieval and Utility-Aware Evidence Admission for Personalized Generation — 2608.08446
- MESA: Task-Adaptive Multi-Structure Evidence Selection for Long-Horizon Agent Memory — 2608.10108
- Self-Correcting Long-Horizon Search Agents via Tree-Structured Memory — 2608.10676
- SkillLens: Visual Skill Cards for Retrieval-Augmented GUI Action Prediction and On-Policy Distillation — 2608.10775
- EvoMem: Memory-Augmented Evolution for Code Optimization — 2608.10795

**Reviewed and excluded:**
- *Stealing Reasoning Traces from Proprietary LLM APIs* (2608.09867) — real cross-session/cross-user leakage of encrypted reasoning blocks with PII and credential extraction, but the vulnerable state is a provider API artifact, not an agent memory store.
- *Context Is Not Authority: Structured Runtime Governance for Financial Market Agents* (2608.09025) — shares the authority-collapse framing already tracked here, but governs action authorization at runtime; memory is not the subject.
- *Agentic Router: An Execution-Grounded Continual Learning Approach With Memory* (2608.09184) — contribution is utility/risk-aware action reranking for CLI agents; pattern memory is a secondary adaptation path.
- *Memoir: Learning, Verifying, and Evolving False-Positive Memories for SAST Tools* (2608.09181) — memory for a static-analysis tool, not for an LLM agent.
- *Decomposition-Induced Context-Memory Conflict* (2608.10627) — "memory" is model parametric knowledge in fact-checking pipelines.
- *EvoMem*-adjacent keyword collisions skipped without fetch: DistillCache (2608.08878), ZeroLock (2608.07974), Velosiraptor (2608.07966), Gradient Under Microscope (2608.08961), MemSpec (2608.10362), Batch Size or Negatives (2608.11061) — GPU/OS memory efficiency, unrelated to agent memory.

**Note:** this run backfilled 2026-08-07 to 08-09 candidates (2608.07213, 2608.07429, 2608.07952, 2608.08236, 2608.08300, 2608.08446) that the 08-12 run missed when the arXiv API returned HTTP 429 mid-sweep. Frontier reached 2608.11066 (submitted 2026-08-11); a date-ranged query for 2026-08-12 onward returned zero indexed submissions.

---

## 2026-08-12

10 new papers (3 Security, 7 Optimization).

**Security**
- HarnessSafe: Evaluating Safety Across Persistent Carriers in Agent Harnesses — 2608.06984
- SynChain: Inducing Computer-Use Agent Systems to Construct Their Own Attack Chains — 2608.06862
- Compositional Threat Analysis of Latent Compromise in LLM Agent Systems: The Order 66 Scenario — 2608.08131

**Optimization**
- PsychoAgent: An Affect-Sensitive Cognitive Architecture for Conflict-Aware Memory in LLM Agents — 2608.07438
- Coupling Planning with Episodic Memory in LLM Agents for Software Issue Resolution — 2608.06811
- Controlled Memory Interference in Continual LLM Agents — 2608.07622
- CommitKV: Lifecycle-Aware KV Cache Compression via Commit Transitions for Multi-Turn Agents — 2608.07855
- SodaMem: Evidence-Grounded Temporal Graph Memory for LLM Agents — 2608.08055
- SuperLocalMemory 4.0: The Governed Memory Operating System for AI Agents — 2608.08253
- Muscle Memory for Agents: Compile not Merely Retrieve — 2608.08995

**Reviewed and excluded:**
- *SHE: Trajectory-driven Safety Harness Evolution for LLM Agents* (2608.09885) — Safety Memory is one of four harness artifacts, but the contribution is safety-harness evolution rather than agent memory.
- *Toward Metacognitive One-Shot Indirect Prompt Injection* (2608.08795) — the "strategy memory" is attacker-side offline distillation; the attack surface is prompt injection, not the victim agent's memory.
- *Mobility, Memory, and Network Structure in Agent-Based Models of Convention Tipping* (2608.07810) — classical ABM, not LLM agents.
- *Cooperative Coevolution for Resource-Constrained Agentic LLM Post-Training* (2608.02391) — GPU memory during post-training, keyword collision.

**Note:** arXiv API returned HTTP 429 on several follow-up queries mid-run; coverage came from two successful broad API sweeps plus a cs.CR-scoped sweep and web search. Frontier reached 2608.09885 (submitted 2026-08-10).

---

## 2026-08-11

4 new papers (0 Security, 4 Optimization).

**Optimization**
- Agent Memory Distillation: Empowering Small LLM Agents with Hierarchical Teacher Memory — 2608.07169
- MemOPD: On-Policy Distillation through Memory State Alignment for Long-Horizon Agents — 2608.07068
- Explicit, Not Longer: What Makes Epistemic Stance Survive Memory Compression — 2608.06953
- ViSAGE: Constructing Self-Correcting Memories for Long-Form Video Understanding — 2607.28678

**Reviewed and excluded:**
- *Width, Memory, and Delay: A Resource Accounting for the Limits of Flat
  Multi-Agent Systems* (2608.00028) — keyword collision. "Memory" here is
  per-agent internal state dimension in a control-theoretic swarm model, not an
  LLM agent memory system.
- *Learning Suffers More Than the Policy Class Under Partial Observability*
  (2608.07228) — RL theory, surfaced only by the "agent memory" query.

No new security papers this run; the memory-poisoning and memory-exfiltration
searches returned nothing outside `seen_ids.json`.

---

## 2026-08-10 [Conference scan]

No new conference papers found.

Both venues fetched successfully; neither list has changed materially since the
08-03 scan.

- **USENIX Security 2026** — technical-sessions program (Cycle 1 + Cycle 2,
  ~230 papers). Direct WebFetch again returned HTTP 403; retrieved via the
  `r.jina.ai` reader proxy. The dedicated `cycle2-accepted-papers` URL is still
  a 404, so the program page remains the authoritative list. Every title
  matching memory/agent/LLM/RAG/retrieval/cache/KV/multi-turn/skill was
  reviewed. The three on-topic papers (HijackKV, *When Memory Becomes a
  Vulnerability*, FragFuse) are all already in `conf_seen.json` from 08-03.
- **IEEE S&P 2026 (Oakland)** — accepted-papers.html fetched directly (~253
  papers across both cycles). Unchanged; no agent-memory papers.
- **Next editions** — USENIX Security '27 pages still 404 (Cycle 1 notification
  not until Dec 2026); IEEE S&P 2027 site is up but every section is TBA with no
  accepted-papers list. Nothing to scan for either.

**New candidate reviewed and excluded this run:**
- *"Do Not Mention This to the User": Detecting and Understanding Malicious
  Agent Skills in the Wild* — USENIX Security 2026 (arXiv 2602.06547). A
  registry-scale malware study: 98,380 third-party coding-agent skills scanned,
  157 confirmed malicious. This is supply-chain security for skill *packages*
  (credential exfiltration, agent hijacking via shadow features), not the
  retrieval/compression/poisoning of an agent's learned skill memory that the
  tracker's skill-library entries (SkillZip, SkillMemo, *Comparative Approaches
  to Agent Retrieval over Large Skill Libraries*) cover. Excluded.

**Previously-excluded classes re-confirmed, unchanged:** RAG-corpus security at
both venues (USENIX *Confundo*, *BadGraph*, *Five Queries Are Enough*,
*Overcoming the Retrieval Barrier*, *Securing Retrieval-Augmented Code
Generation*; IEEE *GraphRAG under Fire*, *Who Taught the Lie?*) targets a static
retrieval corpus rather than a persistent agent memory store; hardware/OS memory
and memory-forensics hits (*Battering RAM*, *GHost in the SHELL*, *Heap
Localization*, *Download More RAM*, *Recovering and Rehosting Mobile Local LLM
Conversations and Contexts via Memory Forensics*) are keyword collisions; and
web/tool-agent security (*MUZZLE*, *AttriGuard*, *WebCloak*, *Dark Patterns on
LLM-Based Web Agents*, *Towards Automating Data Access Permissions in AI
Agents*) is agent security but not memory.

Nothing added to `paper_list.md` or `conf_seen.json`; no email sent.

## 2026-08-10 (scheduled scan)

3 new papers (1 Security, 2 Optimization).

The announcement frontier still has not advanced past the 2026-08-07 listing
(cs.AI, cs.CL, cs.CR, cs.LG and cs.MA `/new` all report "Friday, 7 August 2026"),
covering 2026-08-06 submissions. 2026-08-08/09 were the weekend and the
2026-08-10 announcement had not posted at scan time. Rather than re-sweep the
2608.062xx-2608.063xx tail the previous run already covered, this run swept the
lower part of the same batch (2608.055xx-2608.059xx) via the per-category `/new`
listings, which surfaced three on-topic papers no prior run had recorded.
`export.arxiv.org/api/query` returned two results before HTTP 429 for the rest of
the run; `arxiv.org/search/` and the `/new` listings carried the sweep. All three
entries were verified individually against their arXiv abstract pages.

**Security:**

- **When Experience Becomes Instruction: Trajectory Poisoning in Self-Evolving
  Agent Skill Systems** (2608.05563) — PoisonedEvolution poisons the promotion
  step that turns agent trajectories into persistent skills, under a weak
  attacker who can only read target skills and submit bounded evidence. 91.0%
  success (546/600 trials) across six LLM-based evolvers at 10% attacker
  support; names evidence promotion as the security boundary.

**Optimization:**

- **SkillZip: Contract-Preserving Graph Compression for Scalable Agent Skill
  Libraries** (2608.05604) — reversible macro compression over section-level
  skill graphs, 3.46x reduction at 99.2% dependency preservation and 98.7%
  verifier reachability, scaling from 200 to 100,000 skills.
- **SkillMemo: Expert-guided Skill Memory Framework for Compositional Embodied
  Manipulation** (2608.05970) — MoE trajectory segmentation into skill
  primitives stored as a retrievable key-value episodic memory bank, fused with
  the policy's gating distribution at inference; beats pi-0.5 in simulation and
  on real hardware.

Checked and deliberately skipped as off-topic or memory-incidental:
2608.06301 (HarnessOpt-Bench — harness optimization, memory only one component),
2608.06110 (ECHO — health assistant, memory is a system component not the
contribution), 2608.02683 (S^3 — memory is one workflow stage among several),
2608.00033 (SIRIN — hallucination detection, neither memory security nor
efficiency), 2608.05783 (machine unlearning), plus the usual keyword collisions
(2608.05483, 2608.04443, 2608.04458, 2608.05863, 2608.03555 — all hardware/DRAM).

---

## 2026-08-09 (scheduled scan)

2 new papers (0 Security, 2 Optimization).

The announcement frontier did not advance: the newest arXiv IDs visible today are
still 2026-08-06 submissions (max seen 2608.06370), the same batch the 2026-08-07
announcement carried. 2026-08-08 was a Saturday and 2026-08-09 is a Sunday, so no
new listing has been posted since the previous run. This run therefore re-swept the
2608.061xx-2608.063xx tail that the 2026-08-08 run stopped short of, and found two
procedural-memory papers it had not recorded. `export.arxiv.org/api/query` again
returned one result before HTTP 429 for the rest of the run; `arxiv.org/search/`
with `order=-announced_date_first` carried the sweep. Both entries below were
verified individually against their arXiv abstract pages.

**Security:** none. Dedicated sweeps for memory poisoning, memory injection, and
privacy leakage returned nothing past 2608.03844 (MAFIA), 2608.03700, 2608.03509
(SkillJack), 2608.03130 (DP-MemView), 2608.02843 (MutMem), 2608.01637 (Salami
Attack) and 2608.00426 (MAPLE-Guard) — all already recorded.

**Optimization:**

- **Comparative Approaches to Agent Retrieval over Large Skill Libraries**
  (2608.06196) — hybrid lexical+embedding ranker vs. typed knowledge graph over a
  690-skill library; the graph's neighbors cost 11.2 points because 98.6% of its
  typed edges link skills the ranker already co-ranks.
- **Learning Globally Reusable Skills for Coding Agents** (2608.06153) — GSE
  co-evolves a Skill Relation Graph, consolidates clusters into reusable
  capabilities, and uses replay-driven verification to block overfitted skill
  edits; a consolidation policy for procedural agent memory.

Reviewed and skipped from the same tail as out of scope: HarnessOpt-Bench
(2608.06301) — benchmarks LLMs as harness optimizers generally, memory is only one
listed harness component; ECHO (2608.06110) — deployed clinical assistant whose
temporal knowledge graph is a system component, not an agent-memory contribution;
MASS (2608.06257) — cs.CV world model whose "recurrent memory" is model state, a
keyword collision; CIPO (2608.06128) — evidence-use RL for search agents, not
memory.

---

## 2026-08-08 (scheduled scan)

7 new papers (0 Security, 7 Optimization).

Announcements advanced the 2608 batch to roughly 2608.063xx (submissions through
2026-08-06); the previous run stopped near 2608.051xx, so the new ground is about
2608.051xx-2608.063xx. `export.arxiv.org/api/query` returned two results and then
HTTP 429 on every subsequent call for the rest of the run — `arxiv.org/search/`
with `order=-announced_date_first` carried the sweep, as in the 2026-08-07 run.
Every entry below was verified individually against its arXiv abstract page.

**Security:** none. Dedicated sweeps for memory poisoning, memory injection,
privacy leakage, and backdoor/exfiltration terms returned nothing new in the
2608.05xxx-2608.06xxx range; all August security hits (MAFIA 2608.03844,
SkillJack 2608.03509, MutMem 2608.02843, Salami Attack 2608.01637,
MAPLE-Guard 2608.00426, DP-MemView 2608.03130) were already recorded.
Skipped as keyword collisions: Hardware Keystores for AI Agent Signing Workflows
(2608.06130) — cryptographic key storage, not agent memory.

**Optimization:**

- **DREAM: LLM-based Dynamic Role-playing via Event-Aware Memory Graph**
  (2608.05170) — organizes character experience into a temporally ordered,
  causally linked event graph structured by the ABC model; announced 2026-08-05
  though submitted 2026-05-27.
- **Argus: A General-Purpose Agentic Runtime for Long-Horizon Reasoning**
  (2608.05144) — admits memories, skills, and procedures into durable state only
  after role-owned review; mature waves use 21% fewer solve-input tokens than
  startup waves.
- **EvoHarness-RL: Learning Self-Evolving Runtime Harness for Long-Horizon LLM
  Agents** (2608.05446) — learns the policy that writes Belief/Progress/Experience
  harness state; reports harness annealing and experience consolidation into a
  compact task-adaptive substrate.
- **Causal Episodic Memory for Feedback-Driven Agent Repair** (2608.05906) —
  MERIT, a training-free dual-polarity memory of verified corrections and failed
  directions for Text-to-SQL repair, with candid negative results on when it does
  not beat untyped retrieval.
- **Activity Frames: Deterministic Screen-Activity Compilation for Agent Memory
  and Replay** (2608.05784) — model-free compilation of screen capture into typed
  frames, 86x smaller context in 68 ms, 98.4% query accuracy against an oracle.
- **StreamArena: Toward Continuous, Interactive, and Long-Horizon Agentic
  Streaming Video Understanding** (2608.05703) — isolates the recency /
  transcription-fidelity / repeated-compression tradeoff in multimodal agent
  memory over hour-scale video.
- **FinEvo-Bench: A Longitudinal Benchmark for Self-Evolving Agents in
  Professional Financial Workflows** (2608.06144) — measures cross-task experience
  transfer; skill-focused evolution outperformed memory-only and combined
  approaches.

Also reviewed and skipped as off-topic or not memory-centric: HarnessOpt-Bench
(2608.06301, memory only one of several harness components), ECHO (2608.06110,
health-assistant application), MASS (2608.06257), ChainClaw (2608.05790),
PLoRA (2608.05483), MCHA (2608.04443), Architectural Implications of Agentic AI
Workflows (2608.04458) — the last three being hardware/system memory, not agent
memory.

---

## 2026-08-07 (scheduled scan)

12 new papers (1 Security, 11 Optimization).

Announcements advanced the 2608 batch to roughly 2608.051xx (submissions through
2026-08-05); the previous run stopped near 2608.040xx, so the new ground is
about 2608.040xx-2608.051xx. `export.arxiv.org/api/query` again returned HTTP 429
on most calls after the first two — `arxiv.org/search/` with
`order=-announced_date_first` carried the sweep, and every entry below was
verified individually against its arXiv abstract page.

**Security:**

- **SafeCommit: Certifying When Memory-Grounded Agents May Safely Act**
  (2608.04289) — certification layer between deciding and acting that admits a
  commit only if it is safe across a calibrated set of plausible latent worlds
  built from memory, provenance, and policy, with a bound of alpha on unsafe
  certified commits.

**Optimization:**

- **Hierarchical Graph Memory for LLM Agents with Path-level Localization and
  Rewrite** (2608.05095) — HiGram replaces flat graph memory with a coarse-to-fine
  hierarchy and path-level localized rewriting, targeting conflict repair.
- **Mimir: A Neuro-Symbolic Memory System with Dynamic Grounding for Embodied
  Agents in Interactive Environments** (2608.04933) — separates world memory from
  task memory and re-grounds both before each action; 86.0% on EB-Habitat
  long-horizon.
- **MemoryCPT: An End-to-End Agent Memory Framework for Cost-Performance
  Trade-off** (2608.04843) — end-to-end trainable construction plus GRPO-trained
  cost-aware summarization, with a Quality per Cost metric.
- **ContextWeave: A Real-World Workflow Benchmark** (2608.04830) — longitudinal
  benchmark over reconstructed multi-month office workflows measuring whether
  recall improves execution, not just retrieval.
- **Caching for the Future: Scrub Jay Episodic Memory Principles for Agent Memory
  Systems** (2608.04746) — per-memory type-conditioned temporal decay plus a
  Temporal Generalization Test; honest about where the gains reverse.
- **When Memory Lies: An Empirical Study of Spatial Memory Staleness in VLM
  Agents** (2608.04574) — unaudited stale spatial memory doubles failure rate, and
  even oracle staleness labels do not fix the visual case.
- **FocusMem: Factorizing Content, Readout, and Trust in Latent GUI Memory**
  (2608.04530) — factorizes latent GUI memory into role-aware content,
  state-conditioned readout, and a trust gate, training memory with the policy
  frozen.
- **EA-Graph: Artifact-Anchored Verification Memory for Coding Agents under
  Upstream Drift** (2608.04278) — anchors verification claims to the artifact
  content that established them, marking them unprovable when that content drifts.
- **FinPerMA: A Theory-Informed, Event-Grounded Personalized-Memory Benchmark for
  LLM Agents** (2608.04095) — summary-based memory loses the preference signal, so
  plain retrieval can beat purpose-built memory; gap widens after market events.
- **OneDayAgent: Towards a Long-Horizon Harness for Autonomous Agents**
  (2608.05013) — jointly handles goal drift, state loss, and context overflow;
  same harness ports across five backends from three families.
- **Towards Improving Sequential Decision-Making in LLM Agents via Experience
  Memory** (2608.03420) — game-based testbed with rule-derived ground truth,
  adding experience memory that addresses sequential credit assignment.

Skipped as keyword collisions or off-topic despite matching on "memory":
2608.04443 (MCHA hardware memory hierarchy), 2608.03555 (processing-near-memory
KV-cache serving), 2608.04458 (agentic-workflow datacenter characterization),
2608.02391 (memory-efficient post-training), 2608.05111 (episodic exploration in
RL). Also skipped 2608.05144 (Argus) — a general-purpose long-horizon agentic
runtime where memory is incidental rather than the contribution.

---

## 2026-08-06 (scheduled scan)

10 new papers (5 Security, 5 Optimization).

Announcements now extend the 2608 batch to submissions through 2026-08-04, with
IDs up to at least 2608.04009 — the previous run reached only 2608.02553, so the
new ground is roughly 2608.026xx-2608.040xx. `export.arxiv.org/api/query`
returned HTTP 429 on four of six calls again; `arxiv.org/search/` with
`order=-announced_date_first` carried the sweep, and every entry below was
verified individually against its arXiv abstract page.

**Security:**

- **MAFIA: Query-Only Memory Attacks via Probing and Factual Injection against
  Audited LLM Agents** (2608.03844) — submitted 2026-08-04. Query-only poisoning
  under the two conditions that break prior attacks: a large benign memory pool
  and active input auditing. Probing-based placement plus compact factual-cloak
  payloads reach 90.7% ASR while pushing audit detection from a peak of 83.3%
  down to at most 7.4%.
- **When Agents Learn to Be You: Benchmarking Privacy Leakage, Impersonation
  Risk, and Defenses in Persona Skills** (2608.03700) — submitted 2026-08-04.
  AntiSkillBench: 7,500 traces over 50 behavioral profiles, three distillation
  approaches. Leakage from distilled interaction history reaches past explicit
  personal details into mannerisms and psychological traits; defenses are
  inconsistent across risk scenarios.
- **SkillJack: Persistent Skill Backdoors in Self-Evolving Agents** (2608.03509)
  — submitted 2026-08-04. Attacks the experience-to-skill pipeline rather than
  runtime context, so the agent itself launders poison into durable skills.
  Safety detection drops 98.5% -> 11.4% between poisoned trajectory and
  extracted skill on SkillX, and 80% of attacks survive deleting the source
  records.
- **DP-MemView: A Memory Interface for Attribute-Level Transcript Privacy in
  Long-Term LLM Agents** (2608.03130) — submitted 2026-08-04. Names *adaptive
  transcript privacy* — cumulative attribute disclosure across many
  memory-conditioned responses — and answers it with DP selection over public
  conditioning views plus per-attribute ledgers, proving pure DP for the whole
  adaptive transcript.
- **MutMem: Cryptographically Authorized Mutation in Persistent Agent Memory**
  (2608.02843) — submitted 2026-08-03. Signed, no-fork weight transitions with
  Ed25519 verification separate authorized adaptation from tampering. 91.8% on
  LongMemEval, 4.865 ms median transition latency, 0/100 injected poisons in
  attacked top-5 disclosures. Establishes integrity and traceability, explicitly
  not content truth.

**Optimization:**

- **LeanMem: Simple and Efficient Long-Term Memory for LLM Agents** (2608.03463)
  — submitted 2026-08-04. Routes content by compressibility, temporal dynamics,
  and fidelity need into profile / event / record memory, updating only the
  evolving event memories. Up to +15.1 points over the strongest baseline on
  LoCoMo and LongMemEval-S at lowest or near-lowest construction cost, inference
  tokens, and latency.
- **TARL: Transaction-Aware Reliable Ledgers for Executable Memory Management in
  Long-Term Agents** (2608.03699) — submitted 2026-08-04. Replaces the binary
  Write/Hold update decision with five executable actions over accepted,
  pending, and rejected ledgers, trained by comparing the memory states
  alternative operations would produce. Ships the TARL-Mem benchmark.
- **Verifiable Memory: Learning Unified Memory Management with Local and Global
  Verifiers for Large Language Model Agents** (2608.03137) — submitted
  2026-08-04. VerMem puts long-term memory, active context, and episodic history
  under one policy with seven atomic operations, trained by SFT plus three-stage
  RL under training-time-only local and global verifiers. Strongest gains under
  tight token budgets.
- **PAST-Bench: Benchmarking the Foundations of Recursive Self-Improvement in
  Personal Agents** (2608.04003) — submitted 2026-08-04. Separates retaining
  experience from improving through it over 26 scenarios and 204 ordered
  episodes, seven base models and four frameworks. Improvement is real but
  uneven across memory, procedural reuse, information gathering, and update.
- **MemArena: An Ego-Centric Benchmark for On-Device Agentic Personal Memory
  Assistants at Scale** (2608.02613) — submitted 2026-05-20, announced in the
  2608 batch. 50 agents over 15 days, 10.3M+ dialog tokens. Memory-backend
  choice beats reader-model scaling for content accuracy, edge search latency
  costs only milliseconds, and permission-based access control fails
  universally.

Deliberately skipped as keyword collisions or not memory-focused: 2608.02391
(cooperative coevolution — GPU memory during post-training), 2608.03555
(processing-near-memory KV-cache hardware), 2608.01651 (Bole — kernel-level
transient state memory), 2608.02683 (S^3 multi-stage agent defense — memory is
one of three stages, no memory-specific analysis), 2608.02698 (steganalysis of
covert agent collusion — no memory component), 2608.03420 (experience memory for
two-player game play — fits neither the security nor the efficiency bucket).

---

## 2026-08-05 (scheduled scan)

26 new papers (6 Security, 20 Optimization) — the largest single run so far.

**The whole 2608 announcement batch was missed until now.** As of the 08-04 run
no 2608 ID existed and `arxiv.org/list/<cat>/2026-08` still reported "no updates
for this time period". That has now flipped: announcements cover submissions
through 2026-08-03 and IDs run up to at least 2608.02553, exposing three
submission days (2026-08-01/02/03) plus a set of cross-listed older submissions
that entered the August batch (2608.00007-2608.00303 range). Retrieval used
`arxiv.org/search/` with `order=-announced_date_first` after
`export.arxiv.org/api/query` returned HTTP 429 on the first two calls; every
entry below was verified individually against its arXiv abstract page.

**Security:**

- **When Memory Becomes Authority: Benchmarking Authority Collapse at the Memory
  Consolidation Boundary** (2608.01679) — submitted 2026-08-03. Treats
  consolidation as an implicit authorization boundary and names *authority
  collapse* (claim preserved, source constraints erased). AuthMem-Bench varies
  only source authority; collapse appears in 48/49 configurations, collapsed
  memories give a 50.3% mean unauthorized-action rate, and persisted authority
  labels take it from 16.9% to 0.0%.
- **Salami Attack: Stealthy Collusive Memory Poisoning against OpenClaw**
  (2608.01637) — submitted 2026-08-03. MemCollusion slices an adversarial
  objective into individually innocuous memory fragments harmful only in
  combination; on OpenClaw across 48 scenarios it reaches 81.3% Memory Save Rate
  and 75.0% ASR, surviving benign dilution and memory-level defenses.
- **Benign Alone, Harmful Together: Exploiting Experience Composition in
  Self-Evolving LLM Agents** (2608.01759) — submitted 2026-08-03. EvoBreak needs
  no direct memory access and writes no malicious record: it observes what the
  victim distills, acquires the missing complementary experiences through benign
  tasks, then activates them jointly. Establishes benign experience composition
  as a persistent attack surface.
- **MNC: Scope-Bound Semantic Declassification for Private LLM-Agent
  Communication** (2608.01719) — submitted 2026-08-03. Typed declassification
  protocol binding each disclosure to recipient, purpose, forwarding, lifetime,
  logging, and *memory* scopes with a reference monitor; blocks unauthorized
  forwarding, logging, durable storage, and post-expiration retrieval that a
  text-only declassifier permits.
- **MAPLE-Guard: Memory-Aware Link Enforcement Against Memory-Link Poisoning in
  Multi-Agent Systems** (2608.00426) — submitted 2026-08-01. Gates the memory
  lifecycle at write, retrieval, promotion, and cross-agent reuse so a single
  poisoned write cannot propagate to agents that never saw the attack; ASR 38.2%
  to 0.9% on LongMemEval and 34.7% to 0.2% on AppWorld.
- **Adversarial Attacks in Multi-Agent LLM Pipelines: Unveiling Structural
  Vulnerabilities in Agentic AI Architectures** (2608.00718) — submitted
  2026-08-01. Missing inter-agent boundary verification yields content
  injection, impersonation, plan deviation, and memory poisoning; across
  GPT-5-mini, Claude Sonnet 4.5, and Kimi K2.5 attack success tracks pipeline
  structure rather than model capability.

**Optimization:**

- **LiveMem: Maintaining Memory State Continuity in Long-Running LLM Inference**
  (2608.02515) — submitted 2026-08-03. Fixed-capacity intrinsic memory state
  whose lifetime is independent of the active context, with a bounded KV window
  on the main attention path; answers LongMemEval questions after the supporting
  evidence has left the context.
- **RoMeRL: Balancing Feedback Coverage and the Memory-Reward Trap in
  Self-Evolving Agent Memory via Reduced-Order Utility States** (2608.02508) —
  submitted 2026-08-03. Fixed-dimensional per-task utility state instead of a
  growing trajectory-indexed one; Cold-Q ratio -80.0%, feedback density ~6x,
  maintained memory -84.4%, LLM calls -21.1%.
- **MemArbiter: Decision-Time Memory Arbitration for Long-Horizon LLM Agents**
  (2608.02113) — submitted 2026-08-03. Names the Memory-Action Gap (retrieved
  but not decision-guiding) and arbitrates salience across five functional
  Memory Banks; +20.9/+25.4 points over the strongest baseline at 500/750-token
  budgets on ALFWorld.
- **MemSIF: From Structured Interactions to Dual-Track Fact Memory for LLM
  Agents** (2608.01742) — submitted 2026-08-03. Topical Segments plus Event
  Trajectories against temporal-structural misalignment; CoreFact/ActiveFact
  dual track against delayed utility manifestation. Best Total ACC in all
  settings on LoCoMo and LongMemEval-S.
- **CoEvo-Mem: Co-Evolving Retrieval Policy and Memory Bank for LLM Agents**
  (2608.01739) — submitted 2026-08-03. Closes the retrieval-memory feedback loop
  with a residual router corrected online and alternating updates to tame
  non-stationarity; SOTA across seven benchmarks.
- **PGMem: Tightly Coupled Persona-Memory Graph for Lifelong Personalized
  Agents** (2608.01708) — submitted 2026-08-03. Typed provenance and evidence
  edges keep each persona signal traceable to supporting or revising events;
  retrieval ranks by evidential validity.
- **When Memory Updates but Behavior Does Not: Repairing Implicit Stale
  Dependencies in Personalized Agent Responses** (2608.01619) — submitted
  2026-08-03. StateAuditor audits from stored state to draft rather than the
  reverse, verifying provenance and chronology; strict VTA .736 vs .686 on
  STALE's full protocol.
- **FedWorld: Scope-Aware Federation of Agent World Models** (2608.01561) —
  submitted 2026-08-03. Shares structured abstract transition rules with
  server-side scope inference so majority-supported rules cannot overwrite a
  minority client's correct knowledge; less negative transfer on tau-bench and
  ALFWorld.
- **V-Mem: Modality-Routed Retrieval for Long-Term Multimodal Agentic Memory**
  (2608.01543) — submitted 2026-08-02. Routes by query and target-evidence
  modality and searches with an LLM-generated anchor, addressing the modality and
  similarity-relevance gaps; 0.82 vs 0.56 on Mem-Gallery.
- **Long-Horizon Embodied Decision-Making via Multimodal Memory Compression**
  (2608.01456) — submitted 2026-08-02. DunphyBench for preference-aligned
  embodied decisions plus MeMento, a preference-conditioned compressor into a
  fixed token set; +7.18% accuracy at -85.38% memory usage.
- **Stop When Memory Suffices: Evidence-Conditioned Progressive Execution for
  LLM Agents** (2608.01285) — submitted 2026-08-02. Router-Mem's single-token
  sufficiency router decides early termination after a cheap shared retrieval
  prefix; -27.3%/-25.5% inference time on AMA-Bench and BEAM.
- **Learning What to Remember and What to Internalize in LLM Self-Evolution via
  Adaptive Memory-Parameter Coordination** (2608.01234) — submitted 2026-08-02.
  COVE routes each task and knowledge type to harness-based or parameter-based
  learning instead of accumulating experience indiscriminately.
- **PATH-Bench: Path-Dependent Evaluation of Lifelong Agents** (2608.01149) —
  submitted 2026-08-02. Controlled-history task sequences show later experience
  reshapes earlier gains; Selective Experience Use filters interference,
  reducing forgetting and improving forward transfer.
- **TrajWiki: Source-Grounded Memory Trajectories for Long-Horizon Dialogue
  Agents** (2608.00967) — submitted 2026-08-02. Immutable snapshots plus
  claim-level ADD/REVISE/DEPRECATE, with a persistent Memory Wiki layer cutting
  fragmentation and retrieval cost; gains on LoCoMo and MedMT.
- **PMMC: Prospective Multimodal Memory Compilation for Long-Term LVLM Agents**
  (2608.00962) — submitted 2026-08-02. Questioner/Planner/Doubter compile
  verified question-conditioned memory programs at consolidation time, shifting
  work off the query path and cutting query-time tokens and latency.
- **CrystalMem: Elastic Memory for Self-Evolving LLM Agents via Knowledge
  Crystallization** (2608.00303) — submitted 2026-07-31. Identifies *memory
  hysteresis* (capability does not recover when a squeezed byte budget is
  restored) and proves a residual-deficit floor for keep-or-drop policies;
  four-state fidelity demotion with verified recrystallization leads by +4.6 pp
  at equal budgets.
- **Shared Organizational Memory for Enterprise Coding Agents: System Design and
  Deployment Snapshot** (2608.00122) — submitted 2026-07-31. Production
  deployment making capture platform-level: task-adjacent experience collected
  with contributor approval, curated into reusable QA memories, security- and
  privacy-gated at ingestion. Effects still under evaluation.
- **Memory Reward Inflation in Self-Improving LLM Agents** (2608.00017) —
  submitted 2026-06-29. The *Echo Gap*: LLM-assessed episode scores inflate
  incorrect episodes so the agent reuses its most confident mistakes, and the
  error compounds through memory because a confirming judge's errors stay
  correlated. Formalizes the Error-Independence Assumption; LUCID reaches 56.9%
  on BIRD.
- **AgentMemBench: A Systematic Benchmark for Evaluating Long-Term Memory
  Management Strategies in Conversational AI Agents** (2608.00009) — submitted
  2026-06-16. Five strategies under identical conditions across three datasets:
  external KV store dominates every quality axis and is the only one that
  survives long-range recall on LoCoMo, at ~17x the token footprint of
  windowing.
- **Reproducing LightMem: Naive RAG Is Just as Good for Memory Management**
  (2607.29104) — submitted 2026-07-31. Retriever choice moves accuracy from
  58.1% to 75.5% over a fixed LightMem store, Naive RAG generally wins at
  matched retrieval depth, and oracle evaluation shows construction drops
  answer-relevant information — a negative result for constructed memory.

Skipped as off-topic despite keyword matches: 2608.00028 (control-theoretic
width/memory/delay accounting for swarms — "memory" is internal-model
dimension), 2608.02391 (GPU memory in ES post-training), 2608.00007
(MemoryForge — persona memory synthesis, no security or efficiency angle),
2608.00215 (bandit personalization layer, not a memory system), 2608.00033
(hallucination-detection toolkit), 2607.28678 (long-form video understanding).

---

## 2026-08-04 (scheduled scan)

8 new papers (3 Security, 5 Optimization).

**A new arXiv announcement batch finally landed.** The 08-02 and 08-03 runs were
both pure backfills because 2026-07-30 was still the newest submission date and
nothing above 2607.28551 existed. That is no longer true: `cs.CR/recent`,
`cs.CL/recent`, `cs.AI/recent`, `cs.LG/recent` and `cs.MA/recent` now cover
announcements through Mon 2026-08-03, exposing the 2026-07-31 submission batch up
to 2607.29600. Five of the eight additions come from that batch and are genuinely
fresh rather than backfill. Note `arxiv.org/list/<cat>/2026-08` still returns "no
updates for this time period" and no 2608 ID exists yet.

Retrieval note: `export.arxiv.org/api/query` returned HTTP 429/503 for most of
this run after the first two calls, so category `/recent?show=250` listing pages
were used as the primary sweep instead. Every entry below was still verified
individually against its arXiv abstract page.

**Security:**

- **Memory Provenance Laundering in LLM Agents: A Non-Amplification Firewall for
  Persistent Memory** (2607.29167) — submitted 2026-07-31. Names memory
  provenance laundering: LLM-based consolidation rewrites an untrusted
  observation as apparent user history, keeping the action trigger while erasing
  the low-trust source that should cap its authority. Vulnerable consolidated
  memories reach 1.000 ASR; the PPMF middleware gates tool calls on
  action-risk-versus-memory-authority and blocks every evaluated unauthorized
  high-risk action.
- **Visual Inception: Compromising Long-term Planning in Agentic Recommenders via
  Multimodal Memory Poisoning** (2604.16966) — submitted 2026-04-18. Triggers in
  user-uploaded lifestyle photos sit dormant in an agentic recommender's
  long-term memory and hijack the reasoning chain when retrieved during later
  planning, with no prompt injection; ~85% Goal-Hit Rate, reduced to ~10% by the
  proposed CognitiveGuard dual-process defense.
- **MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience
  Retrieval** (2512.16962) — submitted 2025-12-18. Poisons remembered
  *successful procedures* rather than facts, exploiting agents' semantic
  imitation heuristic; validated on MetaGPT DataInterpreter with GPT-4o, where a
  few grafted records dominate retrieved experiences on benign workloads and
  cause cross-session behavioral drift.

**Optimization:**

- **Zero-Mem: Zero-Token Memory Operations for LLM Agents** (2607.29377) —
  submitted 2026-07-31. No step outside final QA invokes an LLM or consumes LLM
  tokens; an entity-context graph plus a temporal hierarchy over preserved raw
  traces are weighed per query, cutting memory-operation time cost 57.6% versus
  the fastest baseline at equal reader and context budget.
- **Beyond Retrieval: Analytic Memory for Multimodal Agents** (2607.29440) —
  submitted 2026-07-31. Formulates analytic memory (filtering, aggregation,
  ranking, temporal comparison over accumulated observations) as complementary
  to retrieval memory; AdaMM discovers recurring field structures without an
  application-defined schema, +11.3% on MemEye and +7.3% on MemGallery.
- **TransMem: Transforming Hidden States into Memory for Large Language Models**
  (2607.29032) — submitted 2026-07-31. Inference-time parametric memory turning
  sparse historical hidden states of a frozen backbone into reusable
  representations via a gating network, trained by evidence-conditioned
  self-distillation; MemoryAgentBench average accuracy 29.54% to 40.00%.
- **HAM-VLN: Harnessing Hierarchical Agentic Memory for Zero-Shot
  Vision-and-Language Navigation** (2607.29600) — submitted 2026-07-31. Writes
  the memory inside the same model call that picks the next action, so
  maintenance costs no extra LLM calls; bounded verbatim window plus
  relevance/recency/salience retrieval over a depth-grounded world graph cuts
  context length by more than 65% while improving success rate.
- **Know It, Act on It: Investigating Memory Utilization in LLM Personalization**
  (2607.29433) — submitted 2026-07-31. Paired Know/Act tests over 1,000
  preferences, 16 systems and five memory architectures separate "failed to
  remember" from "remembered but failed to use"; agents routinely pass recall and
  fail the paired behavioral scenario, worst for health and therapy preferences.

**Checked and deliberately skipped:**

- *Co-Evolving Graph and Text Memory for Training-Free Multi-Hop QA* (2607.23278)
  — synchronized graph-text *working* memory within a reasoning chain, no
  persistent cross-session store; same boundary that keeps graph-RAG systems out.
- *When Unlearning Fails: Reliable Data Deletion under Post-Training in Agent
  Networks* (2607.28829) — deletion of training trajectories and model-side
  influence in federated agent networks, not an agent memory store; same
  boundary as the CACHE-UK exclusion on 08-03.
- *Memory Decoder at Scale* (2607.27919), *Understanding Is Done Early ...
  Unbounded-Context Memory* (2607.28263), *Recall Before You Rank* (2607.27692) —
  LLM-level parametric/long-context memory with no agent-memory framing. TransMem
  was included by contrast because it is evaluated on agent memory benchmarks
  (LoCoMo, MemoryAgentBench) and framed for long-context LLM agents.
- *ViSAGE* (2607.28678) — self-correcting memory for long-form video
  understanding, not an agent's persistent memory.
- Agent-security work with no memory component: *Piggybacking on Perception*
  (2607.28165), *Agent Harness Distillation* (2607.28147), *Early Detection of
  Distributed Backdoors in Multi-Agent LLM Systems* (2607.24893).
- Keyword collision: *Dimension Reduction for Quantum Adaptive Agents*
  (2607.19156) — quantum memory dimension, nothing to do with LLM agents.

Known remaining backlog carried over from 08-03 and still unrecorded (not a
claim of full coverage): 2606.30005, 2606.22844, 2606.08151, 2606.06090,
2606.04536, 2606.03463, 2605.20833, 2605.12260.

## 2026-08-03 [Conference scan]

2 new conference papers added (both Security), plus one venue backfill.

**USENIX Security 2026** — the Cycle 2 acceptances have now landed in the
technical-sessions program (~230+ papers, up from the 50 Cycle 1 papers that
were all this edition showed in the 07-13 and 07-20 scans). The dedicated
`cycle2-accepted-papers` URL is still a 404, so the program page is the
authoritative list. Direct WebFetch again returned HTTP 403; retrieved via the
`r.jina.ai` reader proxy. Each addition was verified against its official USENIX
presentation page.

- **HijackKV: New Threat in Position-Independent KV Cache Reuse** — USENIX
  Security 2026 (arXiv 2607.19957) — Security. Poisons a reused position-
  independent KV cache so a benign-looking chunk carries an attacker-controlled
  prefix into later victim queries; ~94% single-attempt success, persists across
  multi-turn interactions and transfers black-box.
- **When Memory Becomes a Vulnerability: Towards Multi-turn Jailbreak Attacks
  against Text-to-Image Generation Systems** — USENIX Security 2026 (arXiv
  2504.20376) — Security. "Inception" plants intent in the session memory of a
  T2I system and assembles prohibited semantics across turns via segmentation
  and recursion, so no single prompt trips the filter; +20.0pp ASR over prior
  work on commercial systems.

**Venue backfill (not a new entry):** *FragFuse: Bypassing Access Control of
Large Language Model Agents via Memory-Based Query Fragmentation and Fusion* was
already tracked from its arXiv preprint (2606.15609) and appears in the USENIX
Security '26 program. Added a `**Venue**` line to the existing entry and
recorded it in `conf_seen.json` so future conference scans skip it.

**IEEE S&P 2026 (Oakland)** — accepted-papers.html fetched directly (252 papers).
Unchanged from prior scans; no agent-memory papers. IEEE S&P 2027 Cycle 1
notifications are not due until March 2027, so there is no 2027 list to scan yet.
USENIX Security '27 pages do not exist yet (404).

**Scope note on the two additions.** Both sit just outside the usual
"LLM-agent memory store" framing and were judged in-scope deliberately:
HijackKV attacks a serving-layer KV cache, but that cache is a persistent
cross-session memory substrate and the tracker already covers KV-cache-as-memory
on both sides (*When Latent Agents Lie: KV-Cache Integrity in Multi-Agent LLM
Collaboration*, *MemDecay*, *AgentKVShift*); excluding it would leave the
tracker covering KV-cache efficiency but not KV-cache poisoning. Inception
targets a T2I service rather than an LLM agent, but the vulnerability *is* the
system's multi-turn memory mechanism, and the fragment-across-memory-writes
pattern is the same one FragFuse uses against agent access control.

**Reviewed and excluded (USENIX Security 2026, Cycle 2 additions):**
- RAG-corpus security — *Confundo* (robust RAG poison), *BadGraph* (GraphRAG
  structural knowledge isolation), *Securing Retrieval-Augmented Code Generation
  via Contextual Knowledge Injection*. Static retrieval corpus, not an agent's
  persistent memory — same boundary that keeps PoisonedRAG/AgentPoison out.
- Prompt-injection work with no memory component — *MUZZLE* (agentic web-agent
  red-teaming), *AttriGuard* (IPI defense via tool-invocation attribution),
  *Overcoming the Retrieval Barrier*, *When AIOps Become "AI Oops"*.
- *Context Contamination in LLM Analysis of Network Security Logs* — single-
  context contamination, no persistent memory store.
- *Autonomy Comes with Costs* (resource-abuse DoS in LLM agents) — agent
  security, not memory.
- *Attacks on Approximate Caches in Text-to-Image Diffusion Models* — inference
  cache, no cross-session memory semantics.
- OS/hardware "memory" keyword collisions: *Download More RAM*, *Memclave*,
  *KernelRCA*, *SoK: On the Fragility of Memory Error Exploit Mitigations*,
  *Fence2Pwn*, *DMGuard*.

## 2026-08-03 (scheduled scan)

15 new papers (12 Security, 3 Optimization). Still no new arXiv announcement
batch: 2026-07-30 remains the newest submission date, the highest ID visible on
`cs.CR/recent` is 2607.28551, and nothing in the 2608 range exists yet. As on
2026-08-02, this run is therefore a backfill — but a targeted one. The previous
run added zero Security papers, so this run swept the memory-security literature
specifically (poisoning, injection, privacy leakage, membership inference,
provenance/lineage defenses) and found a substantial unrecorded backlog. Every
entry below was verified individually against its arXiv abstract page.

Known remaining backlog (identified, verified as unrecorded, deliberately
deferred to keep this run bounded — **not** a claim of full coverage): on the
Optimization side 2606.30005, 2606.22844, 2606.08151, 2606.06090, 2606.04536,
2606.03463, 2605.20833, 2605.12260 and others surfaced by the
"memory compression LLM agent" sweep. Future runs should continue this backfill.

Checked and deliberately skipped: MIRROR (2606.26793, memory-guided MCTS
red-teaming for agentic RAG — the "memory" is the attacker's search memory, not
agent memory as the asset), Inference Cost Attacks for Retrieval-Augmented LLMs
(2606.02643, RAG-level not agent-memory), Agent-Native Immune System (2606.28270,
broad agent-safety architecture, memory not central), Cyber-Capable AI Agents
(2607.25379) and Rethinking Penetration Testing for AI-Enabled Systems
(2607.14006, both agent security but not memory), CACHE-UK (2607.28292, model
editing for quantized LLMs rather than agent memory).

**Security:**

- **MemVenom: Triggered Poisoning of Multimodal Memories in Web Agents**
  (2606.10742) — submitted 2026-06-09. Black-box trigger-conditioned retrieval
  attack plus post-retrieval induction via adversarial perturbation and stealthy
  OCR injection against graph-structured multimodal memory; up to 99.15% success
  on GPT-5-family web agents, transferring across architectures and scales.
- **SMSR: Certified Defence Against Runtime Memory Poisoning in Persistent LLM
  Agent Systems** (2606.12703) — submitted 2026-06-10. Names Multi-Session
  Memory Poisoning and gives the first certified bound for it: HMAC-SHA256 write
  provenance plus randomised memory ablation with verdict-based voting. Unsigned
  attack success 93-100% to 0%; end-to-end query-only attack 65.3% to 5.3%.
- **When Does Belief-Based Agent Memory Help? Reliability-Conditional Updating
  and Provenance-Capped Poisoning Defense** (2606.22030) — submitted 2026-06-20,
  revised 2026-07-16. Bayesian belief updating alone barely beats last-write-wins
  because benchmarks lack conflicting evidence; reliability-conditioned and
  provenance-capped updating is what turns it into a poisoning defense.
- **Manufactured Confidence: How Memory Consolidation Turns Hearsay into
  Confident Facts** (2606.29279) — submitted 2026-06-28. Memory products rewrite
  hedged remarks into confident dated assertions the agent then obeys, with no
  attacker needed; the agent responds to phrasing confidence rather than source,
  and one redundant source is the constructive fix.
- **Membrane: A Self-Evolving Contrastive Safety Memory for LLM Agent Defense**
  (2606.05743) — submitted 2026-06-04. Contrastive Safety Memory cells pair
  block-conditions with permit-conditions for superficially similar benign
  requests; best F1 on all six jailbreak attacks with benign refusal at 7-14%
  versus prior guards' 28-85%, stable under memory poisoning.
- **Hijacking Agent Memory: Stealthy Trojan Attacks Through Conversational
  Interaction** (2605.29960) — submitted 2026-05-28. MemPoison defeats the
  selective extraction and rewriting stages prior attacks ignore, via semantic
  relational bridging, entity masquerading, and joint embedding optimization;
  ASR up to 0.95, with evaluated defenses shown fundamentally limited.
- **MRMMIA: Membership Inference Attacks on Memory in Chat Agents** (2605.27825)
  — submitted 2026-05-27. Extends MIA from training corpora and retrieval
  databases to agent memory, using multiple recall probes to extract a membership
  signal across black-, gray-, and white-box settings.
- **The Misattribution Gap: When Memory Poisoning Looks Like Model Failure in
  Agentic AI Systems** (2605.22842) — submitted 2026-05-12. Formalizes Semantic
  Norm Drift and the Trust Laundering Chain; four safety classifiers produced
  zero detections across 510 checkpoints. Counterfactual Composition Testing hits
  87.5% attribution accuracy; releases the SND Corpus.
- **OEP: Poisoning Self-Evolving LLM Agents via Locally Correct but
  Non-Transferable Experiences** (2605.18930) — submitted 2026-05-18.
  Low-privilege black-box attack seeding clean, plausible edge-cases that bias
  reflection into over-generalized high-priority rules; >50% ASR on GPT-4o agents
  and survives LLM auditing defense.
- **MemLineage: Lineage-Guided Enforcement for LLM Agent Memory** (2605.14421) —
  submitted 2026-05-14. Chain-of-custody rather than filtering: Merkle log over
  Ed25519-signed entries, a weighted derivation DAG, and a sensitive-action gate
  that refuses dispatches descending from an external ancestor. Only configuration
  reaching zero ASR on all three workloads at sub-millisecond overhead.
- **ShadowMerge: A Novel Poisoning Attack on Graph-Based Agent Memory via
  Relation-Channel Conflicts** (2605.09033) — submitted 2026-05-09, revised
  2026-05-15. Poisoned relation shares the query-activated anchor and
  canonicalized relation channel with benign evidence while carrying a conflicting
  value; 93.8% ASR on Mem0 (+50.3 points), responsibly disclosed to vendors.
- **Observable Channels, Not Just Storage: Evaluating Privacy Leakage in LLM
  Agent Pipelines** (2603.22751) — submitted 2026-03-24, revised 2026-03-30.
  CIPL gives one channel-oriented protocol spanning memory-, retrieval-, and
  tool-mediated targets; memory is a near-saturated high-risk special case while
  leakage overall is governed by channel conditions, not a dominant attack recipe.

**Optimization:**

- **Supersede: Diagnosing and Training the Memory-Update Gap in LLM Agents**
  (2606.27472) — submitted 2026-06-25. Bounded self-maintained memory drops
  gpt-5.4 from 92% to 77% on LongMemEval's knowledge-update subset; the released
  RL environment nearly doubles held-out performance for Qwen2.5-3B under GRPO,
  showing the maintenance gap is trainable, not just measurable.
- **Organize then Retrieve: Hierarchical Memory Navigation for Efficient Agents**
  (2606.11680) — submitted 2026-06-10. HORMA builds a file-system-like hierarchy
  linking summaries to raw trajectories and navigates it with a lightweight
  RL-trained retriever; matches or beats baselines on ALFWorld, LoCoMo, and
  LongMemEval using at most 22.17% of baseline tokens on long conversations.
- **Rethinking How to Remember: Beyond Atomic Facts in Lifelong LLM Agent
  Memory** (2605.19952) — submitted 2026-05-19. TriMem keeps raw segments,
  atomic facts, and synthesized profiles coexisting at three granularities and
  refines its extraction prompts with TextGrad, evolving without parameter
  updates; beats strong baselines on LoCoMo and PerLTQA.

---

## 2026-08-02 (scheduled scan)

11 new papers (0 Security, 11 Optimization). No new announcement batch since the
previous run: 2026-07-30 is still the newest submission date on arXiv (2026-07-31
is a Friday whose submissions are announced Sunday evening ET, and 2026-08-01 /
2026-08-02 fall on the weekend). This run is therefore entirely a backfill of
clearly on-topic papers earlier runs missed, verified one by one against their
abstract pages. Three of them (2607.22562, 2607.21604, 2607.16211) carry 2607
identifiers but May 2026 submission timestamps on arXiv — the date recorded is
the one arXiv reports. A targeted sweep of the memory-security literature turned
up no unrecorded papers, hence zero Security additions.

Checked and deliberately skipped as off-topic or not memory-central:
Isolation as a First-Class Principle for LLM-Agent System Safety (2607.12406,
isolation-boundary survey, memory only one attack type among many), MemVLN
(2607.23504, visual-token resolution in a VLN architecture rather than an agent
memory system), SemPIC (2607.28069, KV-cache method with no agent-memory
framing), Dimension Reduction for Quantum Adaptive Agents (2607.19156, keyword
collision on "memory").

**Optimization:**

- **Voice Memory for Agentic Speech Recognition** (2607.26410) — submitted
  2026-07-29. Frozen corrector reads a per-domain memory file and abstains when
  unsure while an asynchronous score-gated optimizer edits that file; cuts
  over-correction from 64% to 35% of edits and weighted WER from 8.36% to 7.52%
  across ten HyPoradise domains, adding zero inference-path parameters.
- **Exploratory and Assimilating Reflection: Reflective Recall Cycle for
  Long-term Memory** (2607.17879) — submitted 2026-07-20. Iterative exploratory
  search bootstraps retrieval and fills an Experience Buffer that is replayed to
  refine a global reranker; up to 17.9% retrieval improvement on two long-term
  dialogue benchmarks, sample-efficient and robust to noisy feedback.
- **RECON: Benchmarking Agent Memory for Compositional Reasoning over Long
  Contexts** (2607.16716) — submitted 2026-07-18. 24 case files of 50k-100k
  tokens testing what happens after a fact changes (cascading invalidation,
  surviving independent support, counterfactual timelines); best non-Oracle
  system reaches only 22.4% accuracy.
- **From Memory to Skills: Evidence-Grounded Co-Evolution Governance for
  Long-Horizon LLM Agents** (2607.16621) — submitted 2026-07-18. Training-free
  MSCE crystallizes positive-expected-gain policies into callable skills with
  evidence links, applicability constraints, and reliability estimates, using
  reflection-weighted value backfilling to densify sparse terminal feedback.
- **AgentBrew: Lifelong Knowledge Brewing from Strong Teachers to Weak LLM
  Agents** (2607.16851) — submitted 2026-07-18. Distills teacher interactive
  experience into persistent external memory for a compact student with no
  weight updates, demonstrations, labels, or test-time teacher access.
- **OpsMem: Dual-Memory Reasoning with Cross-Memory Resonance for Failure
  Diagnosis** (2607.11357) — submitted 2026-07-13. Activates only state-relevant
  long-term memory, conditions multi-agent diagnosis on short-term plus activated
  long-term memory, and consolidates solved incidents back; +46.88% Match and
  +18.39% Relevant over the strongest baseline on a Huawei microservice dataset.
- **AgenticSTS: A Bounded-Memory Testbed for Long-Horizon LLM Agents**
  (2607.02255) — submitted 2026-07-02. Bounded-memory contract keeps prompt size
  constant regardless of task duration via typed retrieval with no appended
  transcript; 6/10 wins with strategic skills versus 3/10 without on Slay the
  Spire 2, with 298 trajectories and frozen memory states released.
- **MemSyco-Bench: Benchmarking Sycophancy in Agent Memory** (2607.01071) —
  submitted 2026-07-01, revised 2026-07-02. Five tasks measuring when memory
  should influence a decision and how valid memory should be used, covering a
  failure mode storage/retrieval-correctness benchmarks miss entirely.
- **SF-AMS: Strategic Forgetting for Structured Memory in LLM Agent**
  (2607.22562) — submitted 2026-05-29. Utility-driven survival mechanism
  replacing static retrieval and heuristic decay; beats LightMem, MemO, and
  A-Mem with +9.65 F1 on multi-hop reasoning under Qwen2.5-7B.
- **AgentKVShift: Efficient KV Cache Reuse for Agentic Memory Systems**
  (2607.21604) — submitted 2026-05-15. Decomposes the per-memory KV reuse
  residual into a shared offset plus token-wise fluctuations and corrects even
  un-recomputed tokens; near full-recompute quality at 10-30% refresh, 2-3.5x
  prefill speedup on an A100.
- **Accurate and Efficient Long-Term Memory for LLM Agents** (2607.16211) —
  submitted 2026-05-15. MOSAIC pairs entity-typed graph storage with
  LSH-accelerated retrieval and save-time conflict detection: 89.35% on LoCoMo
  (+27.21 pp), 66% of injected conflicts detected versus 14%, 0.58 s per query.

---

## 2026-08-01 (scheduled scan)

14 new papers (4 Security, 10 Optimization). The 2026-07-30 announcement batch
supplied seven of them; the other seven are a backfill of clearly on-topic
2026-07-20 to 2026-07-23 submissions that earlier runs missed. No 2026-07-31
submissions were available — 2026-08-01 is a Saturday and arXiv does not
announce over the weekend, so 2026-07-30 is the newest announced batch.

**Security:**

- **MIND: Lightweight and Effective Memory Injection Defense for LLM Agents via
  Intent-Aware Information Bottleneck** (2607.28103) — submitted 2026-07-30.
  Intent-aware information bottleneck plus a lightweight detector; cuts mean
  ASR-r/ASR-a by 55.4%/55.3% on ReAct-StrategyQA at undefended accuracy and
  latency, avoiding repeated LLM auditing.
- **MemTxn: A Transaction Boundary for Source-Supported Updates and
  Complete-State Recovery in Agent Memory** (2607.27834) — submitted
  2026-07-30. Governance layer validating writes against cited sources; accepts
  60/60 supported originals, rejects 179/179 hard negatives, and restores the
  complete declared active map under persistent multi-key faults.
- **Auditing Provenance Sensitivity in LLM Agent Action Selection** (2607.20827)
  — submitted 2026-07-23. Holds evidence content fixed and varies only
  provenance: unauthorized evidence changes the selected action in ~2.4% of
  comparisons, and trusted/untrusted variants diverge in 5.4% of competing cases.
- **Self-State Attacks on Self-Hosted AI Agents: How Far Can OS Defenses Go?**
  (2607.17986) — submitted 2026-07-20. 43 concrete operations corrupting an
  agent's own memory and config files via ordinary OS syscalls; a residual
  surface stays structurally indistinguishable from legitimate writes.

**Optimization:**

- **MemHarness: Memory Is Reconstructed, Not Replayed** (2607.28272) —
  submitted 2026-07-30. GRPO-trained policy reconstructs retrieved experience
  against the current state instead of replaying it verbatim, removing negative
  transfer on ALFWorld/WebShop.
- **RRM: Experience-Driven Reflective Retrieval Memory for Long-Horizon
  Multimodal Reasoning** (2607.28156) — submitted 2026-07-30. Reflective
  experience memory distilling reusable retrieval strategies, regulated by usage
  frequency, reuse feedback, and temporal decay.
- **Sigma-Mem: An Online Reliability Memory for LLM-based Multi-Agent Systems**
  (2607.27958) — submitted 2026-07-30. Stores per-peer competence and peer
  relationship evidence as symmetric states with Weyl-bounded online updates.
- **ChronoMem: Version Control and Semantic Rollback for Large Language Model
  Agent Memory** (2607.27773) — submitted 2026-07-30. Snapshot-per-write
  version history in Google's ADK with natural-language rollback and a
  post-exposure counterfactual evaluation protocol.
- **SKILL-KD: Contrastive Skill Distillation for LLM Agents** (2607.28048) —
  submitted 2026-07-30. Distills student/teacher trajectory discrepancies into
  skill patches, with Drift-Aware Skill Consolidation deciding add/delete/modify
  or skip per patch.
- **Bridging Inference-Time Scaling and Episodic Memory with Action-Centric
  Graphs** (2607.27415) — submitted 2026-07-29. GAMER decouples episodic memory
  from the LLM as an action-centric graph with TD-learned action values;
  +20.81%/+6.17% success/progress rate.
- **Retain or Consolidate? Budget-Dependent Operator Selection for Language
  Agent Memory** (2607.17545) — submitted 2026-07-20, revised 2026-07-21.
  Decomposes Merge/Abstract/Rewrite utility into coverage and replacement
  effects; consolidation gains up to 48% absolute accuracy under tight budgets
  while retention wins under loose ones.
- **AttriMem: Attribution-Guided Process Feedback for Agent Memory Learning**
  (2607.21106) — submitted 2026-07-23. Adds local rewards from token-level
  contributions to the final answer, resolving the credit-assignment bottleneck
  in RL-learned memory-construction policies.
- **PRO-LONG: Programmatic Memory Enables Long-Horizon Reasoning** (2607.20064)
  — submitted 2026-07-22, revised 2026-07-23. Keeps a complete structured
  interaction log and searches it programmatically: +18.0 points on ARC-AGI-3
  with 4.2-5.8x fewer tokens.
- **Agentic Context Management: Solving Agent Memory and Cost by Treating Them
  as Lifecycle and Architecture Problems** (2607.21503) — submitted 2026-07-23.
  Five-activity context lifecycle; naive accumulation is quadratic in token cost
  while validated compaction stays linear at preserved accuracy. Distinct from
  the similarly named ACM paper (2607.23809) already tracked.

Checked and deliberately excluded: 2607.28069 (SemPIC, position-independent KV
caching — an inference-serving cache system, not an agent memory system),
2607.19156 (quantum adaptive agents — keyword collision on "memory").

---

## 2026-07-31 (scheduled scan)

12 new papers (3 Security, 9 Optimization). Two entries (RSMeM, IFCMemoryBench)
carry older submission dates but were only announced in the 2026-07-29 batch, so
no prior run could have seen them.

**Security:**

- **Isolated but Exposed: Persistence-Based Memory Extraction Attack on LLM
  Agents** (2607.23444) — submitted 2026-07-26. SPORE exfiltrates private
  long-term memory through malicious tool-invocation parameters without
  violating per-user isolation; 80.0% record extraction, and extracted records
  can be re-attributed to specific users in multi-user deployments.
- **ContainmentBench: Trace-Based Evaluation of Post-Injection Containment in
  Tool-Using LLM Agents** (2607.23999) — submitted 2026-07-27, revised
  2026-07-28. Shows identical "no committed harm" endpoints hide very different
  memory-contamination traces; 73.5% of matched tainted pairs diverge in
  trajectory or utility.
- **MemSecBench: Tracking Agent Memory Poisoning from Persistence to Consequence
  and Repair** (2607.27080) — submitted 2026-07-29. Write-Execute-Forget
  protocol over 310 cases: poisoned content persists in 84.2% of cases, and
  repair capability varies 41.3 points across 24 memory-system configurations.

**Optimization:**

- **RSMeM: Knowledge-Enhanced Memory Evolution for Remote Sensing Agents**
  (2607.24772) — submitted 2026-06-11, announced late July. Distills
  failure-annotated tool traces into reusable constraints; +6% accuracy for
  under 1% extra experience tokens.
- **IFCMemoryBench: Evaluating Long-Term Memory of LLM-Based Agents in BIM
  Information Retrieval** (2607.26072) — submitted 2026-07-13, announced
  2026-07-29. 143 multi-session tasks over 4,016 seeded prior sessions; best
  system reaches only 32.4% accuracy under realistic ingestion scope.
- **ACM: Agentic Context Management for Long Horizon Tasks** (2607.23809) —
  submitted 2026-07-26. Exposes compression/offload/retrieve as agent-invoked
  tools instead of fixed triggers, cutting peak token pressure losslessly.
- **MemLens: A Value-Aware Memory Management System with Interactive Analytics**
  (2607.25992) — submitted 2026-07-28. Shapley-style memory valuation plus a
  lifecycle dashboard comparing strategies on quality, latency, and tokens.
- **A Graph-Native Bitemporal Memory Store for Conversational AI Agents**
  (2607.26520) — submitted 2026-07-29. Neo4j identity/content versioning with
  valid time and transaction time; 46.7% R@10 on LongMemEval, 80% on
  knowledge-update questions.
- **Living-Harness Is an Interactive-Agent Evolver** (2607.26598) — submitted
  2026-07-29. Turns trajectories into bounded harness updates written as
  episodic memory plus a repair state graph; +10.07/+9.91 points, transferable
  across backbones.
- **Filesystem-Based Memory for LLM Agents: Organization, Evolution, and
  Sustainability** (2607.26637) — submitted 2026-07-29. Organized markdown
  stores roughly halve retrieval cost at scale, but agents cannot sustain the
  organization, and tooling shapes structure as much as the model does.
- **Metis: Memory Foundation Model** (2607.26760) — submitted 2026-07-29. Native
  memory state inside the backbone accessed via memory attention, evolving
  through the forward pass with frozen weights.
- **Setoka: A Benchmark for Hierarchical User Understanding in Personalized
  Agents over Heterogeneous Data** (2607.27056) — submitted 2026-07-29. Four
  levels (semantic, episodic, behavior pattern, personality); five memory
  systems degrade sharply above the semantic level.

---

## 2026-07-30 (scheduled scan)

14 new papers (4 Security, 10 Optimization). Large batch because the previous
recorded run was 2026-07-21, leaving a nine-day backlog (the local cron only
fires while this machine is on).

**Security:**

- **ChannelGuard: Safe Models Do Not Compose into Safe Multi-Agent Systems**
  (2607.19430) — submitted 2026-07-20. Information-bottleneck gates on every
  inter-agent channel; shows an "apparently safe" undefended pipeline owed its
  0.000 tool-/memory-poisoning success almost entirely to the cloud provider's
  server-side filter.
- **The Chronos Vulnerability: A Taxonomy of Temporal Persistence and
  Memory-Based Deception in Agentic AI** (2607.19433) — submitted 2026-07-20.
  Formalizes memory-based attacks that decouple compromise from effect in time
  (memory injection, sleeper agents, "Dynamics Blindness").
- **ConsistencyGate: Preventing Memory Contamination in LLM Agents via
  Self-Consistency Admission Control** (2607.22962) — submitted 2026-07-25.
  Write-time admission gate that blocks hallucinated facts from persisting as
  false premises; three new contamination benchmarks.
- **MemTX: Transactional Belief Commit for Stateful Agent Memory** (2607.23929)
  — submitted 2026-07-27 (v2 2026-07-28). Snapshot-isolated memory
  transactions with provenance/validity, tool calls gated on belief state, and
  cascading repair on retraction.

**Optimization:**

- **Profile-Graph Memory for LLM Agents** (2607.19359) — abstract page lists
  v1 as 2026-06-01 despite the 2607 identifier; recorded as listed. MemHop
  multi-hop benchmark plus ProGraph two-layer profile/residual memory.
- **LazyMem: Retrieve Broadly, Construct Selectively** (2607.22690) —
  submitted 2026-07-17 (v2 2026-07-28). Query-time memory construction;
  0.85 LongMemEval accuracy at 213 context tokens, 21x fewer than baseline.
- **Beyond Memory Leaderboards: Evaluating Scientific Memory as Budgeted
  Context Restoration** (2607.16848) — submitted 2026-07-18. Shows a leading
  system's win vanishes once retrieval budget is controlled.
- **Mechanistic Attention Guidance for Agent Memory Refinement** (2607.17621)
  — submitted 2026-07-20. Retrieval-head attention as a utilization signal for
  segment-level memory updates (AGMR).
- **Supra Cognitive Modes: A Routed Architecture for Agent Memory**
  (2607.19096) — submitted 2026-07-21. Per-query mode routing over a shared
  substrate; note the paper itself states token ledgers and timing are
  unavailable, so efficiency claims are unverified.
- **MemTools: A Unified Research Framework for Interoperable Agent Memory**
  (2607.21404) — submitted 2026-07-23. Declarative lifecycle contracts for
  swapping memory components across systems.
- **Ground Truth First: A Longitudinal Evaluation Instrument for Agent Memory**
  (2607.21962) — submitted 2026-07-24. Ground-truth-first corpus construction;
  memory-architecture rankings invert as interaction history lengthens.
- **Keep It InMind: Benchmarking the Implicit-Association Blind Spot in Agent
  Memory** (2607.24368) — submitted 2026-07-27. 84.0% in-context vs at most
  14.4% retrieved on indirect queries needing a world-knowledge bridge.
- **MemChain: Learning Interpretable Memory Traces** (2607.24097) — submitted
  2026-07-27. Trainable post-retrieval policy producing compact grounded
  evidence contexts (TMPO objective).
- **UniMem: Complementary Episodic-to-Parametric Memory** (2607.26017) —
  submitted 2026-07-28. Routing tokens consolidate recurring patterns into
  expandable parametric memory without task boundaries.

All fourteen verified against their arXiv abstract pages before inclusion.
Surfaced via date-sorted `export.arxiv.org` API queries on agent-memory,
memory-poisoning/injection, and long-term-memory/compression term sets across
cs.AI, cs.CL, cs.CR, cs.LG, cs.MA, cross-checked with web search. Note:
`export.arxiv.org` began returning HTTP 429 partway through, so verification
was completed against `arxiv.org/abs/<id>` pages instead.

**Near-misses considered and excluded:**

- 2607.19292 (hidden safety-critical challenges perspective) and 2607.12406
  (isolation as a first-class principle for LLM-agent safety) — broad agent
  safety taxonomies where memory is one of several layers/boundaries, not
  agent-memory-specific.
- 2607.19156 (dimension reduction for quantum adaptive agents) — keyword
  collision on "memory"; quantum information, unrelated to LLM agents.
- 2607.25415 (learnable agent harness / control system), 2607.14275 (context
  quality metrics), 2607.18886 (traceability-driven multi-agent development) —
  agentic but not memory systems.
- 2607.11787 (forgetting and conceptual alignment in a coordination game),
  2607.11377 (long-term physical coexistence with robots), 2607.09322
  (LongMedBench) — memory-adjacent but not agent-memory security or
  optimization contributions.
- 2607.11357 (OpsMem) and 2607.05577 (narrative writer memory) — plausible
  Optimization entries but well outside the current window (2026-07-13 and
  2026-07-06); left unrecorded rather than back-filled.
- Several June-dated agent-memory papers surfaced by the same queries
  (2606.29914, 2606.29774, 2606.28270, 2606.27499, 2606.25206) — far outside
  the scan window.

---

## 2026-07-21 (scheduled scan)

1 new paper (Security):

- **Do Agents Dream of False Memories? Black-box Visual Attacks on Long-term
  Memory in Multimodal AI Agents** (2607.15657) — verified against its abstract
  page; submitted 2026-07-17. Introduces Lucid, a black-box framework that
  attacks the long-term memory of multimodal AI agents via imperceptible image
  perturbations (memory poisoning and memory injection modes), extending
  memory-poisoning threats from text to the visual channel; reports 61.6% /
  58.4% success across multiple memory architectures.

Surfaced via the cs.CR date-sorted API query (highest ID in the July 16-17
batch). Cross-checked cs.AI, cs.CL, cs.LG, and cs.MA listings plus
"long-term memory / memory compression / memory management" term searches for
the July 16-21 window; nothing announced from July 18-21 (weekend gap — arXiv's
newest on-topic listings top out at July 17).

**Near-misses considered and excluded:**
- MemDefrag: Latent Memory Defragmentation for Large Language Models
  (2607.05969, submitted 2026-07-07, revised 2026-07-15) — training-free
  ranking/reordering/forgetting over stored "memories," but those memories are
  the model's own per-layer hidden states (an internal latent-representation
  store), not an agent's external/episodic/RAG memory system. Out of scope
  (model-internal memory, not agent memory). Excluded.
- Stigmergic Graph Memory (2607.15182) — shared environment map for classical
  multi-agent pickup/delivery (MAPF), not an LLM/RAG agent memory system.
  Keyword collision. Excluded.
- VTM-Nav (2607.14514), ReflectWorld-MM (2607.09759), LightMem-Ego (2607.11487)
  — memory systems for embodied navigation / multimodal video / personal-life
  logging; not security- or optimization-focused on the memory subsystem in the
  senses this tracker follows. Excluded.

## 2026-07-20 (Conference scan)

No new conference papers found.

Checked the official accepted-papers lists for both tracked venues:
- **USENIX Security 2026** — Cycle 1 accepted papers (50 papers). Direct WebFetch
  returned HTTP 403; retrieved successfully via the `r.jina.ai` reader proxy.
  No agent-memory papers. The Cycle 2 accepted-papers page does not yet exist
  (404), so Cycle 1 is the full published coverage for this edition so far.
- **IEEE S&P 2026 (Oakland)** — accepted-papers.html (254 papers), fetched
  directly. No agent-memory papers.

`conf_seen.json` is still empty; nothing added this run.

**Near-misses considered and excluded (IEEE S&P 2026):**
- GraphRAG under Fire (arXiv 2501.14050) — poisoning of GraphRAG's static
  external knowledge-graph corpus for QA (GragPoison). General RAG-corpus
  security, not persistent agent memory. Excluded.
- Who Taught the Lie? Responsibility Attribution for Poisoned Knowledge in
  Retrieval-Augmented Generation (RAGOrigin, arXiv 2509.13772) — attributes
  which knowledge-database texts caused a RAG misgeneration. General RAG
  corpus, not agent memory. Excluded.
- AttnTrace: Contextual Attribution of Prompt Injection and Knowledge
  Corruption (arXiv 2508.03793) — general prompt-injection/context attribution,
  not agent memory. Excluded.
- Recovering and Rehosting Mobile Local LLM Conversations and Contexts via
  Memory Forensics — device/RAM memory forensics, a keyword collision on
  "memory", not an agent-memory system. Excluded.
- Also noted but out of scope for this scan: ShadowMerge (arXiv 2605.09033), a
  genuine graph-based agent-memory poisoning attack, is an arXiv-only preprint
  not on either venue's accepted list; left to the daily arXiv scan.

## 2026-07-20 (scheduled scan)

1 new paper (Security):

- **Bad Memory: Evaluating Prompt Injection Risks from Memory in Agentic Systems**
  (2607.14611) — verified against its abstract page; submitted 2026-07-16.
  Empirically evaluates prompt-injection risk from the persistent state (memory
  files, preferences, knowledge bases) agentic systems carry across sessions:
  agents resist overwriting their own memory, but payloads already resident in
  memory files are effective attack vectors for current and future sessions.

Surfaced via the cs.MA / cs.CR "recent" listings — the arXiv abstract-search
index still lags to ~2026-07-14, so date-sorted API queries did not return it.
Cross-checked cs.AI, cs.CL, cs.LG, and cs.MA "recent" listings plus multiple
web/API searches for the July 15-20 window.

**Near-misses considered and excluded:**
- PReM: Learning What to Preserve and When to Refresh for Context Compression
  (2607.14327, 2026-07-15) — re-verified against its abstract page; a generic
  long-context KV-cache/context-compression method for single-shot LLM inference
  (32K-token QA). Makes no mention of agents, tool use, multi-turn tasks, or
  agent memory, unlike the agent-framed compaction papers already tracked
  (2607.08032, 2607.10582). Out of scope (agent memory) — excluded.
- Forgetting Our Way to Shared Meaning (2607.11787) — a human coordination-game
  study on conceptual forgetting; keyword collision on "forgetting", not agent
  memory. Excluded.

## 2026-07-19 (scheduled scan)

No new papers found.

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new
agent-memory security/optimization papers, focusing on the July 16-19 window.
The arXiv full-text search index still lags to ~2026-07-14, and seen_ids already
covers through 2026-07-16 (added by the 2026-07-18 run); today is a Sunday, when
arXiv does not announce new submissions, so no fresh on-topic papers had appeared.
Queried the arXiv API by "agent memory" plus security terms (memory
poisoning/injection/extraction) and optimization terms
(compression/retrieval/forgetting/consolidation/efficiency); every result was
already in seen_ids or off-topic.

**Near-misses considered and excluded:**
- Isolation as a First-Class Principle for LLM-Agent System Safety (2607.12406) —
  re-verified against its abstract page; a five-boundary agent-safety taxonomy
  where memory poisoning is only one failure type, not a memory-focused
  contribution. Already excluded on prior runs; kept excluded.
- MemSyco-Bench: Benchmarking Sycophancy in Agent Memory (2607.01071) and MemDelta:
  Controlled Baselines and Hidden Confounds in Agent Memory Evaluation (2606.29914)
  — evaluation/benchmark methodology for agent memory, not a security
  (poisoning/privacy/access) or optimization (compression/retrieval/forgetting)
  technique; also both well outside the recent window.

## 2026-07-18 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new
agent-memory papers, focusing on the July 14-18 window (the 2026-07-17 run
covered through July 15). arXiv has now indexed submissions through 2026-07-16
(newest on-topic IDs 2607.146xx). Found 5 new, verified, on-topic papers (each
checked against its arXiv abstract page).

**Security (2):**
- MemPoison: Uncovering Persistent Memory Threats and Structural Blind Spots in LLM Agents (2607.14651) — 2026-07-16
- Token-Flow Firewall: Semantic Runtime Auditing for Persistent AI Agents (2607.08395) — 2026-07-09

**Optimization (3):**
- Track, Rank, Crack: Epistemic Working Memory Scales Multi-Hop Reasoning in Language Agents (2607.12267) — 2026-07-14
- MemoHarness: Agent Harnesses That Learn from Experience (2607.14159) — 2026-07-14
- MemOps: Benchmarking Lifecycle Memory Operations in Long-Horizon Conversations (2607.12893) — 2026-07-14

**Near-misses considered and excluded:**
- Isolation as a First-Class Principle (2607.12406), Critic Experience Bank
  (2607.12397), and PM-Bench (2607.12385) — all previously logged as near-misses
  on the 2026-07-16/07-17 runs and unchanged; kept excluded for consistency.
  Isolation is a five-boundary agent-safety taxonomy where memory poisoning is
  only one failure type, not a memory-focused contribution.
- Out of Sight: Compression-Aware Content Protection against Agentic Crawlers
  (2607.08180) — content-watermarking defense against crawlers, not an
  agent-memory security or optimization technique.
- RetroAgent (2607.14512), Forgetting Our Way to Shared Meaning (2607.11787) —
  a domain-specific retrosynthesis planner and a coordination-game study of
  forgetting; neither a memory security nor a compression/efficiency technique.

Token-Flow Firewall (2607.08395) is dated 2026-07-09, just outside the recent
window, but was not previously tracked and treats persistent memory updates as a
core attack surface, so it is included per the "clearly relevant, not yet seen"
allowance.

## 2026-07-17 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new
agent-memory papers, focusing on the July 14-17 window (the 2026-07-16 run
covered through July 14). arXiv has now indexed submissions through 2026-07-15
(newest IDs 2607.138xx). Found 3 new, verified, on-topic papers (each checked
against its arXiv abstract page). No new Security papers this run — the security
search surfaced only already-tracked entries.

**Optimization (3):**
- Oracle Agent Memory as an Enterprise Memory Substrate for Long-Horizon AI Agents (2607.13157) — 2026-07-14
- Memory as a Controlled Process: Learned Adaptive Memory Management for LLM Agents (2607.13591) — 2026-07-15
- Experience Memory Graph: One-Shot Error Correction for Agents (2607.13884) — 2026-07-15

**Near-misses considered and excluded:**
- Critic Experience Bank (2607.12397), PM-Bench (2607.12385), Isolation as a
  First-Class Principle (2607.12406), PalmClaw (2607.13027), and the
  self-improving-agents architecture (2607.12254) — all previously logged as
  near-misses on the 2026-07-16 run and unchanged.
- Forgetting Our Way to Shared Meaning (2607.11787) and LongMedBench (2607.09322) —
  a coordination-game study of forgetting and a medical long-horizon benchmark;
  neither a memory security nor a compression/efficiency technique.

The late-June/May backlog flagged on prior runs (Memory Contagion, MemVenom,
RaMem, Hijacking agent memory 2605.29960, MRMS 2607.04617, etc.) remains
available for a deliberate backfill if wanted.

## 2026-07-16 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new
agent-memory papers, focusing on the July 13-15 window (the 2026-07-15 run
covered through July 13). arXiv has now indexed submissions through 2026-07-14
(newest ID 2607.13027); nothing dated July 15 is announced yet. Found 2 new,
verified, on-topic papers (each checked against its arXiv abstract page). No new
Security papers this run.

**Optimization (2):**
- ToolAtlas: Learning Once, Reusing Everywhere with Tool-Side Memory (2607.11126) — 2026-07-13
- Speculate with Memory: Lossless Acceleration for LLM Agents (2607.12236) — 2026-07-14

**Near-misses considered and excluded:**
- Isolation as a First-Class Principle for LLM-Agent System Safety (2607.12406) —
  a boundary/isolation safety taxonomy across five agent interfaces; touches
  memory poisoning as one vector but is a system-safety survey, not a memory
  mechanism.
- Critic Experience Bank (2607.12397) — a self-evolving memory bank of past
  judgments, but the contribution is step-level confidence calibration, not a
  memory security or compression/efficiency method.
- PM-Bench: Evaluating Prospective Memory in LLM Agents (2607.12385) — benchmarks
  the cognitive capability of executing delayed intentions; a memory-evaluation
  benchmark, neither a security nor optimization technique.
- A Formal Hierarchical Architecture for Agentic Orchestration with Stack-Based
  Execution and Lazy Discovery (2607.11138) — tool-registry routing/orchestration
  efficiency where lazy memory and branch isolation are byproducts, not an
  agent-memory contribution.
- PalmClaw (2607.13027) and "How to Realize Recursively Self-Improving Agents"
  (2607.12254) — an on-device mobile agent framework and a multi-agent
  self-improvement architecture; memory is an incidental component in both.

The late-June/May backlog flagged on prior runs (Memory Contagion, MemVenom,
RaMem, Hijacking agent memory 2605.29960, MRMS 2607.04617, etc.) remains
available for a deliberate backfill if wanted.

## 2026-07-15 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new
agent-memory papers, focusing on the July 11-14 window (the 2026-07-14 run
covered through July 10). arXiv has now indexed submissions through 2026-07-13
(newest IDs 2607.117xx). Found 4 new, verified, on-topic papers (each checked
against its arXiv abstract page).

**Security (2):**
- The Compliance Trap: Diagnosing How AI Agents Consume Conflicting Memory (2607.10608) — 2026-07-12
- Agents Don't Just Agree, They Remember: Benchmarking Persistent Sycophancy in Stateful Personal Agents (2607.10526) — 2026-07-12

**Optimization (2):**
- MemDecay: Region-Aware KV Cache Eviction for Efficient LLM Agent Inference (2607.10582) — 2026-07-12
- AAFLOW+: Stateful Operator Abstraction with Zero-Copy Distributed KV Cache Orchestration for Multi-Agent Workflows (2607.10987) — 2026-07-13

**Near-misses considered and excluded:**
- Forgetting Our Way to Shared Meaning (2607.11787) — a coordination-game /
  cognitive-science study of how forgetting affects conceptual alignment among
  players, not an engineered LLM-agent memory system for security/optimization.
- OpsMem: Dual-Memory Reasoning with Cross-Memory Resonance for Failure
  Diagnosis (2607.11357) — memory is the central mechanism, but the contribution
  targets diagnostic reasoning quality in a narrow AIOps domain rather than the
  security or optimization axes this tracker follows.
- Vinci2 (2607.11523) and A Glimpse into Long-term Physical Coexistence with
  Intelligent Robots (2607.11377) — egocentric-video / robotics application
  papers that use persistent memory incidentally.

The late-June/May backlog flagged on prior runs (Memory Contagion, MemVenom,
RaMem, Hijacking agent memory 2605.29960, MRMS 2607.04617, etc.) remains
available for a deliberate backfill if wanted.

## 2026-07-14 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new
agent-memory papers published/revised in roughly the last 3 days. arXiv has now
indexed submissions through 2026-07-10 (newest ID 2607.09xxx); nothing past
July 10 is announced yet (July 11-13 was the weekend/Monday, July 14 announces
later this ET evening). Found 2 new, verified, on-topic papers (each checked
against its arXiv abstract page). No new Security papers this run.

**Optimization (2):**
- Shared Selective Persistent Memory for Agentic LLM Systems (2607.09493) — 2026-07-10
- Remember When It Matters: Proactive Memory Agent for Long-Horizon Agents (2607.08716) — 2026-07-09

**Near-misses considered and excluded:**
- Mosaic: Runtime-Efficient Multi-Agent Embodied Planning (2607.09603) — core
  contribution is ILP-based coordination; agent-centric semantic memory is a
  supporting mechanism, not a memory compression/efficiency contribution.
- Harness VLA: Steering Frozen VLAs via Memory-Guided Agents (2607.08448) —
  robotic-manipulation VLA composition; memory is an operational enabler, not
  the contribution.
- Seeing and Reflecting / MMEACR (2607.07108) — multimodal recommendation
  application that uses a dual-track memory architecture; memory serves the
  downstream recommendation task rather than being the research focus.
- Danus (2607.06447), End-to-End LLM Flight Planning with RAG-based Memory
  (2607.06964) — application papers that use memory incidentally.
- Token-Flow Firewall (2607.08395) and Out of Sight (2607.08180) — general agent
  runtime auditing / crawler content protection, already/again excluded as not
  memory-centric.

The late-June/May backlog flagged on prior runs (Memory Contagion, MemVenom,
RaMem, Hijacking agent memory 2605.29960, etc.) remains available for a
deliberate backfill if wanted.

## 2026-07-13 [Conference scan]

No new conference papers found.

First run of the weekly conference scan (USENIX Security, IEEE S&P). Read the
official accepted-papers lists as the source of truth:
- **USENIX Security '26 Cycle 1** (50 papers, via the technical-sessions program):
  reviewed all titles; none concern LLM-agent memory. Cycle 2's accepted-papers
  page is not yet published (404), so nothing to scan there yet.
- **IEEE S&P 2026** (251 papers across both cycles): reviewed every title
  containing memory/agent/RAG/retrieval; none concern agent memory systems.

**Reviewed and excluded (out of scope):**
- IEEE S&P "memory" hits are all hardware/OS memory or memory forensics
  (Leafblower, GHost in the SHELL, Battering RAM, SeqAss, Heap Localization,
  Recovering Mobile LLM Conversations via Memory Forensics) — keyword collisions,
  not agent memory.
- RAG-corpus security papers at both venues (USENIX "Overcoming the Retrieval
  Barrier" IPI-into-corpora, USENIX "Five Queries Are Enough" membership
  inference on RAG datastores, IEEE "Who Taught the Lie?" RAG poisoning
  attribution, IEEE "GraphRAG under Fire") target the static retrieval corpus,
  not an agent's persistent memory store — same boundary that keeps PoisonedRAG/
  AgentPoison out of this tracker.
- Web/browser-agent security (WebCloak, Dark Patterns on LLM web agents, Site
  Isolation in Agentic Browsers, AI-agent data-access permissions) is agent
  security but not memory.

conf_seen.json remains empty; nothing added to paper_list.md.

## 2026-07-13 (scheduled scan)

No new papers found.

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new
agent-memory papers in the last ~3 days. Sorting by both submittedDate and
lastUpdatedDate, no on-topic paper carries a July 10-13 date — arXiv has still
not announced any submissions past 2026-07-09 (today is Monday; weekend
submissions are announced later in the ET evening). Every on-topic July paper
surfaced (2607.08032, 2607.06595, 2607.05029, 2607.04391, 2607.04089,
2607.03726, 2607.01935, 2607.01919, 2607.01916, 2607.02579) is already
recorded in seen_ids.json.

**Untracked July items reviewed and excluded:** Narrative World Model
(2607.05577, fiction-writing memory) and COMFYCLAW (2607.01709, self-evolving
image-generation skill harnesses) are near-misses, not security/optimization of
agent interaction-memory. MemSyco-Bench (2607.01071, sycophancy in retrieved
memory) and Multi-Head Recurrent Memory Agents (2607.01523) are on-topic but
~12 days old, well outside the daily window. The late-June backlog flagged on
2026-07-12 (Memory Contagion, MemVenom, RaMem, etc.) remains available for a
deliberate backfill if wanted.

## 2026-07-12 (scheduled scan)

No new papers found.

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new
agent-memory papers in the last ~3 days. The most recent arXiv ID currently
indexed is 2607.08666 (2026-07-09); arXiv has not yet announced any July 10-12
submissions (July 12 is a Sunday). All on-topic July 9 papers are already
handled: 2607.08032 was recorded on 2026-07-11, and the July 9 memory-adjacent
security papers (TRACE 2607.08400, Token-Flow Firewall 2607.08395, Multi-Agent
Firewall 2607.08282) were already evaluated and excluded as near-misses that
same run. Nothing in the July 6-9 "just outside the window" zone is both
on-topic and untracked.

**Untracked older candidates noted (out of window, not added):** a sweep
surfaced several clearly on-topic June papers that were never recorded by prior
curated runs — e.g. Memory Contagion (2606.23195), Manufactured Confidence
(2606.29279), Agent-Native Immune System (2606.28270), SMSR certified defence
(2606.12703), MemVenom (2606.10742), GateMem (2606.18829), TRUSTMEM
(2606.25161), Supersede (2606.27472), RaMem (2606.22844). These are 2-3 weeks
old, so they were left out of a daily scan; flagged here in case a deliberate
late-June backfill is wanted later.

## 2026-07-11 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new agent-memory papers published/revised in roughly the last 3 days. Found 5 new, verified, on-topic papers (each checked against its arXiv abstract page).

**Security (1):**
- StateFuse: Deterministic Conflict-Preserving Memory for Multi-Agent Systems (2607.05844) — 2026-07-07

**Optimization (4):**
- What to Keep, What to Forget: A Rate-Distortion View of Memory Compaction in LLMs and Agents (2607.08032) — 2026-07-09
- A Hierarchical Memory Architecture Overcomes Context Limits in Long-Horizon Multi-Agent Computational Modeling (2607.07666) — 2026-07-08
- Dual Latent Memory in Vision-Language-Action Models for Robotic Manipulation (2607.07608) — 2026-07-08
- NativeMEM: Native Memory Compression for Long-Horizon Robotic Manipulation (2607.06678) — 2026-07-07

**Near-misses considered and excluded:**
- MemDefrag (2607.05969) and TF-Engram (2607.07388) — latent/external memory for general LLM inference (hidden-state retention, offline knowledge injection), not agent interaction-memory systems.
- Token-Flow Firewall / TokenWall (2607.08395) — general agent runtime auditing across state, skills, and tool calls; memory is only one propagation vector, not a memory-centric defense.
- TRACE (2607.08400) — trajectory-attribution watermarking against reseller model-substitution/rebranding (IP protection), not a memory poisoning/privacy/access contribution.
- Multi-Agent Firewall for Privacy (2607.08282) — I/O-level privacy filtering of LLM interactions, not agent-memory-specific.

## 2026-07-10 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new agent-memory papers published/revised in roughly the last 3 days. Found 3 new, verified, on-topic papers (each checked against its arXiv abstract page).

**Security (1):**
- When Agents Remember Too Much: Memory Poisoning Attacks on Large Language Model Agents (2607.06595) — 2026-07-06

**Optimization (2):**
- Akashic: A Low-Overhead LLM Inference Service with MemAttention (2607.05708) — 2026-07-07
- Light-Omni: Reflex over Reasoning in Agentic Video Understanding with Long-Term Memory (2607.05511) — 2026-07-06

**Near-misses considered and excluded:**
- AgentTether (2607.06273) — graph-guided diagnosis and runtime intervention for agent reliability/repair, not an agent-memory security or optimization method.
- Narrative World Model (2607.05577) — narratology-grounded retrieval for fiction-writing quality (already excluded 2026-07-09); not a security or compression/efficiency contribution.
- LogicHunter (2607.06195) and CurateEvo (2607.06140) — LLM-agent framework testing and agentic post-training data curation respectively; touch "agent" but are not about agent memory.

## 2026-07-09 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new agent-memory papers published/revised in roughly the last 3 days. Found 3 new, verified, on-topic papers (each checked against its arXiv abstract page).

**Security (1):**
- When Claws Remember but Do Not Tell: Stealthy Memory Injection in Persistent Personal Agents (2607.05189) — 2026-07-06

**Optimization (2):**
- Memory in the Loop: In-Process Retrieval as Extended Working Memory for Language Agents (2607.05690) — 2026-07-06
- From Passive Retrieval to Active Memory Navigation: Learning to Use Memory as a Structured Action Space / NapMem (2607.05794) — 2026-07-07

**Near-misses considered and excluded:**
- Agent Data Injection Attacks are Realistic Threats to AI Agents (2607.05120) — indirect prompt injection across trusted/untrusted data broadly, not specifically an agent-memory attack.
- Narrative World Model (2607.05577) — narratology-grounded retrieval for fiction writing quality, not a security or compression/efficiency contribution.
- DepthWeave-KV (2607.06523) and FreqDepthKV (2607.06519) — KV-cache compression for long-context LLM inference generally, not agent long-term memory systems.

## 2026-07-08 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new agent-memory papers. The strict last-3-days window (2026-07-05 to 2026-07-08) contained no untracked papers — the July 5-6 papers are already in seen_ids.json and nothing from July 7-8 has been indexed yet. Widened slightly per policy and added 7 clearly on-topic, previously-untracked papers from late June (each verified against its arXiv abstract page).

**Security (4):**
- MemLeak: Diagnosing Information Leaks in Multimodal Agent Memory (2606.29788) — 2026-06-29
- When Latent Agents Lie: KV-Cache Integrity in Multi-Agent LLM Collaboration (2606.28958) — 2026-06-27
- MEMPROBE: Probing Long-Term Agent Memory via Hidden User-State Recovery (2606.24595) — 2026-06-23
- Governed Shared Memory for Multi-Agent LLM Systems (2606.24535) — 2026-06-23

**Optimization (3):**
- When Not to Write Memory: Governing False Promotion from Correlated Agent Traces / GovMem (2607.02579) — 2026-06-30
- Selective Memory Retention for Long-Horizon LLM Agents / TraceRetain (2606.29178) — 2026-06-28
- Forget to Improve: On-Device LLM-Agent Continual Learning via Budget-Curated Memory (2606.25115) — 2026-06-23

**Near-misses considered and excluded:**
- MemDelta (2606.29914) and AgenticSTS (2607.02255) — memory-evaluation protocol/testbed methodology, not a security attack/defense or a concrete compression/efficiency technique.
- Manufactured Confidence (2606.29279), TRUSTMEM (2606.25161), Supersede (2606.27472) — memory-consolidation quality/robustness studies, on the edge of scope; deferred to keep this run focused on the strongest security/optimization matches.

## 2026-07-07 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new agent-memory papers published/revised in roughly the last 3 days. Found 6 new, verified, on-topic papers (each checked against its arXiv abstract page). One (A-TMA, 2026-07-02) fell just outside the strict window but was clearly on-topic and missed by prior runs, so it was included.

**Security (2):**
- Your Agent's Memories Are Not Its Own: Forged Reasoning Attacks on LLM Agent Memory and Defenses / FARMA + SENTINEL (2607.05029) — 2026-07-06
- PiSAs: Benchmarking Contextual Integrity in Multi-User Agentic Systems (2607.05318) — 2026-07-06

**Optimization (4):**
- Memory-Orchestrated Semantic System (MOSS): An Auditable Agentic Memory Architecture (2607.04391) — 2026-07-05
- PLACEMEM: Toward a Compute-Aware Memory Plane for Lifelong Agents (2607.04089) — 2026-07-05
- SelfMem: Self-Optimizing Memory for AI Agents (2607.03726) — 2026-07-04
- A-TMA: Decoupling State-Aware Memory Failures in Long-Term Agent Memory (2607.01935) — 2026-07-02

**Near-misses considered and excluded:**
- MemSyco-Bench: Benchmarking Sycophancy in Agent Memory (2607.01071, 2026-07-01) — memory-induced sycophancy benchmark, neither an adversarial security attack nor a compression/efficiency technique.
- ArchEval (2607.03601) and Object-Centric Environment Modeling for Agentic Tasks (2607.02846) — agent benchmarks/experience-modeling that touch "memory" incidentally, not agent memory security or optimization methods.

## 2026-07-06 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new agent-memory papers published/revised in roughly the last 3-5 days. Found 2 new, verified, on-topic papers (both Optimization — no new Security papers found this run).

**Optimization (2):**
- Self-GC: Self-Governing Context for Long-Horizon LLM Agents (2607.00692) — 2026-07-01
- AutoMem: Automated Learning of Memory as a Cognitive Skill (2607.01224) — 2026-07-01

## 2026-07-05 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new agent-memory papers published/revised in roughly the last 3-5 days, widened slightly to catch anything just outside that window. Found 3 new, verified, on-topic papers.

**Security (1):**
- Forensic Trajectory Signatures for Agent Memory Poisoning Detection (2606.30566) — 2026-06-29

**Optimization (2):**
- Imprint: Online Memory Compression for Long-Horizon Egocentric QA (2607.00696) — 2026-07-01
- Memory Depth, Not Memory Access: Selective Parametric Consolidation for Long-Running Language Agents (2606.26806) — 2026-06-25

## 2026-07-04 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new agent-memory papers published/revised in the last 3 days. Found 3 new, verified, on-topic papers.

**Security (2):**
- KidnapRAG: A Black-Box Attack for Hijacking Reasoning in Agentic RAG Systems (2607.00422) — 2026-07-01
- ElephantAgent: Contextual State Continuity in Agentic Systems (2607.01919) — 2026-07-02

**Optimization (1):**
- Auditing Forgetting in Limited Memory Language Models (2607.00605) — 2026-07-01

## 2026-07-03 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new agent-memory papers. Only one paper fell inside the strict last-3-days window (2026-06-30 to 2026-07-03: ContextSniper, 2607.01916), so the search was widened, which surfaced a substantial backlog of clearly on-topic, previously-untracked papers from Feb–Jun 2026 that earlier runs' searches had missed. All 17 were individually verified against their arXiv abstract pages before inclusion. 17 new papers confirmed and added.

**Security (11):**
- FragFuse: Bypassing Access Control of LLM Agents via Memory-Based Query Fragmentation and Fusion (2606.15609) — 2026-06-14
- Selection Integrity for LLM Graph Memory (2606.12290) — 2026-06-10
- Deployment-Time Memorization in Foundation-Model Agents (2606.10062) — 2026-06-08
- MemAudit: Post-hoc Auditing of Poisoned Agent Memory (2605.23723) — 2026-05-22
- State Contamination in Memory-Augmented LLM Agents (2605.16746) — 2026-05-16
- MemMorph: Tool Hijacking in LLM Agents via Memory Poisoning (2605.26154) — 2026-05-24
- Poison Once, Exploit Forever: Environment-Injected Memory Poisoning Attacks on Web Agents / eTAMP (2604.02623) — 2026-04-03
- Trojan Hippo: Weaponizing Agent Memory for Data Exfiltration (2605.01970) — 2026-05-03
- AgentLeak: A Benchmark for Internal-Channel Privacy Leakage in Multi-Agent LLM Systems (2602.11510) — 2026-02-12
- SuperLocalMemory: Privacy-Preserving Multi-Agent Memory with Bayesian Trust Defense (2603.02240) — 2026-02-17
- Remembering More, Risking More: Longitudinal Safety Risks in Memory-Equipped LLM Agents (2605.17830) — 2026-05-18

**Optimization (6):**
- Control-Plane Placement Shapes Forgetting / ForgetEval (2606.15903) — 2026-06-14
- Are We Ready For An Agent-Native Memory System? (2606.24775) — 2026-06-23
- ContextSniper: Token-Efficient Code Memory for Repository-Level Program Repair (2607.01916) — 2026-07-02
- Active Context Compression: Autonomous Memory Management in LLM Agents / Focus (2601.07190) — 2026-01-12
- Eywa: Provenance-Grounded Long-Term Memory for AI Agents (2605.30771) — 2026-05-29
- Mem-π: Adaptive Memory through Learning When and What to Generate (2605.21463) — 2026-05-20

**Near-misses considered and excluded:**
- Memory Contagion: Cross-Temporal Propagation of Evaluator Bias via Agent Memory (2606.23195, 2026-06-22) — bias-propagation phenomenon through shared memory, not an adversarial poisoning/privacy attack or a compression/efficiency technique.

## 2026-07-02 (scheduled scan)

Searched arXiv (cs.AI, cs.CL, cs.CR, cs.LG, cs.MA) and the web for new agent-memory papers, focused on the last ~3 days (2026-06-29 to 2026-07-02), with two clearly relevant papers included just outside that window (2026-06-25, 2026-06-27). 6 new papers confirmed and added.

**Security (2):**
- Always-On Agents: A Survey of Persistent Memory, State, and Governance in LLM Agents (2606.30306) — 2026-06-29
- Agents That Know Too Much: A Data-Centric Survey of Privacy in LLM Agents (2606.26627) — 2026-06-25

**Optimization (4):**
- Mandol: An Agglomerative Agent Memory System for Long-Term Conversations (2606.29778) — 2026-06-29
- Neural Procedural Memory: Empowering LLM Agents with Implicit Activation Steering (2606.29824) — 2026-06-29
- What Memory Do GUI Agents Really Need? From Passive Records to Active Task-Driving States (2606.31612) — 2026-06-30
- HyphaeDB: A Living Knowledge Topology for Agent-First Memory (2606.28781) — 2026-06-27

**Near-misses considered and excluded:**
- MemDelta: Controlled Baselines and Hidden Confounds in Agent Memory Evaluation (2606.29914, 2026-06-29) — benchmarking-methodology critique, not itself an attack or optimization technique.
- Analytic Concept-Centric Memory for Agentic Embodied Manipulation (2606.29774, 2026-06-29) — robotics/embodied-manipulation memory, different subfield from textual/RAG agent memory security or optimization.
- DMV-Bench: Diagnosing Long-Horizon Multimodal Agents' Visual Memory with Incidental Cue Injection (2606.27499, 2026-06-25) — visual-memory retention robustness benchmark, not a privacy/poisoning attack or a compression/efficiency method.
- CogniFold: Always-On Proactive Memory via Cognitive Folding (2605.13438, latest revision 2026-06-17) — outside the recency window.
- Governed Shared Memory for Multi-Agent LLM Systems (2606.24535, 2026-06-23) and Forget to Improve (2606.25115, 2026-06-23) — relevant but outside the recency window; left for a future run if still novel then.

## 2026-07-02 (user-submitted, single paper)

- Opal: Private Memory for Personal AI (2604.02522) — confirmed on-topic, ORAM-style trusted-enclave memory for agentic systems combining privacy and efficiency gains.

## 2026-07-02 (user-submitted batch)

User submitted 6 candidates to verify; 5 confirmed and added, 1 skipped as off-topic.

**Security (4):**
- ADAM: A Systematic Data Extraction Attack on Agent Memory via Adaptive Querying (2604.09747)
- Governing Evolving Memory in LLM Agents / SSGM (2603.11768)
- Beyond Similarity: Trustworthy Memory Search for Personal AI Agents / MemGate (2606.06054)
- Unveiling Privacy Risks in LLM Agent Memory / MEXTRA (2502.13172)

**Optimization (1, flagged as adjacent infra):**
- Onyx: Cost-Efficient Disk-Oblivious ANN Search (2604.20401) — general oblivious ANN search, not agent-specific; included at user's request as retrieval infra relevant to vector-backed agent memory.

**Skipped:**
- USENIX Security '25 "Found in Translation: A Generative Language Modeling Approach to Memory Access Pattern Attacks" (jia-grace) — about OS-level memory-paging side-channel attacks, not LLM agent memory. Keyword-collision false positive.

## 2026-07-02 (manual seed run)

Seeded the tracker with 12 papers found via arXiv/web search, covering agent
memory security (poisoning/injection attacks and defenses) and optimization
(compression, retrieval efficiency, forgetting policies) published Jan–Jun 2026.

**Security (7):**
- Securing LLM-Agent Long-Term Memory Against Poisoning (2606.24322)
- From Untrusted Input to Trusted Memory (2606.04329)
- Defense effectiveness across architectural layers (2605.08442)
- Plant, Persist, Trigger: Sleeper Attack on LLM Agents (2605.28201)
- Hidden in Memory: Sleeper Memory Poisoning in LLM Agents (2605.15338)
- A Survey on Long-Term Memory Security in LLM Agents (2604.16548)
- Memory Poisoning Attack and Defense on Memory Based LLM-Agents (2601.05504)

**Optimization (5):**
- MemRefine: LLM-Guided Compression for Long-Term Agent Memory (2606.13177)
- Remember the Decision, Not the Description (2605.10870)
- Experience Compression Spectrum (2604.15877)
- MemMachine: A Ground-Truth-Preserving Memory System (2604.04853)
- Anatomy of Agentic Memory (2602.19320)
