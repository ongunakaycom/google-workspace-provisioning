# AGENTS.md

Coding-agent operational contract for `ongunakaycom/google-workspace-provisioning`.
Follow these rules strictly across backend (`provisioner/`), alternative runtime (`apps_script/`), frontend/docs (`docs/`), tests (`tests/`), fixtures (`data/`), containerization (`Dockerfile`), and CI/CD (`.github/`).

---

## 1. System Overview & Non-Negotiable Invariants

This repository implements a declarative, idempotent **Joiner-Mover-Leaver (JML)** Identity & Access Management (IAM) reconciliation engine for Google Workspace in high-compliance environments.

Every change across the repository MUST preserve these invariants:

1. **Zero External Python Dependencies**: The core `provisioner/` package and `tests/` use **Python 3.11+ standard library only**. Never add `pip` packages, runtime `requirements.txt` dependencies, or third-party HTTP/CLI libraries unless explicitly instructed by the maintainer.
2. **Pure Plan / Apply Separation**:
   - `build_plan()` MUST remain a pure, deterministic, side-effect-free function (no network I/O, no filesystem writes, no clock/randomness mutations).
   - Dry-run is always the default CLI behavior; live state mutation MUST remain gated behind `--apply`.
3. **Strict Idempotency**: Re-running reconciliation against an already-converged HR export and directory state MUST emit `0` actions.
4. **Compliance & Security Controls (Enforced by Tests)**:
   - **Fail-Fast OU Allowlist**: Unknown or misspelled Organizational Units (e.g., `/Enginering`) MUST abort execution immediately with exit code `2`.
   - **Suspension-First Offboarding**: Leavers MUST be suspended before moves or group removals so partial failures never leave an active sign-in window.
   - **Zero License Reclamation on Leavers**: Never emit license revocation actions during offboarding; licenses remain attached until Drive transfers and Vault legal holds are verified externally.
   - **Resilient Admin SDK Execution**: `call_with_retry` retries HTTP `429` / transient errors with exponential backoff honoring `Retry-After`, and fails immediately on non-rate-limit `4xx` client errors.
5. **Credential Hygiene**: Never commit real tenant snapshots, employee PII CSVs, `.env` files, or `credentials.json`. All automated tests and CI runs execute 100% offline via `FakeDirectory` and `.example` fixtures in `data/`.

---

## 2. Repository Map & Layer Responsibilities

| Path | Layer | Agent Rules & Boundaries |
| :--- | :--- | :--- |
| `provisioner/` | **Backend Core (Python)** | Pure domain models, CSV/snapshot loaders, `build_plan()` reconciliation engine, `call_with_retry` Admin SDK adapter, `FakeDirectory`, and `cli.py` entrypoint. Keep modules typed (`from __future__ import annotations`), modular, and stdlib-only. |
| `tests/` | **Automated Verification** | `unittest` suite (unit + end-to-end tests; 26 offline tests). Every backend behavior change or bugfix MUST include corresponding offline tests. |
| `apps_script/` | **Alt Runtime (Apps Script)** | Lightweight Google Sheets / Apps Script admin runtime. Keep reconciliation semantics (idempotency, dry-run preview, suspension-first, no leaver license revocation) aligned with `provisioner/`. |
| `data/` | **Sanitized Fixtures** | Contains `*.example.csv` and `*.example.json` fixtures only (e.g., Ada Lovelace, Grace Hopper, Tim Berners, Alan Turing, Katherine Johnson). Never overwrite fixtures in ways that break documented dry-run assertions without updating tests and `README.md`. |
| `docs/` | **Frontend / GitHub Pages** | Static landing & documentation site (`docs/index.html`, `docs/decisions.md`, `docs/llms.txt`, `docs/sitemap.xml`, `docs/robots.txt`) served at `https://ongunakaycom.github.io/google-workspace-provisioning/`. Keep dependency-free static HTML/CSS/JS, accessible, FOUC-free, and SEO/GEO synchronized with `README.md`. |
| `Dockerfile` & `.dockerignore` | **Container Runtime** | Hardened `python:3.13-slim` build running as a non-root user. Never run container entrypoints as `root` or copy `.git`, `tests`, or local credentials into the runtime stage. |
| `.github/` | **CI/CD & DevSecOps** | GitHub Actions workflows (Python matrix tests, GHCR image build/publish to `ghcr.io/ongunakaycom/google-workspace-provisioning`, releases), CodeQL, and Dependabot. Preserve least-privilege `permissions:` blocks. |

---

## 3. Local Commands & Verification Loop

Run all verification commands from the repository root before marking any task complete:

