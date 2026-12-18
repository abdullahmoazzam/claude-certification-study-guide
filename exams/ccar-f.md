# CCAR-F study guide: Claude Certified Architect, Foundations (CCA-F)

CCAR-F, also written CCA-F, checks that you can weigh the tradeoffs of a real Claude build across Claude Code, the Claude Agent SDK, the Claude API and the Model Context Protocol (MCP). Its five domains cover agent architecture, tool and MCP design, Claude Code configuration, prompting and structured output, and context management.

Anthropic wrote it for solution architects who design and build production applications with Claude. The guide expects about six months of practical work with the Claude API, the Agent SDK, Claude Code and MCP.

[← All exams](../README.md)

## Exam facts

| | |
|---|---|
| Fee | $125 |
| Questions | 60, set in four scenarios that the exam draws from a published bank of six |
| Time | 120 minutes |
| Pass mark | 720 on a scale of 100 to 1,000 |
| Format | Scenario-based multiple choice |
| Guide version | 1.2, December 2026 |
| Before this exam | You can sit it as your first Claude exam. |

## Domains, heaviest first

| Domain | Weight |
|---|---|
| 1. Agentic architecture and orchestration | 27% |
| 3. Claude Code configuration and workflows | 20% |
| 4. Prompt engineering and structured output | 20% |
| 2. Tool design and MCP integration | 18% |
| 5. Context management and reliability | 15% |

### Domain 1: Agentic architecture and orchestration (27%)

This domain covers how an agent loop runs and when it stops. You design a coordinator that hands work to subagents and decide what context each subagent receives. You build multi-step workflows whose steps and handoffs are enforced, and you use Agent SDK hooks to intercept tool calls and clean up their data. The domain also covers splitting a large task into parts, and saving, resuming and forking sessions.

### Domain 3: Claude Code configuration and workflows (20%)

This domain covers how a team sets up Claude Code. You place CLAUDE.md files at the right levels and know how they combine, write custom slash commands and Skills, and add rules that load only for certain paths. You decide when to plan first and when to act directly, refine work over several passes and run Claude Code in CI/CD. Version 1.2 of the guide adds permission rules, turn and budget limits, and system prompt flags.

### Domain 4: Prompt engineering and structured output (20%)

This domain covers prompts that give reliable, checkable output. You write explicit criteria that cut false positives, add few-shot examples for consistency and enforce JSON output through tool use and schemas. You build validation and retry loops for extraction, plan batch processing, and design reviews that use several instances or several passes.

### Domain 2: Tool design and MCP integration (18%)

This domain covers the tools an agent uses. You write tool descriptions and boundaries that steer Claude to the right tool, return structured errors from MCP tools, and decide which agent gets which tools and how tool choice is set. You connect MCP servers to Claude Code and to agents, and you pick the right built-in tool among Read, Write, Edit, Bash, Grep and Glob.

### Domain 5: Context management and reliability (15%)

This domain covers keeping a long task on track. You preserve key facts across a long conversation, escalate or ask for clarity when a request is unclear, and decide how errors travel between agents. You explore a large codebase while keeping the context window lean, design human review with calibrated confidence, and keep track of where each fact came from. Version 1.2 of the guide adds sliding context windows.

## Study order

1. Spend the most time on domain 1. At 27%, it is the heaviest single domain on any of the five exams.
2. Study domains 3 and 4 next. Together they carry 40% of the marks.
3. Finish with tools and MCP, then context management. Both build on the agent patterns from domain 1.

## Hands-on exercises

These are our own practice builds, written for this guide.

- Build a coordinator agent with the Agent SDK that sends two research subagents off in parallel and merges their answers. Note what context you pass to each.
- Write a CLAUDE.md at the project level and another in a subfolder, then check which instructions Claude Code follows in each place.
- Define one tool with a vague description and one with a precise description, and compare how often Claude picks the right one.
- Return structured JSON through a tool schema, then add a validation step that retries with the error message when a field is missing.

## Reading list

- [Building effective agents](https://www.anthropic.com/research/building-effective-agents) and [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)
- Agent SDK: [overview](https://code.claude.com/docs/en/agent-sdk/overview), [sessions](https://code.claude.com/docs/en/agent-sdk/sessions), [hooks](https://code.claude.com/docs/en/agent-sdk/hooks) and [permissions](https://code.claude.com/docs/en/agent-sdk/permissions)
- Claude Code: [memory and CLAUDE.md](https://code.claude.com/docs/en/memory), [Skills](https://code.claude.com/docs/en/skills), [subagents](https://code.claude.com/docs/en/sub-agents), [hooks](https://code.claude.com/docs/en/hooks), [settings](https://code.claude.com/docs/en/settings), [permission modes](https://code.claude.com/docs/en/permission-modes), [MCP](https://code.claude.com/docs/en/mcp) and [headless mode](https://code.claude.com/docs/en/headless)
- [Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), [defining tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) and [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents)
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) and [structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) and [context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Model Context Protocol introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Anthropic's Claude Architect learning path](https://anthropic-partners.skilljar.com/path/claude-architect), about 9 hours (Partner Academy account needed)

## More on CCAR-F

- [CCAR-F exam guide and practice test](https://preptopus.com/certifications/architect-foundations/?src=github)
- [How I passed CCAR-F with 932](https://preptopus.com/guides/how-i-passed-ccar-f/?src=github)
- [Claude Code hooks, Skills and subagents](https://preptopus.com/guides/claude-code-hooks-skills-subagents/?src=github)
- [CCAR-F or CCAR-P](https://preptopus.com/guides/ccar-f-vs-ccar-p/?src=github)
- [What version 1.2 of the CCAR-F guide added](https://preptopus.com/guides/claude-exam-guide-changes-december-2026/?src=github)

Source: the Claude Certified Architect, Foundations exam guide, version 1.2, on the [Anthropic Partner Academy](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification).
