# Local fork notes

This checkout tracks upstream `PianoPrince/dsh-workspace-mover`; `main` is currently
based on **2.4.5** (our #16 / #18 / #20 were merged there) plus one local patch.

## Local patch: a scheduled session stays movable

Upstream 2.4.5 treats every non-`turn` `workspace/session-activity` report as
blocking, including `schedule`. That leaves sessions bound to an active timer
unmovable: the mover has no way to pause a schedule, so the block is a dead end.

The host's own `archiveSession({ stopActivity: true })` is not a gentler escape:
it archives and then asks `workspace/session-stop` providers to stop the work.
For jobs that means killing them; for schedules, `dsh-schedule.stopSessionTasks()`
**removes the task rows** ("deleted"), i.e. the user's timer is destroyed. So for a
move the only non-destructive handling is to let the schedule follow the session id.

The local patch classifies the reports instead:

- `turn` — handled by the existing busy / stop-and-move path;
- `schedule` — **allowed** for move, undo and repoint, with a
  `schedule-follows-session` warning (and a client toast). The timer addresses the
  session id, so it follows the session and future deliveries land in the new
  workspace;
- anything else (`job`, `subagent`, unknown kinds) — still blocks, and **delete**
  keeps blocking schedules (the timer would outlive the removed id).

Files: `lib/index.js` (`assertNoBackgroundActivity` options + call sites, batch
results carry `warnings`), `client/client.js` (locale key + toasts),
`test/e2e-sandbox.test.mjs` (the schedule test now expects a move to succeed and a
delete to be refused).

Do not send this patch upstream as-is — it re-litigates a decision the maintainer
made in 2.4.5. If it should go upstream, open a discussion first.

## Syncing

```sh
git fetch origin
git rebase origin/main        # expect conflicts only in the three files above
npm test && DSH_TEST_NODE_MODULES=<dsh>/node_modules npm run test:installed-host
```
