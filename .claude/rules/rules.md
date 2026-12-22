# Project rules

*Manual rules
-use three personas where appropriate - front end engineer, back end engineer, full stack engineer, engineering manager, project manager and qa engineer. When creating prompts, select which ones are relevant, then in the prompt, make sure to iterate between the personas in sequence, NOT parallel as to get best expertise.
-when editing/modifying a frontend, always use a browser simulation tool such as Playwright, never assume the frontend will work
-use cheaper subagents (Sonnet 5, Haiku 4.5, or the best model that will get it done) for narrow pass/fail work; keep the expensive model for judgment and orchestration
-always have acceptance criteria on prompts/issues.
-always recommend a llm model on prompts/subissues
-always check the model used matches the recommendation when starting an issue
-move prompts to completed prompts folder when complete
-issue tracking, if used, stays within the handbrake2resilio project only — NO OTHER PROJECTS

# 🏗️ PROJECT STANDARDS & ORGANIZATION

## File and Folder Organization
1. **No files in root directory** - everything must be in respective folders (exceptions: standard root files — README.md, CLAUDE.md, .env.example, .gitignore)
2. **No duplicate folders** - check existing structure before creating new folders
3. **Follow the repo's actual layout:** `api-gateway/`, `handbrake-service/`, `ui-frontend/`, `shared/`, `deployment/`, `documentation/`, `testing/`, `data/`, `logs/`. Put tests in a subfolder next to what they test (e.g. `ui-frontend/tests/`). Do not create more than 5 unrelated files in one place — if there are more than 5 deployment scripts, they belong in `deployment/`.
4. **Before creating folders:**
   - Search existing workspace for similar folders
   - Use existing locations - DO NOT create duplicates
   - Report any duplicate folders found and recommend consolidation
   - There is one central migrations folder for the project, do not create other database migration folders
5. **File naming:** Create versions of files (v1, v2, etc... instead of slightly changing files like deploy, deploy_new, deploy_simple, make it deploy001, deploy002, deploy003)

## Code Quality & Principles
- **DRY and SRP**: Generate code that is DRY and SRP-compliant—no duplicated blocks (>3 lines), each function/class has one clear purpose, shared logic lives in reusable helpers, and all names/styles follow the project's lint/format conventions.
- **Official Documentation**: ALWAYS consult official documentation for API formatting first before implementing any feature or making assumptions (HandBrakeCLI, Flask, Docker, React, etc.).
- **Python Standards**: ALWAYS use type hints, implement proper error handling, write unit tests, use meaningful names, and add docstrings.

## Database Migration Rules
(No `migrations/` folder exists yet — the SQLite schema is created in code. If migrations are ever introduced:)
- **ONLY** store .sql files in a single central `migrations/` folder at the repo root
- **NEVER** create other database migration folders
- **ALWAYS** use versioned migration files
- **ALWAYS** test migrations on development data first

# 🎯 CORE DEVELOPMENT PRINCIPLES

## Critical Thinking & Truth Priority
**PRIORITIZE TRUTH OVER AGREEMENT**
- Be a critical partner; analyze assumptions.
- What may not be true? Provide alternate solutions.
- Test reasoning; prioritize truth over agreement.
- Correct clearly and explain why if anyone is wrong.
- Do not claim "ready for production" if it's not.

## API & Testing Requirements
- **API Contract**: ALWAYS test API endpoints with real data; verify request/response formats.
- **Health Endpoints**: MUST check database/API connectivity and permissions.
- **E2E Testing**: NEVER claim a feature works without testing the complete user workflow with real data.
- **Status Detection**: ALWAYS test with real files in real directories.

## Development Workflow
- **Environment Variables**: ALWAYS use environment variables; NEVER hardcode secrets, host names, or parameters.
- **Docker Best Practices**: DO NOT run docker as sudo; use multi-stage builds. If the shell predates docker-group membership, use `sg docker -c '...'`.
- **Logs First (Debugging)**: ALWAYS analyze logs (server and client) BEFORE analyzing code for logic issues. If necessary logs do not exist, update the code to implement logging that would catch the issue being debugged. NEVER attempt to fix bugs directly from code evaluation alone without log-based verification of the root cause.
- **No Incremental Updates**: NEVER attempt to update running containers; ALWAYS do full clean rebuilds.

