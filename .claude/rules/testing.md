---
paths:
  - "Core/**"
  - "Core.Tests/**"
  - "Harness/**"
---

# Tests and coverage

Test coverage, when you want to see what is untested:

```powershell
dotnet test --coverlet --coverlet-output-format cobertura --results-directory Core.Tests/TestResults --filter "FullyQualifiedName!~CoreAssemblyContractTests"
```

Tests run on Microsoft.Testing.Platform rather than VSTest (#204): `global.json` puts `dotnet test` in that mode, and `Core.Tests` builds into an executable that runs its own tests. VSTest-style `--filter` expressions work unchanged. Two options are worth knowing while iterating: `--maximum-failed-tests 1` stops the run at the first failure instead of finishing the whole suite, and `--timeout 20m` ends a run that has hung.

The filter is load-bearing. `coverlet` instruments `KingdomWatch.Core.dll` to insert hit tracking, and the rewritten assembly picks up `System.Runtime` and `System.Threading` references — so the zero-dependency contract test fails under coverage, correctly, because the instrumented assembly is not the one that ships. CI runs the full suite uninstrumented, so nothing is skipped there. Output lands in `Core.Tests/TestResults/` (git-ignored).

There is no coverage target and no gate. Coverage is a tool for finding untested branches, not a number to hit.

**Full coverage is not the same as tested.** Coverage measures which lines *ran*, not which inputs were *considered*, so a constructor can be at 100% line and branch coverage and still accept values nobody thought about. Three rounds of review on #56 found exactly that: every finding was an invariant that was documented but not enforced, in code that coverage reported as fully covered.

So write tests against the input space, not the line count. For each public entry point, ask what a caller can actually pass rather than what the docs say they should:

- **Widening what something accepts or reports includes its documentation.** When a rule starts firing for a second case, or a type starts accepting a third kind of owner, the summary that named the first one becomes wrong in the same commit — and it is wrong in the way nobody notices, because it still reads as a sentence about the code. Three consecutive review rounds on #91 found exactly this, and on two of them the drift had been introduced by the round before, while fixing the same class. Re-read the doc of anything whose reach you changed, and audit the set rather than the line you touched.
- **Enums are the classic trap.** An enum parameter looks like the type system pins it to the declared members, but an enum is an int with names and `(EntityKind)999` casts in silently. Any public API taking an enum must reject undefined values — see `EnumGuard`.
- **Sentinels and boundaries.** Zero, negative, `MaxValue`, the empty collection, the default struct — and any state where two "is this empty/none/valid?" predicates could disagree with each other.
- **Values that bypass the guards.** A collection handed out through a read-only interface can still be downcast and mutated unless it is genuinely read-only.

A null-forgiving `!` is allowed in `Core.Tests` for the single purpose of reaching an `ArgumentNullException` guard — `new SimulationClock(null!)` — and nowhere else. Nullable reference types make the call a compile error otherwise, so without it the guard ships untested. This does not extend to `Core`, `Harness`, or to silencing a nullable warning in test setup.
