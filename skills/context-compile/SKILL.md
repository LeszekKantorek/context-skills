---
name: context-compile
description: Turn established project procedures, such as runbooks, checklists, and documented workflows, into skills that agents select and execute, with one maintained source per procedure. Use when a documented procedure should become a skill, or a compiled skill must follow its changed source. Not for recording decisions, findings, or session-only procedures (use context-preserve first), reorganizing knowledge (use context-maintain), building routing maps (use context-map), or diagnosing agent mistakes (use context-diagnose).
metadata:
  version: "20261202.2240.0"
---

# Compile Project Procedures

## Goal

Agents select the procedure as a skill from their task and reach its result. The procedure keeps its meaning and has one editing location.

## Inputs

- The procedure: supplied documents or a named location.
- Related project decisions and requirements.
- Existing skills and project conventions for skill location and format.

If no procedure source is identified, ask the user. Treat proposals and unresolved parts as gaps, not instructions. If the sources hold no established procedure, stop and report it. If the procedure exists only in a session, preserve it first with context-preserve.

For a generated skill whose source changed, keep its Step 2 arrangement. Run Step 1 on the changes, then regenerate in Step 4 and check in Step 5.

If several procedures are requested, give each to a parallel subagent with this skill; it runs Steps 1–3. Compare their boundaries, resolve overlaps, then run Steps 4–5 yourself.

## Steps

### 1. Understand the procedure

Answer these questions from the procedure and its related decisions and requirements:

| Question | Example |
| --- | --- |
| What result does it produce? | A release procedure produces a verified package ready for distribution. |
| When does it apply, what must hold first, and what is excluded? | Packaging applies to a selected release version, not every development build. |
| Which actions, choices, dependencies, and completion criteria guide it? | The target platform determines packaging steps and required checks. |
| Which rationale, sources, exceptions, and open matters support or limit it? | A compatibility decision explains why one target needs a separate package. |

Add your own questions while it stays unclear how the procedure reaches its result. Ask the user only about gaps the sources cannot answer.

Done when the procedure, its scope, and its needed context are clear, or the gaps are recorded.

### 2. Set the skill boundary and source ownership

Decide with Step 1 results, existing skills, and project conventions:

| Decision | Question | Result |
| --- | --- | --- |
| Skill boundary | Do the actions serve one outcome and share selection conditions? | A scope agents recognize from their tasks |
| Existing skill | Does the procedure extend an existing skill or need a new one? | The skill to update or create, and its relation to related skills |
| Procedure ownership | Does the skill own the procedure, or is it generated from a maintained document? | One editing location and the role of each resulting file |
| Supporting knowledge | What must accompany the instructions, and what can stay in linked sources? | Content needed during execution, and conditions for reading more |

Choose another arrangement if it preserves the procedure better. For a generated skill, decide how to regenerate it and how to detect drift from its source.

Done when the boundary, content locations, and source ownership are decided.

### 3. Write the skill instructions

Express the Step 1 actions and decisions within the Step 2 arrangement:

| Source contribution | Skill expression |
| --- | --- |
| Situations and conditions | Name and description that support selection |
| Intended result | Goal stating the outcome |
| Actions and dependencies | Steps whose results feed later steps |
| Conditional choices | Decision criteria, questions, or tables |
| Supporting knowledge | Context beside the instruction, or a link with a reading condition |
| Completion criteria | Checks of the result, and actions for unresolved gaps |

Use another form if a listed one loses content needed for execution.

Write short commands: one action per sentence, under 15 words where possible. Delete words that do not change what the agent does. Choose each form by the content: steps as a numbered list, choices as a table, branches as a decision tree. Keep exact commands, names, values, and required phrasing, even if longer.

Done when the skill text, or for a generated skill the source text, expresses the procedure with its needed context and explicit gaps.

### 4. Integrate the skill with its sources

Place the skill at the Step 2 location. Apply each arrangement that holds:

| Arrangement | Action |
| --- | --- |
| Skill owns the procedure | Move the instructions into the skill. Replace the previous procedure with a reference to the skill. |
| Source document owns the procedure | Put the Step 3 instructions into the source document. Generate the skill from it. Add a check that regenerates the skill and fails when it differs from the committed skill. |
| Supporting documents remain separate | Keep their rationale and knowledge. Link them from the skill where needed. |
| Existing routes reference the procedure | Update links and entry points to reach the skill or its supporting knowledge. |

Update other affected relationships the table does not cover.

Done when the skill is reachable, the procedure has one editing location, and related sources keep their needed context.

### 5. Check the skill

1. Compare the skill with the Step 1 procedure and the Step 2 arrangement.
2. Write matching and nonmatching tasks. Confirm the description selects only the matching ones.
3. Run one representative matching task. Choose one without irreversible effects, or use a dry run or a scratch copy. If subagents are available, give a fresh one only the skill and the task inputs. If no safe task exists or no subagent is available, record execution as untested.
4. Assess the results:

| Check | Establish | Correction |
| --- | --- | --- |
| Meaning | Actions, conditions, exceptions, and completion criteria are intact | Restore missing content or correct changed meaning |
| Selection | Name and description match intended tasks and exclude unrelated work | Clarify the description or adjust the boundary |
| Execution | The task reaches its result without reconstructing missing instructions | Restore actions, decisions, or context from the procedure |
| Source consistency | One editing location; generated output can be checked against its source | Remove independent copies or repair generation and freshness checks |
| References | Required knowledge is reachable through valid links | Repair paths, anchors, or missing relationships |

Add a check when another consequence affects selection, execution, or maintenance. Correct problems and repeat the affected checks.

Done when each problem is corrected or recorded with the reason it remains.

## Report

Return:

- the skill path, and whether it was created or updated;
- the editing location of the procedure, and the freshness check for a generated skill;
- references and entry points changed;
- check results, each marked as observed in execution or found by inspection;
- what remains untested, and unresolved gaps.
