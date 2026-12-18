# CCDV-F study guide: Claude Certified Developer, Foundations

CCDV-F checks that you can build and ship applications, agents and workflows with Claude. It covers the Messages API and SDKs, the Claude Agent SDK, tools and MCP, and Claude Code, with evaluation and security throughout.

Anthropic wrote it for software engineers, AI and ML engineers, full-stack and backend developers, and solutions engineers. The guide expects one to five years of software engineering, at least six months of hands-on work with Claude, and comfort with Python or TypeScript, REST APIs, JSON and the command line.

[← All exams](../README.md)

## Exam facts

| | |
|---|---|
| Fee | $125 |
| Questions | 70, of which 60 are scored |
| Time | 120 minutes |
| Pass mark | 720 on a scale of 100 to 1,000 |
| Format | Scenario-based multiple choice |
| Before this exam | You can sit it as your first Claude exam. |

## Domains, heaviest first

| Domain | Weight |
|---|---|
| 2. Applications and integration | 20% |
| 1. Agents and workflows | 17% |
| 6. Prompt and context engineering | 15% |
| 5. Model selection and optimization | 12% |
| 4. Eval, testing and debugging | 10% |
| 8. Tools and MCP | 10% |
| 3. Claude Code | 8% |
| 7. Security and safety | 8% |

### Domain 2: Applications and integration (20%)

This domain covers the Messages API in real code: message structure, tool use, streaming, vision, thinking, prompt caching, structured output and stop reasons, and the choice between real-time calls and batches. You judge what content crosses your application's boundary, and you set configuration across environments through CLAUDE.md, settings.json, pinned model versions, prompt versions and CI. You also read failing integration code, such as retry logic that treats a rate limit, an overload and an invalid request the same way.

### Domain 1: Agents and workflows (17%)

This domain asks whether a task needs a fixed workflow or an agent, how to split work between an orchestrator and subagents, and whether to host the harness yourself or use a managed, sandboxed runtime. You build Agent SDK definitions, custom loops and hooks that make required actions run every time. Given a trace of a misbehaving agent, you find the missing pattern, such as loop termination, subagent isolation or context management.

### Domain 6: Prompt and context engineering (15%)

This domain covers long sessions and reliable output. You fix context bloat with compaction, pruned tool output, subagents or a fresh session, and you revise a prompt that regression evaluations show is off target. You use structured output with strict schemas and parse any free-text fallback safely. You ground answers in supplied documents with citations, and you have Claude report plainly when the answer is absent from the documents.

### Domain 5: Model selection and optimization (12%)

This domain covers how tokens, context windows, sampling, non-determinism, adaptive thinking and effort levels shape what Claude returns. You pick a model tier against quality, latency and cost, and you plan for behaviour changes across releases with regression evaluations. You also find the main cost driver in usage data and reduce it with prompt caching, batch processing or token budgets.

### Domain 4: Eval, testing and debugging (10%)

This domain covers evaluations built from golden sets, regression tests, behavioural checks and LLM judges calibrated against human labels. Given a trace, you name the failure, such as hallucination, refusal, context loss or format drift, and you tell whether it starts in your integration code or in the model output.

### Domain 8: Tools and MCP (10%)

This domain covers tool schemas, descriptions that lead to the right call, and results trimmed to what the model needs. You build and deploy an MCP server with its tools, resources and prompts, over stdio or HTTP, with authentication. You also choose between built-in tools, custom tools, Skills and MCP servers for a given need.

### Domain 3: Claude Code (8%)

This domain covers using Claude Code across the CLI, desktop, IDE, web and mobile, with sessions, the CLAUDE.md hierarchy, settings.json, permission modes and headless runs. For a repeated team workflow you choose the right extension, whether a Skill, plugin, rules file, hook, subagent or slash command, and you package it for others.

### Domain 7: Security and safety (8%)

This domain covers layered defences against prompt injection and jailbreaks in agents that read untrusted content. You use hooks and least privilege so that destructive actions stay blocked even under hostile instructions. You keep API keys on the server, scope them to a workspace, separate them by environment and rotate them.

## Study order

1. Start with the Messages API and agents (domains 2 and 1), which carry 37% of the marks and underpin the rest.
2. Study prompting and context (domain 6) with model selection and cost (domain 5).
3. Finish with evaluation, tools and MCP, Claude Code, and security.

## Hands-on exercises

These are our own practice builds, written for this guide.

- Call the Messages API with streaming on, and print the stop reason and token usage of each response.
- Build a small agent with the Agent SDK that uses one custom tool, then add a hook that logs every tool call.
- Write a minimal MCP server with one tool and connect it to Claude Code.
- Score one prompt against a set of ten test inputs, change the prompt, and compare the scores.

## Reading list

- [Using the Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages), [streaming](https://platform.claude.com/docs/en/build-with-claude/streaming), [API errors](https://platform.claude.com/docs/en/api/errors) and [rate limits](https://platform.claude.com/docs/en/api/rate-limits)
- [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview), [choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) and [extended thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) and [batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) and [citations](https://platform.claude.com/docs/en/build-with-claude/citations)
- [Building effective agents](https://www.anthropic.com/research/building-effective-agents) and the [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- [Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) and [building an MCP server](https://modelcontextprotocol.io/docs/develop/build-server)
- Claude Code: [overview](https://code.claude.com/docs/en/overview), [memory and CLAUDE.md](https://code.claude.com/docs/en/memory), [hooks](https://code.claude.com/docs/en/hooks), [subagents](https://code.claude.com/docs/en/sub-agents) and [MCP](https://code.claude.com/docs/en/mcp)
- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- [Mitigate jailbreaks and prompt injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)
- [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks), worked notebooks for most of these topics
- [Anthropic's Claude Developer learning path](https://anthropic-partners.skilljar.com/path/claude-developer), about 8 hours (Partner Academy account needed)

## More on CCDV-F

- [CCDV-F exam guide and practice test](https://preptopus.com/certifications/developer-foundations/?src=github)
- [CCDV-F or CCDV-P](https://preptopus.com/guides/ccdv-f-vs-ccdv-p/?src=github)
- [CCDV-F or CCAR-F first](https://preptopus.com/guides/ccdv-f-vs-ccar-f/?src=github)
- [Claude Code hooks, Skills and subagents](https://preptopus.com/guides/claude-code-hooks-skills-subagents/?src=github)
- [What changed in the CCDV-F guide in December 2026](https://preptopus.com/guides/claude-exam-guide-changes-december-2026/?src=github)

Source: the Claude Certified Developer, Foundations exam guide, effective 7 December 2026, on the [Anthropic Partner Academy](https://anthropic-partners.skilljar.com/claude-certified-developer-foundations-certification).
