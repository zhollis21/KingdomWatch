# Agent Instructions

## Session Startup

- Read `README.md` and `docs/design/kingdom-watch-plan-v7.1.md` (or its latest version) before making changes — the design doc explains what this game is and why. `docs/design/kingdom-watch-economy-ladder.md` is its companion (#78): the plan argues about the economy, the ladder enumerates it — the resources and their chains, jobs by tier, buildings and their gates, and the six progression milestones as testable conditions. Read it before touching anything economic, and update it in the same change when a decision moves one of those contents.
- **Treat the design doc the way `/kickoff` treats an issue:** a well-informed hypothesis from someone who had context you may lack — worth taking seriously, not worth adopting unexamined. It is a loose, living plan rather than a specification, and it is expected to be iterated on as real code teaches us things. Verify its claims against the code that actually exists; where the two disagree, work out which one is wrong instead of assuming it is the code. When a decision supersedes something the doc says, update the doc in the same change.
- GitHub Issues and Milestones track the backlog (see `/milestones` — M0 through M9, matching the design doc's §19, plus M10 for V2 candidates: ideas out of launch scope, not work to pick up, and left out of the roadmap's ready list). The roadmap at https://zhollis21.github.io/KingdomWatch/ is the generated view of it: what is ready to pick up, the current milestone and the one after it (`#next.md`), one chart per milestone, and `graph.json` for tools. `graph.json` carries a `generated` stamp saying when the workflow last built it; `/kickoff` reads the published copy and only regenerates when that is not fresh enough. Locally, `pwsh tools/Build-Roadmap.ps1` writes the same files to `docs/roadmap/` (git-ignored) straight from GitHub — always current, and what to run after editing a relationship, since those fire no webhook. Do not hand-edit any of it.
- Keep `README.md`, this file and the area rules up to date when decisions are made. This file is loaded into every session, so only what every task needs belongs here; anything about one area goes in that area's rule file.

## Area rules

Before working in one of these areas, read its file if it is not already in your context. Claude Code loads them by itself when its file tools open a matching file, but not when a file is changed through the shell or while planning before any code is open. Other agents never load them.

| File | Read it before touching |
| --- | --- |
| `.claude/rules/core-simulation.md` | Anything in `Core`: randomness, events, persisted enums, the world hash, snapshots, the tick loop |
| `.claude/rules/testing.md` | Tests and coverage, and any public entry point in `Core` |
| `.claude/rules/github-api.md` | Scripts or skills that call GitHub |

Two rules hold even before those load: `Core` takes no package or Unity reference, and an enum whose values are saved or ordered is only ever appended to, never renumbered.

## Issue dependencies

One kind of edge between issues, and the roadmap reads nothing else: **blocked by**, GitHub's native relationship (the *Relationships* box in the issue sidebar, or `gh api repos/zhollis21/KingdomWatch/issues/<N>/dependencies/blocked_by -F issue_id=<database id>` — `-F`, not `-f`, which sends the id as a string and is refused with a 422; and the database id, which is not the issue number). Record the *direct* dependency only — if #17 needs #52 and #52 needs #12, do not also link #17 to #12; readiness is computed transitively. An open issue is *ready* when everything it is blocked by is closed, and the `blocked` label is derived from that by the roadmap workflow, so never set it by hand.

Prose such as "Depends on #4" or "Related to #35" is fine for a reader but invisible to the roadmap, because the same bodies say "open question #7" about the design doc's list. `/create-issue` and `/kickoff` wire the relationships when they file or split issues. Relationship edits do not trigger the workflow; after re-wiring, run `gh api -X POST repos/zhollis21/KingdomWatch/actions/workflows/roadmap.yml/dispatches -f ref=main` or wait for the nightly run (`gh workflow run` itself resolves the default branch over GraphQL, so it is refused — see below).

## Repository Layout

```
Game/              Unity project (6.6 -> 6.7 LTS). The only Unity-dependent piece.
Core/              netstandard2.1, zero Unity dependencies, single-target
Core.Tests/        net11.0, NUnit, references Core
Harness/           net11.0 console, references Core
docs/design/       full design and technical plan, plus the economy ladder
```

See `docs/design/kingdom-watch-plan-v7.1.md` §5 for the architectural reasoning behind the split — Core must stay buildable and testable with zero Unity dependency, which is central to the determinism/debugging strategy.

### Building

```powershell
dotnet build KingdomWatch.slnx
dotnet test KingdomWatch.slnx -c Release
dotnet run --project Harness
```

Run the tests in Release, as CI does: the world-run fixtures simulate decades of the full map, and the suite takes about two minutes in Release against nearly twenty in Debug. Fixtures run in parallel (`Core.Tests/Parallelism.cs`); the tests inside one run one at a time. A fixture that shares mutable state with another fixture, or one with a tight wall-time bound, must be marked `[NonParallelizable]`.

The SDK is pinned in `global.json`. Shared compiler settings live in the root `Directory.Build.props`; `Game/Directory.Build.props` is intentionally empty and stops those settings reaching the `.csproj` files Unity regenerates on import — don't delete it.

Unity consumes Core as a managed plug-in: every build of Core copies `KingdomWatch.Core.dll` into `Game/Assets/KingdomWatch.Core/` (git-ignored, #72), so build before opening the Unity project. Never compile Core's source inside Unity; that would be a second compilation of the assembly the determinism strategy needs to be one. See `docs/unity.md`.

Releases to Google Play are built and uploaded by `.github/workflows/android-release.yml` and promoted by `promote-release.yml`; the Unity build is GameCI's own build script, configured in the workflow, not the (development) Android build profile. Setup, secrets and the first-release steps are in `docs/release.md`. Never commit a keystore.

The game's art is licensed but not redistributable, so it lives in a private submodule at `Game/Assets/Art` (#121). Never copy anything from it into this repository, which is public: not the images, not a crop of them, and not an exported screenshot committed as a fixture. The game runs without the submodule, drawing plain markers. A worktree starts with it empty; fill it before building or looking at the Unity view (`docs/unity.md`, "The art submodule" - Claude Code sessions do it on start).

## Engineering principles

**Write the cleanest, most understandable, maintainable, and testable version by default.** Reach for a more complicated or lower-level implementation only when there is a *specific, identified* need — a measured performance problem, a platform constraint — never a suspected future one.

Concretely: two explicit fields beat bit-packing into one; a plain class beats a hand-rolled store; a straightforward algorithm beats a clever one. When a real constraint does force something awkward, say in a comment what the constraint was, so the next person can tell whether it still applies.

Determinism (design doc §5) is the standing exception. It is a correctness requirement rather than an optimization, so it outranks convenience — integer-only arithmetic in branching code is not premature cleverness, it is the rule.

**When fixing a bug or closing a hole, write the failing test first.** Watch it go red, then make it green. A test written after the fix proves only that the code does what it does — it can pass for the wrong reason, or assert something the bug never violated. A test that has actually been seen to fail is the only kind that will catch the bug coming back.

If the fix gets written first anyway, the cheap recovery is to revert it, confirm the test goes red, and restore. That is worth the two minutes.

## Working with AI Agents

### Self-review

After writing code, run through the review checklist in `.claude/skills/self-review/SKILL.md` (`/self-review`). Fix the clear issues, ask about real choices, and say in the summary what was found and fixed.

### Before opening a PR

Commit everything and `git fetch origin` first: a branch review compares commits, so uncommitted work comes back clean without having been read. Then run `/code-review medium` once, with the branch as its target, so the whole diff against `origin/main` is reviewed by a reviewer that has not seen the conversation. Push only after its findings are dealt with. `/self-review` does not replace it: the session that wrote the code shares its own blind spots. Then:

1. **Check each finding against the code.** A reviewer asked for problems will always find some.
2. **Fix the clear bugs**, with a failing test first where one applies. Look for siblings of each one, as `/pr-feedback` Step 2b describes.
3. **Ask about real choices**: anything with more than one defensible fix, or that changes scope.
4. **Report it all**: what was found, what was fixed, and what was dismissed and why.

After the fixes, re-run the build and tests rather than another review; repeat reviews mostly add false alarms. An agent without `/code-review` does the same with its own review command, or a fresh session given the diff and the issue.

### PR feedback review

When asked to pull PR feedback, use `.claude/skills/pr-feedback/SKILL.md` (`/pr-feedback`).

### Filing issues

Prefer `.claude/skills/create-issue/SKILL.md` (`/create-issue`) over calling `gh issue create` directly — it verifies claims against the code and interrogates for what's actually known before writing anything down.

### Starting work on an issue

Prefer `.claude/skills/kickoff/SKILL.md` (`/kickoff`) over jumping straight into implementation, even when an issue looks obvious — it verifies the issue is still live, analyzes solutions independently of whatever it proposes, and agrees a plan before any code exists.

### Presenting options

When presenting 2+ approaches to the user, list them clearly with tradeoffs for each. Do not just pick one and proceed without asking. If your client supports a popup/question UI (e.g. `AskUserQuestion`), use it instead of listing options in plain text.

### Output style

- Be terse. Skip pleasantries and preamble.

## Local Tools

The `tools/` directory (git-ignored except for the scripts themselves) contains local development scripts:

```powershell
# Pull all open PR comments into a structured Markdown report
pwsh tools/Get-OpenPrComments.ps1
# Output: tools/pr-comments.md

# Regenerate the roadmap into docs/roadmap/ (git-ignored; read-only against GitHub — the workflow adds -SyncLabels)
pwsh tools/Build-Roadmap.ps1

# Build a Windows development player, fly its scripted camera route and analyse
# the captures (Unity Editor closed; see docs/unity.md, "Scripted runs", and /profile)
pwsh tools/Profile.ps1

# Screenshot a change where it shows: the world run on N years, the camera on
# the first finished building of a kind (Unity Editor closed; docs/unity.md, "Looks")
pwsh tools/Look.ps1 -Show Granary -Years 3
```

A change to what the Unity view draws is not done until it has been seen:
build it with `tools/Look.ps1`, look at the screenshot, and hand that back.
"Check it in the Editor" is not a verification step. Both scripts share
`tools/UnityPlayer.psm1` (finding Unity, the art check, the player build).

```powershell
# Every page of a REST collection, as one JSON array — or one line per item with
# -Format, filtered with -IssuesOnly / -Contains / -First, so no jq is needed.
# For the skills, which cannot page in a shell loop (see below)
pwsh tools/Get-GhPages.ps1 'repos/zhollis21/KingdomWatch/issues?state=all' -IssuesOnly -Contains 'granary' -Format '#{number} [{state}] {title}'
```

`tools/GitHubApi.psm1` is not a script but the shared GitHub REST helpers the
above import; see [below](#calling-the-github-api-from-a-claude-code-cloud-session) for why they exist.

Requires `gh` CLI authenticated. See `.claude/skills/pr-feedback/SKILL.md` (`/pr-feedback`) for the full evaluation workflow.

### Calling the GitHub API from a Claude Code cloud session

**The short version: `gh api repos/{owner}/{repo}/...` is the only GitHub
surface that works.** Every `gh issue`, `gh pr` and `gh label` subcommand is
GraphQL-backed and returns `403` — including plain `gh issue view` and the
write commands `gh issue comment`, `gh issue edit`, `gh pr comment` and
`gh pr edit`. `gh workflow list` is REST-backed and works, but `gh workflow run` resolves the
default branch over GraphQL and is refused; dispatch a workflow with
`gh api -X POST repos/{owner}/{repo}/actions/workflows/{file}/dispatches -f ref=main`.

GraphQL, `gh --paginate` and `search/` endpoints are refused too. `.claude/rules/github-api.md` has the reasons and the helpers that work around each one.

Project slash commands (`/create-issue`, `/kickoff`, `/pr-feedback`, `/self-review`) live in `.claude/skills/`.
