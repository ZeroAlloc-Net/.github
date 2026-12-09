# ZeroAlloc-Net: guidance for agents and contributors

Every ZeroAlloc-Net library makes two promises: it works under NativeAOT and trimming, and its hot path
allocates nothing. This file records what the 2026-10-11 org-wide sweep found when it checked those
promises, so the same mistakes are not made again. The sweep found no AOT breaks, but 16 of 28 repos
allocated on the hot path, and most of them had docs claiming 0 B. Search GitHub issues for "Found in the
2026-10-11 org-wide" to see every finding.

## 0. The product line

The ZeroAlloc libraries are part of Marcel Roozekrans's .NET product line, and the other products build on them.
The [product-line standards](https://github.com/MarcelRoozekrans/product-line/blob/main/standards.md) hold here
too; this guide adds what is specific to the libraries. The product line's
[catalog of building blocks](https://github.com/MarcelRoozekrans/product-line/blob/main/docs/zeroalloc.md) says which
library a product uses for which need, so add a new library there.

## 1. Know your hot path

The hot path is the operation a consumer runs repeatedly: `Send`, a cache hit, `Validate`, `Map`,
`Serialize`, a resilience call, building a REST request, a state transition, appending an event, a worker
poll. Startup, registration and configuration code are not hot path.

For a source generator, the hot path is the code it **emits**. Judge the snapshots and the generated output,
not the generator.

A worker or poll loop is hot path too, including the idle poll. A poll that allocates while doing nothing
costs memory all day.

## 2. Allocation patterns the sweep kept finding

None of these show up in a review unless you look for them. Each one shipped in at least one repo.

| Pattern | Where it hid | Instead |
|---|---|---|
| `async ValueTask` that only awaits and returns | AdoNet.Async adapters | `return new ValueTask<T>(inner.XAsync(ct));` when the method only forwards a `Task<T>` (return a forwarded `ValueTask<T>` directly). The wrapper stores a synchronous throw in the returned task; the direct return lets it, and the cancellation status of the callee, reach the caller. Keep the `async` wrapper when callers depend on either |
| `Task.WhenAll` when every task already completed | AsyncEvents, Mediator `[ParallelNotification]` | skip the await only when every task has `IsCompletedSuccessfully` (`Status == TaskStatus.RanToCompletion` on `netstandard2.0`); otherwise `await Task.WhenAll`, which also reports faults and cancellation of completed tasks |
| `TagList` / log `params object[]` built before checking `Enabled` or `IsEnabled` | Scheduling, Saga | check first, or use `LoggerMessage.Define` |
| allocating event args before checking for subscribers | Notify | copy the handler to a local, check, then allocate |
| `new Serializer()` / `new Utf8JsonWriter()` per call | Serialisation dispatcher and adapters | cache stateless instances; reuse writers with `Reset` |
| `GetString()` / `ToString()` round-trips in JSON converters | ValueObjects, Serialisation | parse and format through spans |
| `ToArray()` / `ToList()` copies between layers | EventSourcing append path, Outbox, MessagePack | pass `ReadOnlyMemory<T>` or spans through; copy once at most |
| LINQ in emitted code | Mapping nested collections | emit `for` loops |
| `yield` iterators returned from a public `GetEnumerator` | Collections Heap* types | a public struct enumerator; this is a breaking change once shipped, so do it first time |
| `Enum.IsDefined(typeof(E), value)` with a boxed value, `decimal.GetBits(value)` to read the scale | Validation | `Enum.IsDefined<E>(value)` when `value` has type `E` (.NET 5 or later, so not on .NET Framework, `netstandard2.0`, `netstandard2.1` or .NET Core 3.1); `value.Scale` for a scale read only (.NET 7 or later, never for the coefficient or sign). Keep the old call on older targets |
| re-parsing or re-reading configuration per call | Scheduling cron, Snowflake env var | parse once and cache |
| an `AsyncLocal` write per call | Mediator 6.4.2 | pass state explicitly; write only when a consumer needs it |
| a capturing lambda or method-group delegate per call | Flux `InvokeAsync(StateHasChanged)`, Mediator DI chain | cache the delegate in a field, or use a static lambda |
| a per-key object that is never removed | Saga lock manager, InMemory job store | remove on release, or keep it off the scan path; this is a leak, not only an allocation |

Inherent allocations are fine when documented: the consumer's own result object, an exception on a failure
path, a one-time cache fill.

## 3. Prove it with tests, not benchmarks run by hand

- **Every hot path has an allocation gate test.** Use `AllocationGate` from ZeroAlloc.TestHelpers and
  measure the **whole** public call. The Mediator 72 B regression shipped because its gate set the state
  outside the measured region.
- **Budgets are exact, not generous.** A 512 B budget around a 32 B cost hides the next regression. If a
  path legitimately allocates, assert that number, and comment what it is.
- **Test the generated code**, not a hand-written stand-in. Templates benchmarked a `FakeMediator`; Flux and
  Saga had no allocation test for what they emit.
- **Cover every shape.** Validation tested many rules but not `[PrecisionScale]` or `[IsInEnum]`; Mapping
  tested flat members but not nested collections. Both allocated.
- **A test that measures async code must also cover the asynchronous case.** Synchronous in-memory SQLite
  never shows the cost of an `async` forwarder; use a fake that returns pending tasks.

## 4. Benchmarks

- Every repo runs its benchmarks in CI through the shared `benchmark-smoke.yml` workflow. Two Resilience
  benchmarks had crashed for months, and four AdoNet.Async XML benchmarks had never worked.
- Measure the library, not the harness: no allocation inside the benchmark body except what the library
  does. Allocating a new buffer, writer or machine per operation in the benchmark hides the real number.
- Target the library's LTS frameworks, so every code path that differs per framework is measured.
- Locally, run BenchmarkDotNet with `--inProcess`; deep worktree paths exceed MAX_PATH otherwise.
- Publish exact allocations and same-run ratios, never absolute timings. The benchmark host is a shared
  VM with background load and an unknown core layout, so nanoseconds drift between runs while the
  ratio of two benchmarks measured side by side holds. Mark a `Baseline`, run with `--launchCount 3`,
  pin the process to fixed CPUs with `taskset`, and give the spread when a ratio varies across launches.
  Label every table: allocations are exact, speed is a same-run ratio.

## 5. NativeAOT

- Every packable runtime project sets `IsAotCompatible=true` on its modern target frameworks, so the trim and
  AOT analyzers run. Projects that consumers publish, such as template projects, set it too.
- Analyzers and source generators target `netstandard2.0`. The compiler loads them in every host,
  including Visual Studio on .NET Framework, and a newer target fails to load there.
- Analyzers, source generators and Roslyn helper libraries reference `Microsoft.CodeAnalysis.CSharp`
  5.0.0, the compiler of SDK 10.0.1xx, the oldest supported SDK. A compiler older than the Roslyn a
  generator references skips it with `CS9057`, and the generated code is missing; CI builds with SDK 11
  and stays green. 18 majors of 2026-11 shipped against 5.12 that way. The shared Renovate preset holds
  the version below 5.1, and repos with a generator call `roslyn-floor.yml` from CI. If a generator
  needs a newer Roslyn API, change the code; raise the floor only together with the minimum SDK.
- No reflection or runtime code generation on any supported path. An opt-in reflection fallback carries
  honest `[RequiresUnreferencedCode]` / `[RequiresDynamicCode]`.
- A suppression must be true. Remove dead ones; the sweep found suppressions justified by "no runtime code
  generation" on a path that does exactly that.
- The AOT smoke sample:
  - publishes with `TreatWarningsAsErrors=true`, not a list of six IL codes. If a third-party rollup warning
    really blocks it, use a narrow, justified suppression for that warning. `WarningsNotAsErrors` selects
    codes, not assemblies, so it would also downgrade the same warning from generated code.
  - exercises the hot path of **every** package in the repo, not only the core one, and runs it. The sweep
    reported no AOT breaks, yet ZeroAlloc.EventSourcing.Kafka crashed on its first client the moment a smoke
    ran it: Confluent.Kafka binds its native methods by reflection and the trimmer removed them. A
    package with no smoke has unknown AOT status, not a passing one.
  - runs adapter packages against real services. Start them as CI service containers and pass the
    addresses in environment variables; a NativeAOT binary cannot drive Testcontainers. Publish-only is a
    last resort.
  - for apps and templates, makes real authenticated requests, not only an anonymous `/healthz`.

## 6. Docs must match measurements

Most failing repos claimed zero allocation somewhere they did not have it. When you change a hot path,
re-measure and update `docs/performance.md` and the README with the numbers you measured. Never write
"0 B" without a test that asserts it.

## 7. Wiring lessons from the templates

The templates are what adopters copy, so wiring mistakes there spread.

- Pin current package versions. Mediator 6.0.0 dropped behaviors from referenced packages, so validation
  and authorization silently never ran.
- `UseAccessor<T>()` resolves `T` from DI; it does not register it.
- The mediator validation behavior skips requests without a registered `ValidatorFor<T>`. Register
  validators with `AddZeroAllocValidators()` from ZeroAlloc.Validation.Inject.
- The validation and authorization behaviors return a failed `Result` only when the error type is
  `ValidationError` or `AuthorizationFailure`. For any other error type they throw, so the app needs an
  `IExceptionHandler` that maps the exceptions to 400 and 403.
- CI must send an invalid request and assert the 400. Nothing did, which is how this stayed hidden.

## 8. Shipping changes

- Fix review findings in the change under review; file an issue only for what genuinely cannot go in it.
- Commits follow Conventional Commits; release-please reads them on the default branch.
- A change that adds public API is `feat:`, even when its purpose is performance.
- Public API changes are additive. Never add an optional parameter to a shipped signature; api-compat
  guards it. A breaking end state goes in an issue labelled `next-major`.
- A behaviour change gets a `## Behaviour change` section in the PR body; the release notes collect it.
- Commit subjects start lowercase, body lines stay within 100 characters, and commit bodies never contain
  nested parentheses: release-please drops the whole commit if they do.
- Local packs use `9.9.9-local.<sha>`, never a real version, so the shared NuGet cache is not poisoned.
- A green release pipeline proves nothing shipped; verify the package on NuGet.
