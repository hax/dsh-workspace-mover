# Local fork notes

This checkout tracks upstream `PianoPrince/dsh-workspace-mover`; `main` is based on
**2.4.5** (our #16 / #18 / #20 were merged there) plus one local patch.

## Local patch: a scheduled session stays movable

Upstream 2.4.5 treats every non-`turn` `workspace/session-activity` report as
blocking, including `schedule`. A session bound to an active timer therefore has to
have its task paused first, moved, and resumed — workable, but three steps the mover
does not explain.

The three kinds differ:

- `job` / `subagent` fix their working directory at start, so they keep writing under
  the old path after a move — blocking them is right;
- `schedule` addresses the session by id and delivers into it wherever it lives, so
  it can follow a move.

The patch classifies instead of blocking everything:

- `turn` — the existing busy / stop-and-move path;
- `schedule` — allowed for move, undo and repoint; **delete blocks it**, because the
  timer would outlive the removed id (`assertNoScheduledSession` wraps the check);
- `job`, `subagent` and unknown kinds — still block.

## Local patch: a delivery waits for an in-flight move

A delivery resolves its target agent through `schedule/resolve-agent` and then
resumes the Session, which would race a move's header rewrite and relocation. The
patch answers that waterfall with a wait on the mover's existing `session:<id>` lock —
no second registry, no timeout: a move either finishes or fails and rolls back, both
bounded local file operations, and the delivery is postponed rather than lost.
`repoint` now takes the same per-session lock while it rewrites and relocates each
session, so it is covered too.

## Upstream

Do not send these patches upstream as-is: the schedule allowance re-litigates a
decision the maintainer made in 2.4.5. If it should go upstream, discuss first; the
branch `proposal/schedule-follows-move` carries both changes plus tests for that
conversation.

## Syncing

```sh
git fetch origin
git rebase origin/main        # conflicts expected in lib/index.js, client/client.js, tests
npm test && DSH_TEST_NODE_MODULES=<dsh>/node_modules npm run test:installed-host
```
