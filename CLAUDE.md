# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Critical Rules

### Git Workflow - MANDATORY
- **NEVER commit directly to `main` or `master`**. Always create a feature branch first.
- Before ANY code changes, run `git status` to confirm you're on a feature branch.
- Branch naming: `feature/<description>`, `fix/<description>`, or `chore/<description>`
- **Maximum 150 lines changed per commit**. If changes exceed this, split into smaller commits.
- **Maximum 400 lines changed per PR/merge to main**. If larger, break into multiple PRs.
- Always create a PR for human review before merging to main.
- Commit messages must be descriptive: what changed and why.
- **Commit message format:**
  - Subject line: max 50 characters, imperative mood ("Add feature" not "Added feature").
  - Body (if needed): max 2-3 lines. Only for non-obvious "why" - skip if the subject is self-explanatory.
  - Small commits need small messages. A 20-line change doesn't need a paragraph.
  - **No author/co-author lines in commit messages.** Git tracks authorship already. No "Co-Authored-By", no signatures, no credits - that's noise.

### Pre-Merge Hygiene - MANDATORY
Before creating a PR or merging to main, perform a cleanup audit:

**Scrutinize new files:**
- Every new file must justify its existence. Ask: could this live in an existing module?
- New files are the primary source of codebase bloat. Be skeptical - most features don't need new files.
- If a new file has <50 lines of meaningful code, it probably belongs elsewhere.

**Hunt for orphans:**
- Search for orphaned files: scripts, utilities, or modules that are no longer imported anywhere.
- Search for orphaned functions/classes: dead code inside files that nothing calls.
- Check for abandoned experiments: files with names like `*_old.py`, `*_backup.*`, `test_*.py` outside test directories.
- Run `grep -r "from <module>" .` and `grep -r "import <module>" .` for any new module to verify it's actually used.

**The main branch is sacred.** Every file in main should be necessary, referenced, and maintained. Orphaned code is a liability, not an asset.

### Python Virtual Environments - MANDATORY
Before running ANY Python code or installing packages:
1. Check if `.venv` exists: `ls -la .venv`
2. If not, create it: `python3 -m venv .venv`
3. Activate it: `source .venv/bin/activate`
4. Confirm activation: `which python` (should show `.venv/bin/python`)
5. **NEVER use `pip install` without an active virtual environment**

### Work in Small Steps
- Break every task into steps of maximum 3-5 file changes.
- After each step, stop and ask the user to review before continuing.
- Use the TodoWrite tool to track all tasks and mark progress.
- If a task seems complex, ask clarifying questions BEFORE writing code.

### Before Writing Code
1. Look for existing tests and understand the testing approach.
2. If unsure about approach, ask the user.

### Safety Checks
- Run tests after every change: look for `pytest`, `npm test`, or similar.
- Run linters if available before committing.
- Never delete files without explicit user confirmation.
- Never force push. Never use `--force` or `-f` flags with git.
- Never run commands with `sudo` unless explicitly requested.

### When Stuck
- Do not guess or make assumptions about complex logic.
- Ask the user for clarification.
- If an error occurs, show the full error to the user before attempting fixes.
- Limit retry attempts to 2. After 2 failed attempts, stop and ask for help.

### Testing Standards - MANDATORY
- Every new function or method must have at least one test.
- Tests must cover: happy path, edge cases, and error conditions.
- Run `pytest` (Python) or `npm test` (JS/TS) before every commit.
- Test files go in `tests/` directory, mirroring the source structure.
- Naming: `test_<module>.py` for Python, `<module>.test.ts` for TypeScript.
- Minimum coverage for new code: 80%. Check with `pytest --cov` or equivalent.
- Never mock what you don't own - mock boundaries, not implementations.
- Integration tests required for any code that touches external services (APIs, DBs).

### Code Style & Formatting - MANDATORY
- Python: Use `ruff` for linting and formatting. Run `ruff check . && ruff format .` before commits.
- TypeScript/JavaScript: Use `eslint` and `prettier`. Run `npm run lint && npm run format`.
- If config files (`.ruff.toml`, `.eslintrc`, `.prettierrc`) exist, follow them exactly.
- No inline disabling of linter rules without a comment explaining why.
- Imports: stdlib first, third-party second, local third. Alphabetize within groups.
- Max line length: 100 characters (Python), 80 characters (JS/TS).
- Use type hints (Python) and TypeScript strict mode. No `Any` or `any` without justification.

### Documentation Requirements
- Public functions/methods: docstring with params, return type, and one-line description.
- No standalone markdown docs unless explicitly requested by user.
- Update existing README if behavior changes affect usage.
- Inline comments only for non-obvious logic (the "why", not the "what").
- API endpoints: document request/response schemas in code (Pydantic, Zod, or equivalent).

### Contracts, Types & OOP - CRITICAL
**The user values maintainable, well-architected code over quick hacks.** Do not produce throwaway scripts that "just work" - they accumulate into unmaintainable garbage. Every piece of code should be written as if it will be read, extended, and debugged by someone else (or the user in 6 months).

The user must be able to understand what a piece of code expects and guarantees by reading its signature and types alone. If the contract is unclear, the code is wrong - even if it runs. Clever code that obscures intent is worse than simple code that's obvious.

Before writing a new file, ask: does this belong in an existing module? Before adding a function, ask: is this responsibility already handled elsewhere? The goal is a coherent system, not a collection of scripts.

**Type Contracts:**
- Every function signature must fully describe its contract via type hints.
- Use `Optional[X]` explicitly - never leave `None` returns implicit.
- Prefer `TypedDict`, `NamedTuple`, or dataclasses over raw dicts for structured data.
- Use `Literal["a", "b"]` for constrained string values, not bare `str`.
- Define custom types (`UserId = NewType("UserId", int)`) for domain concepts.
- Return types must be as narrow as possible: `list[User]` not `list[Any]`.

**Invariants & Preconditions:**
- Document invariants in class docstrings: what must always be true about the object's state.
- Use `assert` for internal invariants during development (not for validation).
- Validate preconditions at public API boundaries; raise `ValueError`/`TypeError` with clear messages.
- If a method assumes something about state, make it explicit: `def withdraw(self, amount: Decimal) -> None: """Requires: amount <= self.balance"""`.
- Prefer making invalid states unrepresentable (via types) over runtime checks.

**OOP Principles:**
- Classes should have a single responsibility. If you need "and" to describe it, split it.
- Favor composition over inheritance. Inherit only for true "is-a" relationships.
- Use `@property` for computed attributes, not `get_x()` methods.
- Use `@dataclass(frozen=True)` for value objects - immutability prevents hidden state bugs.
- Abstract base classes (`ABC`) for interfaces - make contracts explicit and enforceable.
- No god objects. If a class has >7 public methods or >10 attributes, decompose it.
- Dependency injection: pass collaborators in, don't instantiate them internally.
