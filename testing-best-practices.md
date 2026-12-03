# Testing Best Practices

This document consolidates externally-sourced testing guidance across unit testing and Unity Test Framework EditMode testing. Every prescription cites external authority (Microsoft Learn, Roy Osherove, Robert C. Martin, Unity / NUnit documentation).

**General testing references:** [Microsoft .NET testing docs](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), Roy Osherove's naming standards, Martin Fowler's and Robert C. Martin's foundational writing.
**Unity testing reference:** [Unity Test Framework documentation](https://docs.unity3d.com/Packages/com.unity.test-framework@1.4/manual/index.html)

---

## Foundational principle — tests verify intent

A test must encode **why** a behavior matters, not just **what** the code currently does.
A test that can't fail when the underlying business rule changes is tracking the implementation
instead of pinning the requirement — and gives false confidence during refactors. When writing
a test, ask: *"if the rule changes, will this test be forced to change with it?"* If no, the
assertion is tied to incidental behavior; rework it until the assertion is tied to the rule.

> "The minimalist approach helps tests become more resilient to future changes in the codebase and focus on verifying the behavior over the implementation." — Microsoft

This principle sits above the rules that follow. FIRST (§1), naming (§2), structure (§3) and
the rest describe HOW to write good tests once the intent is clear; this section defines what
makes an assertion the right one. Consequences:

- A test that "still passes after refactoring because the implementation didn't change" is not
  evidence the test is good — it may simply be insensitive to the rule.
- When a test does fail after a refactor, the first question is: *"did the rule change, or just
  the implementation?"* If only the implementation, the test is over-specified and should be
  rewritten to pin the rule, not the path.
- When a business rule changes, the test must be **updated alongside** the production code —
  never silently left passing. A passing test that no longer reflects the current rule is the
  most dangerous failure mode (see §12).

---

## 1. What Makes a Good Unit Test (FIRST)

| Property | Meaning |
|----------|---------|
| **Fast** | Runs in milliseconds. Thousands of tests must be runnable in seconds. |
| **Isolated** | Depends on nothing external (file system, database, clock, network). |
| **Repeatable** | Always produces the same result given unchanged code. |
| **Self-checking** | Pass/fail is determined automatically — no human inspection required. |
| **Timely** | Writing the test should not take disproportionately longer than writing the code under test. If it does, the design needs a seam. |

> "It's not uncommon for mature projects to have thousands of unit tests. Unit tests should take little time to run. Milliseconds." — Microsoft

---

## 2. Naming: Three-Part Format

**Pattern:** `MethodOrUnit_StateOrScenario_ExpectedBehaviour`

```csharp
// ✅ correct
public void Add_SingleNumber_ReturnsSameNumber() { }
public void Reducer_WhenActionUnhandled_ReturnsSameStateReference() { }
public void CreateStore_WithPreloadedState_UsesProvidedState() { }

// ❌ anti-pattern — no scenario, no expected result
public void Test_Single() { }
public void TestReducer() { }
```

**Rules:**
- Include *what is being tested*, *under what condition*, and *what is expected*.
- Each part reads as plain prose; a reader should understand the behaviour without opening the test body.
- Avoid a `Test` prefix unless the framework requires it.
- Use named constants for hard-coded values inside tests: `const string VALID_USER_ID = "42"`.

> "Just by looking at the suite of unit tests, you should be able to infer the behavior of your code and not have to look at the code itself." — Microsoft

---

## 3. Structure: Arrange / Act / Assert (AAA)

Every test has exactly three phases, visually separated:

```csharp
[Test]
public void Reducer_WhenActionUnhandled_ReturnsSameStateReference()
{
    // Arrange
    var store = CounterStore.CreateStore();
    var stateBefore = store.GetState()!;

    // Act
    store.Dispatch(new UnknownAction());

    // Assert
    Assert.That(store.GetState(), Is.SameAs(stateBefore));
}
```

**Rules:**
- Capture the Act result in an explicit `actual` variable before asserting. Never write `Assert.That(store.Dispatch(...), ...)`.
- One Act per test. Two act-and-assert pairs belong in two separate tests (or a `[TestCase]` / `[TestCaseSource]`).

> "Readability is one of the most important aspects when writing a unit test." — Microsoft

---

## 4. Use Minimum Input

Use the simplest value that exercises the scenario — not a realistic-looking one.

```csharp
// ✅ testing "single number" path — 0 is sufficient
var actual = stringCalculator.Add("0");

// ❌ 42 carries irrelevant meaning and noise
var actual = stringCalculator.Add("42");
```

> "The input for a unit test should be the simplest information needed to verify the behavior you're currently testing." — Microsoft

---

## 5. No Logic in Tests

Tests must contain no `if`, `for`, `while`, `switch`, or `try/catch` blocks. Logic in a test can itself be buggy, giving false confidence.

```csharp
// ❌ logic in test
foreach (var (input, expected) in cases)
    Assert.That(reducer(input), Is.EqualTo(expected));

// ✅ use [TestCase] / [TestCaseSource] — each row is an independent invocation
[TestCase(0, 1)]
[TestCase(5, 6)]
public void Reducer_Increment_IncreasesByOne(int initial, int expected) { ... }
```

> "If you include logic in your test suite, the chance of introducing bugs increases dramatically." — Microsoft

---

## 6. Prefer Helper Factories over SetUp / TearDown

`[SetUp]` and `[TearDown]` hide context that the reader needs to understand the test. Prefer an explicit factory method called inside each test.

```csharp
// ✅ context is visible inside the test
var store = CreateStoreWithInitialCount(5);

// ❌ context is invisible — reader must scroll to [SetUp]
// (and tests may share mutable state accidentally)
```

NUnit's `[SetUp]` is acceptable for *truly* invariant plumbing (e.g. creating a `StringBuilder`), but never for test-specific state.

> "Less confusion when reading the tests because all code is visible from within each test." — Microsoft

---

## 7. Test Through the Public Interface

Private methods are implementation details. Test the public method that calls them.

```csharp
// ✅ test the public Reducer property — _InternalHelper is covered implicitly
var result = CounterSlice.Reducer(state, CounterSlice.Actions.Increment());

// ❌ do not reflect into or expose private methods just to test them
```

> "Private methods are an implementation detail and never exist in isolation." — Microsoft

If the urge to test a private method is strong, it is a design signal: the class may have too many responsibilities. Extract a new class whose public API is that logic.

---

## 8. Introduce Seams for Non-Deterministic Dependencies

Static calls to `DateTime.Now`, `Guid.NewGuid()`, `Random`, etc. make tests non-repeatable. Introduce an interface or delegate parameter as a seam.

```csharp
// ✅ inject a controllable clock
public record FetchAction(DateTime Timestamp) : Action;
var action = new FetchAction(fixedClock.UtcNow);

// ❌ production code bakes in DateTime.UtcNow — test cannot control it
```

> "One principle of a unit test is that it must have full control of the system under test." — Microsoft

---

## 9. Keep Unit Tests Isolated from Infrastructure

Unit tests must not touch file systems, databases, network, or Unity scene loading. Those are integration tests and belong in a separate suite.

> "The dependencies make the tests slow and brittle and should be reserved for integration tests." — Microsoft

---

## 10. Test-Double Terminology

Using the wrong term creates incorrect assumptions about what a test actually verifies.

| Term | Definition | Assert against it? |
|------|------------|--------------------|
| **Stub** | Provides controllable inputs (return values, state). | No |
| **Mock** | Records interactions for later verification. | Yes |
| **Fake** | A working but simplified implementation (e.g. in-memory store). | Sometimes |
| **Spy** | A stub that also records calls (subset of mock). | Yes |

> "You run Assert operations against a mock object, but not against a stub." — Microsoft

> **Terminology note:** Microsoft's unit-testing guide (updated 2026-11-06) explicitly notes that testing literature uses these terms inconsistently: common .NET usage treats *fake* as the generic umbrella term (covering both stubs and mocks), whereas classic xUnit / Fowler / Meszaros literature (reflected in the table above) uses *fake* more narrowly for a working simplified implementation.

---

## 11. Code Coverage is a Tool, Not a Goal

High coverage % does not imply high quality. It indicates which lines were *executed*, not which behaviors were *verified*.

- Do not set blanket percentage targets.
- Use coverage to find untested paths, not to drive test volume.
- Skip tests for trivial getters/setters and generated boilerplate. Test effort is proportional to complexity and risk.

> "A high code coverage percentage isn't an indicator of success, and it doesn't imply high code quality." — Microsoft

---

## 12. Test Code Quality = Production Code Quality

Tests are not throwaway scaffolding. Unmaintained, misleading, or non-deterministic tests are worse than no tests — they erode confidence in the entire suite.

- Apply the same naming, formatting, and review standards as production code.
- Readability takes priority over strict DRY: some duplication in tests is acceptable. Extract a shared helper only when the same setup pattern appears three or more times.
- A passing test that no longer reflects the current behaviour is the most dangerous kind.

> "Test code is just as important as production code. It is not a second-class citizen." — Robert C. Martin, *Clean Code*

---


## Reference Links

- [Unit testing best practices — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)
- [Unit testing in .NET overview — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/core/testing/)
- [Naming standards for unit tests — Roy Osherove](https://osherove.com/blog/2005/4/3/naming-standards-for-unit-tests.html)
- [Clean Code: A Handbook of Agile Software Craftsmanship — Robert C. Martin](https://www.oreilly.com/library/view/clean-code-a/9780136083238/) (ch. 9, "Unit Tests")
- [Unit Test — Martin Fowler](https://martinfowler.com/bliki/UnitTest.html)
- [Practical Test Pyramid — Martin Fowler](https://martinfowler.com/articles/practical-test-pyramid.html)
- [GivenWhenThen — Martin Fowler](https://martinfowler.com/bliki/GivenWhenThen.html)

---

## Unity Test Framework — Additional Guidance

These are Unity Test Framework / NUnit facts, cited to the Unity and NUnit documentation. The
project-specific application of them (always-`[Test]`, no-`[Description]`-boilerplate, the VContainer
stub, etc.) lives in [`testing-conventions.md`](testing-conventions.md) § "Unity-test project
conventions". The operational recipes for *running* the tests (CLI result parsing, editor-lock check,
run-freshness verification) live in [`testing-workflow.md`](testing-workflow.md).

## 1. Test Runner Window — What Is Actually Displayed

Understanding what the Test Runner UI renders directly shapes how tests should be written and annotated.

### What appears in the UI

| Information | Shown in Test Runner window | Shown in a CI test report |
|---|---|---|
| Method name (full hierarchical: Assembly → Namespace → Fixture → Method) | ✅ Always | ✅ Always |
| Parameter values for `[TestCase]` / `[Values]` (appended in parentheses) | ✅ Always | ✅ Always |
| Pass / fail / skip status icons | ✅ Always | ✅ Always |
| Failure message and stack trace | ✅ On failure (lower panel) | ✅ On failure |
| `[Description]` text | ❌ Not shown | ✅ Shown alongside the test name |
| `[Category]` as a filter | ❌ No filter button (text search only) | ✅ Filterable |

### The method name is the documentation

`[Description]` text is written to the NUnit XML result file and can be surfaced by external reporting tools, but it provides little practical value in a developer-to-developer workflow:

- In the **Unity Editor**, `[Description]` is never displayed — method names are the only visible documentation.
- In **CI**, a reviewer who sees a failing test will open the source file to understand and fix it anyway. The description rarely saves that step.
- `[Description]` adds a maintenance burden: it can drift out of sync with the test, becoming misleading.



---

## 2. `[Test]` vs `[UnityTest]`

| Attribute | When to use |
|---|---|
| `[Test]` | Pure synchronous C# logic |
| `[UnityTest]` | Only when the test must skip Unity frames (`yield return null`) or needs `WaitForFixedUpdate` / `WaitForSeconds` in Play Mode |

`[UnityTest]` has additional restrictions worth knowing:

- **Cannot** be combined with `[Repeat]` or `[Retry]` (these throw at runtime with `[UnityTest]`).
- **Cannot** use `[TestCase]` parameters directly (only `[ValueSource]` is supported).
- Runs within `EditorApplication.update` in EditMode, not a MonoBehaviour coroutine.
- **Coroutines or frame-throttle operators that rely on per-frame ticks may not advance** in synchronous EditMode tests.



---

## 3. `[Category]` — CI Filtering, Not UI Filtering

`[Category]` does **not** add a filter button or dropdown to the Test Runner window. The UI search box filters by method name only.

`[Category]` is useful for:
- **CLI test runs:** `-testCategory "Unit"` or `-testCategory "!Integration"` when invoking `Unity.exe -runTests`.
- **Programmatic filtering** via `TestRunnerApi` with `Filter.categoryNames`.



---

## 4. EditMode Test Lifecycle

The standard NUnit lifecycle applies in EditMode:

```
[OneTimeSetUp] → [SetUp] → [Test] body → [TearDown] → [OneTimeTearDown]
```

**Prefer explicit factory helpers over `[SetUp]`** (see §6 above). `[SetUp]` is acceptable for genuinely invariant plumbing that every test in the fixture needs and that carries no test-specific configuration.

### Domain reload (EditMode concern)

Domain reloads occur when entering/exiting Play Mode inside a test or triggering script recompilation. A test suite that never calls `EnterPlayMode` or `RecompileScripts` is unaffected by domain reloads.

### Cleaning up Unity objects created in EditMode tests

If a test creates a `GameObject` or any `UnityEngine.Object`, use `Object.DestroyImmediate()` (not `Object.Destroy()`) in `[TearDown]` to clean it up synchronously. `Object.Destroy()` defers destruction to the next frame, which does not occur in EditMode, leaving the object alive and polluting subsequent tests.

```csharp
// ✅ Immediate destruction in EditMode
[TearDown]
public void TearDown() => Object.DestroyImmediate(_gameObject);

// ❌ Deferred — the frame never runs in EditMode; object is never destroyed
[TearDown]
public void TearDown() => Object.Destroy(_gameObject);
```



---

## 5. `LogAssert` — Handling Unity Log Output

When production code calls `Debug.Log`, `Debug.LogWarning`, or `Debug.LogError`, Unity's test runner treats unexpected log errors/exceptions as test failures by default.

**To assert that a specific log is expected**, declare it *before* the code that produces it:

```csharp
LogAssert.Expect(LogType.Error, "expected message");
// Act — code that produces the log
store.Dispatch(badAction);
```

**To explicitly verify no unexpected logs occurred** (more explicit than relying on default behaviour):

```csharp
LogAssert.NoUnexpectedReceived();
```

**To suppress all error logs** (use sparingly — this hides real problems):

```csharp
LogAssert.ignoreFailingMessages = true;
```

---

## 6. Assembly Structure for Test Assemblies

Per Unity's [Package layout](https://docs.unity3d.com/Manual/cus-layout.html) and [Add tests to a package](https://docs.unity3d.com/Manual/cus-tests.html) guidance, UPM test assemblies live under `Tests/Editor/` (EditMode) and `Tests/Runtime/` (PlayMode) and follow this naming pattern:

```
<package-root>/
  Runtime/
    <organization-name>.<package-name>.asmdef
  Tests/
    Editor/
      <organization-name>.<package-name>.Editor.Tests.asmdef
      *Tests.cs
    Runtime/
      <organization-name>.<package-name>.Tests.asmdef
```

(This repository's concrete `CoreSDK.*` test layout tree lives in [`unity-project-structure.md`](unity-project-structure.md) §1, and test conventions live in [`testing-conventions.md`](testing-conventions.md).)

**`.asmdef` settings for EditMode test assemblies:**

```json
{
  "name": "<organization-name>.<package-name>.Editor.Tests",
  "references": [
    "UnityEngine.TestRunner",
    "UnityEditor.TestRunner",
    "<production-assembly>"
  ],
  "includePlatforms": ["Editor"],
  "overrideReferences": true,
  "precompiledReferences": ["nunit.framework.dll"],
  "autoReferenced": false,
  "defineConstraints": ["UNITY_INCLUDE_TESTS"]
}
```

(Pattern per Unity's [Assembly Definition File Format](https://docs.unity3d.com/Manual/AssemblyDefinitionFileFormat.html) and [Unity Test Framework](https://docs.unity3d.com/Packages/com.unity.test-framework@1.4/manual/index.html) (general 1.4 reference; the harness pins `1.6.0`); this repository's own EditMode test asmdefs under `src/CoreSDK.Redux.*/Tests/Editor/` use `"overrideReferences": false` and `"precompiledReferences": []`.)

Test assemblies are automatically excluded from production builds by Unity. They must never be referenced by any production assembly.

---

## 7. NUnit 3 Async Exception Assertions

### `Assert.CatchAsync<T>` vs `Assert.ThrowsAsync<T>`

These two assertions behave differently in NUnit 3:

| Assertion | Type matching | Returns (NUnit 3) |
|-----------|--------------|-------------------|
| `Assert.ThrowsAsync<T>(...)` | **Exact type only** — fails if a subclass is thrown | `T` (the exception, synchronously) |
| `Assert.CatchAsync<T>(...)` | **Subclass-compatible** — passes if `T` or any subclass is thrown | `T` (the exception, synchronously) |

> "When used with a Type argument, `Assert.Throws` requires that exact type to be thrown. … you may use `Assert.Catch`, which differs from `Assert.Throws` in allowing derived types." — NUnit documentation

(`CatchAsync` / `ThrowsAsync` are the async counterparts of `Catch` / `Throws` and share the same type-matching semantics.) `TaskCanceledException` is a subclass of `OperationCanceledException`, so `Assert.ThrowsAsync<OperationCanceledException>` on a task that throws `TaskCanceledException` **fails** the exact-type check. 

### `Assert.ThrowsAsync<T>` and `Assert.CatchAsync<T>` return synchronously in NUnit 3 — no `await`

In NUnit 3, `Assert.ThrowsAsync<T>` and `Assert.CatchAsync<T>` return the caught exception as `T` directly (not `Task<T>`). Do NOT `await` them:

```csharp
// ✅ No await — CatchAsync returns T synchronously
Assert.CatchAsync<OperationCanceledException>(async () => await delayTask);

// ❌ CS1061 — cannot await T (does not contain a GetAwaiter definition)
await Assert.CatchAsync<OperationCanceledException>(async () => await delayTask);
```

### `async Task` test methods require at least one `await`

A test method declared `async Task` with no `await` generates CS1998. If a test body has no `await` (e.g., it only calls `Assert.CatchAsync` which returns synchronously), declare the test as `void` instead:

```csharp
// ✅ No await in body → void
[Test]
public void DelayAsync_WhenEffectTokenCanceled_ThrowsOperationCanceledException()
{
    // ...
    Assert.CatchAsync<OperationCanceledException>(async () => await delayTask!);
}

// ❌ CS1998 — async with no await
[Test]
public async Task DelayAsync_WhenEffectTokenCanceled_ThrowsOperationCanceledException()
{
    // ...
    Assert.CatchAsync<OperationCanceledException>(async () => await delayTask!);
}
```

---

## 8. Unity Asmdef — Explicit References Required for Third-Party Packages

Unity's `.asmdef` system does **not** have transitive dependencies. If a test assembly
needs to directly use types from a third-party package (e.g. `IContainerBuilder` from
VContainer), the test `.asmdef` must explicitly list the third-party package's GUID in
its `references` array — even if the production assembly under test already references it.
