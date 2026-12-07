# Centura reusable GitHub Actions workflows

This repository contains the reusable workflows every Centura Frappe app calls from its own `.github/workflows/`:

- `ci.yaml` — bench setup, `bench run-tests` for the app, coverage report
- `linter.yaml` — pre-commit (ruff, prettier) and Semgrep
- `docs.yaml` — checks for the customer docs in `client_docs/`
- `create-version-based-on-tag.yaml` — version bump from a pushed tag

## Workflow: `ci.yaml`

Called with `uses: Centura-AG/centura_workflows/.github/workflows/ci.yaml@develop`.

The Frappe-stack apps (payments, erpnext, hrms) are installed without their desk assets and without their postinstall frontends (erpnext/banking, hrms/frontend, hrms/roster), none of which `bench run-tests` ever serves. The app under test and every app in `additional_apps` keep both, because `before_tests` hooks run frontend suites out of those `node_modules` trees. The yarn, uv and bench caches are all scoped to the pull request that wrote them, because every caller runs `on: pull_request` — they speed up re-runs and follow-up pushes within the same PR, not the first run of a new one.

An `additional_apps` entry is `org/repo` or `org/repo@ref`. Without `@ref` the app is fetched at the `frappe_branch` (`version-16`) if it has such a branch, else at the pull request's base branch, else at `develop`, else at its default branch. A pinned `@ref` has no fallback.

`apt_packages` is a space-separated list of extra apt packages the app's tests need on the runner, for example `poppler-utils tesseract-ocr`. They are installed on every run, also when the bench cache is restored.

### Runner minutes

Every push to a pull request re-runs the whole suite, so the workflow cuts runs where it can:

- A newer push to the same PR cancels the running jobs (`concurrency`, also in `linter.yaml` and `docs.yaml`).
- The test jobs are skipped when the PR only changes `*.md`, `client_docs/`, `docs/`, `.planning/`, `.claude/` or `LICENSE*` files. `Sanity Checks` still runs.
- `test_shards` (path of a JSON file in the app repo, default empty): splits the suite into parallel jobs. Each shard runs all its modules in one Python process instead of one `bench run-tests --module` per module, which saves the start-up and `before_tests` of every further module. Needs Frappe version-16 or later. In one process, tests run category by category (all unit tests of the shard, then all integration tests), and state a module leaves behind (patches, `frappe.flags`, caches) reaches the modules after it, so tests must clean up after themselves. A module that fails to import gets an error annotation and fails the shard; the other modules still run. Coverage is written once at the end of the shard, so a shard that hits the timeout reports none.
- `use_bench_cache` (boolean, default `true`): the bench with frappe, payments, erpnext and hrms (clones, venv, node_modules, built assets) and a dump of the test site with those apps installed are cached. The key holds the exact commit of every stack app (`git ls-remote` in `Sanity Checks`), the exact Python version, the Node version, the ISO week and a hash of the embedded install script; the bench is only saved when its clones match those commits. A restored bench loads the dump instead of `reinstall` + `install-app` of the stack, then fetches and installs the app under test and the `additional_apps` fresh, as before. With more than one test shard a `Build bench` job builds and saves the bench once and the shards restore it; if that job fails, every shard builds its own bench as without the cache. The yarn cache is only used when the bench cache is off. The `BENCH_CACHE_VERSION` repository variable busts the cache manually.
- `fail_fast` (boolean, default `true`): the first failing test shard cancels the other shards. Set `false` to see every shard's failures in one run.
- `skip_draft` (boolean, default `false`): no test jobs while the PR is a draft. The caller must then also trigger on `ready_for_review`, otherwise marking the PR ready starts no test run:

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

jobs:
  ci:
    uses: Centura-AG/centura_workflows/.github/workflows/ci.yaml@develop
    with:
      app_path: ${{ github.event.repository.name }}
      skip_draft: true
