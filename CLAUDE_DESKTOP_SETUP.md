# Claude Desktop / Claude Code Setup

## Recommended workflow
Use Claude Desktop's Code tab (Claude Code) with the local Git repository. Keep durable instructions in `CLAUDE.md` and `.claude/rules/`; keep product and architecture truth in `docs/`.

## Setup
1. Create the GitHub repository `nivasa-ai` (working name; confirm before creating).
2. Clone it locally.
3. Add this documentation package to the repository and commit it.
4. Open Claude Desktop, choose the Code tab, and start a local session using the repository folder.
5. Ask Claude to read `CLAUDE.md`, `docs/PRD.md`, `docs/HLD.md`, `docs/LLD.md`, `docs/OPEN_QUESTIONS.md` and summarize its understanding.
6. Ask Claude to identify contradictions and unresolved decisions. Do not ask it to generate application code yet.
7. Use Plan mode for architecture and implementation tasks. Review diffs before accepting changes.
8. Connect GitHub in Claude settings if you want repository context/sync in Claude Projects or cloud workflows. Grant only the repository access required.
9. If using a Claude Project for persistent knowledge, add the core docs and keep them synchronized with Git. The repository remains the source of truth.

## First prompt
"Read CLAUDE.md and all documents under docs/. Do not edit files. Summarize the product, roles, modules, architecture, security invariants, unresolved decisions and delivery milestones. Identify contradictions between the proposed FastAPI direction and the earlier Supabase-based specification. Propose an ADR update plan. Ask me only the blocking questions needed before Milestone 1."

## Working prompt template
"Work on Milestone [N] / task [name]. First inspect relevant code and documentation. In Plan mode, describe the intended change, affected files, data/API/security implications, tests and rollback/migration considerations. Wait for my approval before editing. After approval, implement the smallest vertical slice, run relevant checks, inspect failures and report actual results. Update documentation and ADRs. Do not commit or push unless I explicitly ask."

## GitHub connection
Claude's GitHub integration can add selected repository files to Claude Projects knowledge and sync updates. For local Claude Code sessions, open the local clone in the Code tab. Cloud coding sessions require GitHub access and a configured environment; do not assume local filesystem settings transfer to cloud sessions.

## Safe permissions
- Begin in Plan mode.
- Review every file diff.
- Keep secrets out of prompts and repository files.
- Do not enable broad auto-approval for shell, network or destructive commands.
- Require explicit confirmation before migrations against shared/production databases, pushing, merging or deploying.
