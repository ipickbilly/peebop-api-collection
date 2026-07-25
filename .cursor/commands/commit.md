# Write commits (peebop-api-collection)

Create Git commits for the **Peebop API Collection** repository (Bruno / OpenCollection request YAML).

Follow **`docs/GITHUB-SOURCE-CONTROL-QUALITY-PROCESS.md`** (Commit Guidelines and Code Quality & Best Practices).

---

## Input (optional)

{{input}}

Use the input to narrow scope when provided, for example:

- Explicit file paths that belong to the current change.
- A short note like "only the vendor location request" so unrelated dirty files are excluded.

If the input is empty, infer scope from **`git status`**: commit **only** files that are part of the logical change the user is finishing—never stage unrelated untracked or modified files.

---

## Rules

### Commit frequency

- **One commit per logically complete change per file.**
- Keep commits small and focused on one concern (e.g. one request, one folder’s metadata, or one docs update).
- Do not mix unrelated edits in one commit (e.g. Auth login + Orders lifecycle).
- When several files (or unrelated logical changes) are in scope, split them into **separate commits**, each with the appropriate flag and message.

### Commit message format

```
<flag>:<short description>
```

**Valid flags** (from the quality process — use only these):

| Flag | Use for |
|------|---------|
| `feat:` | New requests, folders, or endpoint groups |
| `fix:` | Small fixes (e.g. typo, path, sample body, variable name) |
| `bugfix:` | Actual request/collection bug resolution (wrong method, path, auth, schema) |
| `update:` | Documentation, collection config, or dependency/process updates |
| `test:` | Test/assertion-related collection changes |

**Examples:**

- `feat: add credit management reconcile request`
- `feat: add vendor accept and reject order endpoints`
- `bugfix: correct cart update item request body`
- `fix: align authenticated user path with /api/v1/auth/me`
- `update: document collection structure in README`
- `update: remove secrets from collection auth defaults`

Keep the description short, imperative, and scoped to that file’s change.

Match recent repo history where it already follows this format (`git log --oneline`); prefer the flags and rules above when history uses older variants (e.g. `documentation:` → use `update:`).

### What belongs in this repo

Typical staged paths:

- Request YAML under domain folders (`Auth/`, `Users/`, `Areas/`, `Products/`, `Carts/`, `Orders/`, `Promotions/`, `Credit Management/`, …)
- `folder.yml` when adding or updating a folder
- `opencollection.yml` for collection metadata / shared defaults (never with live secrets)
- `README.md` and `docs/` process docs

### Staging

- Stage **only** paths in scope. Do not add incidental untracked or generated files unless the input explicitly includes them.
- **Never commit secrets.** Do not stage live bearer tokens, Firebase passwords, API keys, or environment files that contain them. If `opencollection.yml` or a request still has a real token, strip it (or replace with `{{userToken}}` / empty) before committing—or skip that file and warn in the chat summary.
- Prefer not staging accidental Bruno artifacts (e.g. oddly named download/request YAML from pasted URLs) unless the user confirms they are intentional collection requests.
- Paths under **`.cursor/`** or local Bruno **`environments/`** may be gitignored or local-only; if the user wants them versioned, use **`git add -f <path>`** only when safe (no secrets) and mention that in the chat summary.
- Prefer staging **one file (or one logical file-level change) per commit** so each commit stays reviewable and bisect-friendly.

**Afterward:** **`git status`** should be clean except for intentionally excluded work.

---

## Output (chat)

Concise summary:

1. Each commit: **hash** (if available), **message**, **file(s)** in that commit.
2. Note any **`git add -f`** used and why.
3. Note any files **skipped** because they contained secrets or looked accidental.
