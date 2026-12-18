---
name: t3-threads
description: Find, read, create, stop, resume, configure, fork, move, organize, or message T3 Code threads, including threads on linked machines, and get a typed result back from one. Use for requests about another T3 thread or session, or to move this thread to another machine. Ordinary coding work does not need this skill.
---

# T3 threads

Use T3's app-owned MCP tools. Names can appear as `mcp__t3_code__...` or `mcp__t3-code__...`; Codex also registers `t3-code-direct` for tools it keeps out of Code Mode, such as the blocking `t3_thread_wait`. Use the direct tool when it is there. Tools are often deferred: load them through the harness's tool search, and try a tool once before calling it absent.

Checked on 2026-12-18 against release `v0.1.16` (`64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff`) and running 0.1.16 servers. Servers lag upstream and machines can run different versions. The live tool schema is the source of truth for fields; `t3_environment_read` (with `environmentId` for another machine) returns `serverVersion`. Don't send a field the live schema lacks.

Version notes: 0.1.12 added structured output (`outputSchema`, `t3_submit_output`, `untilOutput`). 0.1.14 added `t3_thread_handoff` (move a thread to another machine) and per-environment MCP server tools. 0.1.15 changed no tools; thread moves now work in repos with Git submodules. 0.1.16 added `t3_thread_group` (Labs), `t3_thread_force_stop` (outside agents only) and `notifyOnCompletion` on launch; marks provider-run subagents `readOnly`; refuses sends to a thread blocked on a question; moves Git LFS repos and subagent branches; and made linked environments a regular feature instead of a Labs beta.

Sources for future updates:

