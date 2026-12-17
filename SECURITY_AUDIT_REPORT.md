# Security Audit Report: RESQIVO

| | |
|---|---|
| Date | 2026-12-17 |
| Scope | Working tree (tracked, untracked and ignored files) and full Git history (6 commits, all branches) |
| Tools | Gitleaks 8.30.1 (`git` and `dir` modes, redacted output), `git grep` / `git log -p` pattern searches, `git check-ignore` |
| Result | **No credentials or personal data are committed, now or in history.** Hygiene fixes applied to `.gitignore`. |

No secret values appear in this report. Where a value had to be inspected, it was masked or compared by hash.

## 1. Findings

| # | Severity | Finding | Status |
|---|---|---|---|
| R1 | Info | `backend/.env` holds a real `GOOGLE_API_KEY`. It is ignored by Git, has never been committed, and is mode `600`. | No action needed |
| R2 | Info | `frontend/.next/` build output contains Next.js-generated preview/encryption IDs that Gitleaks flags (8 hits). They are build artifacts, ignored by `frontend/.gitignore`, never committed. | Ignored; also added to root `.gitignore` |
| R3 | Info | `backend/tests/test_observability.py` and `backend/tests/test_stress.py` contain `AIza…`-style strings. These are deliberately fake canaries used to prove keys are never logged. They do not match the real key and are not a valid Google key length. | False positive; no action |
| R4 | Info | `docs/dependency-compatibility.md:252` contains `api_key="not-a-real-key"`. | False positive; no action |
| R5 | Low | Root `.gitignore` covered only `.env`, so files such as `.env.production`, `*.pem`, `*.log`, `*.db` or a credentials JSON could be committed by accident. | **Fixed** |
| R6 | Low | `frontend/.env.local` is mode `644` (readable by other local users). It holds only a public URL today. | Manual: `chmod 600 frontend/.env.local` |
| R7 | Info | Commit metadata (author name and personal email) is public on GitHub. This is inherent to Git, not a file leak. | Manual, optional (see section 5) |

### Checks with no findings

- Hardcoded API keys, passwords or tokens in source, YAML, JSON or docs: none.
- Database connection strings (`postgres://`, `mongodb://`, `redis://` and similar), AWS keys, private keys, service-account JSON: none.
- Absolute local paths (`/Users/…`, `Downloads/`, `OneDrive`, `Google Drive`): none in tracked files or history.
- Email addresses, phone numbers, personal names in tracked files: none.
- `.env` files ever committed: none. Only `backend/.env.example` and `frontend/.env.example` are tracked, and they hold placeholders (`GOOGLE_API_KEY=` is empty).
- CI (`.github/workflows/ci.yml`): uses no repository secrets, declares `permissions`, runs offline.
- Configuration: every setting is read from environment variables (`RagSettings`, `QASettings` and `LimitSettings` use `from_env`). CORS is limited to localhost origins, and the documented server bind address is `127.0.0.1`.

## 2. Files modified

| File | Change |
|---|---|
| `.gitignore` | Appended rules for `.env.*` (templates kept via `!.env.example`), `.envrc`, keys and certificates, credential JSON files, `.streamlit/secrets.toml`, logs, local databases, Next.js output, tool caches and editor folders. No existing rule was removed. |
| `SECURITY_AUDIT_REPORT.md` | This report (new). |

No application code was changed. No files were deleted. Git history was not modified. Nothing was committed or pushed.

## 3. Validation

| Check | Result |
|---|---|
| Gitleaks on full Git history | No leaks found |
| Gitleaks on tracked files only | No leaks found |
| `.env` files tracked | None. `backend/.env` and `frontend/.env.local` are ignored. |
| `.env.example` templates | Placeholders only; still tracked and not ignored after the `.gitignore` change |
| Tracked files matching the new ignore rules | None |
| Backend test suite | 669 passed |
| App start from environment | `app.main` loads with `GOOGLE_API_KEY` from the environment; `GET /health` returns 200 |
| `git status` | Only `.gitignore` modified and this report added; nothing staged |

## 4. Remediation summary

The codebase already follows good secret-handling practice: all configuration comes from environment variables, the model key is backend-only, logs are tested to exclude secrets, and templates hold placeholders. This audit widened `.gitignore` so other kinds of local secrets and artifacts cannot be committed by accident.

## 5. Remaining items for manual attention

1. **Tighten the local file mode (optional):** `chmod 600 frontend/.env.local`.
2. **Commit email (optional):** future commits can use a GitHub no-reply address (`git config user.email <id>+<username>@users.noreply.github.com`) and enable "Block command line pushes that expose my email" in GitHub settings. Changing the email on existing commits means rewriting history, which needs your explicit approval and a force-push.
3. **Add secret scanning to CI (recommended):** add a Gitleaks step to `.github/workflows/ci.yml` and enable GitHub secret scanning with push protection on the repository.
4. **Key rotation:** not required, because the real key was never committed. Rotate it if `backend/.env` was ever shared, copied into a zip, or synced to cloud storage.
