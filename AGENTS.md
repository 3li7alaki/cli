# cli

`new` is the cheap half. `check` is the load-bearing half: a template only stops drift at
creation time, and every drift observed so far happened afterwards.

## One copy of the canonical files

Never add a second copy, not under `check`, not at the repo root, not as a GitHub
template repo. Three copies existed once and that is the exact failure this tool sells
itself as preventing. `go:embed` cannot reach a parent directory, which is why the
single copy lives under `scaffold` rather than at the root.

`cli/go.mod` inside the template is stored as `go.mod.tmpl` because an embedded
`go.mod` would create a nested module boundary. `New` strips the suffix when writing.

## Rules
- No third-party dependencies. `cli/go.mod` must stay free of `require`. Stdlib `flag`
  plus a switch on `os.Args` is the whole command layer, and it is enough.
- Every command takes `--json`. Human output is never the integration protocol.

- A new `check` rule needs a real bug behind it. The nine that exist each catch one that
  was observed in a real repo, not one that seemed plausible.
- Releases roll: every push to main republishes the single `latest` release.
- This repo is scaffolded by itself. `cli check .` must pass here too.

## Gates

    cd cli && gofmt -l . && go vet ./... && go build ./... && go test ./... -count=1
    go run ./cmd/cli check ..
