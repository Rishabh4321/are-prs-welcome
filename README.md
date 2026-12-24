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

"Inferred" rows were not probed with a real pull request: they come from activity (people keep
opening issues, but no outside contributor has opened a pull request for months). Treat them as
likely, and correct them with evidence if you know better.

| Repository | Outside PRs | Verified | Method | Notes |
|---|---|---|---|---|
| [pallets/jinja](https://github.com/pallets/jinja) | 🔒 RESTRICTED | 2026-12-23 | live API probe: `POST /pulls` with a valid cross-repo head → 404; branch visible via compare endpoint | Newest outside PR dates to 2026-09-17; recent merges are maintainer-only |
| [Kludex/starlette](https://github.com/Kludex/starlette) (ex `encode/starlette`) | 🔒 RESTRICTED | 2026-12-23 | live API probe: `POST /pulls` with a valid head → 404 (twice, 20 s apart) | Has [`AI_POLICY.md`](https://github.com/Kludex/starlette/blob/main/AI_POLICY.md): duplicate PRs → **ban**. Repo transferred from the `encode` org to the maintainer. Last outside PR: 2026-11-03 |
| [colinhacks/zod](https://github.com/colinhacks/zod) | 🔒 RESTRICTED | 2026-12-24 | public statement in [issue #6864](https://github.com/colinhacks/zod/issues/6864) ("PRs are restricted to collaborators"); none of the last 100 PRs is from an outside contributor | Ships an `AGENTS.md`; contributors now post patches as fork commits linked from issues |
| [pallets/flask](https://github.com/pallets/flask) | 🔒 RESTRICTED (inferred) | 2026-12-24 | [pr-radar](https://github.com/Rishabh4321/pr-radar): no outside PR since 2026-09-13 while issues keep arriving; only members since | Same timing as jinja |
| [pallets/click](https://github.com/pallets/click) | 🔒 RESTRICTED (inferred) | 2026-12-24 | pr-radar: no outside PR since 2026-09-16 while issues keep arriving | Same timing as jinja |
| [Textualize/rich](https://github.com/Textualize/rich) | 🔒 RESTRICTED (inferred) | 2026-12-24 | pr-radar: no outside PR since 2026-06-06; issues opened through 2026-12-20; only members/collaborators open PRs | Has AI rules in its contribution docs |
| [encode/httpx](https://github.com/encode/httpx) | ✅ OPEN (again) | 2026-12-24 | outside contributors opened PRs on 2026-12-22, 12-23 and 12-24 (e.g. #3979, #3985, #3989) | Was restricted earlier in December (contributor reports on #3334/#3355); the restriction has been lifted |
| [python-openxml/python-docx](https://github.com/python-openxml/python-docx) | ✅ OPEN | 2026-12-23 | live: two outside PRs created and accepted into the queue ([#1691](https://github.com/python-openxml/python-docx/pull/1691), [#1693](https://github.com/python-openxml/python-docx/pull/1693)) | No AI policy; maintenance mode, so merges are slow (3 of the last 99 closed outside PRs merged) |
| [rafalp/Misago](https://github.com/rafalp/Misago) | ✅ OPEN, no AI PRs | 2026-12-24 | outside PRs still opened (2026-12-21) | CONTRIBUTING: "AI tools for checking code or researching solutions" are fine, but "the project is not vibecoded and AI PRs will be rejected" |

Related context: **Algora**, the bounty platform, pivoted to recruiting in
2026 and shut its public bounty board (`algora.io/bounties` → 404); bounty
boards that remain are per-org. Several bounty-funded issues now carry
24–50 competing PRs from agent-driven contributors.

## Automated snapshot

The table below is generated with [pr-radar](https://github.com/Rishabh4321/pr-radar), an MCP
server and CLI that checks a repository's AI policy, how many recently closed outside pull
requests were merged, and whether pull request creation looks limited to collaborators. It is a
starting point, not a verdict on the projects: "caution" often only means the repository has AI
rules you should read first.

| Repository | Verdict | Outside PRs merged (last closed) | Newest outside PR | PR creation | AI policy |
|---|---|---|---|---|---|
| [encode/httpx](https://github.com/encode/httpx) | ✅ go | 17/76 | 2026-12-24 | open | none found |
| [pallets/jinja](https://github.com/pallets/jinja) | ⛔ stop | 0/100 | 2026-09-17 | 🔒 likely collaborators-only | none found |
| [Kludex/starlette](https://github.com/Kludex/starlette) | ⛔ stop | 7/58 | 2026-11-03 | 🔒 likely collaborators-only | AI rules |
| [colinhacks/zod](https://github.com/colinhacks/zod) | ⛔ stop | 10/20 | – | 🔒 likely collaborators-only | agent guidance |
| [python-openxml/python-docx](https://github.com/python-openxml/python-docx) | ⚠️ caution | 3/99 | 2026-12-24 | open | none found |
| [rafalp/Misago](https://github.com/rafalp/Misago) | ⛔ stop | 3/23 | 2026-12-21 | open | bans AI |
| [OpenAPITools/openapi-generator](https://github.com/OpenAPITools/openapi-generator) | ✅ go | 51/52 | 2026-12-24 | open | none found |
| [vega/vega](https://github.com/vega/vega) | ✅ go | 29/38 | 2026-12-24 | open | none found |
| [pypa/pip-audit](https://github.com/pypa/pip-audit) | ⚠️ caution | 3/55 | 2026-12-23 | open | none found |
| [google/adk-python](https://github.com/google/adk-python) | ⚠️ caution | 0/83 (+11/15 via commit) | 2026-12-24 | open | AI rules |
| [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | ⛔ stop | 16/30 | 2026-12-21 | open | bans AI |
| [sqlalchemy/sqlalchemy](https://github.com/sqlalchemy/sqlalchemy) | ⛔ stop | 10/90 (+1/15 via commit) | 2026-12-24 | open | bans AI |
| [psf/black](https://github.com/psf/black) | ✅ go | 60/87 | 2026-12-24 | open | none found |
| [jazzband/pip-tools](https://github.com/jazzband/pip-tools) | ✅ go | 71/86 | 2026-12-23 | open | none found |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | ✅ go | 39/73 | 2026-12-24 | open | none found |
| [python-poetry/poetry](https://github.com/python-poetry/poetry) | ✅ go | 30/71 | 2026-12-24 | open | none found |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | ⚠️ caution | 1/34 | 2026-12-23 | open | none found |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | ⚠️ caution | 10/58 | 2026-12-24 | open | agent guidance |
| [Textualize/rich](https://github.com/Textualize/rich) | ⛔ stop | 27/75 | 2026-06-06 | 🔒 likely collaborators-only | AI rules |
| [pallets/flask](https://github.com/pallets/flask) | ⛔ stop | 2/97 | 2026-09-13 | 🔒 likely collaborators-only | none found |
| [pallets/click](https://github.com/pallets/click) | ⛔ stop | 1/46 | 2026-09-16 | 🔒 likely collaborators-only | none found |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | ⚠️ caution | 1/39 | 2026-12-24 | open | AI rules |
| [eslint/eslint](https://github.com/eslint/eslint) | ⚠️ caution | 50/75 | 2026-12-24 | open | AI rules |
| [vitejs/vite](https://github.com/vitejs/vite) | ⚠️ caution | 20/50 | 2026-12-24 | open | AI rules |
| [prettier/prettier](https://github.com/prettier/prettier) | ⚠️ caution | 14/44 | 2026-12-24 | open | AI rules |
| [axios/axios](https://github.com/axios/axios) | ✅ go | 29/66 | 2026-12-24 | open | agent guidance |
| [nodejs/undici](https://github.com/nodejs/undici) | ✅ go | 19/71 | 2026-12-24 | open | none found |
| [chartjs/Chart.js](https://github.com/chartjs/Chart.js) | ✅ go | 42/49 | 2026-12-24 | open | none found |
| [sindresorhus/ky](https://github.com/sindresorhus/ky) | ✅ go | 23/43 | 2026-06-26 | open | agent guidance |
| [yaml/go-yaml](https://github.com/yaml/go-yaml) | ✅ go | 37/55 | 2026-12-21 | open | agent guidance |

_Generated by [pr-radar](https://github.com/Rishabh4321/pr-radar) on 2026-12-24._

Regenerate it with:

```bash
git clone https://github.com/Rishabh4321/pr-radar && cd pr-radar && npm install && npm run build
GITHUB_TOKEN=... node dist/cli.js encode/httpx pallets/jinja colinhacks/zod > snapshot.md
```

## How to check a repo yourself

Soft signals (no side effects):

0. Run [pr-radar](https://github.com/Rishabh4321/pr-radar) (`node dist/cli.js OWNER/REPO`), or give it to your coding agent as an MCP server.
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
