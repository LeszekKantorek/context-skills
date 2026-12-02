---
name: context-preserve
description: Record project decisions and findings from a session or supplied sources in project documents, with scope, rationale, evidence, and status. Use when asked to preserve, record, or document what work established, or when context-review-sessions passes grouped episodes. Not for finding or reconstructing sessions (context-review-sessions), reorganizing existing knowledge (context-maintain), building routing tables (context-map), locating sources (context-search), turning procedures into skills (context-compile), or diagnosing agent mistakes (context-diagnose).
metadata:
  version: "20261202.2240.0"
---

# Preserve Project Context

## Goal

Future readers can use what the work established without reconstructing the original conversation. The record keeps its meaning, scope, rationale, evidence, and status.

## Inputs

- **Material:** the current session, supplied sources, or grouped episodes with source references.
- **Scope:** the topics to preserve and the documents you may edit.
- **Locations:** project documents that hold related knowledge, from project instructions or the user.
- **Mode:** record, or analysis only (propose without editing). Default: record.

If no material is available, ask the user. If no topic scope is given, cover all the material. If no editable documents are given, edit documents in known project locations.

## Steps

### 1. Select the knowledge to preserve

Measure supplied material before reading. If it exceeds 100 KB or 10 sources, split it by session or document. Give each part, the scope, and the questions below to a parallel subagent. Ask for each item's sources. Merge their items; reconcile duplicates and changes across parts.

Otherwise, read all material within the scope. Answer these questions:

| Question | Look for | Example |
| --- | --- | --- |
| What understanding or decision emerged or changed? | Goals, explanations, decisions, requirements, corrections | The user clarified which component owns retries. |
| What did the work teach? | Findings, effective procedures, failures, and their conditions | Repeated diagnosis revealed a useful sequence of checks. |
| What supports it, and where does it apply? | Rationale, sources, scope, evidence | A decision defines intended behavior. A test shows observed behavior. |
| What remains unresolved? | Proposals, uncertainty, conflicting claims | The cause remains uncertain despite a successful recovery. |
| When could it help again? | Future situations where it affects work | A similar failure can reuse the diagnostic sequence. |

Ask further questions when useful knowledge falls outside the table.

Done when you know what to preserve, what each item establishes, what limits it, and a future situation for it.

If nothing merits preservation, go to [Report](#report).

### 2. Trace the relationships readers need

For each selected item, read directly related sources. Answer the questions the sources support:

| Aspect | Questions | Example |
| --- | --- | --- |
| Intent | Which goal or need explains it? Which priorities or exclusions follow from that goal? | Explicit unavailable states help users distinguish missing data from zero. |
| Behavior | Which expected behavior does it define or constrain? Under which conditions does that change? | A missing reading must remain visibly unavailable. |
| Architecture | Which responsibility or dependency does it affect? What depends on it? | The provider reports availability. The browser presents it. |
| Contracts | Which boundary guarantees does it depend on or establish? Which assumptions must callers and providers share? | An absent value must not become zero during transport. |
| Implementation | Which code or configuration realizes or contradicts it? Which details explain the observed result? | The decoder retains absent values instead of supplying defaults. |
| Evidence | Which observations support or challenge it? What remains untested or uncertain? | A controlled test showed an unavailable reading. Mobile readability remains untested. |

Ask further questions when a needed relationship falls outside the table. Record gaps and disagreements, including differences between intended and observed behavior.

Done when each item has its needed relationships, each with support or a recorded gap.

### 3. Write the record

Read directly related content in known project locations. Then decide:

| Decision | Action |
| --- | --- |
| Location | Update existing content that covers the knowledge. Create a focused entry when no location fits. |
| Grouping | Keep statements readers must understand together in one place. Link related knowledge kept elsewhere. |
| Form | Use prose, tables, diagrams, or ordered steps to fit the content. |
| Context | Place purpose, rationale, scope, conditions, and exceptions beside the statements. Link further context. |
| Status | Keep source links and evidence limits. Keep decisions, observations, proposals, and unresolved matters distinguishable. |

If a choice would lose meaning, adapt the form or location instead.

In analysis mode, do not edit. Run Step 4 on the proposed changes, then go to [Report](#report).

Otherwise, edit only where existing content does not already preserve the knowledge and its relationships. If the fitting location is outside the editable documents, do not edit it. Report the proposed change.

Done when the record holds the selected knowledge, its relationships, and the context for future use.

### 4. Check the record

Compare the record with the results of Steps 1 and 2. Read it as a reader in a future situation from Step 1.

| Check | Problem signal | Correction |
| --- | --- | --- |
| Coverage | Selected knowledge is missing, or existing sources holding it are unreachable | Restore the content or links |
| Meaning | The record says more or other than the sources | Correct the claim |
| Status | Decisions, observations, and proposals are indistinguishable | Restore the distinction |
| Context | Rationale, scope, exceptions, or connections are missing | Restore them |
| Evidence | A claim lacks its support or limits, or an unresolved matter reads as settled | Restore evidence, limits, or the disagreement |
| Future use | The reader cannot act in the future situation | Clarify wording, organization, or links |

Add a check when another problem could change interpretation or use. Correct problems and repeat the affected checks.

Done when all checks pass or remaining problems are listed for the report.

## Report

Return:

- records created or changed, with paths and sections; in analysis mode, each item's sources, proposed location, and change;
- proposed changes to locations outside the editable documents;
- if nothing merited preservation, the reviewed scope and that result;
- selected knowledge not recorded, with the reason;
- unresolved matters and evidence gaps kept in the record;
- problems from Step 4 left uncorrected, with the reason;
- how the material was split, if it was.
