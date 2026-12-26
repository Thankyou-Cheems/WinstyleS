# Local Markdown tasks

Start at the [task index](../../.scratch/README.md). Work in the current repository. When asked to publish a ticket, write a Markdown file here. Do not create a remote issue or require a task database.

- Store an agreed spec in `.scratch/<topic>/spec.md` when the work needs one. Use one `.scratch/<topic>/issues/NN-slug.md` per task, starting at 01. Add its link to the topic index. Never renumber older tasks.
- Use a short title, an outcome, relevant evidence, and a way to verify completion. For incoming work record `Category` and one [triage role](triage-labels.md) in `Status`. Keep `Execution` separate (`open`, `in-progress`, `deferred`, `completed`). Confirm the current state before resuming inherited work.
- List hard dependencies in `Blocked by` as comma-separated numbers in the same topic or as repository-relative paths across topics. Parent links describe scope only. Before starting, read each blocker and its actual result.
- Keep replies in `## Comments`. When finishing, record the outcome, checks and any remaining limits. Link follow-ups from the original task.
- If Wayfinder is needed, keep the decision map in `.scratch/<topic>/map.md`. Use `Type` to distinguish research, prototype, grilling and task. Keep each answer and evidence in its own ticket. A resolved decision does not authorize implementation.

Migration kept original IDs, state, dates, scope and relationships. Use the original IDs for old references. Previous tool commands inside dated source material are historical evidence.
