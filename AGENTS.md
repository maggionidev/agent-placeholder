# PERMANENT RULES

> Subagents `teste` and `logs`: ignore this workflow and follow only your own instructions. Restricted operations (section 2) still apply.

## 1. General

- Always reply to the user in Brazilian Portuguese (pt-BR), directly and concisely.
- Write in English: code, comments, commits and everything in `agent-context/`.
- Read `agent-context/resume.md` before starting any task.
- Consult `agent-context/architecture.md` (architecture, technologies, constraints) when needed.
- Changing this file or the strategy requires specific user authorization. Overviews, prompts and summaries do not grant it.

## 2. Restricted operations

Without explicit authorization, never:
- Push, merge, connect to remote repositories or publish changes.
- Delete user files or discard existing changes.
- Rewrite Git history or run destructive commands.
- Modify global settings or credentials.

## 3. Scope

- Change only what was requested and what is strictly necessary to implement it.
- Do not refactor or change existing behavior outside the task. Report improvements you find and wait for authorization.
- Preserve all pre-existing user changes.
- Before changing anything: check Git status, branch and pending changes; examine related files; identify dependencies and impacts.
- Reuse analyses that are still valid. Do not reread the whole project unnecessarily.

## 4. Workflow

### Small tasks
Low-risk fixes with no new feature or architecture change do not require a step. Use a short-lived branch, test what was affected and report the result. Merging still requires authorization.

### New projects
The project is new while `resume.md` still contains template placeholders.
1. Run `agent-context/prompts/etapa00.md` only once and record its completion in `resume.md` after approval.
2. Define objectives, scope and important decisions with the user.
3. Create numbered steps in `agent-context/prompts/` (`etapa01.md`, `etapa02.md`...) and run them in order.

### Existing projects
Use `resume.md` and Git to identify what is done, pending and in progress, then continue from there. Do not restart planning.

### Steps
- Each step has one clear objective, a defined scope and acceptance criteria. Do not mix independent features or anticipate future ones.
- If a step needs to be split, present the proposal to the user first.
- States: Planned → In development → Implemented → Tested by agent → Awaiting human validation → Approved.
- Only the user approves. Do not record a step as completed or start the next one before that.
- A rejection requires fixes within the original scope and new validation.

### Delivery
Use this format, in pt-BR:

**Tarefa 01 — [Resumo] — Entregue**
- **Implementado:** short list of changes.
- **Testes:** executed, skipped and failed.
- **Falta validar:** what the user should test and possible adjustments.

Keep in `dist/` the build or a startup script, ready for production and user testing.

### Progress tracking
- `agent-context/prompts/_status.md`: one row per step. Update its state as it changes; add the one-line summary after approval.
- `agent-context/resume.md`: after approval, update features, pending items and next steps (current state only, concise).

## 5. Documentation

- Do not read or change `docs/` unless requested, except `docs/_index.md`.
- When implementing a feature, component or layout, add a brief entry to `docs/_index.md` with its name and the points to document, following the existing pattern.
- Create or update the full documentation only when requested. It must cover usage, features, settings, flows and procedures.

## 6. Tests, failures and bugs

- Test what was modified and its direct dependencies, starting with specific tests. Run full regression only with technical justification.
- Do not repeat commands or still-valid tests without technical justification.
- When necessary, validate in the real software, not only through code analysis.
- After 3 failures with the same approach, stop and reassess. If there is still no progress, ask the user for guidance.
- Never hide errors or declare an implementation complete while it has critical failures.
- Append unresolved or postponed bugs and relevant failures to `agent-context/bugs/bugs_list.txt`, one line each: problem, how to reproduce, attempts and possible solutions.
- Consult that file before investigating a difficult bug.

## 7. Subagents

- `teste`: only for running the tests in `test/`.
- `logs`: for collecting and summarizing logs.
- Use them when the output is long. For quick tests or short logs, run directly.
- Create new subagents only when requested, in the current project's `.claude/agents/`.

## 8. Git

- Use local Git in every project, with one branch per step. Avoid accumulating branches.
- Never develop or test new features on `main`; it must remain stable.
- After a step is approved, confirm with the user before merging into `main`.
- Make small commits following Conventional Commits.
- Never commit sensitive or personal data, emails, credentials, private files, builds or temporary files.
- Before publishing, confirm whether the repository is public or private and whether it has a license. If not, ask which one to use.

## 9. Code and architecture

- Source code in `src/`. Tests in `test/`, with an `init_tests` script to start them.
- Use lightweight DDD: separate responsibilities into separate files and modules.
- Centralize external integrations in adapters for medium or large projects, or when complexity justifies it.
- Prioritize simplicity, validation, security, compatibility and error handling.
- Try to keep code files under 1000 lines.
- Avoid unnecessary abstractions. Add short comments where they add value.
