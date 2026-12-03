---
name: t3-threads
description: Find, read, create, stop, resume, configure, fork, organize, or message T3 Code threads, including threads on linked machines. Use for requests about another T3 thread or session. Ordinary coding work does not need this skill.
---

# T3 threads

Use T3's app-owned MCP tools. Names can appear as `mcp__t3_code__...` or `mcp__t3-code__...`. Discover deferred tools through the harness's tool search or catalog, and try the requested tool once before declaring it absent. Codex exposes blocking `t3_thread_wait` separately on `t3-code-direct`; use the direct tool when available.

Checked on 2026-11-16 against upstream `main` at `ad1b1365999c92c3fc7a054e7f3af84623f74fee` and a running T3 0.1.9 environment. The installed server can lag upstream. Use the live tool schema for accepted fields, and `t3_environment_read` when the server version or identity matters. Do not send newer fields to an older tool.

Sources for future updates:

- [Orchestration docs](https://github.com/pingdotgg/t3code/blob/main/docs/orchestration-v2/orchestrator-mcp-server.md) and [outside-agent setup](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md).
- [Thread/run contracts](https://github.com/pingdotgg/t3code/blob/ad1b1365999c92c3fc7a054e7f3af84623f74fee/packages/contracts/src/orchestratorMcp.ts), [thread actions](https://github.com/pingdotgg/t3code/blob/ad1b1365999c92c3fc7a054e7f3af84623f74fee/apps/server/src/mcp/toolkits/thread/tools.ts), and [launch handler](https://github.com/pingdotgg/t3code/blob/ad1b1365999c92c3fc7a054e7f3af84623f74fee/apps/server/src/mcp/toolkits/project/handlers.ts). The launch handler supports retry keys even though the orchestration docs still say otherwise.

## Choose the operation

- A new top-level thread: `t3_thread_launch`. Several top-level threads in the caller's checkout: `create_threads`. Create these only when the user asks for new or separate threads.
- A child task owned by this thread: follow the current harness's delegation rules. When T3 delegation is required, use `delegate_task`, discover capabilities first, and follow its returned `next`. Do not substitute top-level threads for subagents.
- Existing thread work: read the thread, then configure, send, interrupt, transfer, or organize as needed. Use `task_cancel` for a delegated task, not `t3_thread_interrupt` on its child thread.

Ordinary coding tasks need no T3 tools. Never edit T3's databases or provider session files to control a thread.

## Other machines

- `t3_environment_links` lists linked machines and whether they answer now. Pass the selected `environmentId` to tools whose schemas accept it. Thread and project IDs then belong to that machine; pass the target `threadId` explicitly. Do not reuse local project IDs remotely.
- For a user-named machine that is unlinked or expired, call `t3_environment_link` with a `hint` from their words, or its known `environmentId`. Use `url` only when the user gave an address. A `pending` result opens a card; its outcome arrives as a message. End the turn if waiting on that card. Do not poll or repeat the link request, ask for a pairing code in chat, or guess an address.
- Linked-environment tools may be hidden while the Labs feature is off. Report that limitation if it prevents the requested action.
- Environment forwarding is tool-specific. `create_threads` is local-only, and attachment tools currently lack `environmentId`. Do not imply that every tool can target another machine.

## Find the thread first

- By ID or thread link: read the intended thread with `t3_thread_read` before answering about it or changing it. If the supplied value does not resolve, use list/search to find its full ID rather than guessing.
- By name or topic: `t3_thread_search` with `query` searches active threads by title, branch, PR, project, then message text. It skips subagents and is not exhaustive. Set `projectId` to search a particular project; inside T3 it otherwise searches the caller's project, outside T3 it searches all projects.
- For a complete list, use `t3_thread_list`, optionally with `titleContains`, `statuses`, `settled`, `snoozed`, and `includeSubagents`. Set `allProjects: true` for all projects, or select `projectId` from `t3_project_list`. Follow `nextCursor` until exhausted when the user asks for all matches.
- Resolve ambiguity before changing a thread. A unique match to the user's request does not need another permission question.
- To show the user a thread, use the `link` field the tool returned, verbatim. Don't build links by hand or write a bare ID or title.

`t3_thread_read` returns status, active and recent runs, provider/model, pending requests, and organization flags. `view: "messages"` returns messages and plans; `view: "activity"` also includes tool activity, errors, and runtime requests. Keep `limit`, `runLimit`, and `maxCharsPerItem` small initially.

Save `nextPosition` before sending work so you can read only later items with `afterPosition`. For truncated text, use `itemId` and `textOffset: nextTextOffset`. When exposed by the live schema, `beforePosition: earlierPosition` reads older history, and `afterPosition: -1` starts from the beginning. New upstream in-thread reads default to the newest items; outside and linked callers can start at the oldest. Inspect the returned cursor fields rather than assuming the first page contains the latest answer.

Newer results expose `blockedOnThreadWait` and `pendingBackgroundTasks`. A completed run can still be waiting on children or background work. Reading a delegated child's final result marks it delivered to the parent.

## 1. Create a thread

Create top-level threads only when the user asks for a new or separate thread. "Subagent", "delegate", and "parallel" follow the harness's child-delegation rules above.

- One thread: `t3_thread_launch` with `title`, the task in `message`, a stable `clientRequestId` when supported, and a `workspaceStrategy`:
  - `{"type":"root"}` (or omit it) for the project's main checkout. It does not inherit the caller's worktree.
  - `{"type":"worktree","baseRef":"origin/main","branch":"feature/x","startFromOrigin":true}` for independent work when `origin/main` is the actual remote default. Honor a user-requested base. Discover the repository's default rather than assuming `main` or `origin`; with no remote, use the local default. Required unpublished commits and dependent or stacked work use their local base with `startFromOrigin: false`. Uncommitted changes are not copied. Bind the checkout through this field, not shell commands or setup instructions in the prompt.
  - `{"type":"existing_worktree","worktreePath":"/abs/path","branch":"feature/x"}` for a project worktree that already exists (`t3_worktree_list` shows them).
  - `scratch: true` instead of `projectId` and `workspaceStrategy` for a thread with no repository.
- Leave out `message` (and `attachments`) to create an idle thread. Up to 8 uploaded `attachments` can go with the first message.
- `projectId`, `modelSelection`, `runtimeMode` (`approval-required`, `auto-accept-edits`, `auto`, `full-access`) and `interactionMode` (`default`, `plan`) inherit from the caller when omitted. The new thread can't have broader modes than the caller.
- If a launch reply is lost, retry with the same `clientRequestId` when the live tool accepts it. On older servers without that field, inspect existing threads before launching again. Read or wait on the returned thread/run to confirm what started.
- Several threads on the caller's own checkout: `create_threads`, up to 20, each with `title`, optional `prompt`, modes, and an optional `target` with `providerInstanceId`, `model`, and `options`. Project, branch, and worktree inherit from the caller. It cannot select another project or environment even if a shared target schema accepts those fields. Use `t3_thread_launch` for that, for separate worktrees, or from outside T3.

## 2. Stop a thread

1. `t3_thread_interrupt` with `threadId`, a short `reason`, a `clientRequestId`, and `stop: true`. `stop: true` does what the thread's Stop button does: it interrupts whichever turn is running, holds queued messages, ends the thread's PR watches and stops every task it delegated.
   - Without `stop`, it only interrupts one turn (the newest, or `runId`). Queued messages then start a new turn, so use that only when the user wants the current turn cut short and the queue to carry on.
   - The result `status` is `interrupt_requested`, `no_active_run` (nothing was running), or the run's terminal status if it had already ended.
2. Confirm with `t3_thread_wait` on the returned `runId` when one exists. Report its actual terminal status; a turn that finished before Stop can remain `completed` or `failed`. A `no_active_run` result means there was no active provider turn, not proof of an interrupted run.
3. If the user also wants queued messages gone, not just held: `t3_queue` with `action: "list"`, then `action: "cancel"` with each `queuedRunId`.

Related stops:

- A delegated child task started with `delegate_task`: `task_cancel` with its `taskId`. Don't use `t3_thread_interrupt` on a `childThreadId`.
- A Claude workflow running inside a thread: `t3_workflow_stop` with the coordinator's `subagentId` from `t3_thread_read` (`view: "activity"`). This stops only the workflow and leaves the thread running.

Stopping someone else's work is disruptive. Stop only threads the user named or clearly asked you to stop.

## 3. Switch a thread's model

1. `orchestrator_capabilities` lists provider instances, model IDs, options, and availability constraints. Query the target environment for a remote thread. The model list is deliberately short; use `search` for omitted models before declaring one unavailable. Respect the user's model restrictions and report unavailable providers or unsupported settings rather than substituting silently.
2. `t3_thread_configure` with only `threadId` reads the current provider, model and modes.
3. `t3_thread_configure` with `threadId` and `modelSelection` sets it:

   ```json
   {"instanceId":"codex","model":"gpt-6.2-sol","options":[{"id":"reasoningEffort","value":"high"}]}
   ```

   This is a shape example. Use the actual instance ID and option values from capabilities.

4. Read `t3_thread_configure` again, keeping the same `environmentId`, to confirm the saved selection.

What to expect:

- The change applies from the next turn. A turn that's already running finishes on the old model. To make the switch apply now, send with `mode: "restart"` (section 5), or interrupt and then resume.
- Switching between providers (Claude ↔ Codex) works on a thread that already has history. T3 gives the new provider a context handoff of the earlier conversation.
- Permission modes (`runtimeMode`, `interactionMode`) stay as they are.
- If the user asks for a setting the model doesn't offer (for example `max`), report the mismatch. Don't quietly substitute a lower value.
- Never pick a model the user's instructions rule out (for example Fable models).

## 4. Resume a thread

There's no separate resume command. A thread whose last run ended as `interrupted`, `failed` or `completed` resumes when it gets a new message.

1. `t3_thread_read` with `view: "activity"` to find out why it stopped.
2. Fix the cause first:
   - A provider limit or outage: retry when available, or switch only to a fallback the user authorized. Do not treat a request to resume as permission to choose a different model.
   - Pending questions: `t3_pending_request` with `action: "list"`, then `"read"` with a `requestId`, then `"respond"` with `answers` keyed by question IDs. Answer from established context or ask the user for a missing decision. A Codex async question can stay pending while the thread works. These tools cannot approve permission requests; those require the user in T3.
   - Stopped with held queued messages: they're still in `t3_queue` (`action: "list"`). Sending a new message resumes the thread; cancel or edit the queued ones first if they're stale.
   - Archived, settled or snoozed: `t3_thread_organize` with `unarchive`, `unsettle` or `unsnooze`.
3. Send the continuation with `t3_thread_send` (section 5), for example "Continue where you stopped. The usage limit is fixed." Tell the thread what changed; it won't know otherwise.
4. To retry from an earlier point without touching the original: `t3_thread_transfer` with `action: "fork"`, `threadId`, an optional `title`, and `sourcePoint` (`{"type":"latest_stable"}` by default, or `{"type":"run","runId":"…"}` or `{"type":"checkpoint","checkpointId":"…"}`). The fork gets the same setup and no turn runs until you send it a message. `action: "merge_back"` with `targetThreadId` brings a fork's context back into a related thread in the same project; `action: "status"` shows a thread's transfers.

Forking preserves the source workspace setup; it does not create an isolated checkout. `merge_back` transfers conversation context, not Git changes. Read the returned `targetThreadId` to get the fork's link before mentioning it to the user.

## 5. Send a message to a thread

`t3_thread_send` with `threadId`, `message`, a `mode` and a `clientRequestId`:

| mode | Effect |
|---|---|
| `auto` (default) | Starts an idle thread, steers a running turn, or queues behind a turn that can't be steered yet |
| `queue` | Runs as a separate turn after the current one |
| `steer` | Adds the message to the turn in progress |
| `restart` | Interrupts the active turn and starts again with this message |

- Use one stable `clientRequestId` per message so that retries don't send it twice.
- The receiving agent sees it as a user message sent by another agent. Write it so it makes sense on its own: say who it's from if that matters, what you need, and what reply you expect.
- The target thread can't have broader permission modes than the caller.
- When you need a result back, include your own thread link and explicitly ask the receiver to return the result with `t3_thread_send` to that thread. For another environment, include the return `environmentId` and `threadId` too. Do not write "post it here". Tell the user who you are waiting on. Send actionable requests and needed results, not acknowledgements or FYIs that trigger unnecessary turns.
- When a message from another thread asks you for a result, send the result to that thread with `t3_thread_send` when you're done, even if the message didn't spell that out.
- To follow up on a `delegate_task` child, send to its `childThreadId`. A send to a finished child starts a fresh task and returns its `taskId`. For a new review round, call `delegate_task` again instead.
- `freshContext: true` starts a provider session without earlier thread context, like `/clear`. It never steers. Use it only for a requested context reset, not a routine continuation. `steer` and `restart` require an eligible active turn; after a race to idle, re-read and choose the appropriate send mode.
- Files or images: call `t3_attachment_prepare_upload`, then POST the exact bytes to its returned `uploadUrl`, or resolve `relativeUrl` against that MCP server's origin on older versions. Use the returned attachment ID and file metadata in `t3_thread_send_attachments`. This tool has no retry key or environment selector; inspect the thread after an uncertain result instead of resending blindly. Acceptance does not prove the provider read the file.
- Queued messages: `t3_queue` with `action` `list`, `read`, `edit` (new `text`), `cancel`, `reorder` (`beforeRunId`, or null for the end) or `promote_to_steer` (into the active `targetRunId`). Writes fail once a message has left the queue.

## 6. Tidy a thread

- Rename: `t3_thread_update` with `action: "rename"` and `title`, or `action: "regenerate_title"`.
- Pin, snooze (`snoozedUntil`), settle, archive or mark unread: `t3_thread_organize`. A failed turn or a queued message leaves a thread active even after settling.

## Wait and read the result

- Use the direct `t3_thread_wait` tool when available. Pass the `runId` returned by launch/send/interrupt to wait for that specific run. Without it, the tool pins the latest run at call time; an idle thread returns immediately. Terminal states include `completed`, `failed`, `interrupted`, `cancelled`, and `rolled_back`.
- A timeout does not cancel work. If the result supplies `next`, follow it and end the turn for its wake-up. Without `next`, call wait again when needed. Do not replace this with `sleep`, status polling, Monitor, or ScheduleWakeup.
- `untilDelegatedWorkSettled: true` also waits for delegated and background work; `resultRun` identifies the final answer's run. Read the result from that run rather than assuming the selected run's progress text is final.
- Read new timeline items with the saved `afterPosition`. Report failures and outstanding work. A successful send only means T3 accepted a message, and a completed run does not prove the requested task succeeded.

When work is waiting on PR checks or reviews, use `watch_pull_request` and end the turn. It does not wake for a plain push. Call `unwatch_pull_request` when handing the work back. Do not use thread wait or repeated GitHub checks as a PR watcher.

## Agents outside T3

Outside agents use the environment's HTTP `/mcp` endpoint with OAuth. Get the URL from T3's "Use T3 Code in another app (MCP)" wizard or "Copy MCP URL". Hosted agents need an internet-reachable route such as T3 Connect. Local agents can use HTTPS or localhost; plain HTTP on a LAN address cannot complete sign-in.

Current T3 Connect sign-in uses account approval without a pairing code. Direct environment sign-in and older environments may still use a one-time code from the wizard or `t3 auth pairing create`. Follow the documented sign-in flow; do not request codes or tokens in ordinary chat.

Without a calling thread, pass explicit `projectId` or `scratch: true` for launch and explicit `threadId` for thread tools. Use `t3_thread_launch` plus read/wait, not `create_threads` or `delegate_task`. Thread-scoped operations such as secret requests and worktree handoff are unavailable to outside agents. Preserve the connection's permission ceiling.

## Rules

- Act on threads the user named or clearly meant. Ask only when target ambiguity or a missing decision prevents the requested action. Search discovery alone does not require extra confirmation.
- Report what actually happened: the final run status, the model `t3_thread_configure` reads back, the reply you read. A tool returning success only means T3 accepted the request.
- Never edit T3's databases or session files directly. Use these tools.
