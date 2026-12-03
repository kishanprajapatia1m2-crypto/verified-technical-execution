# verified-technical-execution

A Claude skill for writing code, queries, scripts, and configs that work the first time, change as little as possible, and include a way to check them.

## What it does

- Checks the environment and existing behavior before changing anything.
- Makes the smallest correct change and returns only the changed code with its file path.
- Gives one step at a time when you have to run something, then waits for your result.
- States where each command should run.
- Ends every non-trivial change with an expected result and a check.
- Never claims something works without evidence.

## When it triggers

Use this skill when writing, changing, debugging, reviewing, or deploying code, SQL, scripts, workflows, API calls, or configs.

## Install

- Claude.ai: Open Settings, go to the Skills section, and upload this folder as a zip or `.skill` file.
- Claude Code: Copy this folder to `~/.claude/skills/verified-technical-execution/`.

## Files

- `SKILL.md`: the skill instructions

## Works well with

- [root-cause-decision-analysis](#) for bugs
- [adaptive-research-and-improvement](#) for fast-changing tools

## Limits

This skill has not been formally benchmarked, so test it on your own tasks first.

## License

MIT
