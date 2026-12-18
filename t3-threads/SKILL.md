---
name: t3-threads
description: Find, read, create, stop, resume, configure, fork, move, organize, or message T3 Code threads, including threads on linked machines, and get a typed result back from one. Use for requests about another T3 thread or session, or to move this thread to another machine. Ordinary coding work does not need this skill.
---

# T3 threads

Inside a T3 thread, T3 already gives you the routing rules (new thread vs delegate vs subagent, `task_cancel`, links, handoff, no polling, cite threads by `link`) and each tool's own rules in its description. Follow those; they are current for the running server. This skill adds what they leave out: multi-step recipes, caveats, and use from outside T3, where none of that guidance is injected.

Tool names appear as `mcp__t3_code__…` or `mcp__t3-code__…`; Codex also registers `t3-code-direct` for tools it keeps out of Code Mode, such as the blocking `t3_thread_wait`; use that one when it's there. Tools are often deferred: load them through tool search and try once before calling one absent. The live schema is the source of truth for fields; don't send a field it lacks. `t3_environment_read` (with `environmentId` for another machine) returns `serverVersion`.

Checked against `v0.1.16` (`64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff`) on 2026-12-18. To update: diff tool names with `git grep -hoE 'Tool.make\("[a-z0-9_]+"' vX.Y.Z -- 'apps/server/src/mcp/toolkits/*/tools.ts'`, then read [`orchestratorMcp.ts`](https://github.com/pingdotgg/t3code/blob/main/packages/contracts/src/orchestratorMcp.ts), [`orchestrationInstructions.ts`](https://github.com/pingdotgg/t3code/blob/main/packages/provider-core/src/server/orchestrationInstructions.ts) (what T3 injects, so don't repeat it here), [outside agents](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md) and [remote access](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md).

Never edit T3's databases or provider session files to control a thread.

## Find and read

- An ID that doesn't resolve may be a context ID (`thread_…`); the error names the thread behind it.
- `t3_thread_search` matches active threads by title, branch, PR, project, then message text. It skips subagents and isn't exhaustive. For complete answers use `t3_thread_list` (`allProjects: true` or a `projectId`, filters, `includeSubagents`) and follow `cursor` to the end.
- `t3_thread_read` fields worth checking: `pendingQuestionRequestIds`, `blockedOnThreadWait`, `pendingBackgroundTasks`, `group`, and `readOnly` (a subagent its provider runs; message its parent instead). A completed run can still be waiting on children or background work.
- Paging is newest first: `beforePosition` goes back; `afterPosition: -1` starts at the beginning, then follow `nextPosition`. Save `nextPosition` before you send, so afterwards you read only what's new. Cut-off text: `itemId` with `textOffset: nextTextOffset`. Start with small `limit` and `maxCharsPerItem`; `view: "activity"` adds tools, errors and runtime requests.
- On another machine, thread and project IDs belong to that machine; never reuse local project IDs there. A link's access level caps what work there can run. `create_threads`, `t3_thread_send_attachments` and the attachment tools take no `environmentId`.

## Launch

- `existing_worktree` binds a worktree that already exists (`t3_worktree_list`). `scratch: true` replaces `projectId` and `workspaceStrategy` for a thread with no repository. In a multi-repo project, `repositories: [{"path": …}]` picks which Git folders get worktrees.
- A lost reply or error: retry with the same `clientRequestId`; it returns the same thread. Then read it to confirm what started.
- `notifyOnCompletion: true` wakes you once when its first run ends (best effort): launch, then end your turn.
- `create_threads` (up to 20) only for threads on the caller's own checkout and machine; anything else is `t3_thread_launch`.
- Never fill in `delegatedFrom` or `workflowRun`.

## Stop

1. `t3_thread_interrupt` with `stop: true`, a `reason` and a `clientRequestId`. That's the Stop button: it interrupts the turn, holds queued messages, ends the thread's PR watches and stops everything it delegated. Without `stop` only one turn ends and the queue starts the next.
2. Confirm with `t3_thread_wait` on the returned `runId` and report the real terminal status. `no_active_run` means nothing was running; a turn that finished first stays `completed` or `failed`.
3. Held messages: `t3_queue` `list`, then `cancel` each `queuedRunId`.

- A run that ignores Stop: `t3_thread_force_stop` with `threadId` and that `runId`. It can kill the agent process and refuses if a newer run started. Only outside agents get it, and only on the user's request; inside a thread, report that Stop was ignored.
- A Claude workflow inside a thread: `t3_workflow_stop` with the coordinator's `subagentId` from the activity view.

## Switch a model

1. Pick the instance, model and options from `orchestrator_capabilities` (use `search`; the default list is short). Never substitute an unavailable model or a lower setting; report it.
2. `t3_thread_configure` with `modelSelection` `{"instanceId":"codex","model":"gpt-6.3-astra","options":[{"id":"reasoningEffort","value":"high"}]}`, then call it again with only `threadId` and report what it reads back.
3. It applies from the next turn; send with `mode: "restart"` to apply now. A Claude ↔ Codex switch passes a summarized handoff without reasoning or attachments, so repeat critical constraints in the next message.

## Resume

1. Read with `view: "activity"` to see why it stopped.
2. Fix the cause: a usage limit or outage means wait and retry the same model (a resume request is not permission to switch). Open questions: `t3_pending_request` `list`, `read`, `respond` with answers keyed by question ID, only when the answer follows from what the user said. Permission approvals can't be answered here. Edit or cancel stale queued messages. Unarchive, unsettle or unsnooze with `t3_thread_organize`.
3. Send the continuation and say what changed.

To retry from an earlier point without touching the original: `t3_thread_transfer` `action: "fork"` (`sourcePoint` `latest_stable`, a `run` or a `checkpoint`). The fork shares the source's workspace and runs nothing until messaged. `merge_back` brings a fork's context, not its Git changes, back into a related thread.

## Send

- `delivery` in the result says `started`, `queued`, `steered` or `restarted`; a steer has `read` once the provider has seen it.
- A thread waiting on a question refuses messages; answer through `t3_pending_request` as in Resume, or ask the user.
- `freshContext: true` is a `/clear`; only on request. `steer` and `restart` need an active turn; if it went idle, re-read and choose again.
- Attachments: `t3_attachment_prepare_upload`, POST the exact bytes to `uploadUrl`, then `t3_thread_send_attachments` (images ≤ 10 MB, files ≤ 50 MB, 8 per message). There's no retry key: after an uncertain result, read the thread before resending.
- Queue: `t3_queue` `edit`, `reorder` (`beforeRunId`, null for the end) and `promote_to_steer` (into `targetRunId`) work until the message leaves the queue.
- Make the message self-contained. When you need a result, include your own thread link (and `environmentId` from another machine) and ask for it back with `t3_thread_send`, or use a typed result.

## Typed result

1. Pass `outputSchema` (JSON Schema) on `t3_thread_send`, or on `t3_thread_launch` with `message`.
2. The receiver calls `t3_submit_output` with matching `json`; rejections say what to fix. When you receive such a request, answer that way; it works in read-only and plan mode.
3. `t3_thread_wait` with the `runId` and `untilOutput: true` returns `output`.

## Wait

`t3_thread_wait` defaults to 30 s (max 45 s). A timeout doesn't cancel anything: follow `next` if present, otherwise wait again. `untilDelegatedWorkSettled: true` also waits for children and background work; `resultRun` names the run with the final answer. `completed` doesn't prove the task succeeded; read the reply.

## Move this thread to another machine

`t3_thread_handoff` returns `state: "proposed"`; nothing moves until the user accepts the card, and a new message before then cancels it. Know what does and doesn't travel:

- It lands in a new worktree there; the source copy turns read-only. Ignored files (`.env`) stay behind, and so do scheduled tasks that send to the thread: they switch off on their next run, so recreate them there.
- Over 50 MB asks for a push first. A folder that isn't a Git repo with a commit can't move. If the branch is checked out there, the new worktree starts detached on the thread's commit; if it isn't and has commits the source lacks, the move is refused. Resolve a merge in progress first.
- With 0.1.16 on both ends, LFS repos move as pointers (commit and push LFS content first), and unpushed subagent checkouts travel as `t3code/moved/…` branches. Let subagents finish or stop them first; their threads stay behind.
- Over a link below full access, the moved thread runs at most at the link's mode. Another thread moves only through its own **Continue on another machine** menu.

## Groups and tidying

- `t3_thread_group` (`group` with `{id, name}`, or `ungroup`) exists only on machines with Settings → Labs → Thread groups on; say so if it's missing. Threads sharing an `id` form one group across projects and machines: reuse an `id` from `t3_thread_list`, or a new UUID with a short topic name. A thread in another group needs `ungroup` first. Threads an agent starts join the starter's group automatically; subagents, delegates and workflow steps never do.
- Settling this thread applies at the end of the turn; a failed turn or queued message keeps a thread active.

## Agents outside T3

Claude Code or Codex in a terminal, ChatGPT and other OAuth MCP clients get no injected T3 guidance; follow this skill.

- Endpoint: `https://<address>/mcp` from **Settings → Sharing & access → MCP URL**. OAuth needs `https://` or `localhost`. `claude mcp add --transport http t3 <url>` then `claude mcp login t3`, or `codex mcp add t3 --url <url>` then `codex mcp login t3` (`--no-browser` on headless hosts). The user approves in T3; never ask for codes or tokens in chat. Sign-ins last 30 days. Choosing an agent's mode, approval-skipping modes and workflow runs need full access.
- No calling thread: pass `projectId` or `scratch: true` to launch, `threadId` to every thread tool, `allProjects: true` to list. Tools that act as the calling thread (`delegate_task`, `create_threads`, `request_secret`, `html_render`, `preview_*`, `device_*`, `t3_worktree_handoff`, `t3_thread_handoff`, `t3_submit_output`) are hidden or fail. `t3_thread_force_stop` is only here.
- On the server machine a script can skip OAuth with the `t3 thread` CLI: `start [flags] <project-id-or-path> "task"` (`-` reads stdin) prints the ID; `send <id> "msg" --wait`, `show`, `list`, `configure`. Start flags: `--worktree <base> --branch <name>`, `--title`/`--generate-title`, `--provider --model --option id=value`, `--output-schema <file>`, `--json`. `--wait` exits 1 on failure and 2 when it waits for an answer. `send` never interrupts; to a thread shown as `needs input` it answers the question. `configure` with `--provider/--model/--option` sets the next turn's model (a running turn blocks a provider change).

## Rules

- Act only on threads the user named or clearly meant; ask only when the target is ambiguous.
- Report what happened: the terminal status, the model read back, the reply you read. Tool success only means T3 accepted the request.
