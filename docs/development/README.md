# Orbit Data: development

The contract package is intentionally dependency-free at runtime. Changes here affect multiple
capability and provider packages, so keep the shared API small, typed, and explicit about its
behavioral guarantees.

## Local setup and checks

From the repository root:

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
pip-audit --skip-editable --progress-spinner off
python -m build
```

The protocol tests use in-process fixtures and need no database or network service. These checks
verify this package's shape and typing; they do not prove that provider implementations meet the
contract or that transaction behavior is correct against a live database.

## Changing a public contract

Before adding a method or changing a signature, inspect all capability and provider consumers in
the workspace. State which behavioral guarantees are required for every conforming implementation
and which remain implementation-defined. Prefer provider-neutral terms and Python standard types;
do not add driver dependencies here.

Add tests for runtime protocol structure and supported public exports, and coordinate any behavior
change with the affected adapters. Update the README, architecture and operations guides, docstrings,
and release notes when the contract changes. Because this project is alpha, incompatible API
changes are possible, but they still need clear migration guidance for workspace consumers.

## Contribution practices

Follow [CONTRIBUTING.md](../../CONTRIBUTING.md), the code of conduct, and project governance. Keep
examples runnable, explain security-sensitive behavior, and distinguish local validation from
hosted CI or release verification. Do not include real credentials or production data in fixtures.

## Release readiness

The README identifies Orbit Data as an unpublished alpha package. CI validates the CPython
3.11–3.14 matrix, dependency audit, and wheel/source build, but there is no package-publishing job.
Those checks do not establish installation from built artifacts or release provenance.

Before a release:

- Update the package version and changelog. Review the Python range, Apache-2.0 metadata, and
  packaged README; confirm the runtime dependency set remains empty unless a dependency is required
  by the public contract.
- Require hosted CI, dependency audit, and both distributions to build on the exact release commit.
- Install and exercise the wheel and source distribution in a clean environment. Inspect their
  contents and metadata, including `Requires-Python` and the dependency list.
- Verify protocol compatibility with `orbit-sql` and each supported repository adapter. Cover
  bounded reads, missing-result behavior, conflict mapping, transaction commit/rollback, context
  lifetime, and cancellation using deterministic implementations. Record provider-backed behavior
  separately when it is required for an adapter release.
- Add and review a protected publishing workflow that records artifact provenance and uses
  short-lived credentials, such as trusted publishing with OIDC where the registry supports it.
  Verify registry ownership and release permissions before enabling publication.

Do not claim that a provider implementation meets the repository contract based on this protocol
package's unit tests alone.
