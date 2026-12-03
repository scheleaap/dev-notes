# Template for user stories

User stories should be structured as follows. Everything prefixed with `>` is guidance for the author and should not be part of the actual issue.

```
> A concise, one sentence summary of the task, indicating the what and the why, structured as: "As a [persona], I want [goal], so that [reason]."

## Background
> Any relevant information that helps to explain the background of the task and what is needed. If the information is complex, use subheadings to structure it.

## Acceptance Criteria
> A list of bullet points describing the expected outcome, not the steps to implement the outcome (good: "A user for John exists", bad: "Create a user for John"). Focus on criteria from the user's perspective.
> Should cover both expected behavior and key error/edge cases.

### Out of Scope
> Include this section only if needed.
> Sometimes it can be helpful to explicitly specify what is _not_ part of the story to avoid scope creep and misunderstanding.

## Hints
> Include this section only if there is any important relevant information.
> It can include, but is not limited to:
> * Suggested steps for implementation
> * API endpoints that could provide the necessary data
> * ...
```

Instead of mentioning related work items in the description you must use Jira’s work item functionality to actually link them.
