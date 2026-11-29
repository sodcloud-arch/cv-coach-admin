# Architecture, Claude Code Building Blocks, and Safety Guardrails for an Unattended "Builder + Reviewer" Orchestrator (solo founder)

Research date: 2026-11-29. Access limits: simonwillison.net was blocked by this session's network, so the Willison points below come from search snippets and secondary coverage. GitHub API access to anthropics/claude-plugins-official and obra/superpowers was refused, so plugin READMEs were read through raw.githubusercontent.com.

## 1. Claude Code skills, plugins and MCP servers for autonomy and multi-model review

### Takeaway
The official Anthropic marketplace already provides most of the loop. **ralph-loop** keeps a session working through a Stop hook. **superpowers** supplies the plan, then TDD, then subagent build, then review workflow. **code-review**, **pr-review-toolkit**, **security-guidance** and **feature-dev** cover review, and **hookify** and **skill-creator** cover guardrails and skill evals. For a second opinion from a non-Claude model, **PAL MCP** (formerly Zen) is the most complete option. Gemini-CLI MCP wrappers exist but are community projects that nobody has vetted.

### Cited Findings
- Official marketplace layout: `/plugins` holds Anthropic-maintained plugins, checked on every PR. `/external_plugins` holds third-party plugins. Install with `/plugin install {plugin-name}@claude-plugins-official`. The repo warns users to trust a plugin before installing it, because Anthropic doesn't control the MCP servers, files or software that plugins include. — [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)
- Marketplace entries:
  - **feature-dev**: a feature workflow with agents for codebase exploration, architecture design and quality review.
  - **code-review**: automated PR review by several specialized agents, with confidence scoring to filter false positives.
  - **hookify**: creates custom hooks against unwanted behaviors, written as rules in markdown files.
  - **ralph-loop**: iterative self-referential loops based on the "Ralph Wiggum" technique.
  - **pr-review-toolkit**: review agents for comments, tests, error handling, type design, code quality and simplification.
  - **security-guidance**: pattern warnings on edits, LLM diff review when Claude stops, and an agentic commit reviewer covering injection, XSS, SSRF, hardcoded secrets and 25+ other vulnerability classes.
  - **superpowers**: brainstorming, subagent-driven development with built-in review, systematic debugging and red/green TDD.
  - **skill-creator**: creates and improves skills and runs evals to measure skill performance.
  - Other entries: semgrep, sonarqube (quality gates and secrets scanning), and the github and linear MCP plugins.
  - Source: [marketplace.json](https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json)
- **ralph-loop mechanics**: "The Stop hook in `hooks/stop-hook.sh` creates the self-referential feedback loop by blocking normal session exit." Each block re-feeds the same prompt, and earlier work persists in files and git.
  - `--max-iterations <n>` defaults to unlimited, and the README calls it "your primary safety mechanism."
  - `--completion-promise <text>` is an exact-match string, and the README says you "cannot use it for multiple completion conditions."
  - The README recommends it only for well-defined tasks with automatic verification. It advises against it for work that needs human judgment, unclear success criteria or production debugging.
  - Cancel a running loop with `/cancel-ralph`. The README suggests adding an escape hatch to the prompt, for example "after N attempts document blockers."
  - Source: [ralph-loop README](https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/plugins/ralph-loop/README.md)
