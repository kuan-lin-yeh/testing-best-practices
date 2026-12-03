# Testing Best Practices

Cross-project objective best practices for unit testing (.NET / NUnit) and Unity Test Framework EditMode testing.

## Contents

- [`testing-best-practices.md`](testing-best-practices.md) — FIRST properties, three-part naming, AAA structure, deterministic seams, test-double terminology, and Unity Test Framework EditMode facts.

## Usage via `git subtree`

Add to a repository:

```bash
git subtree add --prefix=docs/best-practices/testing https://github.com/kuan-lin-yeh/testing-best-practices.git main --squash
```

Pull updates:

```bash
git subtree pull --prefix=docs/best-practices/testing https://github.com/kuan-lin-yeh/testing-best-practices.git main --squash
```

> Note: Merge PRs containing `git subtree add` / `pull` using **Create a merge commit** so Git preserves the `git-subtree-*` trailers for future pulls.
