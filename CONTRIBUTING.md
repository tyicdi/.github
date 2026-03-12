# Contributing to Told You I Could Do It

Thank you for being part of the team! This document covers the conventions and workflow we follow across all repositories.

---

## Branching Strategy

We use a simple **Git Flow** approach:

- `main` — production-ready code only. Never commit directly to `main`.
- `develop` — active development branch. All feature branches merge here first.
- `feature/<short-description>` — for new features (e.g. `feature/checkout-redesign`)
- `fix/<short-description>` — for bug fixes (e.g. `fix/cart-quantity-bug`)
- `hotfix/<short-description>` — for urgent production fixes

---

## Pull Requests

- All changes require a **Pull Request** — no direct pushes to `main` or `develop`.
- Assign at least **one reviewer** (Dylan as team lead must review before merging to `main`).
- Write a clear PR title and description. Use the PR template provided.
- Link the relevant issue in your PR description (e.g. `Closes #12`).
- Squash commits before merging when possible.

---

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>
```

**Types:** `feat`, `fix`, `chore`, `docs`, `style`, `refactor`, `test`

**Examples:**
- `feat(checkout): add discount code input`
- `fix(cart): resolve quantity not updating`
- `docs(readme): update setup instructions`

---

## Code Style

- Use **2 spaces** for indentation (JS, Liquid, CSS).
- Use `const` and `let`, never `var`.
- Write meaningful variable and function names.
- Comment complex logic — but prefer readable code over excessive comments.
- Run a linter before pushing (ESLint config is in the repo).

---

## Reporting Issues

Use the issue templates provided in GitHub. Always include:
1. What you expected to happen
2. What actually happened
3. Steps to reproduce
4. Environment (browser, OS, Shopify theme version if relevant)

---

## Questions?

Reach out to Dylan at dylan@toldyouicoulddoit.com or open a Discussion in the relevant repo.