```

Besides the bench inputs (`frappe_branch`, `install_apps`, `additional_apps`, ...) it has these coverage inputs:

| Name | Type | Default | Meaning |
|---|---|---|---|
| `coverage` | boolean | `true` | Measure coverage in the test job (`bench run-tests --coverage`, or Frappe's `CodeCoverage` around the one process of a test shard) and evaluate the result in a separate `Coverage` job: total and per-file Python coverage in the job summary, patch coverage of the PR with [diff-cover](https://github.com/Bachmann1234/diff_cover), `coverage.xml` + `diff-cover.md/json` as artifact `coverage-<app>` (30 days). |
| `coverage_fail_under` | string | `'85'` | Minimum patch coverage in percent for new or changed lines. |
| `coverage_total_min` | string | `'80'` | Minimum total Python coverage of the app. Apps below it today can set a lower value in their own `with:` block until they catch up. |
| `enforce_coverage` | boolean | `true` | When `true`, the `Coverage` job fails below `coverage_fail_under` or `coverage_total_min`. When `false` (report-only) a warning annotation is written instead. A PR with the label `skip-coverage` is never failed. |
| `coverage_comment` | boolean | `false` | Post the patch coverage report as a sticky PR comment through a separate `coverage-comment` job. The caller job must grant `permissions: pull-requests: write`. |

Jobs and check names: `Sanity Checks` → (`Build bench`, sharded runs only) → `Python Unit Tests` → `Coverage` (→ `Coverage comment`, opt-in). The test job only collects the data (`.coverage` → filtered `coverage.xml`, per-file report, total, uploaded as the short-lived artifact `coverage-data-<app>`); the `Coverage` job needs no bench and takes about a minute: checkout with history, `pip install diff-cover`, download the data, evaluate. Test failures and coverage misses therefore show up as two different checks.

Coverage details:

- Test files, `patches/` and `node_modules/` are excluded from both the total and the patch numbers (`*/test_*.py`, `*/tests/*`, `*/patches/*`).
- The total counts every `.py` file in the app, including files no test imports.
- Patch coverage is computed against `origin/<base branch>` of the pull request (the `Coverage` job checks out with `fetch-depth: 0`). On non-PR runs only the total is reported.
- JavaScript: in the `Coverage` job, every directory with a `vitest.config.*` that contains at least one `*.test.*` / `*.spec.*` file (outside `node_modules/` and `e2e/`) is run with `vitest run --coverage` (v8 provider, lcov) and reported the same way. The package must declare `@vitest/coverage-v8` as a devDependency. Directories without test files are skipped, so frontends that only carry the scaffolded config are unaffected.

Enforcement is on by default. Turning the failing check into a merge gate means adding `Coverage` as a required status check in the repository ruleset; a caller can go back to report-only with `enforce_coverage: false` in its `with:` block.

## Workflow: `docs.yaml`

Checks the customer docs in `client_docs/` against `CONVENTIONS.md` of Centura-AG/centura_docs. A repo opts in with one job:

```yaml
name: Docs

on:
  pull_request:
    types: [opened, synchronize, reopened, labeled, unlabeled]

jobs:
  docs:
    uses: Centura-AG/centura_workflows/.github/workflows/docs.yaml@develop
```

The job is green and skips all setup when the repo has no `client_docs/` folder or the folder is empty. Inputs `python_version` and `node_version` are optional.

Checks (one GitHub annotation per error, with `file` and `line` where known):

- markdownlint (`markdownlint-cli2` 0.18.1, config `docs_check/.markdownlint.jsonc`): no raw HTML, no `#` heading in the body, long lines allowed
- file and folder names, depth, folder `README.md` files and their keys
- frontmatter schema of pages, translations and version variants
- links and images: relative targets exist, `app:` syntax, same-repo `app:` targets exist, `https://` only, images exist or have a `shots.yaml` entry
- `shots.yaml` schema
- covers check on pull requests: a change to an item listed in a page's `covers` fails when no file of that page group changed. The label `no-docs` skips it. It is skipped in the docs app itself (a `client_docs/README.md` with `layer: platform`), where the vendor-folder names are also allowed.

The checker is `docs_check/check_docs.py` (Python, PyYAML 6.0.3 only). The workflow checks out this repo a second time at `github.job_workflow_sha`, the commit of the called workflow file, so the checker always matches the ref in the caller's `uses:` line.

Run it locally in a repo:

```bash
python docs_check/check_docs.py --root /path/to/repo --format plain
python docs_check/check_docs.py --root . --base origin/develop --head HEAD --format plain
```

Run the unit tests (they build fixture trees in temporary folders and need `git`):

```bash
pip install pyyaml==6.0.3
python -m unittest discover -s docs_check/tests -v
```

The workflow `test-docs-check.yaml` runs them on every pull request that touches `docs_check/`.

## Workflow: `create-version-based-on-tag.yaml`

### Purpose
This workflow extracts the version number from a pushed Git tag and updates `__version__` in the specified Python package's `__init__.py` accordingly.

### Location
```
.github/workflows/create-version-based-on-tag.yaml
```

## Inputs
The workflow is designed to be reusable using `workflow_call`. It accepts the following input:

| Name          | Description                                         | Required | Type   | Default          |
|--------------|-----------------------------------------------------|----------|--------|------------------|
| package_path | Path to the package directory containing `__init__.py` | ✅        | string | `my_repo_name`   |

## Permissions
The workflow requires `contents: write` permission to create and push tags.

## Usage Example

### Create Version from TAG

```yaml
name: Version Tag Creator

on:
  push:
    tags:
      - 'v*'

jobs:
  call-version-tag-workflow:
    uses: Centura-AG/centura_workflows/.github/workflows/create-version-based-on-tag.yaml
    permissions:
      contents: write
    with:
      package_path: ${{ github.event.repository.name }}
      pushed_tag: ${{ github.ref_name }}

```

## Requirements
- The target repository must contain a Python package with an `__init__.py` file where `__version__` is defined.
- The workflow should be triggered when a version tag (`v*`) is pushed.
- Ensure `contents: write` permission is granted to allow tag creation.

## License
This project is licensed under the MIT License. You are free to use, modify, and distribute it. However, it comes without any warranty or liability. Use it at your own risk.