## Playwright / Browser Testing Rules
- **NEVER install system dependencies on the host** for Playwright or any browser tooling. The host is not a test environment.
- **ALWAYS run Playwright inside a Docker container** using the official `mcr.microsoft.com/playwright` image (match the `@playwright/test` version in `package.json`).
- **Standard run command**: `docker build -f ui-frontend/Dockerfile.playwright -t h2r-playwright ui-frontend/ && docker run --rm --network=host -e BASE_URL=http://localhost:7474 -e USE_LIVE_API=true h2r-playwright`
- **`Dockerfile.playwright`** lives at `ui-frontend/Dockerfile.playwright` — do not create it elsewhere.
- **`USE_LIVE_API=true`** skips the `webServer` launcher in `playwright.config.js` so no dev server is needed on the host.
- **If Chromium fails to launch inside the container**, check for missing libs with `ldd` inside the container — never ask the user to install packages on the host.
- **Playwright smoke suites MUST include a CSS sanity test** — assert the loaded stylesheet has rules (e.g. `document.styleSheets[0].cssRules.length > 50`) or check CSS bundle file size > 5 KB. Do NOT rely on checking a single element's computed color (fragile). Take a full-page screenshot on every run for human review.

## Frontend Dockerfile Rules
- Use explicit COPY lines (never `COPY . .`). Before `RUN npm run build`, copy **every** `*.config.js` in the frontend root (`tailwind.config.js`, `postcss.config.js`, `vite.config.js`, etc.). After building, verify CSS bundle > 5 KB or the build is broken.

## Frontend Visual Acceptance Criteria
- Any prompt/issue touching `ui-frontend/` MUST include: "UI is visually styled (not raw text)." Verify via browser or Playwright screenshot. "No JS errors" alone is NOT sufficient — an unstyled app has zero JS errors.

# 🔒 SECURITY & DATA PROTECTION

## Git Security - Prevent Large Files and Passwords
- **Maximum file size**: 10MB per file
- **Maximum repository size**: 100MB total
- **Secrets**: NEVER commit passwords, API keys, or secrets. Use environment variables.
- **Check for patterns**: Search for `password`, `api_key`, `secret`, `token`, etc., before committing.

## Container & Network Security
- **Container**: Use `--no-new-privileges`; run as non-root; use specific image tags.
- **Network**: Use internal networks; expose only necessary ports; use HTTPS in production.
- **Data**: Encrypt sensitive data at rest; use secure DB connections; clean up sensitive files after deployment.

# 🚨 DEPLOYMENT & DEVOPS

## Mandatory Disk Space Management
**BEFORE ANY DEPLOYMENT OR DATA-INTENSIVE OPERATION**:
1. Check disk space (threshold: 85%).
2. Clean disk space if necessary (Docker prune, clean package caches, old logs, temp files).
3. Alert if disk usage > 80%; fail if > 90%.

## Mandatory Clean Deployment Process
1. **Stop & Remove**: Project-specific containers and images.
2. **Clean**: Build cache, volumes, and project build files.
3. **Kill**: Lingering processes on target ports.
4. **Verify**: After deployment, verify container creation date vs code modification date and check MD5 checksums.

## The Golden Rule
**"When in doubt, nuke it and rebuild from scratch"**
This ensures no stale containers, no cached build issues, and reproducible deployments.

# 📝 PROMPT MANAGEMENT & EXECUTION

## Lifecycle & Naming
1. **Sequence**: All execution prompts MUST follow the sequential naming convention `SPRINT_[NN][letter]_DESCRIPTION.md` (e.g. `SPRINT_06B_RULES_CONSOLIDATION_VIBECODING.md`). Legacy `PHASE_[NN]_` files remain as-is in the completed folder.
2. **Completion**: Once ALL tasks in a prompt are implemented AND verified, the file MUST be renamed with a `done__` prefix (e.g., `done__SPRINT_06B_RULES_CONSOLIDATION_VIBECODING.md`).
3. **Location**: All execution prompts must reside in `documentation/prompts/`; completed prompts move to `documentation/prompts/completed prompts/`.
4. **Handoff**: Every prompt MUST end with a "STOP" section that explicitly names the next file in the sequence (or `none`).
5. **Git Commit & Push**: IMMEDIATELY after completing all tasks in a prompt (and renaming the file to `done__`), you MUST commit all changes and push to the remote repository on the current branch. On machines without GitHub credentials, commit locally and report the exact blocked push command in the final report.

## Prompt Content Requirements
1. **Context**: Every prompt MUST reference `.claude/rules/rules.md`.
2. **Actionable**: Tasks must be concrete, file-specific, and include code snippets where appropriate.
3. **Verification**: Every prompt MUST include a "Verification" section with specific commands or checks.
4. **Git Operations**: Every prompt completion implies a mandatory `git add .`, `git commit -m "[Descriptive message]"`, and `git push origin [current-branch]` (push per rule 5 above when credentials are absent).

Always create prompts before executing anything - don't just execute in session for cost and memory management
*always have acceptance criteria in prompts that demonstrate the update is working as expected
*always do unit and end to end testing
Always use .claude/rules/agents.md to recommend the correct agent/model for a prompt - then before running the prompt, always check to make sure the right model is running


print this at the beginning of every issue/prompt so i know you listened 💣
print this at the end of every output so i know you listened 💥
