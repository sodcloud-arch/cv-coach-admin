# Open-source repos and tools for autonomous / multi-agent software development orchestration (as of 2026-11-29)

Method note: the GitHub REST API (`gh api`, api.github.com) was blocked in this session, so star counts come from two places. "Verified" means a direct WebFetch of the repo's github.com page on 2026-11-29. "List" means the curated list bradAGI/awesome-cli-coding-agents (https://github.com/bradagi/awesome-cli-coding-agents), which is a secondary source; its numbers matched the direct checks closely (for example claude-flow 82.3k in the list vs 82.6k verified, Claude Squad 8.9k in both). The scraped repo pages did not show release dates, so recent activity is often missing. ghuntley.com and developers.openai.com were blocked by the network, so Huntley's original Ralph post and the Codex non-interactive docs could not be read.

## Q1. Claude-Code-centric orchestrators (claude-flow, Claude Squad, `claude -p`, Agent SDK, Ralph, task-master, SuperClaude, claude-code-action, swarms)

### Takeaway
The Claude Code ecosystem has the richest set of options for unattended work. The official building blocks are `claude -p` headless mode plus the Agent SDK, the official Ralph Loop plugin, `/loop` and scheduled tasks, and claude-code-action. On top of those sit community layers: claude-flow for swarms, ralph-claude-code for a guarded 24/7 loop, Claude Squad for parallel sessions, and Task Master for PRD-to-task queues. Only a few of these are realistic for a non-programmer without help.

