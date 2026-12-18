# CCDV-P study guide: Claude Certified Developer, Professional

CCDV-P checks that you can run Claude applications and agents in production at scale. Its eight domains cover orchestration, reliability and retrieval, monitoring, incident response, evaluation, cost and latency, runtime guardrails, and fleets of coding agents.

Anthropic wrote it for senior and staff engineers, platform and site reliability engineers who now look after LLM systems, and solutions engineers who answer for a live Claude application. The guide expects that you have built and deployed at least one tool-using agent in production.

[← All exams](../README.md)

## Exam facts

| | |
|---|---|
| Fee | $175 |
| Questions | 70, of which 60 are scored |
| Time | 120 minutes |
| Pass mark | 720 on a scale of 100 to 1,000 |
| Format | Scenario-based multiple choice and multiple response |
| Before this exam | Developer Foundations is the recommended preparation. You may still sit CCDV-P first. |

## Domains, heaviest first

| Domain | Weight |
|---|---|
| 2. Production integration, reliability and knowledge grounding | 20% |
| 1. Advanced agent architecture and orchestration | 17% |
| 3. Observability and production monitoring | 12% |
| 5. Evaluation engineering and quality assurance | 12% |
| 7. Runtime guardrails and production security | 11% |
| 4. Advanced debugging and incident response | 10% |
| 8. Agent fleet operations for software delivery | 10% |
| 6. Cost and latency optimization at scale | 8% |

### Domain 2: Production integration, reliability and knowledge grounding (20%)

This domain asks how a Claude service stays up under real load. You design retries, backoff, circuit breakers and fallbacks that handle a rate limit, a safety refusal and a full context window each in its own way. You also plan queues, batch pipelines and quotas for many tenants, run MCP servers in production with versioned tools and prompts, and roll out a new model or prompt in stages with a way back. The retrieval half covers agentic search against RAG, chunking, hybrid search, reranking and answers that cite their sources.

### Domain 1: Advanced agent architecture and orchestration (17%)

This domain covers multi-agent designs in production, such as a supervisor with workers, parallel subagents and steps that wait for a person's approval. You make long-running agents survive a restart through checkpoints and saved sessions, and you use cost and quality data to decide whether a system should stay a fixed workflow or become an agent. For agents that approach their context limit, you choose among compaction, context editing, persistent memory and tool search.

### Domain 3: Observability and production monitoring (12%)

This domain covers what you measure in a live Claude system. You add traces for agent loops and tool calls, token and cost metrics, and cache diagnostics, while respecting privacy limits such as zero data retention. You set service level indicators and objectives, build alerts and dashboards, and watch for quality drift after a model update. At high volume you sample and group traces to find failures that only show up across many of them.

### Domain 5: Evaluation engineering and quality assurance (12%)

This domain covers offline and online evaluation. You build golden sets, regression suites and evaluation gates in CI, and you keep them valid as the product changes. You build an LLM judge and check it against human labels for calibration, bias and drift across model versions. On live traffic you measure quality with sampling, A/B tests and user feedback, choosing metrics that suit the task.

### Domain 7: Runtime guardrails and production security (11%)

This domain covers layered guardrails for agents in production: input and output filters, PII redaction, hooks that enforce policy, sandboxes, and approval gates for irreversible actions. You defend agents that read untrusted content against prompt injection, tool and memory poisoning and data leaks, using the OWASP Top 10 for LLM Applications and the NIST AI Risk Management Framework. You also give agents their own identity, replace static API keys with workload identity federation, grant tools the least privilege they need and keep audit logs.

### Domain 4: Advanced debugging and incident response (10%)

This domain asks where a production failure starts: in the model output, the agent harness, a tool or the data. Refusals and retrieval failures count as failure types in their own right. During an outage or a quality drop you triage, mitigate, roll back and communicate, and afterwards you turn the incident into new evaluations, new monitoring and a postmortem.

### Domain 8: Agent fleet operations for software delivery (10%)

This domain covers many coding agents working at once. You split a large engineering task across agents on separate worktrees and plan how their changes merge. You introduce AI code review in shadow mode and calibrate it against human review before it can block a merge. You run agents on a schedule or in response to CI events, and you set managed settings, MCP allowlists and shared Skills for a whole organization.

### Domain 6: Cost and latency optimization at scale (8%)

This domain covers spend and speed across a fleet. You model and forecast cost, route requests between Claude models, tune caching, weigh batch against real-time pricing and enforce budgets per tenant. For latency you separate time to first token from total time, and you use streaming, parallel tool calls, cache checkpoints and effort settings to meet a target.

## Study order

1. Start with domain 2 and domain 1, which together carry 37% of the marks.
2. Study domains 3, 4 and 5 as one block, since monitoring, debugging and evaluation feed each other in production.
3. Finish with guardrails, fleets of coding agents, and cost and latency.

## Hands-on exercises

These are our own practice builds, written for this guide.

- Wrap a Claude API call in a retry policy that backs off on rate limits and stops at once on a refusal. Log which path each failure took.
- Add prompt caching to a long system prompt, then read the cache fields in the usage block to confirm the cache hits.
- Build a ten-case golden set for one task and run it in CI before any prompt change can merge.
- Write a Claude Code hook that blocks a destructive shell command and records the attempt.

## Reading list

- [Rate limits](https://platform.claude.com/docs/en/api/rate-limits) and [API errors](https://platform.claude.com/docs/en/api/errors)
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) and [batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction), [context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) and the [memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- [Tool search](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) and [citations](https://platform.claude.com/docs/en/build-with-claude/citations)
- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) and [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [Mitigate jailbreaks and prompt injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)
- [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) and [streaming](https://platform.claude.com/docs/en/build-with-claude/streaming)
- Claude Code: [hooks](https://code.claude.com/docs/en/hooks), [settings and managed policies](https://code.claude.com/docs/en/settings), [monitoring usage](https://code.claude.com/docs/en/monitoring-usage), [headless mode](https://code.claude.com/docs/en/headless) and [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) and the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework), which the exam guide names
- [Anthropic's Developer Professional prep courses](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional) (Partner Academy account needed)

## More on CCDV-P

- [CCDV-P exam guide and practice test](https://preptopus.com/certifications/developer-professional/?src=github)
- [How I passed CCDV-P with 937](https://preptopus.com/guides/how-i-passed-ccdv-p/?src=github)
- [CCDV-F or CCDV-P](https://preptopus.com/guides/ccdv-f-vs-ccdv-p/?src=github)

Source: the Claude Certified Developer, Professional exam guide, on the [Anthropic Partner Academy](https://anthropic-partners.skilljar.com/claude-certified-developer-professional-certification).
