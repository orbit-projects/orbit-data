# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Document local workspace installation because `orbit-data` is not available on public PyPI.
- Define async repository and unit-of-work contracts with bounded list operations and explicit
  commit, rollback, and context-lifetime behavior.
- Add typed conflict errors that keep storage-driver messages and stored values out of public errors.
