---
name: codex-delegation
description: Delegate a bounded task to Codex or run Codex from a script, CI job, or application. Use to choose a delegation interface, pick a specific Codex model, or run, review, resume, or fork a programmatic Codex session.
---

# Delegate work to Codex

Codex does not see your conversation. Give it a self-contained brief: the outcome, required context, files it may change, and checks to run. When it finishes, read the diff and rerun the checks yourself before reporting the work as done. Give concurrent editors separate worktrees or non-overlapping files.

## Choose how to run it

| Situation | Use |
| --- | --- |
| T3 Code thread | A native subagent for same-provider work with the same settings. Otherwise `delegate_task`. |
| Another agent host | Its native subagent, if it can run the requested Codex model. |
| Shell script or CI job | [`codex exec`](https://learn.chatgpt.com/docs/non-interactive-mode) |
| Diff, branch, or commit review | `codex exec review` |
| Application that starts and resumes local threads | [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk): `@openai/codex-sdk` (TypeScript) or `openai-codex` (Python) |
| Custom client managing sign-in, history, approvals, and streamed events | Experimental [app server](https://learn.chatgpt.com/docs/app-server) |

### In T3 Code

Follow the thread's orchestration rules. Call `orchestrator_capabilities` before the first `delegate_task`, then use the returned provider and model IDs. Always set effort in `target.options`, for example `{"id":"reasoningEffort","value":"high"}`; T3 defaults most Codex models to `low` or `medium`. Add `{"id":"serviceTier","value":"priority"}` only when the user asks for faster runs.

A T3 delegate receives no parent history. Put the full brief in `task`, and keep secrets out of it. `isolation: "worktree"` starts from the parent's last commit and excludes uncommitted edits; commit them or describe them in the brief. Save the `taskId`, follow the tool's `next` instruction, and stop the run with `task_cancel`.

### SDK and app server

Save the thread ID the SDK returns so your application can resume the thread later. Published Python SDK builds use a pinned Codex runtime by default. `codex mcp-server` no longer exists; move callers to the app server's JSON-RPC protocol ([migration notes](https://learn.chatgpt.com/docs/mcp-server)).

## Select the model

Default to `gpt-6.2-sol` at `high` effort unless the user or task instructions specify otherwise. On the CLI, pass `-m gpt-6.2-sol -c model_reasoning_effort=high`. Codex 0.177 marks `-c` as deprecated, but single runs still need it to set effort, including `--remote` runs. For a standing default, set `model_reasoning_effort` in `config.toml` or a profile.

If `gpt-6.2-sol` is unavailable, wait and retry. Next, fall back to `gpt-6.1-sol`, then `gpt-5.6-sol`. Use only models in the current catalog, and tell the user about the switch. Use an astra model, including `gpt-6.3-astra`, only when the user names it. If the user's explicit choice is unavailable or T3 can't run the requested settings, report the blocker. If Codex still fails, ask before doing the work yourself or switching providers.

Two efforts change run behavior, not only thinking time. `ultra` lets Codex delegate parts of the task automatically. `persistent` (only on `gpt-6.3-astra`) keeps Codex working on long-running tasks. Both run longer and spend more quota. Use them only when asked.

### List models and efforts

For a T3 child, read the Codex provider in `orchestrator_capabilities`; pass `search` for models beyond its short list. For an app-server client, call [`model/list`](https://learn.chatgpt.com/docs/app-server#models).

For the CLI, use the same profile and provider configuration as your planned run. This prints each picker model ID with its supported efforts:

```sh
codex debug models | jq -r '
  .models[] | select(.visibility == "list") |
  [.slug, ([.supported_reasoning_levels[].effort] | join(", "))] | @tsv
'
```

Codex CLI 0.177.3 returned this table on 2026-12-13. Check the catalog before picking a model; this list goes stale.

| Model IDs | Efforts |
| --- | --- |
| `gpt-6.3-astra` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra`, `persistent` |
| `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6.1-terra`, `gpt-6.1-sol`, `gpt-6-astra`, `gpt-6-sol` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` |
| `gpt-6-luna`, `gpt-5.6-luna` | `low`, `medium`, `high`, `xhigh`, `max` |

## Run the CLI

Check `codex --version` and read the subcommand's `--help` before using an unfamiliar flag.

- **Sandbox.** Use `--sandbox read-only` for analysis and `--sandbox workspace-write` for edits. `--approve-for-me` uses `workspace-write` and sends approval requests to automatic review. `--full-auto` no longer exists.
- **Checkout.** Add `--worktree` when the job needs its own managed Git worktree.
- **Project trust.** Codex loads project config and MCP servers only for trusted projects. `--trust` saves trust permanently, even with `--ephemeral`. Because project MCP servers can run commands outside the sandbox, pass `--trust` only for repositories you trust.
- **Clean config.** `--ignore-user-config` skips `$CODEX_HOME/config.toml` (sign-in still works) and can't be combined with `--trust`. `-p NAME` layers `$CODEX_HOME/NAME.config.toml` on top of it. `--strict-config` fails on keys this version doesn't recognize.

Set `repo` to the checkout path and pick fresh output paths for each run. Pass the prompt inline or on stdin with a quoted heredoc.

```sh
codex exec -C "$repo" --sandbox workspace-write --json \
  -m gpt-6.2-sol -c model_reasoning_effort=high \
  -o "$final_file" - > "$events_file" 2> "$stderr_file" <<'PROMPT'
Update the requested module and run its existing checks. Report the diff and test results.
PROMPT
```

With `--json`, stdout is JSONL. Read `thread_id` from the `thread.started` event. Verify the exit status and final turn event before trusting the `-o` file. Pass `--output-schema` when another program reads the result. Add `--ephemeral` for one-off runs whose history you don't need.

Keep the process or tool-session handle until the run exits. If a tool returns a background handle, the job may still be running; wait for or cancel it through that tool. If you background a CLI process yourself, save `$!` immediately. Check the exit status and any partial changes before retrying.

## Review a change

`codex exec review` inspects the repository at `-C`. Pass either a scope flag (`--uncommitted`, `--base BRANCH`, or `--commit SHA`) or a prompt, not both; the CLI rejects combining them. State the scope in the prompt itself, for example: "Review the changes on this branch against main." Review doesn't support `--output-schema`.

```sh
codex exec -C "$repo" --sandbox read-only review --base main --json \
  -m gpt-6.2-sol -c model_reasoning_effort=high \
  -o "$final_file" > "$events_file" 2> "$stderr_file"
```

## Resume or fork a session

Resume with the saved ID or thread name, using the original provider and checkout. As with `review`, put `-C` and `--sandbox` before the subcommand and grant the permissions the follow-up needs. Runs started with `--ephemeral` save no session. Avoid `resume --last` when runs may overlap; it can pick up another run's session.

```sh
codex exec -C "$repo" --sandbox read-only resume --json \
  -m gpt-6.2-sol -c model_reasoning_effort=high \
  -o "$final_file" "$thread_id" - > "$events_file" 2> "$stderr_file" <<'PROMPT'
Summarize the checks from the previous turn and identify any gaps.
PROMPT
```

To branch off without changing the original thread, run `codex exec fork "$thread_id"` with the same flags. This copies the session into a new thread; read its ID from the new `thread.started` event.

## Diagnose failures

| Symptom | What to check |
| --- | --- |
| `--full-auto` is unrecognized | Use `--sandbox workspace-write`, or `--approve-for-me` for automatic approval review. |
| `unexpected argument '--search'` | Put `--search` before `exec` when you mean to enable live search. |
| Git repository check fails | Check `-C`. Add `--skip-git-repo-check` only when you mean to run outside Git. |
| Project config or MCP servers don't load | The project isn't trusted. Pass `--trust` only if you trust the repository. |
| Unsupported effort, missing model metadata, or newer CLI required | Check the exact model ID and effort against the selected provider. If the error names a version, check `codex --version`. |
| HTTP 429 or retries exhausted | Read the underlying error. Report exhausted quota. For a temporary rate limit, honor any retry delay and retry with bounded backoff. |
| `bwrap` fails with `Operation not permitted` | The host can't start the Linux sandbox. Keep the requested permissions; report the failure if the host can't meet them. |
| `AuthRequired` for a configured MCP server | Check whether the run finished and whether it needed that server before changing authentication. |
| Installation, config, or sign-in looks broken | Run `codex doctor`. |

In zsh, use `=` inside `[ ]`; `==` fails with `= not found`. Zsh doesn't split unquoted variables into words by default. Store argument lists in arrays and expand them as `"${args[@]}"`.
