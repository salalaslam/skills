---
name: codex-delegation
description: Hand a bounded task to Codex or run Codex from a script, CI job, or application. Use when asked to use a specific Codex model, choose a delegation interface, or capture or resume a programmatic Codex run.
---

# Delegate work to Codex

Give the child a self-contained brief with the outcome, relevant context, file scope, and checks to run. Review its diff and verify the result. Give concurrent editors separate worktrees or disjoint file scopes.

## Choose how to run it

- In T3 Code, follow the thread's orchestration rules. Use a permitted native subagent for same-provider work when it can inherit the required settings. Use `delegate_task` for background work, a different provider, explicit settings, or a separate checkout. Check `orchestrator_capabilities` before the first call. Select the model and provider it returns and put effort in `target.options`. For the Codex provider, the option is `{"id":"reasoningEffort","value":"high"}`.
- Put the full brief in `task` for every T3 delegate because it receives no parent history. Keep secrets out of the brief. Use `isolation: "worktree"` for a separate checkout. T3 starts it from the parent's commit, so uncommitted edits are absent. Keep the `taskId`, follow the tool's `next` instruction, and use `task_cancel` if you need to stop it.
- In another host, use its native subagent when the session permits it and it can run the requested Codex model. For a standalone shell run or CI job, use [`codex exec`](https://learn.chatgpt.com/docs/non-interactive-mode).
- For an application that starts or resumes local Codex threads, use the [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk), `@openai/codex-sdk` for TypeScript or `openai-codex` for Python. Keep the thread ID for resume. Published Python SDK builds use a pinned Codex runtime by default.
- For a custom client that manages sign-in, conversation history, approvals, and streamed events, see the experimental [Codex app server](https://learn.chatgpt.com/docs/app-server). The old `codex mcp-server` command was removed. Existing callers must migrate to the app server's JSON-RPC protocol. [Migration notes](https://learn.chatgpt.com/docs/mcp-server).

## Select the model

Default to `gpt-6.2-sol` at `high` effort unless the user or task instructions ask for a different setting. For the CLI, pass `-m gpt-6.2-sol -c model_reasoning_effort=high`.

If `gpt-6.2-sol` is unavailable, wait and retry. Then fall back to `gpt-6.1-sol`, then `gpt-5.6-sol`, using only models the current catalog still lists, and report the switch. Don't fall back to an astra model unless the user named it. If an explicit choice is unavailable or T3 cannot run the requested settings, report the blocker. If Codex still fails, ask before doing the requested work yourself or changing providers.

### List models and reasoning levels

For a T3 child, check the Codex provider in `orchestrator_capabilities`. Use its `search` argument to find a model beyond the short list. For an app-server client, use [`model/list`](https://learn.chatgpt.com/docs/app-server#models).

For the CLI, use the same profile and provider configuration as the intended run. This command prints the picker-visible model IDs and their supported efforts.

```sh
codex debug models | jq -r '
  .models[] | select(.visibility == "list") |
  [.slug, ([.supported_reasoning_levels[].effort] | join(", "))] | @tsv
'
```

Codex CLI 0.173.0 returned these entries on 2026-12-03. The list goes out of date; check the provider's catalog before selecting a model.

| Model IDs | Reasoning levels |
| --- | --- |
| `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6.1-terra`, `gpt-6.1-sol`, `gpt-6-astra`, `gpt-6-sol` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` |
| `gpt-6-luna`, `gpt-5.6-luna` | `low`, `medium`, `high`, `xhigh`, `max` |

## Run the CLI

Check `codex --version` and the subcommand's `--help` when using unfamiliar flags. Use `read-only` for analysis and `workspace-write` for edits. Add `--worktree` when the installed CLI supports it and the job needs its own managed Git checkout.

Set `repo` to the checkout path and choose fresh output paths for each invocation. Pass the prompt inline or through stdin with a quoted heredoc.

```sh
codex exec -C "$repo" --sandbox workspace-write --json \
  -m gpt-6.2-sol -c model_reasoning_effort=high \
  -o "$final_file" - > "$events_file" 2> "$stderr_file" <<'PROMPT'
Update the requested module and run its existing checks. Report the diff and test results.
PROMPT
```

With `--json`, stdout is JSONL. Read the `thread_id` from `thread.started`. Check the exit status and terminal turn event before consuming the final response from `-o`. Use `--output-schema` when another program needs structured output. Add `--ephemeral` for a one-off run whose history does not need to be saved.

Retain the specific process or tool session handle until it exits. A returned background handle means the job can still be running. Use the caller's wait or cancel API. For a CLI process you backgrounded yourself, save `$!` immediately. Check the exit status and any partial changes before retrying.

## Resume the same session

Use the saved ID with the original provider and checkout. Put `-C` and `--sandbox` before `resume` and choose the permissions the follow-up needs. A run started with `--ephemeral` has no saved session to resume. Avoid `resume --last` when runs may overlap; it can pick up another run's session.

```sh
codex exec -C "$repo" --sandbox read-only resume --json \
  -m gpt-6.2-sol -c model_reasoning_effort=high \
  -o "$final_file" "$thread_id" - > "$events_file" 2> "$stderr_file" <<'PROMPT'
Summarize the checks from the previous turn and identify any gaps.
PROMPT
```

## Diagnose failures

| Symptom | What to check |
| --- | --- |
| `--full-auto` is unrecognized | Use `--sandbox workspace-write` to allow edits. |
| `unexpected argument '--search'` | Put `--search` before `exec` when intentionally enabling live search. |
| Git repository check fails | Verify `-C`. Add `--skip-git-repo-check` only when intentionally running outside Git. |
| Unsupported effort, missing model metadata, or newer CLI required | Check the exact model ID and effort against the selected provider. Check the CLI version if the error names a version requirement. |
| HTTP 429 or exhausted retries | Read the underlying error. Report exhausted quota. For a transient rate limit, respect any retry delay and retry with bounded backoff. |
| `bwrap` fails with `Operation not permitted` | The host cannot start the Linux sandbox. Preserve the requested permissions and report the failure if they cannot be met. |
| `AuthRequired` for a configured MCP server | Check whether the run completed and whether it needed that server before changing authentication. |

If the calling shell is zsh, use `=` inside `[ ]`; `==` fails with `= not found`. Zsh does not split unquoted scalar variables into words by default, so store argument lists in arrays and expand them as `"${args[@]}"`.