```bash
# 1. Run full offline unit & e2e test suite (must pass 100%)
python -m unittest discover -s tests -t . -v

# 2. Verify CLI dry-run execution against example fixtures
#    Expect 11 actions (Ada Lovelace emits 0), exit code 0, and no writes.
python -m provisioner.cli \
  --input data/new_hires.example.csv \
  --snapshot data/snapshot.example.json

# 3. (When touching Dockerfile or container packaging) Build & smoke-test non-root image
docker build -t google-workspace-provisioning:test .
docker run --rm \
  -v "$(pwd)/data:/app/data:ro" \
  google-workspace-provisioning:test \
  --input data/new_hires.example.csv \
  --snapshot data/snapshot.example.json
```

---

## 4. Layer-Specific Engineering Standards

### Backend (`provisioner/` & `tests/`)

* Use strict Python 3.11+ type hints (`dataclasses` with `frozen=True` where appropriate for immutable `Action` / state objects).
* Preserve deterministic action ordering in `build_plan()` so CLI diffs and test assertions remain reproducible across Python versions (3.11, 3.12, 3.13).
* Exit codes are part of the public CLI contract (e.g., `0` success, `2` policy/OU validation failure). Do not alter exit codes casually.

### Apps Script (`apps_script/`)

* Use modern V8 Apps Script syntax (ES6+).
* Separate pure plan calculation from `AdminDirectory` mutation calls so Sheet operators can inspect a dry-run log before applying changes (`DRY_RUN = true` default).
* Mirror backend guardrails: validate OUs upfront, suspend leavers first, and never auto-revoke licenses on offboarding.

### Frontend & SEO/GEO (`docs/`)

* **Single-Pass Static Speed**: Avoid introducing bundlers, Node build steps, or heavy JS frameworks into `docs/` unless explicitly requested. Keep `docs/index.html` ultra-fast with semantic HTML5 and accessible contrast/focus states.
* **Documentation Parity**: Whenever CLI flags, GHCR image tags (`ghcr.io/ongunakaycom/google-workspace-provisioning`), Python versions, or architecture guarantees change in `README.md`, update `docs/index.html` and `docs/llms.txt` in the same commit/PR.
* **SEO & GEO Integrity**: Preserve canonical URL (`https://ongunakaycom.github.io/google-workspace-provisioning/`), geographic meta tags (`ES-VA` / Valladolid), Open Graph tags, and valid JSON-LD `@graph` (`Person`, `WebPage`, `SoftwareSourceCode`). Validate that JSON-LD parses cleanly without syntax errors.

### Docker, CI/CD & Security (`Dockerfile`, `.github/`, `SECURITY.md`)

* Keep `Dockerfile` minimal, deterministic, and running under an explicit non-root `USER`. Prefer multi-stage builds if build tooling is ever added.
* In `.github/workflows/`, always declare explicit top-level or job-level `permissions:` (`contents: read` by default, elevating `packages: write` only on release/publish jobs).
* Never print environment variables, tokens, or raw service account payloads in workflow logs or error tracebacks.

---

## 5. Agent Workflow & Pull Request Checklist

Before concluding an editing session or opening a PR:

1. **Run `python -m unittest discover -s tests -t . -v`** and confirm zero failures.
2. **Run the CLI dry-run** on `data/new_hires.example.csv` + `data/snapshot.example.json` and confirm expected output (11 actions; Ada Lovelace emits 0 actions; exit code `0`).
3. **Check Cross-Layer Sync**: If behavior or CLI usage changed, verify `README.md`, `docs/index.html`, `docs/llms.txt`, and `apps_script/` remain consistent.
4. **Conventional Commits**: Format commit messages using Conventional Commits matching repository history (`feat(provisioner): ...`, `fix(cli): ...`, `docs: ...`, `feat(ci): ...`, `chore(deps): ...`).

---

## 6. Git Workflow (Enterprise Hard Rule)

This rule applies to **everyone**, including maintainers and admins. No exceptions.

1. **Never push directly to `main`**. `main` is protected and deployable at all times.
2. **All work happens on a feature branch** created from `main`:
   - `git checkout -b <type>/<short-description> main`
   - Branch naming: `feat/...`, `fix/...`, `docs/...`, `chore/...`
3. **Open a Pull Request** against `main` before any change is merged.
4. **PR must be green before merge**: CI (Python matrix tests across 3.11/3.12/3.13 + GHCR build) must pass, and all checklist items in Section 5 must be satisfied.
5. **Merge only via the PR** (squash or merge commit). Admins and maintainers follow the same process — no self-merging bypassing CI.
6. **Require at least one approval** from a different contributor/admin for non-trivial changes (backend logic, Dockerfile, CI/CD workflows, security files).
7. **Keep PRs small and focused**. One logical change per PR; do not bundle unrelated changes.
