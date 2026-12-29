# skills

$wayfinder

**Active project:** Web  
**Work item:** #67

## 1. Repository and project context

- Inspect the repository structure and identify the active project.
- Read and respect all applicable `AGENTS.md` files, existing agent configurations, development standards, and documentation.
- Develop a comprehensive understanding of the repository's architecture, business logic, dependencies, coding conventions, and existing implementation.
- Do not limit repository exploration to the active project or task directory. Analyze other projects, APIs, frontend applications, shared libraries, tests, and configurations as necessary.
- Identify cross-project dependencies and changes required to satisfy the work item.
- Treat the active project as the primary focus, not a restriction on engineering scope.
- Avoid unrelated changes or refactoring.

## 2. Task workspace

- Identify the existing task directory conventions within the active project.
- Locate the directory corresponding to the specified work item.
- If the task directory does not exist, propose the appropriate location and ask for my approval before creating it.
- Read all existing documents within the task directory.
- Reuse existing files and avoid duplicate task directories or documents.

## 3. Work item retrieval

- Identify the work item tracker associated with the repository.
- Retrieve the specified work item directly from the tracker, regardless of whether it is a task, user story, bug, or feature.
- Retrieve its title, type, description, requirements, acceptance criteria, relevant comments, attachments, and related work items.
- Save the retrieved information in `WORK-ITEM.md` inside the task directory, including the original source URL and retrieval date.
- If an equivalent document already exists, update it instead of creating a duplicate.
- Preserve the original work item information and distinguish it from inferred requirements or engineering recommendations.
- Do not ask me to manually provide information that you can retrieve yourself.
- If access is unavailable or information is incomplete, explain the limitation and ask how to proceed.

## 4. Git branch and commit strategy

- Inspect the repository's Git status, current branch, existing branches, branching conventions, and commit history.
- Identify the appropriate base branch according to the team's established workflow.
- Based on the retrieved work item and existing naming conventions, determine an appropriate task-specific branch name.
- If the correct base branch or naming convention is unclear, ask me before proceeding.
- Create and switch to the local task branch, or reuse the appropriate existing branch if one already exists.
- Preserve existing uncommitted changes. Do not discard, overwrite, or stash changes without my approval.
- Perform all subsequent task implementation and commits on the designated task branch.
- Let the requirements, implementation complexity, and invoked skills determine how the work should be divided into logical, cohesive, independently verifiable implementation slices and commits.
- Follow the repository's existing commit message conventions.
- Do not impose an arbitrary number of commits.
- Do not automatically stage, commit, push, merge, or create pull requests without my explicit authorization.

## 5. Documentation and artifact boundaries

- Treat the identified task directory as the exclusive destination for all newly generated task-related documentation and planning artifacts, including requirements, specifications, implementation plans, architectural decisions, glossaries, diagrams, tickets, research notes, and review reports.
- Reuse and update existing task documents whenever appropriate.
- Create files and subdirectories only when meaningful content exists.
- Do not create empty files, placeholders, or redundant documentation.
- Do not create or modify repository-level or project-level agent instructions, configurations, or documentation outside the task directory without my explicit approval.
- The task directory restricts the destination of generated documentation and planning artifacts, not the scope of repository analysis or authorized implementation.
- When implementation is authorized, make necessary source code and test changes in their appropriate locations, including other projects when required.

## 6. Skill integration and workflow

- Follow the invoked skill's native methodology, instructions, and workflow, including any supporting skills, tools, and processes it determines are necessary.
- Preserve the skill's natural workflow without imposing additional steps, sequencing, or unnecessary restrictions.
- Carry forward the established task context, Git branch, documentation boundaries, and authorization requirements throughout the workflow, including any subsequently invoked skills.
- Do not run `setup-matt-pocock-skills` or introduce its default repository structure.
- Do not modify the installed skills.
- If a skill requires missing configuration, adapt to the existing task context where possible. If a conflict cannot be resolved, explain it and ask before proceeding.
- Do not create or modify external work items.
- Do not begin implementation until I explicitly authorize it.

## 7. Persistent task state and session continuity

- Maintain a persistent `TASK-STATE.md` file inside the task directory. If an equivalent document already exists, reuse it instead of creating a duplicate.
- Record and maintain:
  - Active project, work item, task directory, and Git branch.
  - Established task-specific constraints and authorization requirements.
  - Current task status and workflow stage.
  - Skills invoked and their progress.
  - Confirmed requirements and decisions.
  - Completed, in-progress, and pending work.
  - Generated artifacts, their locations, and their purpose.
  - Implementation slices, tickets, and dependencies, where applicable.
  - Implementation progress, Git status, and commits.
  - Verification and test results.
  - Outstanding questions, assumptions, and blockers.
  - Recommended next action or workflow.
- Update the task state at meaningful milestones and whenever I request to pause, checkpoint, or hand off the task.
- Keep the task state concise and reference existing artifacts rather than duplicating their contents.
- Allow invoked skills to generate and maintain their own artifacts according to their native workflows, within the established documentation boundaries.
- Ensure that another agent or a new session can reconstruct the task context without relying on the current conversation history.
- Support both continuation of an interrupted workflow and transition to a different engineering workflow.
- When resuming an existing task, reconcile recorded progress with the actual repository state before continuing.
- Do not unnecessarily repeat completed activities or reopen confirmed decisions unless new information warrants it.

Once the task workspace is established, the work item information has been retrieved and saved, the local task branch is ready, and the persistent task state is initialized, proceed with the invoked skill's native workflow.
