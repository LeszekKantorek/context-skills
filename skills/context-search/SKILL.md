---
name: context-search
description: Locate project sources for a question and return verified path and line references with the gaps. Use before reasoning or planning when you need to know where information is recorded. Not for answering the question itself, building knowledge maps (context-map), recording new knowledge (context-preserve), or reviewing sessions (context-review-sessions).
metadata:
  version: "20261202.2240.0"
---

# Retrieve Project Sources

## Goal

The requester receives verified source locations, each with a short description, plus what was not found, could not be opened, or lies outside the scope.

## Inputs

- **Question:** the subject, decision, or problem. Include known names, identifiers, paths, and constraints such as dates or versions.
- **Scope:** the directories or sources to search. If none is given, search the project root and report the assumption.

Example question:

> Where can I find the reasons for changing the phase two delivery date and confirmation of its approval?
> Locate the decision record and the revised schedule associated with REV-03.

## Execution

1. As the lead agent, collect the inputs above.
2. Spawn a subagent. Give it this skill's path, the instruction to follow [Search](#search), and the inputs.
   If you cannot spawn a subagent, stop and report that `context-search` requires one.
3. As the subagent, run the search within the scope. Return the [report](#3-report) to the lead agent.

## Search

### 1. Derive search terms

Answer these questions:

| Question | Yields | Example |
| --- | --- | --- |
| What is it about? | Subject terms as starting points | `delivery date`, not the whole project name |
| What must be learned about the subject? | Properties, actions, relationships, reasons | Why a date changed: `date change`, `reason`, `decision` |
| What limits its scope? | Conditions, dates, versions | `approved`, `phase two` |
| Which exact references does it give? | Names, identifiers, quotations, paths to search literally | `REV-03` |
| How else is it worded? | Synonyms with the same meaning | `changed date` for `date change` |
| What would a matching source establish? | The kind of source to look for | A decision record explains a chosen date. A completion record shows whether it was met. |

Add questions for other details that affect source selection. Search exact references first. Use descriptive terms for material the question does not name.

### 2. Grep and follow leads

Start from project maps, indexes, and headings. Grep with the terms. Choose the next action from the findings:

| Finding | Action | Example |
| --- | --- | --- |
| Matches fit the subject but not the scope | Add a scope term from the question | Add `phase two` to separate it from other phases |
| No matches | Try alternative wording. Then reach related sources through maps and references. | Search `changed date`, then inspect the decisions index |
| A source cites another source or name on the subject | Follow it or search the name | A schedule cites decision `D-17` for the changed date |
| A section answers part of the question | Keep it. Search for the missing part. | A decision explains the change but not its approval |
| A match has neither requested information nor a lead | Drop it | An agenda lists the date without discussing the change |
| A source cannot be opened | Record its location and the problem. Continue. | An index points to an unavailable decision record |

If a lead points outside the scope, do not open it. Report it as `Outside scope: <path or reference>`.

For findings outside the table, let the remaining gaps choose the next search.

Stop when the sources cover the question or no term or reference gives a new lead.

### 3. Report

Open each reported source. Confirm its project-relative path and exact line range. Return a message in this form (fictional example):

```text
- decisions/delivery-date.md:12-19 — Reasons for changing the phase two delivery date.
- plans/schedule.md:30-38 — Revised dates and the reference to decision D-17.
Not found: confirmation that the revised date was approved.
Unavailable: records/meeting-notes.md — access denied.
Outside scope: archive/2025/schedule-v1.md — cited by plans/schedule.md.
```

Omit `Not found`, `Unavailable`, and `Outside scope` lines that would be empty.

If the scope was assumed, add a line: `Scope: project root (assumed).`
