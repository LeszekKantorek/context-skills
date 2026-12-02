---
name: context-map
description: Create or improve project knowledge maps, tables that route agents from recognizable situations to the documents or sections they need. Use for routing tables in AGENTS.md, index pages, and task-to-source maps. Not for reorganizing or deduplicating the knowledge itself (use context-maintain), for finding sources for one question (use context-search), or for recording new decisions and findings (use context-preserve).
metadata:
  version: "20261111.1740.0"
---

# Map Project Context

## Goal

Agents pick the documents or sections their situation needs from map tables, without reading unrelated content.

## Inputs

- Sources to map: supplied documents, or a collection within the requested scope.
- Existing maps and project guidance.
- Map locations, if the user names them.

If neither sources nor scope are given, ask the user.

## Steps

### 1. Establish what each source contributes

In a collection, select content through headings and existing navigation. Answer these questions per source or section:

| Question | Example |
| --- | --- |
| What does it help an agent understand or do? | A build guide explains how to compile a target. |
| What does it establish: explanation, requirement, decision, recommendation, or procedure? | An architecture decision assigns component responsibilities. An article only recommends an approach. |
| What request or uncertainty would send an agent to it? | Deciding whether reported behavior is a defect. |
| What must the agent know before using it? | The target platform selects the build instructions. |
| What authority, evidence, assumptions, scope, and exceptions limit it? | A decision governs one subsystem. A study measures one workload. |
| How does it relate to other sources: complement, dependency, overlap, or conflict? | A use case defines behavior. A component contract constrains its implementation. |
| What can the agent decide or do after reading it? | Select the applicable checks. Explain expected behavior in an issue response. |

Ask further questions while a contribution stays unclear. Keep source claims, your interpretation, and accepted project decisions apart.

Delegate when the collection is too large for one context and splits into independent areas. Give each area to a parallel subagent. Give each one its sources, the questions, and the paragraph above. Ask it to record gaps. Combine their answers. Establish the relationships between areas yourself.

Done when contributions, limits, and relationships are clear, or the gaps are recorded.

### 2. Connect contributions to situations

Derive situations from actual requests, recurring work, and supported uses of the sources. Map useful applications; do not catalog every source.

Group related situations into knowledge areas. Give each area an entry condition.

Classify each fragment that serves a situation by role. One fragment can play several roles.

| Role | The content | Route to it when |
| --- | --- | --- |
| Task | Supports a concrete request or recurring work | The request seeks that outcome |
| Explanation | Explains concepts, mechanisms, or relationships | The agent lacks that understanding |
| Requirement or constraint | Defines required behavior, boundaries, or obligations | The work is affected by that condition |
| Decision | Records a choice with its scope and rationale | A choice is affected by it; link the rationale and limits |
| Procedure | Gives actions, prerequisites, and an expected result | The requested work matches the procedure |
| Evidence | Supplies observations, measurements, or test results | The agent must assess a claim or compare options |
| Open question | Records missing knowledge or conflicting positions | A route is affected by it; show it on that route |

Name another role if none preserves the meaning. When several sources serve one situation, keep their scope differences and unresolved disagreements.

Done when each situation has sources with use conditions, or a recorded source gap.

### 3. Choose navigation

Compare existing navigation with what agents know at the start and what they must find. Choose a method per situation. Combine or adapt methods if none serves the need.

| Method | Choose when | Structure |
| --- | --- | --- |
| Orientation | The agent can describe its need but not where the knowledge lives | Areas described by the needs they serve, leading to sources or local maps |
| Narrowing | An area holds more than the request needs | Choices by user outcome, component, target, or environment |
| Direct route | A recurring need has an established source | A link to the section, procedure, or skill |
| Conditional route | Different circumstances need different sources | Alternative destinations with explicit conditions |
| Cross-area connection | A request needs knowledge from several areas | A link to the other area with the condition that makes it relevant |

Reuse existing maps. Create a separate map only when selection criteria or detail level differ. Update maps inside the requested scope. Propose changes for maps outside it.

Done when methods, map boundaries, and map locations are decided.

### 4. Write the tables

