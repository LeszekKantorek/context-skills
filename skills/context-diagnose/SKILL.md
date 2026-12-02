---
name: context-diagnose
description: Diagnose why an agent's behavior fell short, apply a targeted correction to the project context, and check its effect on a task. Use when an agent erred, a user had to correct it, or a result was flagged wrong, and the cause must be found and fixed. Not for recording a correction as knowledge (use context-preserve), reviewing sessions for findings (use context-review-sessions), reorganizing knowledge without a behavior failure (use context-maintain), rewriting a skill without a behavior failure (use a skill-authoring skill), or debugging product code.
metadata:
  version: "20261202.2240.0"
---

# Diagnose Agent Behavior

## Goal

The cause of an agent's shortfall is identified with evidence, a targeted correction is applied, and its effect is checked on a task, with limits stated.

## Inputs

- The behavior in question: a mistake, a user correction, or a flagged result.
- The user's request and corrections, applicable project decisions, and work results.
- Project documents, routes, skills, and records of their use.

If the expected behavior cannot be determined from these, ask the user. Missing execution records do not block the diagnosis; record them as evidence limits.

## Steps

### 1. Establish the gap

Answer these questions:

| Question | Example |
| --- | --- |
| What was expected, and which source establishes it? | Project guidance requires a visual overlap check after layout changes. |
| What did the agent do or omit, with what result? | The agent changed the layout and reported only unit test results. |
| Where did the behavior diverge, and with what consequence? | The result lacks evidence about visual overlap. |
| What does the evidence support, and what is missing? | The report omits a visual check; execution records are unavailable. |

Add questions while the difference stays unclear.

Done when the expected behavior, the gap, and its evidence or uncertainty are clear.

### 2. Trace the context at the point of failure

Reconstruct what could have influenced the behavior. Answer these questions:

| Question | Example |
| --- | --- |
| Did the needed knowledge exist at the time? | The visual validation procedure existed before the task began. |
| Which conditions, links, or entry points could lead the agent to it? | A layout route linked to the procedure only for resizing changes. |
| What shows that it was read or applied, and where do records end? | A tool result contains the procedure, but the plan omits its check. |
| What related, competing, or conflicting guidance affected the decision? | Another document calls unit tests sufficient for all interface changes. |

Examine other relationships when the table does not explain the context.

Done when the context, its access paths, and evidence of its use are identified. State which history is unavailable.

### 3. Determine the cause

Explain the gap from Step 1 with the context from Step 2. For each plausible cause, record what supports it, what contradicts it, and what would distinguish it.

| Possible cause | Examine | Correction |
| --- | --- | --- |
| Missing or incorrect knowledge | Did the agent have the information a correct decision needed? | Add or correct the information where the agent looks for it. |
| Ineffective routing | Did the situation lead the agent to the needed source? | Correct the selection condition or link. |
| Unclear instructions | Could the agent identify the applicable condition and required action? | Clarify that condition or action. |
| Excessive or conflicting instructions | Did unnecessary requirements or contradictions interfere with the decision? | Remove, narrow, or reconcile the guidance. |
| Failure to apply available guidance | Do records show the agent read the guidance but omitted or misapplied it? | Find how it was misapplied, then correct that cause. Change the content only if it caused the misapplication. |
| Execution or tool limitations | Did the problem occur despite a correct decision and sufficient context? | Address the constraint, or name the external change needed. |

Investigate another cause when none of these explains the gap. Keep competing explanations the evidence cannot distinguish.

Done when one cause is supported, or each remaining explanation has a check that would distinguish it.

### 4. Apply a targeted correction

```text
Diagnosis from Step 3
    ├── Cause supported ──────────────→ Apply its correction → Step 5
    ├── Causes compete ───────────────→ Run the distinguishing check → Step 3
    └── Check or correction blocked ──→ Name what is needed to proceed → Report
```

Take corrections from the Step 3 table. Adapt or combine them when none fits. State the result each correction should produce. Return to Step 3 whenever new evidence changes the diagnosis.

### 5. Check the effect

Run two tasks:

- a comparable task that exposes the original failure;
- a related case that could reveal unwanted effects.

Run each in a fresh context, such as a subagent, that does not contain the diagnosis. Give the runner only the task. Compare its result yourself with the expected behavior and the original failure. Where the comparison is unclear, also run the task on the uncorrected context. Note run differences that could affect the result. If no task can be run, report the correction as unchecked.

| Check | Establish | Follow-up |
| --- | --- | --- |
| Original failure | Whether the expected behavior now occurs | Return to Step 3 if the gap remains. |
| Applicability | Whether the correction works under the intended conditions | Adjust the correction or its scope. |
| Side effects | Whether it causes unnecessary reading, actions, or new errors | Adjust the correction to remove the side effect. |

Add a check when another consequence could matter. Repeat affected checks after each further correction.

Done when each check has a result. State what was not tested and which explanations remain open.

## Report

Return:

- the gap, with its evidence and limits;
- the cause, or competing explanations with their distinguishing checks;
- corrections applied, with paths;
- check results: observed effect, side effects, and what remains untested;
- what blocks progress, if anything.
