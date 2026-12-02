---
name: context-maintain
description: Reorganize existing project knowledge so it stays coherent. Merge duplicates, resolve or record conflicts, correct outdated content, split overgrown documents, and repair references, keeping meaning, rationale, evidence, and conditions. Use to clean up, deduplicate, or restructure documentation, AGENTS.md, or knowledge directories. Not for building routing tables (use context-map), finding sources for one question (use context-search), recording new decisions or findings (use context-preserve), reviewing sessions (use context-review-sessions), turning procedures into skills (use context-compile), or diagnosing agent mistakes (use context-diagnose).
metadata:
  version: "20261111.1740.0"
---

# Maintain Project Context

## Goal

The knowledge in scope is coherent and easy to use. Its meaning, rationale, evidence, and conditions of use are intact.

## Inputs

- Scope: the documents or directories to maintain.
- Project guidance and existing navigation.

If no scope is given, ask the user.

## Steps

### 1. Scan for suspects

Collect signals without reading whole documents. Adapt these commands to the repository:

```sh
# Last change of each document, oldest first
for f in <documents>; do echo "$(git log -1 --format=%cs -- "$f") $f"; done | sort

# Names a document mentions
grep -noE '`[^`]+`' <document>

# No output from either = missing name
git grep -lF -- '<name>' ':!*.md'; git ls-files | grep -F -- '<name>'

# Commits to files a document names, after the document's last change
git log --format='%h %cs %s' --name-only "$(git log -1 --format=%H -- <document>)"..HEAD -- <named files>

# Documents sharing a heading term
grep -h '^#' <documents>; grep -rli -- '<term>' <documents>

# Links to check
grep -noE '\]\([^)]+' <documents>
```

Resolve link paths from the document's directory. Skip URLs. Match each `#anchor` against the target's headings.

Look for:

- **Broken references:** links, anchors, or paths that do not resolve.
- **Code changed after its documentation:** commits to files a document names, after its last change.
- **Missing names:** commands, files, or options a document names that no longer exist.
- **Shared topics:** documents that share heading terms.
- **Age:** documents unchanged for a long time.

Rank suspects in this order. Use age only to order documents with no other signal. Documents without git history: use links and names only; rank them as unchecked, not clean.

Done when each document in scope has its signals, or none.

### 2. Verify suspects

Read each suspect section and what it should agree with: other documents, code, or decisions. Decide with this table:

| Pattern | Question | Conclusion |
| --- | --- | --- |
| Repeated knowledge | Do the statements set the same rule under the same conditions? | Equivalent statements duplicate one rule. Similar wording alone is not duplication. |
| Different scopes | Do components, environments, or situations explain the difference? | Different conditions can justify separate rules. |
| Conflicting claims | Do the statements disagree under the same conditions? What establishes the intended result? | A conflict. Its resolution may stay uncertain. |
| Outdated content | Has a decision, dependency, or observed behavior changed? | Evidence of change can establish obsolescence. Age alone does not. |
| Fragmented knowledge | Must readers assemble one explanation or procedure from scattered pieces? | A problem when one use needs the assembled context. |
| Overgrown document | Do independent subjects hide what one situation needs? | A problem when they obscure that content or complicate maintenance. |
| Unnecessary instruction | Does a requirement still serve its stated purpose in its scope? | Repetition or a superseded purpose suggests redundancy. That alone does not justify dropping an accepted obligation. Drop it only with a superseding decision; otherwise keep it and record the doubt. |
| Difficult access | Do links, section boundaries, or intermediate documents prevent selective reading? | Broken references or needless detours keep readers from sufficient knowledge. |

Name other problems that affect interpretation, maintenance, or use. A git date is a signal, not proof: confirm staleness against current code or decisions. A disagreement between documentation and code does not show which side is wrong.

If scope has 20 documents or fewer, read it all; the ranking sets the order. If suspects span more than 10 topics, give each topic to a parallel subagent. Ask for problems with file:lines.

Done when each suspect is a confirmed problem with evidence, or dismissed with a reason.

### 3. Choose changes

Choose changes that fix the Step 2 problems:

| Change | Choose when | Preserve |
| --- | --- | --- |
| Keep and clarify | Similar statements differ meaningfully | Scope, conditions, and the reason each variant exists |
| Consolidate | Several locations repeat equivalent knowledge | One maintained source with its rationale and evidence; references from the other locations |
| Connect | Complementary knowledge belongs in separate sources | Links stating the relationship and when the other source is needed |
| Split | Independent subjects need different reading or maintenance | Enough context in each part; links for shared constraints and dependencies |
| Correct or replace | Evidence establishes an error or a superseding decision | The applicable knowledge, support for the correction, and useful decision history |
| Remove | A fragment adds no unique knowledge or is demonstrably obsolete | Still-useful rationale, evidence, and exceptions; a reference to the replacement |
| Leave unresolved | Evidence cannot settle a conflict or justify a change | Competing claims, their sources, and the decision or evidence still needed |

Adapt or combine changes when none preserves the useful knowledge.

Find what references each affected file or anchor: `git grep -n '<file>'`.

Done when each change has a destination, the context to keep, and its known effect on dependent references.

### 4. Apply the changes

Apply each Step 3 change yourself; subagents do not edit. Keep what its Preserve column names. Keep conditions and exceptions beside the content they qualify, or link them with their applicability. Keep rationale, evidence, and their limitations beside the claims they support. Then repair what depends on moved, replaced, or removed content:

- incoming links, section references, and replacement records;
- navigation routes; if routing must be redesigned, use the `context-map` skill;
- tools that read or write the content: keep required formats, or update the tools;
- any other dependency found in Step 3.

Done when changes and affected references are updated, or incomplete work is recorded.

### 5. Check the result

Delegate the check to a subagent with fresh context. Give it the entry documents, the changed documents, and one realistic need per change. Ask for its answer and the file:lines it read. Compare its result yourself with what each need requires. Check Coverage against `git diff` yourself. Run affected tools yourself. Compare with this table:

| Check | Expected result | Correction |
| --- | --- | --- |
| Coverage | Useful statements, rationale, evidence, and exceptions remain reachable | Restore the content or its reference |
| Meaning and authority | Scope holds; decisions, observations, and proposals stay distinct | Fix altered obligations, unsupported certainty, or lost conditions |
| Coherence | Equivalent rules have one maintained source; meaningful variants stay distinct | Remove leftover duplicates or restore lost differences |
| Problem resolution | Each Step 2 problem is resolved or recorded with its reason | Address it or record why it remains |
| Access | Affected links and routes reach sufficient content without unnecessary reading | Fix destinations, missing context, or detours |
| Dependent tools | Affected readers and writers work with the revised content | Fix the change or record the needed migration |

Correct problems and repeat the affected checks.

Done when each check passes or its gap is recorded.

## Report

Return:

- changes made, with paths;
- unresolved problems, with competing claims and the decision or evidence needed;
- incomplete work and failed checks, with the reason;
- suspects dismissed after verification, with the reason;
- review limits, such as sources not opened or claims not verified.
