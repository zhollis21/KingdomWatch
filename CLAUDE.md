# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Conventions for the whole repo live in `AGENTS.md`, imported here because Claude Code does not read it by itself when a `CLAUDE.md` exists:

@AGENTS.md

Rules for one area live in `.claude/rules/` and load when a matching file is opened. If one that applies is not in context, read it.

## Claude-Specific Notes

- **Presenting options**: Always use the `AskUserQuestion` popup tool when presenting 2+ choices. Never list options in plain text.
- **Hooks** (`.claude/settings.json`, scripts in `.claude/hooks/`): every session start checks out the art submodule (`Game/Assets/Art`) in every worktree where it is empty, from the main checkout's copy, when that has the art (no download, and nothing in the main checkout itself). It covers every worktree because the app runs the hook against the main checkout even for a session in a new worktree (#193). Every run appends a line to `init-art.log` in the shared `.git` folder, with UTC times (#98); after changing the hook, run `pwsh .claude/hooks/Test-InitArt.ps1`. Searches into `Library/`, `Temp/` or `obj/`, and recursive shell `grep`/`find` over the repo root or `Game/` that don't exclude Library, are refused. When a reply ends with `.cs` changes in Core, Core.Tests or Harness, the solution is built in Release, and a failing build must be fixed before handing back (or reported, if it still fails). The same goes for `.cs` changes under `Game/Assets`: Unity compiles them headless (a minute or two). When it can't (the Editor has the project open, or Unity isn't installed), the first stop is blocked with the reason, so the reply says the view went unchecked. Review or switch them off with `/hooks`; after changing the search block, run `pwsh .claude/hooks/Test-BlockUnitySearch.ps1`.
- **Branches in cloud sessions**: Work goes on a `feature/<issue#>-<short-slug>` branch cut from `origin/main`, even when the session names a designated `claude/...` branch. Don't ask which to use — this is the standing preference.
