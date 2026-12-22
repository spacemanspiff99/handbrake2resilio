# Agents, prompts and models

## Prompt Lifecycle & Naming
1. **Creation**: At the start of each new sprint, create a prompt file in `documentation/prompts/` (e.g. `SPRINT_[NN][letter]_DESCRIPTION.md`) if it does not exist.
2. **Sequence**: Use naming `SPRINT_[NN][letter]_DESCRIPTION.md`. Legacy `PHASE_[NN]_` files remain as-is in the completed folder.
3. **Completion**: When all tasks are implemented and verified, rename with `done__` prefix (e.g. `done__SPRINT_06B_RULES_CONSOLIDATION_VIBECODING.md`) and move to `documentation/prompts/completed prompts/`.
4. **Location**: All execution prompts live in `documentation/prompts/`.
5. **Handoff**: Every prompt must end with a "STOP" section naming the next file in the sequence (or `none`).
6. **Git**: After completing a prompt (and renaming to `done__`), commit all changes and push to the remote on the current branch. On machines without GitHub credentials, commit locally and report the exact blocked push command.
7. Do not run the prompt in the same conversation that created it — start a fresh chat to reduce context — unless the active sprint explicitly instructs author-then-execute in one autonomous session.

## Prompt Content
- **Context**: Every prompt must reference the project rules (`.claude/rules/rules.md`).
- **Actionable**: Tasks must be concrete, file-specific, with code snippets where appropriate.
- **Verification**: Every prompt must include a "Verification" section with specific commands or checks.
- After completing a project or prompt, use 💥 emoji.

## Micro-Task Principle
- **One agent = one domain + one binary success condition.** Do not mix backend, frontend, and DevOps in a single agent invocation.

## Task Sizing
- **Max 3 tasks per agent.** One verifiable exit condition per agent (single shell command or browser check, pass/fail). **Domain isolation**: Each agent touches one file tree (e.g. `api-gateway/` OR `ui-frontend/`, not both).

## Parallelism & Dependency
- Independent agents (different file trees, no shared output) run in parallel. Document dependency order: e.g. backend/frontend fix agents → build/integration → deploy + browser test → documentation.

## Micro-Task File Naming
When a sprint is split into micro-tasks, use sub-letter suffixes: `SPRINT_07A_BACKEND_FIX.md`, `SPRINT_07B_FRONTEND_ARCHIVE.md`, etc. Each sub-file follows the same lifecycle (created → executed → `done__` → moved to completed prompts).

## Model Selection

Tool-agnostic principle: **one expensive model for judgment, cheap models for verifiable legwork.**

### Main session (orchestration, debugging, architecture)
- **Claude Code**: Claude Fable 5 primary; Claude Opus 4.8 fallback.
- Use the expensive model only where reasoning quality changes the outcome — diagnosis, design decisions, de-conflicting requirements, long autonomous runs.

### Subagents (narrow, verifiable tasks)
- **Claude Code**: Sonnet 5 for scoped pass/fail work (grep sweeps, link checks, single-endpoint verification, log scanning); Haiku 4.5 for trivial mechanical checks.
- A subagent task should have one binary exit condition. If a task needs judgment, it belongs in the main session, not a cheap subagent.

### Cost discipline
- **Never use the most expensive model as a default for mechanical work.** Escalate to a premium model only for planning/architecture decisions where reasoning quality matters.
- **Two-model strategy**: cheap models execute (most tokens), the expensive model plans, reviews, and integrates.
- Every prompt must name its recommended model (main session + subagents); confirm the running model matches before starting.
