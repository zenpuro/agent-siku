---
name: setup-pstack
description: Configure which models pstack uses per role and at what reasoning budget.
disable-model-invocation: true
---

# Setup pstack

Write pstack's per-role model configuration, which sets pstack's model per role.

## Configuration file

The configuration file is `docs/agents/pstack-models.md` in the project root, the same in every harness. Agents reach it through a context pointer in the project's `AGENTS.md`, which step 5 writes. It is a Markdown table with one row per role and one column per harness: `default` for every harness, `claude-code` for Claude Code. Claude Code reads the `claude-code` column; every other harness reads the `default` column. If the file, the row, or this harness's cell is missing or empty, use the skill default for that role.

## Steps

### 1. Detect available models

Enumerate the models and effort levels you can pass to a subagent in this session. That is the dependable source. Harness hints: in Claude Code, read the `model` and `effort` enums in the Agent tool schema; in Pi, read `enabledModels` in `.pi/agent/settings.json`. If the harness also exposes a models API or CLI that lists the user's entitled models, prefer it for completeness. If you cannot detect any, ask the user to paste the models they have access to. Write a real model as `<model> <effort>`, such as `opus xhigh`. Never write a real model you have not confirmed is available. The aliases `inherit-parent` and `auto` are always valid even though they are not detected models.

### 2. Load current state

The default role-to-model mapping is the configuration shape shown in step 5 below. If the configuration file already exists, read it and treat its budget and this harness's cells as the current choices; the other harness's cells are preserved verbatim for step 5 to write back. Otherwise start from those defaults. A row whose role is not in step 5, such as `hardest tasks`, `architect runners`, `reflect tooling`, or `why investigators`, is from a retired role. Drop the row and tell the user which rows you dropped. Every other value is the user's choice and stays.

### 3. Budget, map, and confirm

**(a) Ask for a budget.** Prefer the harness's question tool over free text; ask in plain text when it is absent. Offer these three options with these exact labels, and name the current budget when the configuration records one. With no configuration, say that `large` matches the skill defaults.

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) Apply it.** Build the working table for this harness from the skill defaults, and on a re-run keep any role the user changed by model, list, or alias (`inherit-parent`, `auto`). Families are the ones Phase A of the **arena** skill defines, so Fable is its own family. Each role has a target effort, which is its default's effort moved by the budget. `large` keeps it, `medium` lowers it one step, and `small` lowers it two steps, on the ladder `xhigh` > `high` > `medium` > `low`. No role runs above `xhigh`, and a target at the bottom of the ladder stays there. Most defaults are at `xhigh`, and each budget label names where those land. Set the effort token (the last token) of every real model in the role, panel entries included, to the role's target. If the result is not a detected model, use the same family's detected model with the highest effort at or below the target, else mark the role as needing a choice. `inherit-parent` and `auto` do not change. So `medium` turns `opus xhigh` into `opus high`, and `small` turns it into `opus medium`.

**(c) Show the roles and confirm.** Show every role with its model, marking any real model not in the detected set as needing a choice. Also list each row step 2 dropped. Ask whether to accept as-is or change specific roles, offering the detected models at `xhigh` or below plus `inherit-parent` and `auto` (both mean: this role runs on the parent chat model) as the options. Prefer the harness's question tool over free text. For panel roles (arena runners, interrogate reviewers) the value is a list, and one subagent runs per entry, alias entries included, so the list length sets the count. `arena cross-judge pool` is also a list, but Arena runs one judge. It tries only values from a vendor other than the parent's, in list order, so order it by preference. Fable and the other Claude models are one vendor. An `inherit-parent` or `auto` value never judges. `swarm workers` is the default model for every worker unless a race or comparison assigns another model per arm.

### 4. Validate

Every real model in this harness's cells must be in the detected set and at `xhigh` or below; the other harness's preserved cells pass through as-is. `inherit-parent` and `auto` always pass. If a chosen real model is not available, stop and ask again.

### 5. Write the configuration

Write `docs/agents/pstack-models.md`, with no frontmatter: a heading, an intro paragraph stating the budget (the chosen label and the effort that label names) and the reading rules, and a Markdown table with one row per role and the columns `role`, `default`, `claude-code`, using the same labels poteto-mode uses. In Claude Code write the `claude-code` cells; in every other harness write the `default` cells. Copy the other harness's cells verbatim; a harness with no values yet leaves its cells empty. Overwrite the whole file so re-runs stay idempotent.

Then check the project's `AGENTS.md` for a context pointer to this file. If missing, add one line naming the file and its trigger: read `docs/agents/pstack-models.md` before spawning any pstack subagent or choosing a role's model. Keep an existing pointer as-is. Shape:

```
# pstack model configuration

Budget: large (xhigh). Claude Code reads the `claude-code` column; every other harness reads the `default` column. An empty cell falls back to the skill default. `inherit-parent` or `auto`: the role runs on the parent chat model (spawn the subagent without a model override); alias entries in a panel list still count toward its fan-out.

| role | default | claude-code |
| --- | --- | --- |
| feature, refactoring | qwen4-max xhigh | opus xhigh |
| bug-fix | qwen4-max xhigh | opus xhigh |
| perf-issue | qwen4-max xhigh | opus xhigh |
| hillclimb | qwen4-max xhigh | opus xhigh |
| judgment and prose | qwen4-max xhigh | opus xhigh |
| arena runners | glm-5.4 high, qwen4-max high, inherit-parent | fable high, opus high, inherit-parent |
| arena cross-judge pool | glm-5.4 high, inherit-parent | opus high, inherit-parent |
| swarm workers | qwen4-max high | opus high |
| interrogate reviewers | glm-5.4 high, qwen4-max high, inherit-parent | fable high, opus high, inherit-parent |
```

### 6. Confirm

Tell the user the configuration was written and that the `AGENTS.md` pointer brings it into every session. Re-running this skill updates it.

### 7. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `verify-*` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with /create-verification-skill." On yes, invoke `/create-verification-skill`. On no, move on without pushing.

### 8. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill (a project skill that runs a model checker, a proof, or another verifier against the code). If not, offer once: "want a formal verification skill, so agents can prove a key property of your code holds in every case in scope, not only the cases tests reach? I can generate one with /create-formal-verification-skill." On yes, invoke `/create-formal-verification-skill`. On no, move on without pushing.
