# Scrum Workflow

## Team structure

- Product Owner (`role:po`): orders the backlog, clarifies value and acceptance criteria, and represents stakeholder priorities.
- Scrum Master (`role:sm`): facilitates Scrum events, protects the process, tracks blockers, and drives impediments out of the team's way.
- Developers (`role:dev-1` through `role:dev-4`): implement stories, add unit/component tests, review code, and keep increments potentially shippable.
- QA Engineers (`role:qa-1` through `role:qa-3`): review testability during refinement, own acceptance verification, exploratory and edge-case testing, and PR verification evidence.

## Sprint cadence

- Developers use the shared WSL2 Debian Testing environment and open the repository from its WSL directory with `code .`; Windows Chrome is used only as the remote browser for DevTools MCP.
- Sprint length: two weeks.
- Sprint Planning: select stories from the top of the ordered Product Backlog and agree the Sprint Goal.
- Daily Scrum: async updates in Jira once per workday with completed work, plan for the day, and blockers.
- Sprint Review: demonstrate the integrated increment and record stakeholder/simulated feedback as backlog updates.
- Sprint Retrospective: record what worked, what to improve, and one or two owned actions for the next sprint.
- Sprint 2 includes an explicit Agile Pivot based on Sprint 1 feedback.

## Shift-left quality

- QA reviews acceptance criteria during backlog refinement.
- Developers and QA pair on test cases before implementation.
- Developers run focused unit/component tests and peer review code.
- QA performs exploratory and edge-case testing and verifies each PR's acceptance evidence.
- No story is complete because code exists alone; verification and documentation must be complete.

## Definition of Done

A Jira issue is Done only when:

- Scope matches the story and acceptance criteria.
- Required technical and QA subtasks are complete.
- Unit/component/integration checks applicable to the change have been run.
- Acceptance and exploratory evidence are linked or summarized.
- A PR is merged with the required review.
- Related documentation and Jira status are updated.
- No blocker or critical defect remains unresolved.
