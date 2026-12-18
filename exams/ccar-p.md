# CCAR-P study guide: Claude Certified Architect, Professional (CCA-P)

CCAR-P, also written CCA-P, checks that you can own a Claude solution from design to delivery. Its seven domains cover architecture, models and prompting, integration across the Anthropic API and the cloud platforms, evaluation, governance and risk, stakeholders, and team enablement.

Anthropic wrote it for mid-level and senior solution architects, AI and ML engineers, technical leads and senior software engineers who sit between business needs and the build. The guide expects three or more years in systems architecture or platform engineering and at least six months with Claude in production.

[← All exams](../README.md)

## Exam facts

| | |
|---|---|
| Fee | $175 |
| Questions | 70, of which 60 are scored |
| Time | 120 minutes |
| Pass mark | 720 on a scale of 100 to 1,000 |
| Format | Scenario-based multiple choice |
| Before this exam | Architect Foundations is the recommended preparation. You may still sit CCAR-P first. |

## Domains, heaviest first

| Domain | Weight |
|---|---|
| 3. Integration | 21% |
| 1. Solution design and architecture | 18% |
| 4. Evaluation, testing and optimization | 17% |
| 5. Governance, safety and risk management | 16% |
| 2. Claude models, prompting and context engineering | 13% |
| 7. Developer productivity and operational enablement | 8% |
| 6. Stakeholder communication and lifecycle management | 7% |

### Domain 3: Integration (21%)

This domain covers how a Claude system connects to everything around it. You trim an agent's tool connections to the ones it needs, find exposed credentials and paths to higher privilege, and pick the change that relieves the real bottleneck, whether accuracy or latency. You choose between a RAG pipeline, agentic search and loading the whole corpus, and between MCP, a direct API or CLI call and a handoff to another agent. You also add monitoring that would catch a silent failure, and retries, idempotent tools and fallback routing for production traffic.

### Domain 1: Solution design and architecture (18%)

This domain covers which steps of a business process Claude does, which people keep and which they share. You test an architecture against its scale and access requirements, and you choose between a workflow, an agent, an augmented LLM and a Skills-based design. You judge orchestrator and subagent splits and weigh options by business value under a cost or SLA ceiling. You also pick a deployment surface, such as the Anthropic API, Amazon Bedrock, Google Vertex AI or Microsoft Foundry, and an agent runtime to match.

### Domain 4: Evaluation, testing and optimization (17%)

This domain covers evaluation as an architect's tool. After a failure reaches production, you find the metric the evaluation suite was missing. You derive evaluations from the business decision they support, correct bias in LLM judges such as position, length and self-preference, and run enough trials to separate a real difference from run-to-run noise. You also find root causes in logs and traces, reduce cost and latency using cache hit rates and telemetry, and plan a move to a new model version before the old one retires.

### Domain 5: Governance, safety and risk management (16%)

This domain covers placing guardrails on a misuse path while legitimate use carries on. You keep retrieved documents, tool results, MCP responses and third-party Skills from acting as instructions, and you rank risks by exposure. You place human checkpoints before irreversible actions, choose controls that meet a compliance duty, such as data residency, zero data retention, PII redaction, audit logs and tenant isolation, and trace bias to the data, the prompt or the evaluation.

### Domain 2: Claude models, prompting and context engineering (13%)

This domain covers picking the model tier that meets every latency, cost and quality limit, and fixing an underspecified system prompt. You choose among zero-shot, few-shot, prompted reasoning, native thinking and structured output. You manage token budgets with cache breakpoints that put stable content first and with Skill-based packaging, and you set reasoning effort and a context strategy such as context editing, the memory tool or compaction for long-running agents.

### Domain 7: Developer productivity and operational enablement (8%)

This domain covers packaging a Claude Code workflow as a plugin and rolling it out across an organization with managed settings. You configure permission modes, hooks, subagents and headless runs for team workflows, and you keep people accountable for the code that AI writes.

### Domain 6: Stakeholder communication and lifecycle management (7%)

This domain covers spotting a commitment in requirements or an SLA that goes beyond what the architecture can deliver. You write architecture decision records that state the tradeoff and the remaining risk, and you prepare handoff packages complete enough for the team that will run the system.

## Study order

1. Start with integration (domain 3) and solution design (domain 1), which together carry 39% of the marks.
2. Study evaluation (domain 4) and governance (domain 5) next. Both test judgement on evidence such as traces, results and risk lists.
3. Finish with models and prompting, team enablement and stakeholder work.

## Hands-on exercises

These are our own practice tasks, written for this guide.

- Draw one Claude system you know end to end, then mark the component that fails first if traffic grows tenfold.
- Write an architecture decision record for choosing between agentic search and a RAG pipeline for one corpus, with the remaining risk stated.
- Run the same prompt ten times on two configurations and compare the spread of scores before you compare the averages.
- Package a Claude Code Skill, a hook and a subagent as a plugin, and list which settings you would enforce for every team.

## Reading list

- [Building effective agents](https://www.anthropic.com/research/building-effective-agents) and [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)
- [Claude on Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock) and [Claude on Google Cloud](https://platform.claude.com/docs/en/build-with-claude/claude-on-vertex-ai)
- [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview), [choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) and [model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [effort](https://platform.claude.com/docs/en/build-with-claude/effort), [context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing), [compaction](https://platform.claude.com/docs/en/build-with-claude/compaction) and the [memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) and [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp)
- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) and [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [Mitigate jailbreaks and prompt injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)
- Claude Code: [plugins](https://code.claude.com/docs/en/plugins), [settings and managed policies](https://code.claude.com/docs/en/settings), [permission modes](https://code.claude.com/docs/en/permission-modes), [identity and access](https://code.claude.com/docs/en/iam) and [security](https://code.claude.com/docs/en/security)
- [Anthropic's Architect Professional prep courses](https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional) (Partner Academy account needed)

## More on CCAR-P

- [CCAR-P exam guide and practice test](https://preptopus.com/certifications/architect-professional/?src=github)
- [CCAR-F or CCAR-P](https://preptopus.com/guides/ccar-f-vs-ccar-p/?src=github)
- [What changed in the CCAR-P guide in December 2026](https://preptopus.com/guides/claude-exam-guide-changes-december-2026/?src=github)

Source: the Claude Certified Architect, Professional exam guide, effective 7 December 2026, on the [Anthropic Partner Academy](https://anthropic-partners.skilljar.com/claude-certified-architect-professional-certification).
