# Codex orchestration

Use the tools available in the current runtime and their current schemas. Visible worker chats are user-owned; subagents support bounded tasks inside a chat.

## Chat names

Use `🐙 <Project>` for the orchestrator and pin it when authorized. Honor the user's explicit naming choices.

### Worker names

Name worker chats `🐝 <project>: <assignment>`, using the same agreed project name. Apply the prefix once and keep the assignment title through implementation and review corrections.

## Establish identities and authority

Record returned chat IDs and hosts; a title is not an identity or authority to manage a chat.

Record the user's standing authorization for project messages in both directions between the orchestrator and every worker it creates. Carry that grant and its verifiable human source into worker briefs; reuse it for assignments, steering, questions, blockers, and reports without repeated approval. Recover the original human instruction if its source is missing. Keep chat creation, worktree setup, and communication with unrelated chats within their separately applicable tool permissions.

## Create and retain workers

Call `list_projects` before creating a repository chat and use the returned Codex project ID, not a Linear project ID. Use `create_thread` with a worktree target when explicitly authorized. Honor the user's requested starting state and account for uncommitted work; do not assume setup copies it.

Creation is asynchronous. Resolve a queued client ID to a ready chat ID before messaging it, confirm startup with a compact status observation, and record its checkout and branch. Include the required created-thread directive in the user-facing response after creation.

The worker verifies its root, branch, and starting state before editing. Give each writer its own checkout. Pass absolute paths and explicit command working directories to subagents because they inherit the parent directory. Reviewers must see the exact head and any uncommitted patch. Give them an isolated checkout when they execute checks, create repros, or need a stable snapshot while implementation continues.

Keep a PR's owner while the PR is open, including after CI turns green or the user marks it ready. For a finished assignment, verify the PR state with its host. If merged or closed, call `set_thread_archived` with the recorded worker chat ID, host, and `archived: true`. Confirm the returned ID and archived state. Keep archived chats archived unless the user requests restoration or continuing that specific owner requires it. Preserve artifacts and unfinished work before any replacement.

## Communicate and observe

For subagents, use native completion delivery and collaboration messages for earlier blockers. For visible chats, use `send_message_to_thread` under the standing project communication grant. The worker reads the grant's human source carried in its brief, and sends directly to its recorded orchestrator; the orchestrator sends directly to its recorded workers. Do not ask for new approval for covered messages. Workers send meaningful milestones, blockers, and completion as they occur. If the tool cannot verify or accept the grant, the worker records its report in its own chat and identifies the delivery blocker.

Use a compact status snapshot to confirm startup. After startup, rely on worker reports and end the turn once independent work is dispatched. Use a bounded `wait_threads` call with the recorded host and cursor only when another assignment is blocked on that worker's result. For a user status request or a concrete stall, use an immediate snapshot. Read bounded chat history when a report lacks evidence or the user's actual instruction is needed. Inspect current artifacts before accepting a result or replacing a stalled owner. Read back an uncertain mutation before retrying it.

Keep one monitor per PR or live check. The worker owns `babysit`; the orchestrator observes changed outcomes and dependencies. A readiness notification ends that monitoring pass and leaves the worker available for future corrections.

## Continue deliberately

The worker sends a direct report to resume the orchestrator after it yields. Verify that the runtime supports that delivery before promising automatic resumption. If delivery is unavailable, record the worker chat, the expected report, and the next action for the user's next turn. Preserve the PR owner for direct user steering.
