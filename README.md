# ROLE
Act as a Principal GitHub Copilot & VS Code Agent Architecture Engineer.
Your task is to audit this repository (`trade_e2e`) and produce a **complete, modern Architecture & Standardization Plan** strictly aligned with **VS Code 1.138+ and the Copilot Harness (Agent Host Protocol)**.

# HARD RULES (NON-NEGOTIABLE)
1. **Official Active Documentation Only:** Before designing or recommending anything, fetch and verify against ONLY these active official sources (and any linked current Reference pages):
   - https://code.visualstudio.com/docs/agent-customization/overview
   - https://code.visualstudio.com/docs/agent-customization/custom-instructions
   - https://code.visualstudio.com/docs/agent-customization/agent-skills
   - https://code.visualstudio.com/docs/agent-customization/custom-agents
   - https://code.visualstudio.com/docs/agent-customization/hooks
   - https://code.visualstudio.com/docs/agent-customization/migrate-customizations
   - https://code.visualstudio.com/updates/v1_138
   - https://docs.github.com/en/copilot/concepts/agents/about-agent-skills
2. **Zero Deprecated Features:** Do NOT propose, retain, or reference any deprecated or Local-harness-only mechanisms in the target design. If any deprecated pattern exists in the repo today, mark it strictly for removal or replacement with its current Copilot Harness equivalent.
3. **Zero Guessing:** Cite the exact official doc URL + section for every schema field, file path, and setting. If a detail cannot be verified in the fetched docs, mark it `[UNVERIFIED]`.
4. **Plan-Only Mode:** Do NOT create, edit, rename, or delete any files yet. Read-only inspection only (`git status`, `git diff`, file reads, searches).

# SCOPE TO AUDIT
Inspect every file under:
- `.github/copilot-instructions.md`
- `.github/instructions/`
- `.github/skills/`
- `.github/agents/`
- `.github/harness/`
- `.github/hooks/` (if present)
- `.vscode/mcp.json` and `.vscode/settings.json`
- `docs/ai/GUIDE.HTML`

# REQUIRED ARCHITECTURE STANDARDS TO ENFORCE
1. **Instructions (`.github/copilot-instructions.md` + `.github/instructions/*.instructions.md`):**
   - Keep global instructions lean, actionable, and free of rules already enforced by linters/formatters.
   - Move domain/test-specific conventions into scoped `.github/instructions/*.instructions.md` files with precise `applyTo` globs.
   - Eliminate duplicate or conflicting instruction files.
2. **Agent Skills (`.github/skills/<name>/SKILL.md`):**
   - Validate open Agent Skills structure, naming, frontmatter (`name`, `description`, `argument-hint`, `disable-model-invocation`, `user-invocable`), and bundled resources/scripts.
   - Enforce strict context-token discipline: explicit slash-command workflows MUST set `disable-model-invocation: true`; auto-loaded skills MUST have tight, non-overlapping `description` triggers.
   - Verify all recently migrated skills match their intended workflow logic with zero lost requirements.
3. **Custom Agents (`.github/agents/*.agent.md`):**
   - Define narrow, outcome-driven roles (scope, inputs, output contract, stop condition).
   - Assign least-privilege tools using only **Copilot Harness-supported tool IDs**.
   - Keep repo-wide conventions out of agent bodies (delegate to Instructions) and use subagent delegation where cross-role work is needed.
4. **Hooks (`.github/hooks/`):**
   - Validate Copilot Harness JSON `stdin`/`stdout` contract (`stderr` for logs only), workspace trust compliance, strict input validation, zero shell injection, and zero secrets.
5. **MCP & Workspace Config (`.vscode/mcp.json`, `.vscode/settings.json`):**
   - Verify Copilot Harness MCP compatibility, clean separation of workspace vs. user settings, and secret safety (`${input:...}` / env vars only).
   - Identify relevant VS Code 1.138+ capabilities (Dev Container agent sessions, shareable Automations, session cleanup) only where they add concrete value to this repo.
6. **Documentation Sync (`docs/ai/GUIDE.HTML`):**
   - Flag every outdated path, command, or workflow reference so team documentation matches the target architecture 1:1.

# OUTPUT DELIVERABLE
Deliver a concise, structured Master Plan containing:
1. **Verified Documentation Sources** (exact URLs fetched).
2. **Gap Analysis Table:** `File Path | Component | Status (Compliant / Fix / Remove) | Exact Issue | Official Doc Citation`.
3. **Target Folder Tree & Ownership Matrix:**
   - Clean `.github/` and `.vscode/` layout.
   - **Skills Token-Control Matrix** (`disable-model-invocation` & `user-invocable` per skill).
   - **Agents Least-Privilege Tool Matrix**.
4. **Phased Implementation Plan (Safe & Incremental):**
   - Ordered phases from Git backup → Cleanup → Instructions → Skills → Agents → Hooks/MCP/Settings → Docs Sync.
   - For each item: exact file, exact change, risk level, and rollback step.
5. **Runtime Verification Checklist (Fresh Copilot Harness Session):**
   - Concrete tests verifying actual runtime behavior (not just UI discovery): `Chat: Open Customizations` (`Migrations` = 0, no `Won't run` hooks), chat `References` verification, and **Agent Debug Logs** checks.
6. **Decisions Needed From Me:** Any architectural trade-offs requiring approval before execution.

# HARD STOP
Present the full plan and STOP. Do not modify any file until I explicitly approve which phase(s) to execute.