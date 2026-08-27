# Contributing

Ansible role that installs and configures HAProxy on CentOS, Debian, Ubuntu, and Alpine.

## Development setup

See [AGENTS.md](AGENTS.md#commands) for build/test commands — not repeated here.

## Opening a PR

Use this repo's [PR template](.github/PULL_REQUEST_TEMPLATE.md) — link the ticket (Jira/Linear/an
issue) and describe how the change was verified.

## Before you open a PR

- [ ] `bundle exec kitchen test` passes locally
- [ ] `CHANGELOG.md` updated under `[Unreleased]` if this changes role behavior
- [ ] Docs (`README.md`/`AGENTS.md`) updated if this changes how the role is built, run, or used
