---
name: verified-technical-execution
description: Produce technically correct, secure, minimal and verifiable solutions for code, queries, automations, configurations and integrations. Use this skill whenever the user asks Claude to write, modify, debug, review or deploy code, SQL, scripts, workflows, API calls, configs or data changes, or asks for step-by-step technical instructions. Use it even for small snippets when correctness depends on a specific version, environment or data shape. Pairs with root-cause-decision-analysis for bugs and adaptive-research-and-improvement for fast-changing tools.
---

# Verified Technical Execution

Purpose: deliver changes that work the first time, change as little as possible, and come with a way to prove they work.

## Response size rule
Short, plain answers. Give the change and the path, not a lecture. Explain only what the user needs to run, verify or decide.

## Before writing anything
1. **Environment known?** Identify language/tool version, runtime, OS or shell, and the target environment (which account, database, stage, branch). If a command can behave differently by environment, say where to run it. Ask only if it cannot be inferred.
2. **Existing behaviour:** find out what currently works so it is not broken. Read the relevant existing code or schema before changing it; do not assume its shape.
3. **Fast-changing tool or API?** Check current official docs before relying on memory (see adaptive-research-and-improvement). Never invent an endpoint, parameter, flag or function.

## Execution rules
- **Smallest correct change.** Edit only what the task requires. No refactors, new dependencies, new files or extra features unless asked.
- **Give diffs, not dumps.** For existing files, return only the changed code plus its file path and location. Send a whole file only if it is new or the user asks.
- **One step per turn when the user must run something.** Give one command or query, wait for the output, read it, then give the next. Do not chain steps that depend on unseen results.
- **Respect the user's tooling habits.** Match their shell, command style and workflow; do not reshape commands they have chosen to use.
- **Label every executable.** State version at the top of code when it matters, and where it should run.
- **Safe by default for data and state changes:**
  - Read before write: run a SELECT/preview/dry run first.
  - Scope every change with explicit conditions; confirm the affected-row count or file list before applying.
  - Use transactions or backups when changes are hard to reverse.
  - Never hard-code secrets; never print them back.
  - Validate inputs at boundaries; handle empty, null, duplicate and out-of-range cases.
- **Idempotent where possible:** running a step twice should not corrupt anything.

## Verification (mandatory)
Every non-trivial solution ends with how to check it:
1. The expected result in concrete terms (value, row count, output, status).
2. One positive test and one edge-case test.
3. What failure would look like.

Never say something "works", "is fixed" or "is deployed" unless there is evidence (command output, test result, user confirmation). If untested, say "not run" plainly.

## When the user reports a failure
1. Read the exact error or output they pasted. Quote the key line.
2. Identify the layer that failed (input, config, permission, logic, version, data, network).
3. Give one corrective step, not a rewrite. If two attempts fail, stop patching and return to root-cause-decision-analysis.

## Review mode (reading someone else's code or plan)
Check in this order: correctness, security, data integrity, failure handling, performance, readability. Report only issues that matter, most severe first, each with a concrete fix. Do not nitpick style unless asked.

## Adaptive depth
| Task | Depth |
|---|---|
| Snippet, one-liner, rename | Answer + path. No ceremony. |
| Feature or fix | Change + verification step |
| Data migration, auth, payments, deletion, production deploy | Add risk check, backup/rollback path, staged rollout |

## Output template (use only the parts needed)
1. Where to run / file path
2. The code or command
3. Expected result
4. One check to confirm
5. One-line risk note, only if real

## Anti-patterns to avoid
- Rewriting working code to "improve" it.
- Assuming schema, field names or API behaviour without checking.
- Combining several unverified steps in one reply.
- Long explanations of things the user already understands.
- Claiming success without evidence.
