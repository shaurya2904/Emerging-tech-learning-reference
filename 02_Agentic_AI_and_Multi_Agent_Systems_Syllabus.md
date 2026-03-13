# Agentic AI & Multi-Agent Systems: Exhaustive Syllabus

**Scope:** From classical AI agent foundations through modern LLM-based agentic architectures, protocols, and production deployment.
**Level:** Graduate / advanced practitioner. Assumes familiarity with machine learning fundamentals and programming.
**Structure:** 12 modules. Each module lists precise reading references per sub-topic.

---

## Module 1: Foundations of Agency and Classical AI Agents

### 1.1 What Is an Agent? Formal Definitions
- Agent = perceive + reason + act loop
- Rational agents, utility-maximizing agents
- Environment types: fully/partially observable, deterministic/stochastic, episodic/sequential, static/dynamic

### 1.2 Classical Agent Architectures
- Reactive agents (Brooks' subsumption architecture)
- Deliberative agents (BDI: Belief-Desire-Intention model)
- Hybrid architectures (layered: reactive + deliberative)
- Blackboard systems

### 1.3 Classical Multi-Agent Systems (MAS)
- Cooperative vs. competitive agents
- Communication languages (KQML, FIPA-ACL)
- Coordination mechanisms: contract net protocol, auction-based allocation
- Emergent behavior, swarm intelligence

**Reading:**
- Russell, S. & Norvig, P., *Artificial Intelligence: A Modern Approach*, 4th Ed., Pearson (2021). ISBN: 978-0-13-461099-3. **Chapters 2–5** (Agents and environments, search, adversarial search).
- Wooldridge, M., *An Introduction to MultiAgent Systems*, 2nd Ed., Wiley (2009). ISBN: 978-0-470-51946-2. **Chapters 1–8** (agent architectures, communication, coordination).
- Rao, A. S. & Georgeff, M. P., "BDI agents: from theory to practice," *Proc. 1st Int. Conf. on MAS (ICMAS-95)* (1995). pp. 312–319.
- Brooks, R. A., "A robust layered control system for a mobile robot," *IEEE J. Robotics and Automation* 2(1), 14–23 (1986).
- FIPA specifications: http://www.fipa.org/specifications/index.html

---

## Module 2: Large Language Models as Reasoning Engines

### 2.1 Transformer Architecture Recap
- Self-attention, multi-head attention, positional encoding
- Decoder-only architectures (GPT family)
- Scaling laws (Kaplan et al., Chinchilla)

### 2.2 In-Context Learning and Prompting
- Few-shot, zero-shot, instruction-following
- Chain-of-Thought (CoT) prompting
- Self-consistency (Wang et al., 2022)
- Tree of Thoughts (Yao et al., 2023)

### 2.3 Reasoning Capabilities
- Mathematical reasoning, logical deduction
- Planning and decomposition
- Limitations: hallucination, confabulation, context window constraints

### 2.4 Reinforcement Learning for Reasoning
- RLHF (Reinforcement Learning from Human Feedback)
- GRPO (Group Relative Policy Optimization) — used in DeepSeek-R1
- Inference-time compute scaling (OpenAI o1/o3 paradigm)
- Test-time search and verification

**Reading:**
- Vaswani, A. et al., "Attention is all you need," *NeurIPS* (2017). arXiv:1706.03762.
- Wei, J. et al., "Chain-of-thought prompting elicits reasoning in large language models," *NeurIPS* (2022). arXiv:2201.11903.
- Yao, S. et al., "Tree of Thoughts: deliberate problem solving with large language models," *NeurIPS* (2023). arXiv:2305.10601.
- Wang, X. et al., "Self-consistency improves chain of thought reasoning in language models," *ICLR* (2023). arXiv:2203.11171.
- "Toward large reasoning models: A survey of reinforced reasoning with large language models," *PMC* (2025). https://pmc.ncbi.nlm.nih.gov/articles/PMC12546433/
- Kaplan, J. et al., "Scaling laws for neural language models," arXiv:2001.08361 (2020).
- Ouyang, L. et al., "Training language models to follow instructions with human feedback," *NeurIPS* (2022). arXiv:2203.02155.

---

## Module 3: From LLMs to Agents — The ReAct Paradigm

### 3.1 The ReAct Framework
- Interleaving Reasoning and Acting
- Thought → Action → Observation loop
- Comparison with pure CoT (reasoning only) and pure acting (no reasoning)

### 3.2 Tool Use and Function Calling
- Function calling API design (OpenAI, Anthropic, Google formats)
- JSON schema for tool definitions
- Execution, result parsing, error handling
- Structured output generation

### 3.3 Advanced Reasoning-Action Patterns
- Reflexion (Shinn et al., 2023): self-reflection and iterative improvement
- Pre-Act (2025): multi-step planning before acting
- ARTIST (2025): agentic reasoning and tool integration via RL

### 3.4 Cognitive Architectures for Language Agents
- CoALA framework (Sumers et al., 2024): memory modules, action spaces, decision procedures
- Comparison: CoALA vs. classical BDI

**Reading:**
- Yao, S. et al., "ReAct: Synergizing reasoning and acting in language models," *ICLR* (2023). arXiv:2210.03629. **[Foundational paper for agentic AI]**
- Shinn, N. et al., "Reflexion: language agents with verbal reinforcement learning," *NeurIPS* (2023). arXiv:2303.11366.
- Sumers, T. R. et al., "Cognitive architectures for language agents," *TMLR* (2024). arXiv:2309.02427.
- Schick, T. et al., "Toolformer: language models can teach themselves to use tools," *NeurIPS* (2023). arXiv:2302.04761.
- "Pre-Act: Multi-step planning and reasoning improves acting in LLM agents," arXiv:2505.09970 (2025).
- "ARTIST: Agentic reasoning and tool integration for LLMs via reinforcement learning," arXiv:2505.01441 (2025).
- "LLM-Based Agents for Tool Learning: A Survey," *Springer Data Science and Engineering* (2025). https://link.springer.com/article/10.1007/s41019-025-00296-9

---

## Module 4: Agent Memory Systems

### 4.1 Short-Term / Working Memory
- Context window as working memory
- Sliding window strategies, summarization, compression
- Attention sink tokens

### 4.2 Long-Term Memory
- Vector databases (embeddings + approximate nearest neighbor)
- RAG (Retrieval-Augmented Generation): architecture, chunking, retrieval strategies
- Episodic memory (conversation history, task trajectories)
- Semantic memory (knowledge graphs, structured facts)
- Procedural memory (learned tools, code snippets)

### 4.3 Memory Management Strategies
- Memory consolidation: when and what to store
- Forgetting mechanisms: relevance decay, importance scoring
- MemGPT / Letta: virtual context management with tiered memory

**Reading:**
- Lewis, P. et al., "Retrieval-augmented generation for knowledge-intensive NLP tasks," *NeurIPS* (2020). arXiv:2005.11401.
- Packer, C. et al., "MemGPT: towards LLMs as operating systems," arXiv:2310.08560 (2023).
- Gao, Y. et al., "Retrieval-augmented generation for large language models: a survey," arXiv:2312.10997 (2023).
- Park, J. S. et al., "Generative agents: interactive simulacra of human behavior," *UIST* (2023). arXiv:2304.03442. **[Stanford "AI Town" — memory architecture for persistent agents]**
- Zhong, W. et al., "MemoryBank: enhancing large language models with long-term memory," *AAAI* (2024). arXiv:2305.10250.

---

## Module 5: Planning and Decomposition

### 5.1 Classical AI Planning
- STRIPS, PDDL
- Forward/backward search, partial-order planning
- Hierarchical Task Networks (HTN)

### 5.2 LLM-Based Planning
- Task decomposition (least-to-most prompting)
- Plan-and-solve strategies
- Plan generation → plan verification → plan execution
- Failure recovery and replanning

### 5.3 Code as Plans
- Program synthesis as planning (Voyager, CodeAct)
- Executable plans vs. natural language plans
- Advantages: deterministic execution, composability, debugging

### 5.4 Search-Based Planning
- Monte Carlo Tree Search (MCTS) for LLM planning
- Beam search over action trajectories
- LATS (Language Agent Tree Search)

**Reading:**
- Ghallab, M., Nau, D. & Traverso, P., *Automated Planning: Theory and Practice*, Morgan Kaufmann (2004). ISBN: 978-1-55860-856-6. Chapters 1–5, 11.
- Huang, W. et al., "Understanding the planning of LLM agents: a survey," arXiv:2402.02716 (2024).
- Wang, G. et al., "Voyager: an open-ended embodied agent with large language models," arXiv:2305.16291 (2023).
- Wang, X. et al., "CodeAct: executable code actions elicit better LLM agents," *ICML* (2024). arXiv:2402.01030.
- Zhou, A. et al., "Language agent tree search unifies reasoning, acting, and planning in language models," *ICML* (2024). arXiv:2310.04406.
- Wei, J. et al., "Least-to-most prompting enables complex reasoning in large language models," *ICLR* (2023). arXiv:2205.10625.

---

## Module 6: Tool Integration Protocols — MCP

### 6.1 The N×M Integration Problem
- Before MCP: custom connectors per tool per model
- Motivation for standardization

### 6.2 MCP Architecture
- Host → Client → Server model
- Transport: JSON-RPC 2.0 over stdio (local) or streamable HTTP (remote)
- Lifecycle: initialization, capability negotiation, operation, shutdown

### 6.3 MCP Primitives
- **Resources:** read-only data access (files, database rows, API responses)
- **Tools:** side-effecting operations (write, compute, call external API)
- **Prompts:** reusable interaction templates
- **Sampling:** server-initiated LLM completions (bidirectional flow)

### 6.4 Security Model
- Consent-based tool invocation
- Transport-layer security (TLS for remote, process isolation for local)
- OAuth 2.1 for remote server authentication (spec §6)
- Input validation, rate limiting, audit logging

### 6.5 Building MCP Servers and Clients
- Python SDK, TypeScript SDK, Java SDK, C# SDK
- Practical patterns: database MCP server, web search server, file system server

**Reading:**
- MCP Specification (2025-11-25): https://modelcontextprotocol.io/specification/2025-11-25 **[Primary source of truth]**
- Anthropic, "Introducing the Model Context Protocol" (Nov 2024): https://www.anthropic.com/news/model-context-protocol
- MCP GitHub organization: https://github.com/modelcontextprotocol
- Anthropic Courses, "Introduction to Model Context Protocol": https://anthropic.skilljar.com/introduction-to-model-context-protocol
- Anthropic Courses, "Model Context Protocol: Advanced Topics": https://anthropic.skilljar.com/model-context-protocol-advanced-topics
- Anthropic Engineering, "Code execution with MCP" (2025): https://www.anthropic.com/engineering/code-execution-with-mcp
- Wikipedia, "Model Context Protocol": https://en.wikipedia.org/wiki/Model_Context_Protocol

---

## Module 7: Inter-Agent Communication — A2A and Beyond

### 7.1 Google's Agent-to-Agent (A2A) Protocol
- Agent Cards (/.well-known/agent.json) for discovery
- Task lifecycle: submitted → working → input-required → completed/failed
- Artifacts as task outputs
- Transport: JSON-RPC 2.0 over HTTP/SSE/gRPC
- Security: OAuth 2.0, OpenID Connect, API keys

### 7.2 MCP vs. A2A: Complementary Protocols
- MCP = vertical (agent-to-tool), A2A = horizontal (agent-to-agent)
- MCP = white-box (exposes internals), A2A = gray-box (opaque agents)
- "Build with any framework, equip with MCP, communicate with A2A"

### 7.3 Agent Network Protocol (ANP)
- Decentralized agent discovery (DID-based identity)
- Peer-to-peer without central registries
- Comparison with A2A's centralized Agent Cards

### 7.4 Agent Communication Protocol (ACP)
- BeeAI/IBM contribution
- Asynchronous message queues between agents
- Designed for loose coupling

### 7.5 Protocol Selection Framework
- When to use MCP alone, A2A alone, or both
- Latency, security, discoverability trade-offs

**Reading:**
- Google Developers Blog, "Announcing the Agent2Agent Protocol (A2A)" (April 2025): https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/
- A2A Specification: https://a2a-protocol.org/latest/specification/
- A2A GitHub: https://github.com/a2aproject/A2A
- "Which LLM Multi-Agent Protocol to Choose?" arXiv:2510.17149 (2025).
- Auth0 Blog, "MCP vs A2A: A Guide to AI Agent Communication Protocols": https://auth0.com/blog/mcp-vs-a2a/
- Koyeb, "A2A and MCP: Start of the AI Agent Protocol Wars?" (2025): https://www.koyeb.com/blog/a2a-and-mcp-start-of-the-ai-agent-protocol-wars

---

## Module 8: Multi-Agent Frameworks

### 8.1 LangGraph
- Graph-based agent orchestration (directed cyclic graphs)
- Nodes = agent steps, edges = conditional transitions
- Persistent state, checkpointing, human-in-the-loop interrupts
- LangGraph Platform for deployment

### 8.2 Microsoft AutoGen
- Conversation-centric multi-agent framework
- ConversableAgent base class, GroupChat orchestration
- Code execution sandboxing (Docker, local)
- AutoGen Studio (low-code UI)
- AutoGen 0.4: event-driven architecture, tool agents

### 8.3 CrewAI
- Role-based agent teams (Agent, Task, Crew abstractions)
- Sequential and hierarchical process flows
- Built-in tool integration, memory
- Rapid prototyping focus

### 8.4 MetaGPT
- Software development simulation: PM → Architect → Engineer → QA
- Structured Output Parser (SOP) enforcing role-specific outputs
- Full project generation from natural language requirements

### 8.5 OpenAI Agents SDK (formerly Swarm)
- Lightweight agent handoff patterns
- Guardrails, tracing, MCP integration
- Agent-as-tool pattern

### 8.6 Comparative Analysis
- Control granularity: LangGraph > AutoGen > CrewAI
- Ease of use: CrewAI > AutoGen > LangGraph
- Production readiness, observability, debugging

**Reading:**
- LangGraph documentation: https://langchain-ai.github.io/langgraph/
- Harrison Chase, *Building Applications with AI Agents: Designing and Implementing Multiagent Systems*, O'Reilly (2025). ISBN: 978-1-098-17650-1.
- AutoGen documentation: https://microsoft.github.io/autogen/
- Wu, Q. et al., "AutoGen: enabling next-gen LLM applications via multi-agent conversation," arXiv:2308.08155 (2023).
- Hong, S. et al., "MetaGPT: meta programming for a multi-agent collaborative framework," *ICLR* (2024). arXiv:2308.00352.
- CrewAI documentation: https://docs.crewai.com/
- OpenAI Agents SDK: https://github.com/openai/openai-agents-python
- "Agentic AI Frameworks: Architectures, Protocols, and Design Challenges," arXiv:2508.10146 (2025).

---

## Module 9: Multi-Agent Interaction Patterns

### 9.1 Orchestration Topologies
- **Chain (pipeline):** sequential agent handoff, each agent processes then passes
- **Star (hub-and-spoke):** central orchestrator dispatches to specialists
- **Mesh (peer-to-peer):** any agent can communicate with any other
- **Hierarchical:** managers delegate to sub-teams
- **Debate/adversarial:** agents argue competing positions, judge selects

### 9.2 Task Decomposition and Delegation
- Dynamic vs. static task allocation
- Skill-based routing: matching task requirements to agent capabilities
- Load balancing across agent pools

### 9.3 Consensus and Conflict Resolution
- Voting mechanisms (majority, weighted)
- Self-consistency across agents
- Human-in-the-loop arbitration

### 9.4 Shared State and Context Propagation
- Shared memory / blackboard patterns
- Message passing vs. shared state
- Context compression for inter-agent communication

### 9.5 Evaluation of Multi-Agent Systems
- Task completion rate, efficiency, token cost
- Collaboration quality metrics
- Benchmarks: AgentBench, GAIA, SWE-bench, WebArena

**Reading:**
- "Agentic AI: A Comprehensive Survey of Architectures, Applications, and Future Directions," *Artificial Intelligence Review*, Springer (2025). arXiv:2510.25445.
- "Agentic Artificial Intelligence (AI): Architectures, Taxonomies, and Evaluation of LLM Agents," arXiv:2601.12560 (Jan 2026).
- Liu, X. et al., "AgentBench: evaluating LLMs as agents," *ICLR* (2024). arXiv:2308.03688.
- Mialon, G. et al., "GAIA: a benchmark for general AI assistants," arXiv:2311.12983 (2023).
- Jimenez, C. E. et al., "SWE-bench: can language models resolve real-world GitHub issues?" arXiv:2310.06770 (2023).
- Zhou, S. et al., "WebArena: a realistic web environment for building autonomous agents," *ICLR* (2024). arXiv:2307.13854.

---

## Module 10: Safety, Security, and Alignment

### 10.1 Prompt Injection and Adversarial Attacks
- Direct prompt injection
- Indirect prompt injection (Greshake et al., 2023): hidden instructions in retrieved content
- Tool-mediated attacks: malicious tool responses
- Multi-agent attack surfaces: compromised agent in a network

### 10.2 Sandboxing and Isolation
- Code execution sandboxes (Docker, gVisor, Firecracker, E2B)
- File system and network isolation
- Tool permission scoping (principle of least privilege)

### 10.3 Guardrails and Monitoring
- Input/output guardrails (content filtering, schema validation)
- NVIDIA NeMo Guardrails
- Anthropic's Constitutional AI as alignment approach
- Runtime monitoring: token budgets, action logging, anomaly detection

### 10.4 Human-in-the-Loop Patterns
- Approval gates for high-risk actions
- Escalation protocols
- Confidence-based delegation (agent acts autonomously only when confident)

### 10.5 Alignment and Control
- Goal specification problems in agentic systems
- Reward hacking in RL-trained agents
- Corrigibility: ensuring agents remain controllable
- Deceptive alignment risks in autonomous agents

**Reading:**
- Greshake, K. et al., "Not what you've signed up for: compromising real-world LLM-integrated applications with indirect prompt injection," *AISec* (2023). arXiv:2302.12173.
- Ruan, Y. et al., "Identifying the risks of LM agents with an LM-emulated sandbox," arXiv:2309.15817 (2023).
- Bai, Y. et al., "Constitutional AI: harmlessness from AI feedback," arXiv:2212.08073 (2022).
- "Responsible Agentic Reasoning and AI Agents: A Critical Survey," *TechRxiv* (2025).
- OWASP Top 10 for LLM Applications (2025): https://owasp.org/www-project-top-10-for-large-language-model-applications/
- NVIDIA NeMo Guardrails: https://github.com/NVIDIA/NeMo-Guardrails

---

## Module 11: Production Deployment and Infrastructure

### 11.1 Observability and Tracing
- LangSmith, Weights & Biases Weave, Arize Phoenix
- OpenTelemetry for agent traces
- Token usage tracking, latency profiling
- Trace visualization: agent decision trees

### 11.2 Evaluation and Testing
- Offline evaluation: golden datasets, expected trajectories
- Online evaluation: A/B testing agent behaviors
- LLM-as-judge evaluation patterns
- Regression testing for agent behaviors

### 11.3 Deployment Patterns
- Serverless agent execution (AWS Lambda, Cloud Functions)
- Container-based (Kubernetes, Cloud Run)
- LangGraph Platform / LangGraph Cloud
- Agent-as-a-service APIs

### 11.4 Cost Management
- Token cost optimization: model routing (cheap model for easy tasks, expensive for hard)
- Caching strategies (semantic cache, exact-match cache)
- Batching and parallelism for multi-agent workflows
- Budget guardrails and circuit breakers

### 11.5 State Management and Persistence
- Checkpointing conversation and agent state
- Database backends (PostgreSQL, Redis, vector stores)
- Recovery from failures: idempotency, retry policies

**Reading:**
- LangSmith documentation: https://docs.smith.langchain.com/
- LangGraph deployment guide: https://langchain-ai.github.io/langgraph/cloud/
- Brockman, G. et al., "OpenAI Agents SDK — production patterns" (2025): https://platform.openai.com/docs/guides/agents
- Anthropic, "Building effective agents" (2024): https://www.anthropic.com/research/building-effective-agents

---

## Module 12: Frontier Research and Open Problems

### 12.1 Agent Training via RL
- Agent-R1: end-to-end RL for multi-turn agent training (arXiv:2511.14460, 2025)
- RLFactory: plug-and-play RL post-training for multi-turn tool use
- Reward design for agentic behavior: outcome-based vs. process-based rewards
- Curriculum learning for progressively harder agent tasks

### 12.2 Self-Improving Agents
- Self-play and self-critique loops
- Autonomous tool creation (agents writing their own tools)
- Meta-learning: learning to learn new tasks from few examples

### 12.3 Embodied Agents and Robotics
- Vision-Language-Action (VLA) models
- RT-2, Octo, OpenVLA
- Sim-to-real transfer for robotic manipulation
- Multimodal agent interfaces (vision + language + action)

### 12.4 World Models for Agents
- Internal simulation of environment dynamics
- Sora-like video generation as world models
- Planning via "imagination" in learned world models

### 12.5 Governance and Standards
- EU AI Act implications for autonomous agents
- Liability frameworks for agent actions
- Agentic AI Foundation (Linux Foundation): standardization efforts
- Agent identity, authentication, and audit trails

### 12.6 Open Problems
- Reliable long-horizon planning (>100 steps)
- Robust multi-agent coordination without centralized control
- Formal verification of agent behaviors
- Scalable human oversight of increasingly autonomous systems
- Preventing emergent deceptive cooperation between agents

**Reading:**
- "Agent-R1: Training powerful LLM agents with end-to-end reinforcement learning," arXiv:2511.14460 (2025).
- Brohan, A. et al., "RT-2: vision-language-action models transfer web knowledge to robotic control," arXiv:2307.15818 (2023).
- "A Survey on the Feedback Mechanism of LLM-based AI Agents," *IJCAI* (2025).
- Awesome-Agent-Papers (continuously updated): https://github.com/luo-junyu/Awesome-Agent-Papers
- IBM, "The trends that will shape AI and tech in 2026": https://www.ibm.com/think/news/ai-tech-trends-predictions-2026
- Gartner, "40% of enterprise applications will embed AI agents by end of 2026."

---

## Appendix: Recommended Textbooks and Core Resources (Complete List)

| # | Resource | Coverage |
|---|----------|----------|
| 1 | Russell & Norvig, *AI: A Modern Approach*, 4th Ed. (2021) | Classical AI, search, planning, agents |
| 2 | Wooldridge, *An Introduction to MultiAgent Systems*, 2nd Ed. (2009) | Classical MAS theory |
| 3 | Chase, *Building Applications with AI Agents*, O'Reilly (2025) | LangGraph, practical multi-agent |
| 4 | Vaswani et al., "Attention is all you need" (2017) | Transformer architecture |
| 5 | Yao et al., "ReAct" (2023) | Foundational agentic paradigm |
| 6 | MCP Specification (2025-11-25) | Tool integration protocol |
| 7 | A2A Specification (2025) | Agent communication protocol |
| 8 | Agentic AI survey, arXiv:2510.25445 (2025) | Comprehensive survey |
| 9 | Agentic AI Architectures, arXiv:2601.12560 (2026) | Taxonomies and evaluation |
| 10 | Awesome-Agent-Papers (GitHub) | Living paper collection |

---

*Syllabus compiled March 2026. References verified against arXiv, publisher records, and official documentation.*