Write tables of two or more columns at the chosen locations. Build each table with the structure of its Step 3 method. Pick the columns:

| Column | Include when | Content |
| --- | --- | --- |
| Situation / Task | Rows start from what the agent needs | A recognizable request, outcome, or situation |
| Use when | Rows start from documents, or a situation needs a precise condition | A concrete need, scope, or circumstance |
| Document / Section | One destination suffices | A link, with a section anchor when useful |
| Read first | The situation has a knowledge prerequisite | Links that establish required context or constraints |
| Additional reading | Only some cases need more | A condition paired with a link |
| Narrow by | The destination covers several possibilities | The criterion, such as component, user outcome, target, or environment |

Add or adapt columns when selection information does not fit. Keep useful existing column names.

- Put each selection condition beside its link. Put general reading guidance beside the table.
- Write link paths relative to the map file.
- Keep knowledge and procedure steps in the linked documents.
- Keep the source's authority: advice stays advice, uncertainty stays uncertain.

Example tables, with paths relative to a root `AGENTS.md`. They illustrate column combinations; other structures are fine.

```markdown
| Use when | Document / Section |
| --- | --- |
| Change or diagnose the age of displayed data. | [Freshness limits](.context/cache-freshness.md) |
| Compare cache lifetimes within accepted freshness limits. | [Cache lifetime study](docs/cache-study.md) |
| Investigate delayed responses. | [Response diagnosis](docs/diagnosis.md#response-delays) |
```

```markdown
| Task | Read first | Additional reading |
| --- | --- | --- |
| Choose a cache lifetime | [Freshness limits](.context/cache-freshness.md) | Read the [cache study](docs/cache-study.md) when comparing lifetimes within those limits. |
| Select checks for a change | [Validation scope](docs/testing.md#validation-by-change-scope) | Read [evidence reuse](docs/testing.md#evidence-reuse) when considering previous results. |
```

```markdown
| Situation | Document / Section | Narrow by |
| --- | --- | --- |
| Determine expected product behavior | [Use cases](.context/product/index.md) | User outcome and affected scenario |
| Assess component responsibilities or dependencies | [Architecture](.context/architecture/index.md) | Affected boundary or design decision |
| Compile or run the project locally | [Build guide](docs/build.md) | Target and environment |
| Prepare an issue response | [Response guidance](.context/collaboration/issue-responses.md) | Response purpose and available evidence |
```

Done when each mapped situation has a destination with its selection condition, or a recorded source gap.

### 5. Check the tables

Delegate the check to a subagent with fresh context. Give it the tables, the check table below, and one realistic request per situation from Step 2. Ask it to pick rows for each request, open the linked sources, and report problems. Correct the problems it reports. Send the changed rows back to it.

| Check | Problem signal | Correction |
| --- | --- | --- |
| Coverage | A need from Step 2 has no row, omission reason, or recorded gap | Add a supported row, or record the reason or gap |
| Recognizable situation | Choosing a row requires knowing the destination first | Describe the row by the need it serves |
| Relevant destination | The link shares a topic but lacks the needed knowledge | Link a more relevant document or section |
| Sufficient knowledge | A required constraint, explanation, or procedure is missing | Add the source with its use condition |
| Selective reading | Rows send every request to broad documents or unconditional extra reading | Narrow the link or state when extra reading matters |
| Clear conditions | A row also matches situations where its guidance does not apply | State its scope, conditions, or exceptions |
| Useful navigation | An intermediate map repeats, loops, or offers no choice | Remove the detour; link the source directly |
| Preserved meaning | Advice reads as mandatory, or uncertain knowledge reads as settled | Restore the source's qualifications |
| Valid link | The path or anchor is missing or wrong | Fix the link or record the gap |

Add a check when a problem falls outside these.

Done when each problem is corrected or recorded with the reason it remains.

## Report

Return:

- maps created or changed, with paths;
- proposed changes to maps outside the scope;
- needs left unmapped, with the omission reason or source gap;
- unresolved conflicts and uncertainties shown on routes;
- problems from Step 5 left uncorrected, with the reason.
