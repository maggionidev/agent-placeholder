# STEP 00 — PROJECT INITIALIZATION

## Objective
Understand the project, define its initial structure and prepare the context needed for development. Do not implement features in this step.

## 1. Analysis and alignment
- Follow the permanent rules.
- Analyze the existing files and structure.
- Check the Git state and preserve existing changes.
- Talk to the user to understand objectives, features, technologies, references and constraints.
- Do not invent requirements or make important architectural decisions without alignment.

## 2. Planning
- Define the scope, technologies and initial architecture.
- Organize the project according to its complexity.
- Divide development into small, independent steps.
- Define the objective, scope and acceptance criteria of each step.
- Present the plan to the user before proceeding.

## 3. Initial context
Fill in the existing templates, replacing all placeholders:

- `agent-context/resume.md`: project summary, current state, features, pending items and next steps.
- `agent-context/architecture.md`: architecture, technologies, directory structure, modules and technical decisions.
- `agent-context/prompts/_status.md`: steps and their states.

Keep `agent-context/bugs/bugs_list.txt` for known bugs; leave it empty if there are none.

Also create the numbered step prompts in `agent-context/prompts/`, according to the approved plan.

All documents must be objective and written in English.

## 4. Preparation
- Organize the initial project structure.
- Check required dependencies and tools.
- If there is no Git repository, initialize a local one with the template as the first commit on `main`. Then create the step 00 branch.
- Create the `init_tests` script in `test/` for the chosen technology.
- Preserve existing files and settings.
- Do not install tools or run destructive operations without authorization.

## 5. Delivery
Present in pt-BR:

**Etapa 00 — Inicialização do projeto — Entregue**

- **Contexto:** documentation created.
- **Arquitetura:** structure and decisions defined.
- **Planejamento:** steps and prompts prepared.
- **Git:** branch and changes made.
- **Falta validar:** pending decisions and points that need approval.

Wait for human approval. Do not start step 01 automatically.
