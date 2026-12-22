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

## Soft-verified status (heuristic, Dec 2026)

Read-only heuristic scan of 30 additional major repos on 2026-12-22: an open PR from an **outside author** (non-member, non-bot) within the last 60 days counts as evidence a repo still accepts outside PRs (`PROBABLY OPEN (soft)`); no such PR in the window is `UNKNOWN (soft)` — not evidence of restriction. These rows are heuristics, not probes; the table above remains the live-verified set.

| Repository | Status (soft) | Evidence (latest outside PR #author+date) | AI policy note |
|---|---|---|---|
| `pallets/flask` | UNKNOWN (soft) | none in window (3 open PRs, all maintainer/bot authors) | no AI mention in CONTRIBUTING / AI_POLICY |
| `psf/requests` | UNKNOWN (soft) | none in window (latest outside PR #7579 @spydix 2026-07-11, >60d old; 50 open PRs) | .github/AI_POLICY.md: # Generative AI / LLM Policy<br>.github/CONTRIBUTING.md: as well as our [AI Policy](/.github/AI_POLICY.md). |
| `numpy/numpy` | PROBABLY OPEN (soft) | #33806 @filipecosta90 (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `scipy/scipy` | PROBABLY OPEN (soft) | #27363 @miit-daga (2026-12-22) | CONTRIBUTING.rst: 3. That your submission is compatible with SciPy's **AI policy**, |
| `pandas-dev/pandas` | PROBABLY OPEN (soft) | #73182 @shreya-learn-explores (2026-12-22) | doc/source/development/contributing.rst: .. _contributing.ai: |
| `matplotlib/matplotlib` | PROBABLY OPEN (soft) | #32842 @Jivhesh (2026-12-22) | doc/devel/contribute.rst: .. _generative_ai: |
| `scikit-learn/scikit-learn` | PROBABLY OPEN (soft) | #35831 @BabaSanfour (2026-12-22) | doc/developers/contributing.rst: ### ⚠️ NOTE FOR AI TOOLS AND THEIR USERS: Opening a PR on scikit-learn requires |
| `tqdm/tqdm` | PROBABLY OPEN (soft) | #2015 @Iceland26 (2026-12-22) | CONTRIBUTING.md: - AI-assisted commits should be clearly marked ([author](https://git-scm.com/docs/git-commit#Documentation/git-commit.txt---authorauthor), [Co-authored-by](https://docs.github.com/en/pull-requests/how-tos/commit-changes/ |
| `Textualize/rich` | UNKNOWN (soft) | none in window (latest outside PR #4157 @PierreLapolla 2026-06-05, >60d old; 50 open PRs) | AI_POLICY.md: AI generated code is accepted in this project, but the description must include a message written by a human. If you are not able to respond to a review then do not submit a PR.<br>CONTRIBUTING.md: See also [AI_POLICY.md](https://github.com/Textualize/rich/blob/master/AI_POLICY.md) if you will be using AI. |
| `fastapi/fastapi` | PROBABLY OPEN (soft) | #16998 @Adryian4ik (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `pydantic/pydantic` | PROBABLY OPEN (soft) | #14629 @Satvik-19 (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `celery/celery` | PROBABLY OPEN (soft) | #11302 @ewwhardik (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `aio-libs/aiohttp` | PROBABLY OPEN (soft) | #14914 @AyushRajSinghParihar (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `httpie/cli` | PROBABLY OPEN (soft) | #2035 @savealamb (2026-12-21) | no AI mention in CONTRIBUTING / AI_POLICY |
| `psf/black` | PROBABLY OPEN (soft) | #5931 @0xrichardlu (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `astral-sh/ruff` | PROBABLY OPEN (soft) | #32202 @ntBre (2026-12-22) | CONTRIBUTING.md: ## Use of AI |
| `pytest-dev/pytest` | PROBABLY OPEN (soft) | #15712 @M-Colley (2026-12-22) | CONTRIBUTING.rst: AI/LLM-Assisted Contributions Policy |
| `sphinx-doc/sphinx` | PROBABLY OPEN (soft) | #14984 @Rishabh4321 (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `pypa/pip` | PROBABLY OPEN (soft) | #14542 @ipulbugbounty-coder (2026-12-20) | AI_POLICY.md: # Generative AI / LLM Policy<br>.github/CONTRIBUTING.md: Contributors wishing to use LLM tools should be aware of, and follow, our [AI Policy][ai]. |
| `python-poetry/poetry` | PROBABLY OPEN (soft) | #11382 @harithnabilf (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `astral-sh/uv` | PROBABLY OPEN (soft) | #24132 @Daredaevil (2026-12-20) | CONTRIBUTING.md: ## Use of AI |
| `django/django` | PROBABLY OPEN (soft) | #22523 @sg12 (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `pallets/werkzeug` | PROBABLY OPEN (soft) | #3357 @alanhamlett (2026-12-01) | no AI mention in CONTRIBUTING / AI_POLICY |
| `encode/uvicorn` | PROBABLY OPEN (soft) | #3251 @MarcoGorelli (2026-11-03) | AI_POLICY.md: # AI Policy |
| `tiangolo/typer` | PROBABLY OPEN (soft) | #2056 @gaby (2026-12-17) | no AI mention in CONTRIBUTING / AI_POLICY |
| `urllib3/urllib3` | PROBABLY OPEN (soft) | #5474 @kaushalrog (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `python/cpython` | PROBABLY OPEN (soft) | #164311 @wsfulton (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `NodeBB/NodeBB` | PROBABLY OPEN (soft) | #15283 @shmuel4 (2026-12-22) | no AI mention in CONTRIBUTING / AI_POLICY |
| `denoland/deno` | PROBABLY OPEN (soft) | #37403 @aaqilmohamedkt (2026-12-21) | .github/CONTRIBUTING.md: > **AI-assisted contributions:** If you use AI tools (e.g. Copilot, ChatGPT, |
| `microsoft/TypeScript` | PROBABLY OPEN (soft) | #66033 @sinanbekar (2026-12-21) | CONTRIBUTING.md: ## AI Usage |

Help hard-verify the `UNKNOWN (soft)` rows (flask, requests, rich) — see [Contributing](#contributing).

## Badge

Want the current status visible from your own README? Embed the badge:

```markdown
[![Are PRs Welcome?](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Rishabh4321/are-prs-welcome/main/status.json)](https://github.com/Rishabh4321/are-prs-welcome)
```

renders as:

[![Are PRs Welcome?](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Rishabh4321/are-prs-welcome/main/status.json)](https://github.com/Rishabh4321/are-prs-welcome)
