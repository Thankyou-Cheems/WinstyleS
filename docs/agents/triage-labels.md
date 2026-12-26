# Triage labels

Use one triage role at a time for an incoming report. Write it in the ticket header as `Status: needs-triage`, replacing the value when the decision changes.

| Role | When to use it |
| --- | --- |
| `needs-triage` | The maintainer still needs to assess the report. |
| `needs-info` | Evidence or scope is missing. Record the question. |
| `ready-for-agent` | The task has enough context, acceptance criteria and a clear scope. |
| `ready-for-human` | A person must decide or perform the next step. |
| `wontfix` | The maintainer has declined the change. Keep the reason. |

Classify bugs as `bug` and improvements as `enhancement`. Track execution and blockers separately. A triage role never grants permission to publish, release or change systems.
