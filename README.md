# mailer-cron

Drives the scheduler for [internal-mailer](https://github.com/arnabara4/internal-mailer)
(private repo — no application code lives here on purpose).

Vercel Hobby cannot run cron more often than once a day, on *any* number of
projects — that floor is plan-wide, not per-project. This repo's only job is to
call the app's two cron endpoints on a real schedule:

| Workflow | Calls | Every |
|---|---|---|
| `tick.yml` | `POST /api/cron/tick` | 5 min (GitHub Actions' floor) |
| `poll.yml` | `POST /api/cron/poll` | 10 min |

Public deliberately: GitHub Actions minutes are free and unmetered on public repos
with standard runners; a private repo at this frequency would burn its whole
monthly free-minutes budget in about three days. Nothing sensitive lives here —
`CRON_SECRET` is a repo secret (never printed in logs) and `APP_BASE_URL` is a
public URL either way.

Trigger a run by hand from the Actions tab (`workflow_dispatch`) any time.
