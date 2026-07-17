# Life Tracker

A single-page personal life tracker (habits, tasks, money, sleep) that runs as a static site on GitHub Pages. One `index.html`, no build step, no frameworks, no dependencies. All data is stored as a single `data.json` in a **separate private GitHub repo** of yours, read and written from the browser via the GitHub Contents API.

## Setup

### 1. Create the private data repo

1. On GitHub, create a new **private** repository, e.g. `life-data`.
2. Initialize it with any file (a README is fine) so the default branch exists. The app creates `data.json` itself on first sync.

### 2. Create a fine-grained PAT

1. GitHub → Settings → Developer settings → **Fine-grained personal access tokens** → Generate new token.
2. **Repository access:** "Only select repositories" → pick your data repo (e.g. `life-data`) and nothing else.
3. **Permissions:** Repository permissions → **Contents: Read and write**. Nothing else.
4. Set an expiration you're comfortable with and generate. Copy the `github_pat_…` value.

> The token is stored in your browser's localStorage only and is sent only to `api.github.com`. Since it's scoped to Contents on one private repo, the blast radius if leaked is that one repo.

### 3. Deploy this app to GitHub Pages

1. Put `index.html` in a repo (this one). It can be public — it contains no secrets.
2. Repo → Settings → **Pages** → Source: "Deploy from a branch" → pick your branch (e.g. `main`) and `/ (root)` → Save.
3. After a minute the app is live at `https://<username>.github.io/<repo>/`.

### 4. First run

Open the Pages URL. The setup screen asks for:

- **GitHub username** — the owner of the data repo
- **Data repo name** — e.g. `life-data`
- **Fine-grained PAT** — from step 2

All three are kept in localStorage. Change them any time via the ⚙︎ settings screen. You'll repeat this once per browser/device.

## Using it

- **Today** (default): today's habit check-offs, tasks due/overdue, and a quick entry for last night's sleep.
- **Habits**: define habits with a target frequency; check off daily; see current streak and a last-7-days grid.
- **Tasks**: add/complete/delete, optional due date, incomplete-first sorting.
- **Money**: log contributions/expenses/notes with date, amount, label; running list plus current-month net total.
- **Sleep**: log bedtime/wake time (duration is computed, overnight handled) and optional 1–5 quality; last-7-days list with average duration.

### Syncing

The header shows sync status (**synced / saving / error**). Edits are batched: the app commits ~2.5 s after your last change, one commit per batch — or immediately via "Sync now" in settings. If a write conflicts (stale sha / 409), the app refetches, does an append-only merge by entry id and timestamp, and retries once; it never silently overwrites. If a write fails (e.g. offline), changes are queued in localStorage and pushed on the next load or when the connection returns — tap the error badge to retry manually.

## data.json schema

```json
{
  "habits": {
    "defs": [
      { "id": "m1abc-x7k2q9", "name": "Exercise", "freq": 7, "ts": "2026-07-17T08:00:00.000Z" }
    ],
    "checks": [
      { "id": "m1abd-p3n8r2", "habitId": "m1abc-x7k2q9", "date": "2026-07-17", "ts": "2026-07-17T08:01:00.000Z" }
    ]
  },
  "tasks": [
    { "id": "m1abe-k9w4t1", "title": "Renew passport", "due": "2026-07-20", "done": false, "ts": "2026-07-17T08:02:00.000Z" }
  ],
  "money": [
    { "id": "m1abf-z2q7v5", "date": "2026-07-17", "type": "expense", "amount": 12.5, "label": "Lunch", "ts": "2026-07-17T12:30:00.000Z" }
  ],
  "sleep": [
    { "id": "m1abg-h6s3m8", "date": "2026-07-16", "bed": "23:30", "wake": "07:10", "quality": 4, "ts": "2026-07-17T07:15:00.000Z" }
  ]
}
```

Notes:

- Every entry has a unique `id` and an ISO 8601 `ts` (last-modified timestamp). On merge conflicts, entries are unioned by `id`; for the same `id`, the newer `ts` wins.
- `habits.defs[].freq` is target check-offs per week (7 = daily).
- Deletions are tombstones: deleted entries get `"deleted": true` rather than being removed, so append-only merges never resurrect them.
- `tasks[].due` is `YYYY-MM-DD` or `null`. `money[].type` is `contribution` | `expense` | `note` (notes don't count toward totals). `sleep[].date` is the "night of" date; `quality` is 1–5 or `null`.

## Out of scope (v1)

Charts, reminders/notifications, AI features, auth beyond the PAT, multi-user, service workers.
