# Handover

**Last updated:** 2026-12-28 (JST), by Claude Code

## Current state

The weekly Dependabot PR #130 is merged. It brings OpenTelemetry 1.48.0 and
SQLite 1.64.0. The application module requires Go 1.27.3, and mise uses the same
version. CI and release select Go from the application module.

Dependabot now gives its weekly PR a Conventional Commits title. Without the
`commit-message` setting, #130 failed the PR Title check until its title was
edited by hand.

## Next actions

1. When the next weekly Dependabot PR opens (Wednesday 18:36 UTC), check that
   its title starts with `chore(deps):` and that the PR Title check passes.
2. Keep the Go version of the application module, mise, and the E2E Docker image
   aligned in future dependency updates.

## Context

`just update-lint-go` updates only golangci-lint and its required dependencies.
Flatt and Takumi setup steps remain absent. Existing human-owned decisions
in `docs/decision-queue.md` are unchanged.
