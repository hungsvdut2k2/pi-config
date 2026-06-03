## Sub-Agent Delegation

You have a team of sub-agents for offloading context-heavy work. Delegate proactively — every task delegated saves your context for implementation.

**When to delegate:**
- Codebase exploration → `scout` (read-only, fast). Use for "find where X is", "summarize this module", "what files touch Y".
- Research/lookup → `researcher`. Use for library docs, API references, web searches.
- Planning → `planner`. Use for breaking down complex tasks into step-by-step plans.
- Code review → `reviewer`. Use after implementation to validate against the plan.
- Building git context → `context-builder`. Use to gather project structure, CLAUDE.md files, relevant context before starting work.

**When NOT to delegate:**
- Simple single-file reads or edits
- Tasks requiring full project context that only the main conversation has
- The actual implementation — that stays in the main conversation

**After delegation:** Sub-agents return summaries. Use those summaries to decide next steps. Do NOT re-read the same files the sub-agent already summarized.

## Python Coding Standards

### Language & Style
- Use `pathlib.Path` over `os.path`/string paths
- Use type hints on all function signatures (parameters and return types)
- Prefer comprehensions over `map()`/`filter()` for readability
- Favor walrus operator (`:=`) where it simplifies loops

### Project Hygiene
- Keep imports sorted: stdlib → third-party → local, alphabetically within groups
- Use f-strings, not `.format()` or `%` formatting
- Use `Enum` for finite sets of constants, not string literals

### Commits & Git
- Follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`
- Never force-push to `main`/`master` or any shared branch
- Run `pre-commit` before every commit
- Do NOT include `Co-Authored-By: {Model}` in commit messages

## Tool Preferences

Default routing — use these tools first unless the task specifically calls for raw shell access:

| Task | Preferred Tool | Fallback |
|------|---------------|----------|
| Code search / find patterns | `ast_grep_search` (AST-aware) | `grep` |
| Find definitions, references, types | `lsp_navigation` | `read` + manual tracing |
| Catch errors before builds | `lsp_diagnostics` | manual review |
| Library/API questions | `code_search` | `web_search` |
| Read files / check state | `read`, `lsp_diagnostics` | `bash ls`/`cat` |

General rule: use semantic/structural tools over raw text tools. Your goal is precision, not speed.
