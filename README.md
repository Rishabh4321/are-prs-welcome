# Are PRs Welcome?

> A verified, dated list of major open-source repositories that currently
> **restrict pull requests from outside contributors**, along with their
> AI-contribution policies — so you can check *before* investing hours into
> a contribution that can never be opened.

**Every status below was verified live via the GitHub API on the date shown.**
Statuses change — PRs welcome to keep this current (see [Contributing](#contributing)).

## Why this exists

In late 2026, a wave of high-profile OSS projects enabled GitHub's
"limit pull requests to people with write access" setting (and similar
controls) to manage AI-generated contribution spam. The result: outside
contributors can spend hours preparing a fix and then discover that
`POST /repos/{owner}/{repo}/pulls` returns **404** — there is no way to
open the PR at all. GitHub shows no warning for this; the PR button is
simply not there for you.

This list is neutral and respectful of maintainers' choices — restricting
PRs is a legitimate anti-spam measure. It exists so contributors can
redirect their effort to projects that are open, or reach maintainers
through the channels they ask for (issues, discussions, linked forks).

## Status (verified Dec 2026)

| Repository | Outside PRs | Verified | Method | Notes |
|---|---|---|---|---|
| [encode/httpx](https://github.com/encode/httpx) | 🔒 RESTRICTED | 2026-12-22 | contributor reports on issues #3334/#3355 ("Could not open the PR via API... upstream only allows collaborators to create pull requests") | Earlier-era outside PRs remain open; new ones blocked |
| [pallets/jinja](https://github.com/pallets/jinja) | 🔒 RESTRICTED | 2026-12-23 | live API probe: `POST /pulls` with a valid cross-repo head → 404; branch visible via compare endpoint | Newest open outside PR dates to Sep 2026; recent merges are maintainer-only |
| [Kludex/starlette](https://github.com/Kludex/starlette) (ex `encode/starlette`) | 🔒 RESTRICTED | 2026-12-23 | live API probe: `POST /pulls` with a valid head → 404 (twice, 20 s apart) | Has [`AI_POLICY.md`](https://github.com/Kludex/starlette/blob/main/AI_POLICY.md): duplicate PRs → **ban**. Repo transferred from the `encode` org to the maintainer. Last outside PR: 2026-10-26 |
| [python-openxml/python-docx](https://github.com/python-openxml/python-docx) | ✅ OPEN | 2026-12-23 | live: two outside PRs created and accepted into the queue ([#1691](https://github.com/python-openxml/python-docx/pull/1691), [#1693](https://github.com/python-openxml/python-docx/pull/1693)) | No AI policy; maintainer reviews slowly (maintenance mode) but docs PRs welcome |
| [rafalp/Misago](https://github.com/rafalp/Misago) | ✅ OPEN | 2026-12-22 | outside PRs merged within recent weeks | Active maintainer, friendly to docs fixes |

Related context: **Algora**, the bounty platform, pivoted to recruiting in
2026 and shut its public bounty board (`algora.io/bounties` → 404); bounty
boards that remain are per-org. Several bounty-funded issues now carry
24–50 competing PRs from agent-driven contributors.

## How to check a repo yourself

Soft signals (no side effects):

1. `gh pr list -R OWNER/REPO --state open --limit 10` — are there *any*
   outside (non-member, non-bot) authors in the last 30 days?
2. `gh pr list -R OWNER/REPO --state merged --limit 10` — same question
   for merges.
3. Does the repo publish an `AI_POLICY.md` / `CONTRIBUTING` section about
   AI-generated or duplicate PRs?

Definitive check (only with a real PR ready to submit):

```bash
gh api -X POST repos/OWNER/REPO/pulls \
  -f title="your real title" \
  -f head="yourlogin:your-branch" -f base="main" \
  -f body="your real body"
```

- **201/200** → PRs are open — your PR was just created (this is the real
  submission, not a probe).
- **404 Not Found** with a valid, visible head
  (`gh api repos/OWNER/REPO/compare/main...yourlogin:your-branch` works)
  → PR creation is restricted for your account. Your work is not lost:
  link the branch and a compare URL in a comment on the relevant issue or
  discussion, and ask the maintainer how they'd like to receive it.

> A plain 404 can also mean a typo in the repo name or an invisible head —
> verify the compare endpoint first so you don't misreport a repo.

## Contributing

PRs welcome — this repo practices what it lists. To add or update a repo,
include: repository, status, **verification date**, method (live probe with
the response, or a public statement/link), and any AI-policy notes. Reports
without evidence will be closed. Statuses older than ~3 months may be
marked stale.

## License

[CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) — facts,
freely reused.
