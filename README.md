# skills

$wayfinder

**Active project:** Web  
**Work item:** #67

## 1. Repository and project context

- Inspect the repository structure and locate the active project.
- Read and respect all applicable `AGENTS.md` files, existing agent configurations, development standards, and documentation.
- Focus on the active project while exploring other projects and shared components when necessary to understand dependencies and architecture.

## 2. Task workspace

- Identify the existing task directory conventions within the active project.
- Locate the directory corresponding to the specified work item.
- If the task directory does not exist, propose the appropriate location and ask for my approval before creating it.
- Read all existing documents within the task directory.
- Reuse existing files and avoid creating duplicate task directories or documents.

## 3. Work item retrieval

- Identify the work item tracker associated with the repository.
- Retrieve the specified work item directly from the tracker, regardless of whether it is a task, user story, bug, or feature.
- Retrieve its title, type, description, requirements, acceptance criteria, relevant comments, attachments, and related work items.
- Save the retrieved information in `WORK-ITEM.md` inside the task directory, including the original source URL and retrieval date.
- If an equivalent document already exists, update it instead of creating a duplicate.
- Preserve the original work item information and distinguish it from inferred requirements or engineering recommendations.
- Do not ask me to manually provide information that you can retrieve yourself.
- If access is unavailable, explain the limitation and ask how to proceed.

## 4. Documentation boundaries

- Treat the identified task directory as the exclusive destination for all newly generated task-related artifacts, including requirements, specifications, implementation plans, architectural decisions, glossaries, diagrams, tickets, research notes, and review reports.
- Reuse and update existing documents whenever appropriate.
- Create files and subdirectories only when meaningful content exists.
- Do not create empty files, placeholders, or redundant documentation.
- Do not create or modify repository-level or project-level agent instructions, configurations, or documentation outside the task directory without my explicit approval.

## 5. Skill integration and restrictions

- Follow the Wayfinder methodology while adapting it to the company's existing development workflow.
- Do not run `setup-matt-pocock-skills` or introduce its default repository structure.
- Do not modify the installed skills.
- If a skill requires missing configuration, adapt to the existing task context where possible. If a conflict cannot be resolved, explain it and ask before proceeding.
- Do not create or modify external work items.
- Do not automatically stage, commit, or push changes.
- Do not begin implementation until I explicitly authorize it.

Maintain the active project, work item, task directory, and these constraints throughout the current task, including when additional skills are invoked.

Once the task workspace is established and the work item information has been retrieved and saved, proceed with the Wayfinder workflow.

$wayfinder

Active project: Web
Work item: #67
