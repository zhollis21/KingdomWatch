---
paths:
  - "tools/**"
  - ".claude/skills/**"
---

# Calling the GitHub API from a Claude Code cloud session

Cloud sessions reach GitHub through a proxy that holds the real credentials
outside the container. Its restrictions change how tooling here has to be
written, and none of them is configurable — they apply regardless of the
credentials supplied, and independently of the environment's network access
level, so setting `GH_TOKEN` to a personal token does not lift any of them.

**GraphQL is refused.** Only a pinned set of pull-request operations is served;
anything else on `/graphql` comes back `HTTP 403`. That takes with it
`gh api graphql`, the `gh` subcommands above, and anything GraphQL-only such as
Projects v2. Use REST. Review threads have no REST equivalent on
github.com, so the proxy adds its own routes — `GET  .../pulls/{n}/ccr/review_threads`
and `POST .../pulls/{n}/ccr/comments/{comment_id}/resolve` (also `/unresolve`,
`/auto_merge`, `/ready_for_review`, `/convert_to_draft`). Those are proxy-only
and key off a comment id rather than GraphQL's thread node id, and github.com
answers them with `404` — so anything built on them alone does not run off a
normal machine, and anything built on GraphQL alone does not run in a cloud
session. `Get-ReviewThreads` and `Resolve-ReviewThread` in `tools/GitHubApi.psm1`
try the `ccr/` route and fall back to GraphQL on that `404`; go through them
(or `tools/Resolve-PrThread.ps1`) rather than calling either transport directly.

**`gh --paginate` breaks past the first page.** It follows GitHub's
`Link: rel="next"`, which points at the numeric-ID form
(`/repositories/{id}/issues?...`), and the proxy rejects that form too. It
fails loudly (non-zero exit) rather than truncating silently, but it fails.
Walk pages by hand instead — `&per_page=100&page=N` until a short page arrives.

**Cross-repository endpoints are refused as well.** `search/issues` and friends
come back `403` with "sessions are bound to their configured repositories". Use
a repo-scoped endpoint and filter client-side.

The pagination restriction is the one that bites late: a collection that still
fits one page works, so tooling looks healthy right up until it does not.
`tools/GitHubApi.psm1` holds the two helpers (`Invoke-GhJson`, `Get-Paged`) so
the workaround has exactly one copy — import it rather than hand-rolling a
second. `Get-Paged` refuses a `PageSize` above 100, because GitHub silently
serves 100 for anything larger and the next short page would read as the end of
the collection. `Invoke-GhJson` also retries a 5xx or a dropped connection at
0, 3 and 10 seconds before throwing, since GitHub drops the odd read among the
roadmap's hundred-plus; any other failure throws at once.

**A skill cannot page in a shell loop.** The command-prefix allow rules those
skills are granted match the first word, so a `for … do … gh api … done` starts
with `for` and gets bounced to the interactive classifier — the same trap as
putting `-X POST` before the endpoint. `tools/Get-GhPages.ps1` exists for that:
it prints a whole collection as one JSON array, the command starts with `pwsh`,
and it throws rather than truncating when a collection outgrows its page cap.
Its `-Format` / `-Contains` / `-IssuesOnly` / `-First` filters stand in for
`jq`, which is not installed on the Windows dev machine — don't pipe it into
`jq`.

`tools/` and `.claude/skills/` are clear of all of the above; keep them that
way. A `gh issue`/`gh pr` one-liner from memory is the likely way it creeps
back in.