- [Outside agents](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md), [remote access and moving threads](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md), and [context handoffs](https://github.com/pingdotgg/t3code/blob/main/docs/user/portable-handoffs.md).
- [Contracts](https://github.com/pingdotgg/t3code/blob/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/packages/contracts/src/orchestratorMcp.ts) and the tool definitions under [`apps/server/src/mcp/toolkits/`](https://github.com/pingdotgg/t3code/tree/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/apps/server/src/mcp/toolkits) (`thread`, `project`, `orchestrator`, `environment`). To diff releases: `git grep -hoE 'Tool.make\("[a-z0-9_]+"' vX.Y.Z -- 'apps/server/src/mcp/toolkits/*/tools.ts'`.

## Choose the operation

- A new top-level thread: `t3_thread_launch`. Several in the caller's checkout: `create_threads`. Only when the user asks for new or separate threads.
- A child task owned by this thread: follow the harness's delegation rules. With T3 delegation, call `orchestrator_capabilities` first, then `delegate_task`, and follow its returned `next`. Don't substitute top-level threads for subagents.
- Existing thread work: read it, then configure, send, interrupt, transfer, group or organize. Use `task_cancel` for a delegated task, not `t3_thread_interrupt` on its child thread.
- This thread to another machine: `t3_thread_handoff` (section 7).

Never edit T3's databases or provider session files to control a thread.

## Other machines

- `t3_environment_links` lists linked machines, their access level and whether they answer now. Pass the chosen `environmentId` to tools that accept it; thread and project IDs then belong to that machine. Pass the target `threadId` explicitly and don't reuse local project IDs remotely.
- For a user-named machine that is unlinked or expired, call `t3_environment_link` with a `hint` from their words, or its known `environmentId`. Use `url` only when the user gave an address. It returns `pending` and shows a card; the outcome arrives as a message. End the turn if you need it. Don't poll, repeat the request, ask for a pairing code in chat, or guess an address.
- A link has an access level (`read-only` up to `full-access`). Work you start there can't run above it.
- Linking is no longer a Labs setting from 0.1.16. Linked-environment tools are hidden only when a managed policy turns links off, or on a machine below 0.1.16 with Labs → Linked environments off. Say so if that blocks the request.
- Forwarding is per tool. `create_threads`, `t3_thread_send_attachments` and the attachment tools have no `environmentId`.

## Find the thread first

- By ID or link: `t3_thread_read` the thread before answering about it or changing it. A value that doesn't resolve may be a context ID (`thread_…`); the error suggests the thread behind it. Otherwise find the full ID with list or search.
- By name or topic: `t3_thread_search` with `query` matches active threads by title, branch, PR, project, then message text. It skips subagents and is not exhaustive. Without `projectId` it searches the caller's project inside T3, or all projects outside.
- Complete lists: `t3_thread_list`, optionally with `titleContains`, `statuses`, `settled`, `snoozed` and `includeSubagents` (delegated tasks are listed under the ID `task_status` takes). Use `allProjects: true` or a `projectId` from `t3_project_list`. Follow `cursor` until exhausted when the user asks for all.
- Resolve ambiguity before changing a thread. A unique match does not need another permission question.
- Show a thread to the user with the `link` the tool returned, verbatim. Don't build links or write bare IDs or titles.

`t3_thread_read` returns status, active and recent runs, provider and model, pending requests, `pendingQuestionRequestIds` (live questions the turn waits on), organization flags, `group`, `blockedOnThreadWait` and `pendingBackgroundTasks`. List results also carry `group` and `waitingForInput`. `readOnly: true` marks a subagent its provider runs (a Claude `Agent` or Codex `spawn_agent` child): read it, but message its parent to change its work. `view: "messages"` (default) gives messages and plans; `view: "activity"` adds tool activity, errors and runtime requests. Keep `limit`, `runLimit` and `maxCharsPerItem` small at first.

Paging: results are newest first. `beforePosition: earlierPosition` reads older items; `afterPosition: -1` starts from the beginning, then follow `nextPosition`. Save `nextPosition` before sending work so you can read only what comes after. For cut-off text, pass `itemId` and `textOffset: nextTextOffset`.

A completed run can still be waiting on children or background work. Reading a delegated child's final result marks it delivered to the parent.

## 1. Create a thread

- One thread: `t3_thread_launch` with `title` (or `generateTitle: true`), the task in `message`, a stable `clientRequestId`, and a `workspaceStrategy`:
  - `{"type":"root"}` (the default) for the project's main checkout. It does not inherit the caller's worktree.
  - `{"type":"worktree","baseRef":"origin/main","branch":"feature/x","startFromOrigin":true}` for independent work. Honor a requested base; otherwise find the repository's default branch rather than assuming `main` or `origin`. With no remote, use the local default. Work that needs unpublished commits, or stacked work, uses its local base with `startFromOrigin: false`. Uncommitted edits are not copied. Bind the checkout here, never with shell commands or setup steps in the prompt. In a multi-repo project, `repositories: [{"path": …}]` picks which tracked Git folders get worktrees (default: all, or none above 8).
  - `{"type":"existing_worktree","worktreePath":"/abs/path","branch":"feature/x"}` for a worktree that already exists (`t3_worktree_list` shows them).
  - `scratch: true` instead of `projectId` and `workspaceStrategy` for a thread with no repository.
- Omit `message` and `attachments` for an idle thread. Up to 8 uploaded `attachments` can go with the first message.
- `projectId`, `modelSelection`, `runtimeMode` (`approval-required`, `auto-accept-edits`, `auto`, `full-access`) and `interactionMode` (`default`, `plan`) inherit from the caller when omitted. The new thread can't have broader modes than the caller.
- `outputSchema` asks the first turn for a typed result (see "Get a typed result back").
- `notifyOnCompletion: true` (0.1.16) wakes the caller once when the new thread's first run ends, best effort. Use it instead of waiting when you only need to act on the result later; end your turn after launching.
- A thread started by another thread joins the starter's group when Labs → Thread groups is on (section 8).
- If the reply is lost or errors, retry with the same `clientRequestId`; it returns the same thread. Then read or wait on the returned thread and run to confirm what started.
- `delegatedFrom` and `workflowRun` are set by T3's own delegation and workflow machinery. Don't fill them in.
- Several threads on the caller's checkout: `create_threads`, up to 20, each with `title`, optional `prompt`, modes, and a `target` with `providerInstanceId`, `model` and `options`. Project, branch and worktree inherit from the caller. Use `t3_thread_launch` for another project or machine, separate worktrees, or from outside T3.

## 2. Stop a thread

1. `t3_thread_interrupt` with `threadId`, a short `reason`, a `clientRequestId` and `stop: true`. `stop: true` matches the thread's Stop button: it interrupts the running turn, holds queued messages, ends the thread's PR watches and stops every task it delegated.
   - Without `stop` it interrupts one turn (the newest, or `runId`), and queued messages then start a new turn. Use that only when the user wants the current turn cut short and the queue to carry on.
   - The result `status` is `interrupt_requested`, `no_active_run`, or the run's terminal status if it had already ended.
2. Confirm with `t3_thread_wait` on the returned `runId`, and report its actual terminal status. A turn that finished before the stop stays `completed` or `failed`. `no_active_run` means nothing was running, not that something was interrupted.
3. To remove held queued messages: `t3_queue` `action: "list"`, then `action: "cancel"` with each `queuedRunId`.

A run that ignores Stop: `t3_thread_force_stop` with `threadId` and that `runId` (0.1.16). It can kill the thread's agent process and refuses if a newer run has started. It is offered only to clients outside a thread (outside agents over `/mcp`), never to an agent inside a T3 thread. Use it only when the user asks to force stop. From inside a thread, report that the run ignored Stop and leave the force stop to the user.

Related stops:

- A `delegate_task` child: `task_cancel` with its `taskId` (this also cancels the parent's queued follow-ups in that child).
- A Claude workflow inside a thread: `t3_workflow_stop` with the coordinator's `subagentId` from `t3_thread_read` `view: "activity"`. The thread keeps running.

Stop only threads the user named or clearly asked you to stop.

## 3. Switch a thread's model

1. `orchestrator_capabilities` (with the thread's `environmentId` if remote) lists provider instances, models, options and favorites. The list is short; use `search` before calling a model unavailable. Respect the user's model rules and report unavailable providers or unsupported settings instead of substituting.
2. `t3_thread_configure` with only `threadId` reads the current provider, model and modes.
3. `t3_thread_configure` with `threadId` and `modelSelection` sets it:

   ```json
   {"instanceId":"codex","model":"gpt-6.3-astra","options":[{"id":"reasoningEffort","value":"high"}]}
   ```

   A shape example; take the instance ID, model and option values from capabilities.

4. Read it back with `t3_thread_configure` (same `environmentId`) to confirm.

- The change applies from the next turn. To apply it now, send with `mode: "restart"`, or interrupt and resume.
- Claude ↔ Codex switches work on a thread with history: T3 passes a budgeted context handoff (original request, recent turns, key activity; no reasoning traces or attachments). Repeat critical constraints in the next message.
- Permission modes stay as they are.
- If the model doesn't offer a requested setting (for example `max`), report it; don't quietly pick a lower one.
- Never pick a model the user's instructions rule out.

## 4. Resume a thread

A thread whose last run ended `interrupted`, `failed` or `completed` resumes when it gets a new message.

1. `t3_thread_read` with `view: "activity"` to see why it stopped.
2. Fix the cause first:
   - Provider limit or outage: retry when it's back, or switch only to a fallback the user authorized. A request to resume is not permission to change model.
   - Pending questions: `t3_pending_request` `list`, `read` a `requestId`, then `respond` with `answers` keyed by question ID. Answer from established context or ask the user. Permission approvals are not listed and can't be answered here; the user approves them in T3.
   - Held queued messages: still in `t3_queue`. Cancel or edit stale ones before sending.
   - Archived, settled or snoozed: `t3_thread_organize` with `unarchive`, `unsettle` or `unsnooze`.
3. Send the continuation with `t3_thread_send` and say what changed ("Continue where you stopped. The usage limit is fixed.").
4. To retry from an earlier point without touching the original: `t3_thread_transfer` `action: "fork"` with an optional `title` and `sourcePoint` (`{"type":"latest_stable"}` by default, `{"type":"run","runId":…}` or `{"type":"checkpoint","checkpointId":…}`). The fork has the same setup and runs nothing until it gets a message. It shares the source workspace; it is not an isolated checkout. `action: "merge_back"` with `targetThreadId` brings a fork's context (not its Git changes) back into a related thread in the same project. `action: "status"` lists a thread's transfers. Read the returned thread to get its link.

## 5. Send a message to a thread

`t3_thread_send` with `threadId`, `message`, a `mode` and a `clientRequestId`:

| mode | Effect |
|---|---|
| `auto` (default) | Starts an idle thread, steers a running turn, or queues behind one that can't be steered |
| `queue` | Runs as a separate turn after the current one |
| `steer` | Adds the message to the turn in progress |
| `restart` | Interrupts the active turn and starts again with this message |

The result's `delivery` says what happened: `started`, `queued`, `steered` or `restarted`. With `steered`, `read` says whether the provider has read it yet; a steer is read between tool calls.

- One stable `clientRequestId` per message, so retries don't send it twice.
- A thread whose turn waits on a question refuses messages and nothing is sent (0.1.16). Answer it with `t3_pending_request` (`read`, then `respond`) only when the answer follows from the user's instructions; otherwise ask the user. Never guess.
- A `readOnly` thread (a provider-run subagent) refuses messages. If it's your own subagent, use your provider's subagent tool; otherwise message its parent thread.
- The receiver sees a user message sent by another agent. Make it self-contained: who it's from if that matters, what you need, what reply you expect.
- The target can't run with broader modes than the caller.
- When you need a result back, put your own thread link in the message and ask the receiver to return the result with `t3_thread_send` to that thread (for another machine, also your `environmentId` and `threadId`). Never write "post it here". Or ask for a typed result with `outputSchema` and wait for it yourself. Tell the user who you're waiting on. Send actionable requests and needed results, not acknowledgements or FYIs; every message starts a full turn.
- When another thread asks you for a result, send it to that thread with `t3_thread_send` when done, even if the message didn't say so.
- Following up with a `delegate_task` child: send to its `childThreadId`. A send to a finished child starts a fresh task and returns its `taskId`. A new review round is a new `delegate_task`.
- `freshContext: true` starts a provider session without the thread's earlier context, like `/clear`. Only for a requested reset. It never steers, and neither does `outputSchema`. `steer` and `restart` need an eligible active turn; if the thread went idle, re-read and pick again.
- Files or images: `t3_attachment_prepare_upload`, POST the exact bytes to the returned `uploadUrl` (or the server's `relativeUrl`), then `t3_thread_send_attachments` with the attachment ID and metadata (images up to 10 MB, files up to 50 MB, 8 per message). No retry key and no `environmentId`: after an uncertain result, read the thread before resending. Acceptance doesn't prove the provider read the file. `t3_attachment_discard` drops an upload you won't send.
- Queued messages: `t3_queue` with `list`, `read`, `edit` (new `text`; attachments stay), `cancel`, `reorder` (`beforeRunId`, or null for the end) or `promote_to_steer` (into the active `targetRunId`). Writes fail once the message has left the queue.

## 6. Get a typed result back

For a result your code or next step will use (a verdict, a list, a score), ask for data rather than parsing prose. Needs 0.1.12 or later.

1. Pass `outputSchema` (a JSON Schema object) on `t3_thread_send`, or on `t3_thread_launch` together with `message`.
2. The receiving agent calls `t3_submit_output` with `json` matching the schema; a rejection says what didn't fit and it calls again. If you receive a message that asks for structured output, answer this way; it works in read-only and plan mode.
3. `t3_thread_wait` with the returned `runId` and `untilOutput: true` returns `output` once submitted, even if a later turn submits it.

## 7. Move a thread to another machine

`t3_thread_handoff` (0.1.14 or later, Labs → Linked environments on) moves **this** thread, with its conversation and code (unpushed commits, uncommitted edits, new files), to another machine. Use it when the user asks to continue this thread elsewhere ("move this to toucan", "I'm leaving, carry on on the server").

- Pass `environmentId` to suggest a machine (linked or not; the card can set up the link), `projectId` only for a specific project there, and the remaining work in `continuationPrompt`. Stop at a safe point, call it last, and end your turn. Don't ask about the move in chat; the card is the question.
- It returns `state: "proposed"`. Nothing moves until the user accepts the card; a new message before then cancels it.
- On the destination the thread runs in a new worktree of the same repository, and the source copy becomes read-only. Ignored files such as `.env` stay behind, and so do scheduled tasks that send to the thread (they turn off on their next run; recreate them there). Moves over 50 MB ask for a push first, and folders that aren't Git repos with a commit can't move. If the branch is already checked out there, the new worktree starts detached on the thread's commit; if it isn't checked out and has commits the source lacks, the move is refused.
- From 0.1.16 on both machines, Git LFS repos move (files arrive as pointers; commit and push new LFS content first), and subagent work travels: unpushed subagent checkouts go as `t3code/moved/…` branches. Let subagents finish or stop them first; their threads stay behind.
- Over a link below full access, the moved thread runs at most at the link's mode.
- Another thread can't be moved with this tool. The user can use **Continue on another machine** in that thread's menu.
- `t3_worktree_handoff` is different: it moves this thread into a new worktree on the same machine.

## 8. Tidy a thread

- Rename: `t3_thread_update` `action: "rename"` with `title` (first line only), or `action: "regenerate_title"`.
- Pin, snooze (`snoozedUntil`), settle, archive or mark unread: `t3_thread_organize`. Settling this thread applies at the end of the turn. A failed turn or a queued message keeps a thread active even after settling.
- Group (0.1.16, beta): `t3_thread_group` with `action: "group"` and `group: {id, name}`, or `action: "ungroup"`; omit `threadId` for this thread. Threads sharing a group `id` form one group across projects and machines. Reuse a group `t3_thread_list` shows, or a new UUID with a short topic name. A thread already in another group needs `ungroup` first. To tidy loose threads, list with `allProjects: true` and group only threads without a group. The tool exists only on machines with Settings → Labs → Thread groups on; if it's missing, say so. Subagents, delegated tasks and workflow steps don't join groups.

## Wait and read the result

- `t3_thread_wait` with the `runId` from launch, send or interrupt waits for that run. Without `runId` it pins the latest run; an idle thread returns at once. `timeoutMs` defaults to 30 s, max 45 s. Terminal states: `completed`, `failed`, `interrupted`, `cancelled`, `rolled_back`.
- A timeout doesn't cancel work. If the result has `next`, follow it and end the turn for the wake-up; otherwise call wait again. Never use `sleep`, status polling, Monitor or ScheduleWakeup instead.
- `untilDelegatedWorkSettled: true` also waits for delegated and background work; `resultRun` names the run holding the final answer. `untilOutput: true` waits for structured output.
- Read new items with the saved `afterPosition`. Report failures and outstanding work. A successful send only means T3 accepted the message, and a `completed` run doesn't prove the task succeeded.

For PR checks or reviews, call `watch_pull_request` and end the turn (a plain push doesn't wake it); `unwatch_pull_request` when handing back. Don't use thread waits or repeated GitHub checks as a PR watcher.

## Agents outside T3

Outside agents (Claude Code or Codex in a terminal, ChatGPT, other OAuth MCP clients) use the environment's `https://<address>/mcp` endpoint with OAuth. Get the address from T3's "Use T3 Code in another app (MCP)" command or **Settings → Sharing & access → MCP URL**. Cloud assistants need T3 Connect. OAuth works over `https://` or `localhost`; plain `http://` LAN or Tailscale addresses can't sign in.

- `claude mcp add --transport http t3 https://<address>/mcp` then `claude mcp login t3`; for Codex `codex mcp add t3 --url …` then `codex mcp login t3` (`--no-browser` on headless hosts). The user approves the sign-in in T3; never ask for codes or tokens in chat. Sign-ins last 30 days.
- Access is read-only or supervised up to full access. Choosing an agent's own mode, approval-skipping modes and workflow runs need full access.
- With no calling thread, pass `projectId` or `scratch: true` to launch and `threadId` to thread tools (`allProjects: true` for `t3_thread_list`). Use `t3_thread_launch` with `t3_thread_wait` or `t3_thread_read`. `t3_thread_force_stop` is available here and nowhere inside a thread. Tools that act as the calling thread (`delegate_task`, `create_threads`, `request_secret`, `html_render`, `preview_*`, `device_*`, `t3_worktree_handoff`, `t3_thread_handoff`, `t3_submit_output`) are hidden or fail.
- On the server machine itself, a shell script can skip OAuth with the `t3 thread` CLI (when `t3` is on PATH): `t3 thread start [flags] <project-id-or-path> "task"` prints the thread ID (`-` reads the task from stdin), then `t3 thread send <id> "msg" --wait`, `show <id>`, `list`. Start flags: `--worktree <base> --branch <name>`, `--title`/`--generate-title`, `--provider <id> --model <slug>`, `--option id=value`, `--output-schema <file>`, `--json`. `--wait` prints the reply, exits 1 if the run fails and 2 if it waits for an answer; with `--json` it includes `output`. `send` never interrupts: a busy thread gets the message as its next turn, and a thread waiting on a question (`needs input` in `list`) takes the message as the answer. `t3 thread configure <id>` prints the provider and model; with `--provider`, `--model` and `--option` it sets them for the next turn (a running turn blocks a provider change).

## Rules

- Act on threads the user named or clearly meant. Ask only when the target is ambiguous or a decision is missing.
- Report what actually happened: the final run status, the model read back from `t3_thread_configure`, the reply you read. Tool success only means T3 accepted the request.
- Never edit T3's databases or session files directly.
