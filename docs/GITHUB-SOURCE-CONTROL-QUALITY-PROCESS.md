# Github Source Control Quality Process

## Purpose

To maintain high code quality, consistency, and a collaborative development workflow, this document defines the process developers must follow when working with GitHub for source control.

## Workflow Overview

1. Branching Strategy
2. Commit Guidelines
3. Pull Request Process
4. Code Review Requirements
5. Merge Protocols
6. Automation & CI/CD
7. Code Quality & Best Practices

---

## 1. Branching Strategy

Developers must create a separate branch for every piece of work, following this naming convention:

| Branch Type | Prefix   | Example                      |
|-------------|----------|------------------------------|
| Feature     | feat/    | feat/invest                  |
| Bugfix      | bugfix/  | bugfix/crush-on-trading-wallet |
| Fix         | fix/     | fix/api-timeout              |
| Update      | update/  | update/readme                |
| Test        | test/    | test/login-validation        |

---

## 2. Commit Guidelines

- **Commit Frequency:** One commit per logically complete change per file.
- **Commit Message Format:**

  ```
  <flag>:<short description>
  ```

  **Valid Flags:**

  - `feat:` For new features
  - `fix:` For small fixes (e.g., typo, alignment)
  - `bugfix:` For actual bug resolution
  - `update:` For documentation or dependency updates
  - `test:` For test-related commits

  **Examples:**

  - `feat: add user registration form`
  - `bugfix: resolve crash when loading profile`
  - `update: bump react version to 18.0.0`

---

## 3. Pull Request Process

- Developers must create a pull request to merge their branch into `continuous-development`
- PR title should match the commit format: `<flag>:<feature or issue summary>`
- The description must include:
  - Summary of the change
  - Linked issue or ticket (if any)
  - Steps to test the feature or verify the fix (if any)

---

## 4. Code Review Requirements

- All PRs must be reviewed and approved by at least one other developer
- Review checklist:
  - Code readability and structure
  - Correctness and adherence to business logic
  - Security considerations
  - Test Coverage (if applicable)
  - No commented-out or debug code
  - Naming convention and consistent styling

---

## 5. Merge Protocols

- Only after:
  - All required reviewers have approved.
  - Conflicts have been resolved.
- Do not use no–ff merges unless explicitly approved.
- Squash merging is preferred to keep history clean. Use this only for feature merges.

---

## 6. Automation & CI/CD

_(Section to be expanded as needed.)_

---

## 7. Code Quality & Best Practices

- **Small Commits:** Keep commits small and focused on one concern.
- **Consistent Style:** Enforce a consistent coding style with linters/formatters.
- **Descriptive Naming:** Use meaningful names for variables, functions, and branches.
- **Documentation:**
  - Update or add README or inline comments if behaviour changes.
  - Document new functions or API's added.
- **Testing:**
  - Include or update unit/integration test with every PR*
- **Avoid Code Smells** – Refactor code with:
  - DRY (Don't Repeat Yourself) principles.
  - SRP (Single Responsibility Principle).
  - Proper separation of concerns.

---

## Final Notes

Following this process ensures:

- Higher code quality.
- Faster onboarding for new team members
- Easier debugging and code tracking.
- Clean commit history.

This process is not set in stone and can be improved over time as we have bi-weekly retrospectives.

---

## Summary Checklist

| Task | Description | Done |
|------|-------------|------|
| Create a dedicated branch | `feat/`, `bugfix/`, `fix/`, `update/`, or `test/` prefix | |
| Make a separate commit per file change | Flagged commit message format | |
| Push branch and create PR | Provide a meaningful title and description | |
| Request and receive code review | At least 1 approval | |
| Resolve conflicts and merge via squash | No `--no-ff` unless necessary | |