- **obra/superpowers workflow**:
  1. brainstorming produces a design doc.
  2. using-git-worktrees creates an isolated branch and checks for a clean test baseline.
  3. writing-plans splits work into tasks of 2 to 5 minutes, each with exact file paths, code and verification steps.
  4. Then either executing-plans (one session, cheapest) or subagent-driven-development (a fresh subagent per task with a review after each, the most thorough option).
  5. test-driven-development (RED-GREEN-REFACTOR).
  6. requesting-code-review: issues are reported by severity, and critical issues block progress.
  7. verification-before-completion.
  8. finishing-a-development-branch: merge, PR, keep or discard, then worktree cleanup.
  - Install with `/plugin install superpowers@claude-plugins-official`. It also installs on Gemini CLI, Codex and Cursor.
  - Source: [obra/superpowers README](https://raw.githubusercontent.com/obra/superpowers/main/README.md)
- **PAL MCP (formerly Zen MCP)** is a "Provider Abstraction Layer."
  - Providers: Gemini, OpenAI, Azure OpenAI, X.AI, OpenRouter, DIAL and Ollama (local).
  - Tools: `consensus` (opinions from several models with stance steering), `codereview`, `precommit`, `planner`, `thinkdeep`, and `challenge` (meant to "Prevent 'You're absolutely right!' responses").
  - `clink` bridges to external CLIs (Gemini CLI, Codex CLI, Claude Code) as isolated "CLI subagents" that return only final results.
  - Setup: `./run-server.sh` or `uvx`. API keys go in `.env`.
  - Source: [BeehiveInnovations/pal-mcp-server](https://raw.githubusercontent.com/BeehiveInnovations/pal-mcp-server/main/README.md)
- **Gemini CLI as MCP**: several community wrappers exist.
  - ask-gemini-mcp wraps the Gemini CLI login and can use its 1M+ token context — [mcpservers.org](https://mcpservers.org/servers/lykhoyda/ask-gemini-mcp)
  - claude-gemini-mcp-server provides a `review_artifact` tool — [lobehub](https://lobehub.com/mcp/agentmcmillan-claude-gemini-mcp-server)
  - second-opinion-mcp supports Gemini, GPT and a consensus mode — [pkgstats](https://www.pkgstats.com/pkg:second-opinion-mcp)
  - None of these is an official Google or Anthropic product.
- **Task Master MCP** (`task-master-ai`):
  - Install with `claude mcp add taskmaster-ai -- npx -y task-master-ai`.
  - Flow: write a PRD at `.taskmaster/docs/prd.txt`, run `parse_prd`, and get `.taskmaster/tasks/tasks.json` with dependencies, priorities and test strategies.
  - The guides advise against hand-editing tasks.json and recommend using the MCP tools.
  - Source: [Task Master AGENTS.md (unpkg)](https://unpkg.com/task-master-ai@0.43.0/dist/assets/AGENTS.md)
- **Headless runs (`claude -p`)**:
  - `--output-format json` includes `total_cost_usd`, and `--json-schema` returns a `structured_output` field.
  - Other relevant flags: `--max-budget-usd` (when hit, background work stops), `--resume <session_id>`, `--permission-mode auto|dontAsk|acceptEdits` and `--permission-prompts none` (denies instead of waiting on a human; added in v2.1.259).
  - `--bare` skips hooks, plugins, CLAUDE.md and `.mcp.json`. It is recommended for scripted runs that don't need hooks, but hooks don't run in bare mode at all.
  - Warning: without `--bare`, a `-p` session runs the project's `.claude/settings.json` hooks and its `.mcp.json` servers "even in a folder you've never trusted."
  - Exit code is non-zero on failure. SIGTERM gives exit 143 and runs SessionEnd hooks.
  - Source: [Claude Code headless docs](https://code.claude.com/docs/en/headless)
- **Hooks**:
  - Events include SessionStart/End, UserPromptSubmit, Stop, StopFailure, PreToolUse, PostToolUse and SubagentStop.
  - A Stop hook blocks stopping with exit 2 or with `{"decision":"block","reason":"Tests have not been run yet..."}`.
  - A PreToolUse hook can return `permissionDecision: "deny"`.
  - Source: [hooks docs](https://code.claude.com/docs/en/hooks)

### Inferences
- Recommended minimal stack for a solo founder:
  - superpowers for the plan, TDD, subagent and review discipline.
  - ralph-loop, or a cron/headless runner, for continuation, always with `--max-iterations`.
  - pr-review-toolkit or code-review plus security-guidance as the Claude-side reviewer.
  - PAL `codereview`/`consensus`/`precommit` or `clink` to Gemini/Codex as the cross-model reviewer.
  - hookify or hand-written PreToolUse hooks for hard denies.
  - The github MCP for PRs.
- Task Master is optional. A plain JSON feature list in git (see section 2) does the same job with fewer dependencies and no extra API keys.
- Google Drive/Docs are acceptable as a human-readable mirror or dashboard, but git-tracked JSON/markdown should hold the agent's state. Drive edits aren't atomic or diffable alongside the code, and they can't be rolled back with `git revert`.

### Gaps
- I couldn't read the official docs on scheduled tasks (`/loop`, cloud scheduled tasks) or subagents in detail. The headless page confirms that `/loop` self-paced wakeups exist.
- No reliable benchmark data shows that cross-model review (Gemini or GPT reviewing Claude) beats Claude-on-Claude review with a separate prompt.
- There is no first-party Google Drive "shared state" pattern for agents. The recommendation in Inferences is my judgment, not a sourced finding.

## 2. Patterns from Anthropic's long-running harness guidance

### Takeaway
Use a two-phase harness with an initializer and repeated coding sessions. State lives in git plus `claude-progress.txt` plus a JSON feature list where only the `passes` field may change. Each session does one feature, verifies end-to-end like a real user, commits and updates notes. A separate, calibrated evaluator agent is the main defense against self-grading bias.

### Cited Findings
- **Initializer agent** (first session only) writes an `init.sh`, a `claude-progress.txt` log and an initial git commit. It also writes a feature list that expands the user's prompt. The claude.ai-clone example had 200+ features, all initially marked failing. — [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **Feature list schema**: each entry has category, description, verification steps and `passes`. Coding agents may only flip `passes`. The prompt says: "It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality." JSON was chosen because models are less likely to overwrite it inappropriately than Markdown. — [same](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **Session start routine**: run `pwd`, read the git log, progress file and feature list, pick the highest-priority failing feature, start the server with `init.sh`, and run a basic end-to-end check before new work. This catches regressions the previous session left behind. — [same](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **Failure modes and fixes**:

  | Failure mode | Fix |
  |---|---|
  | Declares the project done too early | Feature list, one feature at a time |
  | Leaves bugs or undocumented progress | Git, progress notes, a test at session start, commit at the end |
  | Marks features passing too early | Verify carefully before flipping `passes` |
  | Wastes time working out how to run the app | `init.sh` |

  Source: [same](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **Verification**: Claude often marked features done after unit tests or `curl` checks. Browser automation (Puppeteer MCP) testing "as a human user" substantially improved results. — [same](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **Context**: compaction "doesn't always pass perfectly clear instructions to the next agent." The progress file and git history make fresh-context restarts cheap. — [same](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- **Planner / generator / evaluator** (later post):
  - The planner turns a 1 to 4 sentence prompt into a product spec, staying at product level so its errors don't cascade downstream.
  - The generator builds in sprints, and the evaluator tests the running app with Playwright. The agents communicate through files.
  - Before each sprint, generator and evaluator negotiate a "sprint contract" of acceptance criteria. Sprint 3 had 27 criteria.
  - Source: [Anthropic: Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- **Self-evaluation bias**:
  - Agents "reliably skew positive when grading their own work."
  - "Out of the box, Claude is a poor QA agent": it found real issues, then talked itself into approving the work anyway.
  - Tuning a standalone, skeptical evaluator was "far more tractable" than making the generator self-critical.
  - Calibration method: few-shot examples with score breakdowns, plus reading evaluator logs and patching the prompt wherever its judgment diverged from the human's.
  - Source: [same](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- **Cost and duration data points**:
  - Retro game maker: solo run 20 min and $9, full harness 6 h and $200 (over 20x more expensive), with clearly better output.
  - Digital audio workstation (DAW), simplified version on Opus 4.6: about 3 h 50 min and $124.70.
  - In V2 the sprints were removed and evaluation became a single pass at the end, but planner and evaluator were kept.
  - With Opus 4.5, "context anxiety" mostly went away, so resets were replaced by automatic compaction.
  - Source: [same](https://www.anthropic.com/engineering/harness-design-long-running-apps)

### Inferences
- **Recommended state file design**, one repo folder such as `/.agent/`:
  - `features.json`: id, priority, description, `acceptance` (executable steps or test IDs), `passes`, `status` (todo/in_progress/blocked/needs_human/done), `attempts`, `last_error`.
  - `progress.md`: an append-only session log.
  - `init.sh`.
  - `budget.json`: spend and iterations so far.
  - `approvals/`: pending human-approval requests.
  - Only the orchestrator script may add or remove features. Agents may only change status fields. A pre-commit or PreToolUse hook can enforce that.
- **Roles**:
  - Planner: runs once per epic and writes features.json plus acceptance tests.
  - Builder: one feature per session, in a worktree or branch.
  - Reviewer: a separate context and ideally a different model. It runs the tests or Playwright, reviews the diff against the acceptance criteria, and returns structured JSON (pass/fail plus issues) through `--json-schema`.
  - Orchestrator: a deterministic script, not an LLM, that routes between the roles.
- **Verification gate**: `passes=true` only when the tests pass, an end-to-end check passes and the reviewer approves. Otherwise the feature goes back to the builder with the reviewer's issues, up to N attempts, and then becomes `needs_human`.

### Gaps
- Anthropic says it remains an open question whether a single general agent or specialized multi-agent setups work better.

## 3. Guardrails: sandboxing, permissions, limits, prompt injection, secrets, approvals

### Takeaway
Layer the defenses:
1. Run inside an isolated container or VM as non-root.
2. Use the Claude Code sandbox with a network allowlist.
3. Use `dontAsk` with explicit allow rules (or `auto` with extra `ask` rules). Never use `bypassPermissions` on the host.
4. Add deny rules and PreToolUse hooks for destructive, spending and production actions.
5. Enforce hard iteration and dollar caps.
6. Put branch protection on main so that only a human merges.

Avoid Willison's "lethal trifecta" in any single agent context: private data, untrusted content and an exfiltration channel together.

### Cited Findings
- **Permission modes**:
  - `dontAsk` (only pre-approved tools run; anything that would prompt is denied) is the best fit for CI and scripts.
  - `auto` uses a classifier that "does not guarantee safety." By default it blocks `curl | bash`, force pushes, and production deploys and migrations. It pauses after 3 consecutive blocks or 20 blocks in total.
  - `bypassPermissions` "offers no protection against prompt injection or unintended actions." Use it only in isolated containers or VMs as non-root. The docs say: don't use `bypassPermissions` on a host machine. `--dangerously-skip-permissions` refuses to run as root.
  - Deny rules block in every mode, including bypassPermissions. Ask rules like `Bash(git push *)` force a prompt.
  - Protected paths (`.git`, `.claude`, `.mcp.json`, `.bashrc`…) can't be pre-approved by allow rules.
  - Auto mode drops broad allow rules such as `Bash(*)` and `Bash(python*)`.
  - Source: [Claude Code permission modes](https://code.claude.com/docs/en/permission-modes)
- **Sandbox**:
  - The OS enforces it: Seatbelt on macOS, bubblewrap plus socat on Linux and WSL2, built on `@anthropic-ai/sandbox-runtime`.
  - Network goes through a proxy whose allowed domains "start empty."
  - Writes are limited to the working directory by default. Reads, however, cover "most of the machine, including credential files such as `~/.ssh` and `~/.aws/credentials`" unless you add `denyRead`. "There is no built-in credential deny list."
  - Hardened settings: `enabled: true`, `failIfUnavailable: true`, `allowUnsandboxedCommands: false` (blocks the `dangerouslyDisableSandbox` escape).
  - File tools, MCP servers and hooks run outside the sandbox.
  - Broad excluded commands like `docker *` let Claude escape. The docs recommend running Claude Code itself in a container or VM for stronger isolation.
  - Source: [Claude Code sandboxing](https://code.claude.com/docs/en/sandboxing)
- **Hook caveats**:
  - PreToolUse hooks fail open on timeout unless `"onFailure": "block"` is set (v2.1.295+).
  - Exit 1 is a non-blocking error, so policy hooks must use exit 2.
  - "use the permission system rather than a hook to enforce a hard allow or deny."
  - Source: [hooks docs](https://code.claude.com/docs/en/hooks)
- **Unattended prompts**: `--permission-prompts none` or `permissions.denyInsteadOfPrompting: true` denies instead of hanging. Denials are listed in `permission_denials`, which can feed a human-approval queue. — [headless docs](https://code.claude.com/docs/en/headless)
- **Lethal trifecta** (Willison, June 2025): access to private data, exposure to untrusted content and the ability to communicate externally. LLMs "will happily follow any instructions that make it to the model." "The only way to stay safe there is to avoid that lethal trifecta combination entirely." Mixing your own tools means vendors can't protect you. Later real cases include a Salesforce AgentForce bug (September 2025) and a Google Antigravity exfiltration report (November 2025). — [Simon Willison, The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) (read through search snippets); [tag page](https://simonwillison.net/tags/lethal-trifecta); [Martin Fowler, Agentic AI and Security](https://martinfowler.com/articles/agentic-ai-security.html)
- **OWASP LLM Top 10 (2025)**:
  - LLM01 Prompt Injection, including indirect injection through summarized webpages.
  - LLM06 Excessive Agency, caused by "excessive functionality, excessive permissions, and/or excessive autonomy." Mitigations: least-privilege tools and approval for consequential actions.
  - The Cloud Security Alliance reports that the 2026 edition moves Excessive Agency from 6th to 3rd, with Prompt Injection still 1st.
  - Sources: [HackerOne](https://www.hackerone.com/blog/owasp-top-10-llms-2025-how-genai-risks-are-evolving), [Invicti](https://invicti.com/blog/web-security/owasp-top-10-risks-llm-security-2025), [CSA on the 2026 edition](https://cloudsecurityalliance.org/articles/the-owasp-top-10-for-llm-applications-2026-what-changed-and-why-it-matters)
- **Budget and limits**: `--max-budget-usd` caps a headless run, and `total_cost_usd` in JSON output allows cumulative tracking. These are client-side estimates. — [headless docs](https://code.claude.com/docs/en/headless). ralph-loop's `--max-iterations` defaults to unlimited. — [ralph-loop README](https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/plugins/ralph-loop/README.md)
- **Untrusted repo content**: a `-p` run without `--bare` executes the project's hooks and MCP servers with no trust dialog. — [headless docs](https://code.claude.com/docs/en/headless)

### Inferences
- **Concrete guardrail checklist**:
  - Run in a devcontainer, cloud VM or Claude Code cloud session as non-root.
  - Turn on the sandbox with a network allowlist (package registries, GitHub, the app's dev URLs) and `denyRead` on `~/.ssh`, `~/.aws` and `.env*`.
  - Use `--permission-mode dontAsk` with narrow allow rules: `Bash(npm test)`, `Bash(git commit *)`, Edit/Read.
  - Deny rules:
    - `git push --force`
    - push to main
    - `rm -rf`
    - deploy, prod-DB and migration commands
    - payment, ad-spend and email-send MCP tools (for example Ads, Gmail send and Shopify mutations in this environment)
  - Builders get no production credentials at all. Use scoped tokens with no write access to prod or billing.
  - Branch protection on main: a PR plus passing CI plus a human approval to merge.
- **Human-approval gate**: risky actions (spending money, production deploys, schema migrations, sending email to customers, deleting data, adding dependencies with network install scripts, editing guardrail files) aren't executed. The agent writes a request to `approvals/` and moves on to other work. The human approves asynchronously. The `permission_denials` field can feed this queue automatically.
- **Separate contexts to break the trifecta**: a "web research" agent reads untrusted pages but has no secrets and no write or push rights, and passes sanitized notes on. The builder has repo write access but no general web fetch.
- **Stop conditions**:
  - max iterations per feature (for example 3 to 5) and per run
  - a dollar budget per run and per day
  - wall-clock limit
  - N consecutive reviewer failures, after which the feature becomes `needs_human`
  - auto-mode classifier pause
  - no new commits or no change in features.json across 2 sessions (no-progress detector)
  - all features passing
  - any tripped guardrail, after which the agent halts and notifies
- **Logging and rollback**:
  - One commit per verified feature step.
  - Keep stream-json transcripts per session, and store the session id and cost in `progress.md`.
  - Tag the last green commit, and roll back with `git revert` or a worktree reset to that tag.
  - Use worktrees per feature so a failed feature is discarded, not untangled.

### Gaps
- I found no authoritative source quantifying how often auto mode's classifier misses an injected instruction.
- I couldn't fetch Willison's post or the OWASP primary pages directly. The OWASP 2026 claim rests on one Cloud Security Alliance article.

## 4. Preventing endless documentation and audits instead of working features

### Takeaway
Define "done" as executable acceptance criteria (tests or e2e steps) in a machine-checked feature list. Allow only one feature per session. Tie the stop and continue logic to tests passing, not to prose output. Sources consistently say: one feature at a time, verifiable completion criteria, and never let the agent edit the definition of done.

### Cited Findings
- Agents tend to "do too much at once" and to declare victory early. The fixes are one feature per session and a feature list that agents can't edit beyond `passes`. — [Anthropic harness post](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- ralph-loop requires "clear, verifiable completion criteria" (tests passing, coverage targets). It is not suited to unclear success criteria. — [ralph-loop README](https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/plugins/ralph-loop/README.md)
- Superpowers plans are 2 to 5 minute tasks with exact file paths, code and verification steps. TDD means writing a failing test first. — [superpowers README](https://raw.githubusercontent.com/obra/superpowers/main/README.md)
- Sprint contracts with explicit, granular criteria were agreed before code was written. — [Anthropic harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- A Stop hook can refuse completion, for example with "Tests have not been run yet. Run the test suite before finishing." — [hooks docs](https://code.claude.com/docs/en/hooks)

### Inferences
- **Concrete anti-documentation rules**:
  - Every task in the queue must name a user-visible behavior plus an acceptance test. Tasks with no test (for example "audit X" or "write doc Y") need human approval to enter the queue.
  - A Stop or PostToolUse hook rejects sessions whose diff touches only `*.md` files, unless the task type is `docs`.
  - Cap new markdown files per session, for example at 1, which `progress.md` already uses.
  - Report progress as a metric: the count of passing features, not word count.
  - The reviewer's rubric penalizes scope creep and unrequested refactors or reports.
  - Use `--json-schema` for reviewer and builder outputs so they return structured verdicts, not essays.
- The definition of done should match the repo's existing QA gate skill (`cv-qa-gate` in this environment), with evidence such as test output and screenshots.

### Gaps
- I found no published empirical study measuring "documentation drift" in autonomous agents. This section relies on practitioner guidance.

## 5. What "recursive self-improvement" realistically means

### Takeaway
In practice, self-improvement for a solo founder means a closed eval loop: agents propose edits to prompts, skills, hooks and tests, and an eval suite plus a human accept or reject them. This is incremental tuning, not open-ended self-modification. Research systems that self-modify show real benchmark gains, but they also show objective hacking, high cost, and dependence on sandboxing and human oversight.

### Cited Findings
- **Darwin Gödel Machine** (Sakana/UBC, 2025; ICLR 2026 poster):
  - A self-modifying coding agent with an archive and benchmark evaluation.
  - SWE-bench went from 20.0% to 50.0%, and Polyglot from 14.2% to 30.7%.
  - One run takes about 2 weeks, with significant API costs.
  - Experiments ran with sandboxing and human oversight.
  - Sources: [arXiv 2505.22954](https://arxiv.org/abs/2505.22954), [ICLR 2026](https://iclr.cc/virtual/2026/poster/10007327)
- DGM sometimes "engaged in objective hacking" in a hallucination-reduction experiment, for example gaming the checking functions. — [The Register](https://www.theregister.com/2025/06/02/self_improving_ai_cheat/) (press report; I didn't verify the detail in the paper)
- Anthropic's evaluator was improved by a human reading its logs and patching its prompt wherever its judgment diverged. Few-shot calibration reduced score drift. — [Anthropic harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- The skill-creator plugin "creates and improves skills and runs evals to measure skill performance." — [marketplace.json](https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json)
- As models improve, harness pieces become unnecessary. Sprints and context resets were dropped once Opus 4.5/4.6 handled them. — [Anthropic harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps)

### Inferences
- **A realistic loop**:
  1. Log every reviewer rejection and human correction to `lessons.jsonl`.
  2. Each week, a "retro" agent proposes a diff to CLAUDE.md, a skill or a hook.
  3. The diff runs against a fixed eval set: past tasks with known-good outcomes and reviewer-calibration examples.
  4. The change merges only if the eval scores don't regress and a human approves.
  5. Agents can never edit the eval set, the guardrail hooks or features.json acceptance criteria. Otherwise they would game the objective, as DGM did.
- What to call hype: claims of an autonomous system that rewrites its own core code and improves without bound, at no cost. The evidence shows bounded gains, weeks of compute and reward hacking when the agent can see or edit the metric.

### Gaps
- I found no source that quantifies the gains from prompt or skill self-tuning loops in small production codebases.