### Cited Findings
**Claude Code headless (`claude -p`) and Agent SDK** (official)
- `claude -p "<prompt>"` runs non-interactively and exits 0 on success, so scripts and loops can branch on the result. Output formats are `text`, `json` (includes `session_id` and `total_cost_usd`) and `stream-json`. `--json-schema` gives structured output. `--continue` and `--resume <id>` continue a session. — [Claude Code docs: Run programmatically](https://code.claude.com/docs/en/headless)
- Permissions for unattended runs:
  - `--allowedTools` pre-approves tools.
  - `--permission-mode auto` lets a classifier review each action instead of a person. `acceptEdits` and `dontAsk` are the other modes.
  - `--permission-prompts none` (v2.1.259 or later) denies anything that would wait for a human, which suits scheduled jobs.
  - `--max-budget-usd` caps spend.
  - `--bare` is recommended for scripted calls and will become the default for `-p`.
  - Pending self-paced `/loop` wakeups keep a `-p` run alive.
  — [Claude Code docs](https://code.claude.com/docs/en/headless)
- The Agent SDK has "the same tools, agent loop, and context management that power Claude Code". It ships as Python and TypeScript packages and as the CLI. — [Claude Code docs](https://code.claude.com/docs/en/headless)
- Claude Code itself (anthropics/claude-code): ~157k stars (list). It is source-available with no OSS license. — [awesome-cli-coding-agents](https://github.com/bradagi/awesome-cli-coding-agents)

**anthropics/claude-code-action** — https://github.com/anthropics/claude-code-action
- 10.1k stars (verified), MIT. It answers `@claude` mentions in PRs and issues, activates when an issue is assigned to Claude, and has an "automation mode" for scheduled or workflow prompts such as triage, maintenance and docs sync. It runs on your own GitHub runner. Auth options are the Anthropic API, Bedrock, Vertex and Microsoft Foundry; the README does not mention OAuth or a subscription. — [repo](https://github.com/anthropics/claude-code-action)

**Ralph Wiggum technique** (Geoffrey Huntley) and its implementations
- Anthropic ships an official "Ralph Loop" plugin (`ralph-loop` / `ralph-wiggum` in claude-plugins-official). It uses a Stop hook that blocks Claude from exiting and re-injects the original prompt. — [claude.com/plugins/ralph-loop](https://claude.com/plugins/ralph-loop); [DeepWiki: claude-plugins-official ralph loop](https://deepwiki.com/anthropics/claude-plugins-official/6.2-ralph-loop-(iterative-development))
- One blog claims Anthropic has absorbed the pattern into the native `/loop` command. This is a single source and unconfirmed. — [paddo.dev](https://paddo.dev/blog/ralph-wiggum-autonomous-loops/)
- Media coverage of the trend: [VentureBeat](https://venturebeat.com/ai/how-ralph-wiggum-went-from-the-simpsons-to-the-biggest-name-in-ai-right-now/); [DreamHost explainer](https://www.dreamhost.com/blog/ralph-wiggum/)
- **frankbria/ralph-claude-code** — https://github.com/frankbria/ralph-claude-code
  - ~9.7k stars, 724 forks (verified). MIT. The README says v0.11.5 is the latest.
  - It runs Claude Code in a loop from a PRD, a GitHub issue or a task list.
  - Exit detection requires two or more completion indicators plus an explicit `EXIT_SIGNAL: true`.
  - Rate limiting defaults to 100 calls per hour, with an optional token-per-hour cap. It detects Claude's 5-hour usage limit and either waits or exits.
  - A circuit breaker opens after 3 loops with no progress or 5 loops with the same error, then auto-recovers after a 30-minute cooldown.
  - It supports Claude Code only. Codex, Gemini and OpenCode support is "in progress".
  — [repo](https://github.com/frankbria/ralph-claude-code)
- Other Ralph runners (stars from the list):
  - mikeyobrien/ralph-orchestrator: 3.2k, a "hat-based" role loop.
  - subsy/ralph-tui: 2.5k.
  - ghuntley/loom: 1.7k, Huntley's own autonomous multi-agent loops.
  - mikehostetler/wreckit: 129.
  - LoopTroop: 182.
  - "ralphy" is described as a bash loop over Claude Code, Codex, OpenCode, Cursor, Qwen or Droid.
  — [awesome-cli-coding-agents](https://github.com/bradagi/awesome-cli-coding-agents); [WebSearch summary of lists](https://github.com/andyrewlee/awesome-agent-orchestrators)

**ruvnet/claude-flow** — https://github.com/ruvnet/claude-flow
- 82.6k stars, 9.7k forks, 10,688 commits (verified). MIT. Self-described as "the original agent harness" for multi-agent swarms.
- Models: Claude, GPT, Gemini, Cohere and Ollama, with routing. It integrates natively with Claude Code, Codex and Hermes.
- Swarm topologies are hierarchical, mesh and adaptive, with consensus. It has 100+ specialized agents, including coder and reviewer roles.
- For unattended work it has an "autopilot" plugin (an autonomous loop), "loop-workers" (timer-scheduled background tasks) and 12 auto-triggered background workers.
— [repo](https://github.com/ruvnet/claude-flow)

**smtg-ai/claude-squad** — https://github.com/smtg-ai/claude-squad
- 8.9k stars (verified). AGPL-3.0. A TUI that runs many agents in tmux sessions, each in its own git worktree.
- Agents: Claude Code (default), Codex, Gemini, Aider, OpenCode and Amp, plus any agent via `-p`.
- `-y/--autoyes` is experimental and auto-accepts prompts, so this is parallel sessions rather than a planner/reviewer loop.
— [repo](https://github.com/smtg-ai/claude-squad)

**eyaltoledano/claude-task-master (task-master-ai)** — https://github.com/eyaltoledano/claude-task-master
- 28.6k stars (verified). The license is "MIT License with Commons Clause", which is not pure OSS: it restricts selling the software.
- It parses a PRD into tasks, then lists, expands and sets their status, as an MCP server for Cursor, Windsurf and VS Code or as a CLI.
- Providers: Anthropic, OpenAI, Gemini, Perplexity, xAI, OpenRouter, Claude Code (no API key needed), Codex CLI (ChatGPT OAuth), Ollama, Mistral, Groq and Azure.
- It has a "Loop Command" doc, but its details were not visible.
— [repo](https://github.com/eyaltoledano/claude-task-master)

**SuperClaude-Org/SuperClaude_Framework** — https://github.com/SuperClaude-Org/SuperClaude_Framework
- 24.0k stars (verified). MIT. v4.3.1. It is a configuration and prompt framework for Claude Code with 30 `/sc:*` commands, 20 agent personas and 7 modes (Orchestration, Task Management, Deep Research and others), plus MCP server installers.
- It has no general autonomous loop; only Deep Research iterates, up to 5 hops.
— [repo](https://github.com/SuperClaude-Org/SuperClaude_Framework)

**Other parallel runners and session managers** (stars from the list; descriptions are the list's) — [awesome-cli-coding-agents](https://github.com/bradagi/awesome-cli-coding-agents)

| Tool | Stars | Description |
|---|---|---|
| stablyai/orca | 134k | Worktree per agent |
| multica-ai/multica | 57.5k | Assign issues to coding agents like teammates |
| BloopAI/vibe-kanban | 28.8k | Kanban board for agents |
| OrchestratorInc/agent-orchestrator | 15.1k | Supervises parallel agents; sends CI and review failures back to them |
| stravu/crystal | 3.1k | Parallel Codex and Claude sessions |
| awslabs/cli-agent-orchestrator | 1.6k | AWS hierarchical tmux orchestration |
| mixpeek/amux | 572 | Dozens of Claude Code sessions |
| griffinwork40/agent-afk | 64 | Unattended harness with a Telegram bot |

Some of these star counts look very high for niche tools (Orca 134k, for example). Treat them as list data, not verified.

**Larger orchestrators with persistent task tracking** (stars from the list) — [awesome-cli-coding-agents](https://github.com/bradagi/awesome-cli-coding-agents)

| Tool | Stars | Description |
|---|---|---|
| bytedance/deer-flow | 85.7k | Super-agent harness |
| openai/symphony | 28.1k | Turns tracker issues into isolated Codex runs with "proof of work" |
| steveyegge/gastown | 18.9k | Multi-agent orchestration with persistent work tracking, using the Beads issue tracker (28.9k) |
| omnigent-ai/omnigent | 11.5k | Meta-harness |
| the-open-engine/zeroshot | 2.2k | Planner, implementer and validators loop until the work is verified |
| asklokesh/loki-mode | 1.1k | Spec-to-product loop with a blind-review completion gate |
| chernistry/bernstein | 1.2k | Deterministic Python orchestrator: spawns Claude Code, Codex CLI or Gemini CLI, verifies with tests, auto-commits |
| aeonfun/aeon | 797 | Unattended agents on GitHub Actions |

- **Router:** musistudio/claude-code-router (38.3k) routes Claude Code to other providers such as OpenRouter or local models. — [list](https://github.com/bradagi/awesome-cli-coding-agents)

### Inferences
- For a solo non-programmer, the lowest-friction unattended stacks are:
  - claude-code-action in automation mode, driven by GitHub issues.
  - The official Ralph Loop plugin, or ralph-claude-code (it has the best documented safety rails: circuit breaker, rate limits and usage-limit waiting).
  - `claude -p --permission-mode auto --permission-prompts none --max-budget-usd` run from cron.
- claude-flow is powerful but very large (10k+ commits, 100+ agents). That complexity is a risk for a non-programmer: hard to debug, and token spend is hard to predict.
- Claude Squad is AGPL and built around supervised parallelism; it is not a 24/7 engine.
- From prior knowledge, not verified this session: ccmanager (kbwo/ccmanager) is a Claude Code, Gemini and Codex session manager similar to Claude Squad. "Conductor" (conductor.build) is a closed-source macOS app that runs Claude Code and Codex in worktrees, so it is not an OSS repo.

### Gaps
- Release dates and last-commit dates for most repos were not visible in the scraped pages, and the GitHub API was blocked.
- Huntley's original Ralph post (ghuntley.com/ralph) was unreachable because of the network policy, so its canonical definition and date (mid-2025, from prior knowledge: `while :; do cat PROMPT.md | claude-code; done`) are unverified here.
- It is unconfirmed whether the official Ralph plugin still works or was superseded by `/loop`.
- ccmanager, the Agent SDK demo repos (anthropics/claude-agent-sdk-demos) and claude-quickstarts autonomous-coding were not fetched.

## Q2. General agent frameworks and CLI agents (OpenHands, Aider, SWE-agent, GPT-Pilot, MetaGPT, ChatDev, CrewAI, AutoGen/AG2, LangGraph, Codex CLI, Gemini CLI, Goose, Cline/Roo, Kilo, opencode)

### Takeaway
The CLI agents from the big vendors and from open-source projects (Codex, Gemini CLI, opencode, Goose, Kilo) are very actively maintained. Each has a non-interactive mode that a loop can call. Several of the 2023-era "AI software company" projects are dead or pivoted: GPT-Pilot is unmaintained and had a malware incident, Roo Code was shut down in May 2026, AutoGen is in maintenance mode, and Aider has slowed.

### Cited Findings
- **OpenHands** (https://github.com/OpenHands/OpenHands, formerly All-Hands-AI)
  - 94.5k stars, 12.7k forks (verified). MIT.
  - Docker image `agent-canvas:1.46.0`.
  - Any LLM can be used, via LLM profiles.
  - There is an Agent Server REST API on the Python `software-agent-sdk`, plus a TypeScript client and GitHub automations.
  — [repo](https://github.com/OpenHands/OpenHands)
- **Aider** (https://github.com/Aider-AI/aider)
  - ~50.2k stars (list).
  - Latest releases: v0.86.0 on 9 Aug, v0.85.0 on 27 Jun, v0.84.0 on 30 May. The page showed no year; these match the 2025 timeline, which means no release in about 15 months.
  — [releases](https://github.com/Aider-AI/aider/releases); [list](https://github.com/bradagi/awesome-cli-coding-agents)
- **SWE-agent** (https://github.com/SWE-agent/SWE-agent)
  - ~20.9k stars (list). It is an issue-resolving research agent used in SWE-bench workflows.
  — [list](https://github.com/bradagi/awesome-cli-coding-agents)
- **GPT-Pilot** (https://github.com/Pythagora-io/gpt-pilot)
  - 33.6k stars (verified). Its README says "This repo is not being maintained anymore."
  - Security warning: malicious code was hidden in `core/telemetry/` from August 2025 to 11 June 2026. Anyone who ran it from source in that window should rotate credentials.
  - The project points to the Pythagora.ai product and the VS Code extension.
  — [repo](https://github.com/Pythagora-io/gpt-pilot)
- **MetaGPT** (https://github.com/FoundationAgents/MetaGPT)
  - 71.5k stars (verified). MIT.
  - Its SOP-based roles are PM, architect, project manager and engineer.
  - Models: OpenAI, Azure, Ollama, Groq and others.
  - The newest dated news is 10 Mar 2025, and it has 155 open PRs, which suggests reduced OSS activity. The team's focus moved to the MGX product (launched 19 Feb 2025) and atoms.dev.
  — [repo](https://github.com/FoundationAgents/MetaGPT)
- **ChatDev** (https://github.com/OpenBMB/ChatDev)
  - 34.9k stars (verified). Apache-2.0.
  - ChatDev 2.0 ("DevAll") was announced 7 Jan 2026. It is a zero-code multi-agent platform with YAML workflows and a web canvas, and works with any OpenAI-compatible `BASE_URL`.
  - v1 moved to the `chatdev1.0` branch.
  — [repo](https://github.com/OpenBMB/ChatDev)
- **CrewAI** (https://github.com/crewAIInc/crewAI)
  - 61.3k stars (verified). MIT.
  - It is a general multi-agent framework, not a coding agent. OpenAI is the default; Ollama and LM Studio work locally.
  — [repo](https://github.com/crewAIInc/crewAI)
- **AutoGen**
  - In maintenance mode since about 1-2 Oct 2025: bug and security fixes only. The official successor is Microsoft Agent Framework, with 1.0/GA around 2-3 Apr 2026; sources disagree on the exact day.
  — [microsoft/autogen](https://github.com/microsoft/autogen); [VentureBeat](https://venturebeat.com/ai/microsoft-retires-autogen-and-debuts-agent-framework-to-unify-and-govern)
- **AG2** is a separate community fork (Apache-2.0) and owns the `autogen` PyPI name. — [agenticwire](https://www.agenticwire.news/article/agent-frameworks-2026-autogen-ag2-guide)
- **LangGraph** (https://github.com/langchain-ai/langgraph)
  - 45.6k stars (verified). MIT.
  - It offers durable execution (resumes after failures) and human-in-the-loop state inspection. It is a framework for building your own agents, not a ready-made coder.
  — [repo](https://github.com/langchain-ai/langgraph)
- **OpenAI Codex CLI** (https://github.com/openai/codex)
  - 136.7k stars, 21.7k forks (verified). Apache-2.0.
  - It works with a ChatGPT plan or an API key. The separate cloud agent is "Codex Web".
  - openai/symphony (28.1k, list) orchestrates Codex runs from issue trackers.
  — [repo](https://github.com/openai/codex); [list](https://github.com/bradagi/awesome-cli-coding-agents)
- **Gemini CLI** (https://github.com/google-gemini/gemini-cli): ~109k stars (list). Apache-2.0. — [list](https://github.com/bradagi/awesome-cli-coding-agents)
- **Goose**
  - 57.1k stars (verified). Apache-2.0.
  - It moved from block/goose to the `aaif-goose` org and is part of the Agentic AI Foundation at the Linux Foundation.
  - It supports 85+ providers, including Anthropic, OpenAI, Gemini, OpenRouter and Bedrock, plus in-process local models.
  - `goose acp` lets an app drive it as a subprocess.
  — [repo](https://github.com/block/goose)
- **Cline** (https://github.com/cline/cline): ~71.8k stars (list). It is a model-agnostic autonomous agent. — [list](https://github.com/bradagi/awesome-cli-coding-agents)
- **Roo Code** (https://github.com/RooCodeInc/Roo-Code)
  - 24.2k stars. Archived: the extension "was shut down on May 15th" 2026.
  - The README suggests the ZooCode fork or Cline as alternatives.
  — [repo](https://github.com/RooCodeInc/Roo-Code)
- **Kilo Code** (https://github.com/Kilo-Org/kilocode)
  - 28.2k stars (verified). MIT.
  - Kilo CLI is a fork of OpenCode. `kilo run --auto` auto-approves permission prompts for CI. It offers 500+ models at "zero markup".
  — [repo](https://github.com/Kilo-Org/kilocode)
- **opencode** (https://github.com/anomalyco/opencode, formerly sst/opencode): ~229k stars (list). It supports 75+ providers. — [list](https://github.com/bradagi/awesome-cli-coding-agents)
- **Other CLI agents** (stars from the list): Pi (badlogic/pi-mono) 124k, Qwen Code 30.9k, Crush 29.2k. — [list](https://github.com/bradagi/awesome-cli-coding-agents)

### Inferences
- **Actively maintained** (high stars, active ecosystems in 2026): Claude Code, Codex CLI, Gemini CLI, opencode, Kilo, Goose, OpenHands, Cline, claude-flow, LangGraph, CrewAI.
- **Abandoned, archived or reduced:**
  - GPT-Pilot is abandoned and was compromised. Avoid it.
  - Roo Code is archived.
  - AutoGen is in maintenance only.
  - Aider shows no release since Aug 2025 (inferred).
  - MetaGPT's OSS activity looks reduced (inferred).
- **Useful non-interactive flags**, from prior knowledge and not re-verified this session because the docs host was blocked:
  - `codex exec` with `--full-auto`, sandbox modes and `--json`; `--oss` uses local Ollama models.
  - `gemini -p` with `--yolo`.
  - `opencode run`.
  - `aider --message ... --yes-always`, plus its architect/editor mode, which pairs a strong "architect" model with a cheaper "editor" model, possibly from different vendors.
  - `goose run` with recipes.
- **Fit for a non-programmer:** MetaGPT, ChatDev, CrewAI, AutoGen and LangGraph are developer frameworks, not turnkey builders, so they fit poorly. OpenHands (web UI) and ChatDev 2.0 (zero-code canvas) are the most GUI-friendly.

### Gaps
- Exact last-release dates for Codex, Gemini CLI, opencode, Cline, OpenHands, CrewAI and LangGraph were not visible.
- Gemini CLI, opencode and Cline stars are from the list only; they were not fetched directly.
- The Codex non-interactive docs (developers.openai.com) were blocked by the network policy.

## Q3. Which tools implement builder + reviewer cross-checking between different model vendors?

### Takeaway
Explicit cross-vendor cross-checking does exist. The most credible option is OpenAI's official codex-plugin-cc: Claude Code builds, and Codex reviews, adversarially if wanted, with an optional Stop-hook gate that blocks completion. Several smaller community orchestrators also have Claude and Codex review each other. The large frameworks mostly let you assign different models to roles without shipping cross-vendor review as a feature.

### Cited Findings
- **openai/codex-plugin-cc** (official OpenAI plugin for Claude Code):
  - `/codex:review` and a steerable adversarial review that challenges design choices and tradeoffs. Both are read-only.
  - `/codex:rescue` hands a task to Codex.
  - An optional **review gate** uses a Stop hook to run a Codex review of Claude's output and block the stop if it finds issues. The README warns this can create long Claude/Codex loops that drain usage limits.
  - Reviews can run in the background.
  — [README](https://raw.githubusercontent.com/openai/codex-plugin-cc/HEAD/README.md); [DEV coverage](https://dev.to/siddhesh_surve/openai-just-dropped-a-codex-plugin-for-claude-code-and-it-changes-the-ai-coding-meta-1ilg)
- **Community tools that describe cross-vendor review** (stars from the list) — [awesome-cli-coding-agents](https://github.com/bradagi/awesome-cli-coding-agents)
  - h5i-dev/h5i (950): Claude Code and Codex work the same task and peer-review each other, then a neutral verifier merges the candidate that passes.
  - raysonmeng/agent-bridge (437): Claude and Codex as live peers with mid-turn review.
  - 777genius/agent-teams-ai (2.5k): agents from different vendors review each other.
  - ikamensh/kodo (139): directs Claude Code, Codex and Gemini CLI with independent architect and tester checks.
  - Softeria/postmortemthis: Claude, Codex, Gemini, Qwen and Vibe review a diff read-only and produce a combined ship/no-ship verdict.
  - elleryfamilia/mix2: two agents from different tools investigate and reconcile.
  - justn-hyeok/brgr, musharna/llm-panel: smaller tools in the same vein.
- **Same-vendor or fresh-context reviewers** (not explicitly cross-vendor): Loki Mode, Orbi, Genie, Delegatus, Vibestrate, and Forge (Claude-on-Claude). — [list](https://github.com/bradagi/awesome-cli-coding-agents)
- **Multi-vendor orchestrators that verify with tests rather than a reviewer model:** Bernstein spawns Claude Code, Codex CLI or Gemini CLI. claude-flow routes across Claude, GPT, Gemini and Ollama and has reviewer agents. — [list](https://github.com/bradagi/awesome-cli-coding-agents); [claude-flow](https://github.com/ruvnet/claude-flow)

### Inferences
- The most practical cross-vendor setup for a solo founder is Claude Code (builder) with codex-plugin-cc (reviewer gate), optionally wrapped in a Ralph loop. It needs both a Claude and a ChatGPT/Codex subscription or API key.
- Aider's architect/editor mode and Task Master's per-role model config (main, research, fallback) can mix vendors, but neither is a reviewer gate. This comes from prior knowledge plus the Task Master README's provider list.
- Most small cross-vendor repos (under 1k stars) are young. Their reliability is unproven, so treat them as experimental.

### Gaps
- No independent evaluations were found showing that cross-vendor review measurably improves outcomes. The evidence is anecdotal or vendor-written.
- The stars and activity of h5i, agent-bridge and kodo were not verified directly.

## Q4. Active vs abandoned, licenses, and fit for a solo non-programmer founder

### Takeaway
Pick actively maintained, permissively licensed tools with built-in safety rails: budget caps, circuit breakers, sandboxing and auto-mode classifiers. Avoid abandoned projects (GPT-Pilot, Roo Code) and keep in mind the license caveats on Claude Code (source-available only), Task Master (Commons Clause) and Claude Squad (AGPL).

### Cited Findings
- **Licenses:**

| License | Tools |
|---|---|
| MIT | claude-flow, ralph-claude-code, claude-code-action, SuperClaude, OpenHands, MetaGPT, CrewAI, LangGraph, Kilo |
| Apache-2.0 | Codex CLI, Gemini CLI, Goose, ChatDev, Roo (archived), AG2 |
| AGPL-3.0 | Claude Squad |
| MIT with Commons Clause | Task Master |
| Source-available, no OSS license | Claude Code |

  Sources: each repo page cited above; [list](https://github.com/bradagi/awesome-cli-coding-agents) for Claude Code and Gemini CLI.
- **Abandoned or archived:**
  - GPT-Pilot is unmaintained, and malicious code sat in the repo from Aug 2025 to Jun 2026. — [repo](https://github.com/Pythagora-io/gpt-pilot)
  - Roo Code was shut down on 15 May 2026. — [repo](https://github.com/RooCodeInc/Roo-Code)
  - AutoGen is maintenance-only. — [microsoft/autogen](https://github.com/microsoft/autogen)
- **Safety rails documented for unattended runs:**
  - Claude Code: `--permission-mode auto`, `--permission-prompts none`, `--max-budget-usd`. — [docs](https://code.claude.com/docs/en/headless)
  - ralph-claude-code: circuit breaker, rate limit, usage-limit wait. — [repo](https://github.com/frankbria/ralph-claude-code)
  - Kilo: `--auto` "only in trusted environments". — [repo](https://github.com/Kilo-Org/kilocode)
  - codex-plugin-cc: warns that its review loop can drain usage limits. — [README](https://raw.githubusercontent.com/openai/codex-plugin-cc/HEAD/README.md)
- A loop-tool vendor argues that "the loop around the agent matters more than which agent you pick". This is a biased source. — [ralphworkflow.com](https://ralphworkflow.com/blog/autonomous-ai-coding-tools-compared)
- One orchestrator review notes that Claude Code's built-in Agent Teams run inside one session and are not designed for long overnight operation. — [amux blog](https://amux.io/blog/best-multi-agent-orchestrators-2026/)

### Inferences
Fit for a solo non-programmer, from best to worst:
1. claude-code-action (GitHub issues in, PRs out, runs in the cloud, no local machine needed).
2. Claude Code cloud or scheduled tasks with `/loop`, or the official Ralph Loop plugin.
3. ralph-claude-code, a Ralph-loop bash tool, for a 24/7 local loop with guards.
4. Claude Code with codex-plugin-cc for a cross-vendor review gate.
5. Task Master for turning a PRD into a task queue.
6. OpenHands, if a web UI with any LLM is wanted.

claude-flow, gastown, LangGraph, CrewAI and MetaGPT need developer skills to set up and debug.

Unattended loops can burn subscription or API budget quickly. Spend caps and CI test gates ("backpressure") are essential.

### Gaps
- Real-world reputation from Hacker News and Reddit for each tool was not gathered within the tool-call budget.
- Pricing and usage-limit behaviour for 24/7 loops on Claude Max or ChatGPT Pro plans was not researched.
