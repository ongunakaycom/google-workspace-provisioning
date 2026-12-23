# Contributing to `google-workspace-provisioning`

This repository follows an **enterprise-grade Git workflow**. All changes — including those by maintainers and admins — go through a branch → Pull Request → green CI → merge process. No direct pushes to `main`.

## 1. Git Workflow (Hard Rule)

| Step | Action |
| :--- | :--- |
| 1 | **Never push directly to `main`**. `main` is protected and deployable at all times. |
| 2 | Create a feature branch from `main`: `git checkout -b <type>/<short-description> main` |
| 3 | Branch naming: `feat/...`, `fix/...`, `docs/...`, `chore/...` |
| 4 | Open a Pull Request against `main` before any change is merged. |
| 5 | PR must be **green** before merge: CI (Python matrix tests 3.11/3.12/3.13 + GHCR build) must pass. |
| 6 | Merge only via the PR (squash or merge commit). No self-merging bypassing CI. |
| 7 | Non-trivial changes (backend logic, Dockerfile, CI/CD, security files) require at least one approval from a different contributor/admin. |
| 8 | Keep PRs small and focused. One logical change per PR. |

## 2. Before Opening a PR

Run the full verification loop from the repository root:

```bash
# 1. Full offline test suite (must pass 100%)
python -m unittest discover -s tests -t . -v

# 2. CLI dry-run against example fixtures
python -m provisioner.cli \
  --input data/new_hires.example.csv \
  --snapshot data/snapshot.example.json

# 3. (When touching Dockerfile / container packaging)
docker build -t google-workspace-provisioning:test .
docker run --rm \
  -v "$(pwd)/data:/app/data:ro" \
  google-workspace-provisioning:test \
  --input data/new_hires.example.csv \
  --snapshot data/snapshot.example.json
```

Expected results:
- 26 tests, zero failures
- CLI exit code `0`, 11 actions (Ada Lovelace emits 0 — idempotent)
- Docker container runs as non-root and exits cleanly

## 3. Commit Message Convention

Use [Conventional Commits](https://www.conventionalcommits.org/) matching repository history:

```
feat(provisioner): ...
fix(cli): ...
docs: ...
feat(ci): ...
chore(deps): ...
```

## 4. Repository Invariants (Enforced by Tests & AGENTS.md)

- **Zero external Python dependencies** — stdlib only (`provisioner/` + `tests/`)
- **Pure plan / apply separation** — `build_plan()` is side-effect-free; `--apply` gates mutation
- **Strict idempotency** — re-running on converged state emits `0` actions
- **Fail-fast OU allowlist** — invalid OUs abort with exit code `2`
- **Suspension-first offboarding** — leavers suspended before group removals
- **Zero license reclamation on leavers** — licenses stay attached until Drive/Vault verified
- **Credential hygiene** — never commit `.env`, `credentials.json`, or real tenant snapshots/PII

See `AGENTS.md` for the full coding-agent contract (the single source of truth for all agents).

## 5. Cross-Layer Sync

When CLI flags, GHCR image tags, Python versions, or architecture guarantees change, update in the same commit/PR:
- `README.md`
- `docs/index.html`
- `docs/llms.txt`
- `apps_script/`

## 6. Opening a Pull Request

1. Push your feature branch: `git push origin <branch-name>`
2. Open the PR on GitHub targeting `main`
3. Verify the CI status check is green before requesting review
4. Request review from at least one other contributor/admin for non-trivial changes
5. After approval and green CI, merge via the PR (squash or merge commit)

---

Thank you for helping keep this high-compliance provisioning engine safe, deterministic, and reviewable.
