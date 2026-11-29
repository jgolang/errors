# AGENTS.md

## Project

**errors**: Go application errors with stable codes, user-safe public messages, kinds for transport status mapping and stack traces; compatible with errors.Is/As

- **Stack:** Go (`go.mod`).
- **Layout** (from the card `context/repos/errors.md` of the workbench):
  - `errors.go`: the `Error` type with `Detail`, `StackTrace` and `StackTraceStr` (`errors.go:15`).
  - `functions.go`: constructors `New`, `NewC`, `Define`, `With`, `WithC`, `Wrap`, `WrapC`, and stack capture capped at 50 frames (`functions.go:13`).
  - `helpers.go`: readers `CodeOf`, `KindOf`, `Is`, `PublicMessage` (`helpers.go:11`).
  - `codes/`: the `Coder` interface, `codes.New` and the built-in codes (`codes/codes.go:4`), and kinds (`codes/kind.go:5`).
  - `example_test.go`, `example_uniqueness_test.go`: runnable examples; `errors_benchmark_test.go`: benchmarks.
  - `docs/adr/`: decision records.
- **Workbench:** part of the jgolang project; its workbench is `jgolang/workbench-jgolang`.

## Commands

```sh
go vet ./...                                             # from CI: .github/workflows/ci.yml
go test -race -cover ./...                               # from CI: .github/workflows/ci.yml
go run golang.org/x/vuln/cmd/govulncheck@v1.10.0 ./...   # from CI: .github/workflows/ci.yml
```

This repo owns and keeps its `mise.toml` current: the workbench scaffolds the baseline once (`mise run mise-scaffold`), and the repo keeps its tools and tasks in step with its code from there on; the workbench never pushes mise updates to it.

## Inherited rules

Read [docs/agents/foundations.md](docs/agents/foundations.md) (global rules, managed by the template) and [docs/agents/project.md](docs/agents/project.md) (this project's rules, synced from the workbench by agents-sync) before you work. The rules here and the invariants below apply even if you cannot read them.

## Invariants

No level can change these, not even with a deviation:

- **I1.** Never commit secrets, credentials or personal data to git.
- **I2.** Never force-push or rewrite the history of the main branch or of a branch with an open PR.
- **I3.** Nothing enters the main branch without a PR and without its checks passing, in every repo, the workbench included; where the GitHub plan offers no branch protection, never commit or push to main directly.
- **I4.** Never disable or skip tests or checks to make something pass.
- **I5.** Report vulnerabilities privately, never in public issues.
- **I6.** A change is not done until the documentation it affects is updated.
- **I7.** Ask for the owner's decisions, do not assume them; confirm what is hard to revert before doing it.
- **I8.** Respect licenses and ownership: do not copy code or content from third parties or other organizations without permission.

## Deviations

None. When this repo changes something a higher level (global, organization or project) defines, add one line here: what changes, why, and a link to the issue or decision. Delete the line when it no longer applies. Invariants cannot be deviated.
