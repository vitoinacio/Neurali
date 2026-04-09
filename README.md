# Neurali

Neurali is an open source, approval-first orchestration framework for AI coding agents operating inside IDE copilots and chat-driven engineering workflows.

Version in this repository: **1.0.5v**.

## What Neurali does
- classifies the current stage of work
- enforces governance and approval gates
- keeps scope explicit and auditable
- supports guided discovery for existing projects and guided foundation for new projects
- recommends the most effective and most economical model profile **without pretending to switch models automatically**
- pauses at a mandatory checkpoint and waits for the user before continuing

## Core principles
- approval-first
- mandatory governance
- no silent scope expansion
- no fake automation claims
- no silent premium escalation
- clear audit trail per stage

## Model policy in 1.0.5v
Neurali does **not** switch models on its own.

It now supports:
- `manual-model-checkpoint` (default)
- `fixed-model`
- `host-native-routing`

In the default mode, Neurali:
1. classifies the stage as `light`, `medium`, `heavy`, or `critical`
2. suggests the best-fit model profile for that stage
3. explains whether premium is actually needed
4. stops and asks the user to switch models manually if desired
5. waits for the user response
6. records an audit entry
7. only then continues

## Repository layout
- `.neurali/` - core framework commands, policies, templates and runtime instructions
- `docs/.neurali/` - governance and example session documents
- `.github/` - community and repo automation files
- `CHANGELOG-NEURALI-*.md` - version history snapshots

## Quick start
1. Clone the repository.
2. Open it in your preferred host/IDE.
3. Use `/iniciar` to classify the workspace and initialize governance.
4. Choose the Git policy.
5. Choose the model policy.
6. Respond to the mandatory model checkpoint.
7. Proceed to `/planejar` and `/executar` only after approvals are in place.

## Supported host posture
Neurali is designed to work with hosts such as Claude Code, Cursor, VS Code, OpenCode, Antigravity, and Trae.

Neurali does **not** claim host-level model switching automation. Model changes are either:
- manual by the user, or
- native to the host, when the user explicitly keeps host-native routing enabled.

## Open source
This repository is released under the Apache License 2.0.

See:
- `LICENSE`
- `NOTICE`
- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`
- `SECURITY.md`

## Status
Current release channel: `alpha`
