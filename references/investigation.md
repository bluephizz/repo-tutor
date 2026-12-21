# Investigating a repo before teaching it

Survey broadly, then read deeply only where the current station needs it. The survey commands here are read-only; for running the project, follow "Running code" in SKILL.md.

## Contents
1. Survey order
2. History
3. Tracing a path
4. Extracting conventions
5. Large or unusual repos

## 1. Survey order

1. README, docs/, ADRs, CONTRIBUTING, CHANGELOG, agent instruction files.
2. Manifests and lockfiles (package.json, pyproject.toml, go.mod, Cargo.toml, pom.xml and so on): language, framework, dependencies, scripts.
3. Tree: `git ls-files`, grouped by top-level directory. Ignore vendored and generated code, and say that you did.
4. Entrypoints: main functions, server bootstrap, CLI definitions, route tables, event and queue consumers, cron jobs, exported public API.
5. Runtime shape: Dockerfile, compose, CI workflows, infrastructure files, env examples.
6. Tests: they show intended behavior and how the author expects parts to be used.

Note `git rev-parse --short HEAD`.

## 2. History

History is the closest thing to the author's memory.

- `git log --oneline | wc -l` and `git rev-parse --is-shallow-repository`: if shallow or squashed, say that intent evidence is thin.
- `git log --reverse --stat | head -200`: what existed first, which is usually the core.
- `git log --format= --name-only | sort | uniq -c | sort -rn | head -20`: files that change most.
- `git log -S'<symbol>' --oneline`: when something appeared or disappeared.
- `git log -L :<function>:<file>` and `git blame`: why a particular line exists.
- `git log -i --grep='revert\|fix\|workaround\|hack'`: scars, which feed station 7.
- Search the code for TODO, FIXME, HACK, XXX, "do not", "careful".

If a PR or issue tracker is reachable through an available tool, read the discussions behind key commits.

## 3. Tracing a path

Pick the most representative operation the system performs. Follow it from entrypoint to final effect, noting for each hop: file and symbol, input shape, output shape, state read or written, and how errors travel. Watch for hops that are invisible in a text search: dependency injection, decorators, middleware registration, event emitters, reflection, code generation, naming-convention routing. If a hop cannot be confirmed, keep it marked as inferred.

## 4. Extracting conventions

A convention is something the code does repeatedly. Open at least three examples before calling it one, and report exceptions. Look at: naming, file and folder layout, module boundaries, error handling, logging, validation, configuration access, async and concurrency style, typing strictness, comments, test structure, commit message style. Linter and formatter configs state which rules are enforced by tools, as opposed to followed by habit. Separate the two.

## 5. Large or unusual repos

- Monorepo: map packages and their dependencies first; teach one, showing where it touches others.
- Library: the trunk follows a typical caller's use of the public API.
- Frontend: follow one user interaction from event to rendered result.
- Data or ML: follow one record from source to output, including schemas and artifacts.
- Infrastructure: follow one change from file to deployed resource.
- No git history: skip section 2 and label intent accordingly.

With subagents available, parallel read-only surveys of separate areas are useful. Verify any claim of theirs before drawing or citing it.
