# Contributing to Neurali

Thank you for contributing.

## Ground rules
- preserve approval-first behavior
- do not introduce silent scope expansion
- do not introduce fake host/model automation claims
- keep documentation aligned with behavior
- prefer simple, auditable changes over hidden complexity

## Contribution flow
1. open an issue or discussion when the change is substantial
2. describe the problem, the intended behavior, and the governance impact
3. send a pull request with focused scope
4. include tests or validation notes when relevant
5. update docs when behavior changes

## Versioning rule
If you change the framework behavior, update:
- `.neurali/version.json`
- the appropriate changelog file
- any affected docs in `docs/.neurali/`

## Model-policy rule
Do not write PRs that imply Neurali switched models automatically unless there is explicit, verifiable host integration and the docs are updated accordingly.
