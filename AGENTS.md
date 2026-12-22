# metagrab

Go library, CLI and HTTP adapter that extract link-preview metadata from URLs. [docs/reference.md](docs/reference.md) is the full usage reference; keep the README short and put details there.

```bash
go test -short -race ./...          # no network
go test -tags=integration ./...     # hits real websites
go vet ./...
go run honnef.co/go/tools/cmd/staticcheck@latest ./...
go run golang.org/x/vuln/cmd/govulncheck@latest ./...
```

## Rules

- The root module depends only on `golang.org/x/net`, `x/sync` and `x/text`. Comparison libraries belong in `bench/go.mod`.
- Every mask gives the same metadata. `ContentField` buffers the body but runs the same streaming extractor, so do not add a separate DOM path. When you change extraction, test masks with and without `ContentField`.
- Anything that fetches URLs must keep working with `WithDenyPrivateNetworks` (SSRF protection, `policy.go`).
- Every error returned to callers is a `*FetchError` with an `ErrorCode`.
- Tests use `httptest`; network tests sit behind the `integration` build tag.
- Public API changes need a `CHANGELOG.md` entry. Changing an exported identifier is a breaking change.
- `docs/benchmarks/` is generated (`cd bench && go run .`). Benchmark claims in the README and `site/` must match `docs/benchmarks/results.json`.
- Conventional Commits.

Pushing a `vX.Y.Z` tag publishes a release. Merging changes to `site/` deploys the website.
