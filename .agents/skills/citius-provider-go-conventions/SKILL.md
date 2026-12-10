---
name: citius-provider-go-conventions
description: "Use before updating or reviewing citius-provider-go, the generated provider-side Go protobuf/gRPC module published from citius-server. Covers public-type dependencies, opaque key material, persistence compatibility and provider release checks."
---

# citius-provider-go conventions

## Scope

Module: `github.com/agile-crypto/citius-provider-go`; the Go directive is in `citius-provider-go/go.mod`.
It distributes the provider wire package `caas.provider.v1` as Go package `provider`.
Canonical source ownership is `citius-server/proto/server/provider/`.
This is not the public `caas.crypto.v1.ProviderService` and not a provider implementation.

Tracked content is generated Go under `gen/provider/` plus `go.mod` and `go.sum`.
There is no handwritten Go, README, local proto generator, test suite, Makefile or `.github/` CI.
Whether source and output agree is a manual regeneration check, not a gate; do not repair output by hand.

## Layout and dependencies

| Path | Owns | May depend on |
|---|---|---|
| `go.mod`, `go.sum` | Module/runtime identity; requires citius-api-go (version in go.mod), no replace | citius-api-go, protobuf, gRPC, gateway and validation descriptors |
| `gen/provider/*.pb.go` | Identity, lifecycle, crypto, establishment, random, key encodings and streaming messages | Exact citius-api-go types/messages plus protobuf runtimes |
| `gen/provider/*_grpc.pb.go` | Five service client/server interfaces and full-method constants | Same generated package and gRPC runtime |
| `gen/provider/*.pb.gw.go` | Unbound HTTP gateway handlers | Same generated package, gateway and gRPC runtimes |
| `graphify-out/` | Local graph only | Never part of publication |

All generated code is in one import path: `github.com/agile-crypto/citius-provider-go/gen/provider`.
Do not use `gen/go/provider` or `gen/go/server/provider` as the published import path.
Server generation writes the git-ignored `gen/go/server/provider` tree in the server checkout
(`citius-server/proto/buf.gen.yaml`); publication copies it to `gen/provider`
(`citius-server/.github/workflows/publish-citius-provider-go.yml`, step "Assemble citius-provider-go module tree").
Shared AlgorithmDetails, scope params and ProviderOutput come from citius-api-go, not duplicated definitions.
Bindings must not import core/server/provider implementations or SDK code.

Core's `provider.Backend` uses these request/response types; optional interfaces
represent Signer, Cipher, Macer, Hasher, Randomizer and KeyEstablisher capabilities.
Server implementations import `citius-provider-go/gen/provider` directly.
Conversion, policy, key lookup/versioning and orchestration remain in core/server.
No Boundary repository/KMS/factory/error-logging layer exists in this generated module.

## Before you change code

1. Read `citius-plans/GOLDEN_RULES.md` from the workspace root.
2. Read the owning provider proto, server Buf template and publishing workflow.
3. Confirm source and output still agree: regenerate in a scratch copy of server proto and diff with `gen/provider`.
4. Trace every shared public type through citius-api-go; publish required public types before provider releases.
5. Preserve caas.provider.v1 and published gen/provider type identity.
6. Do not hand-edit generated output or add a domain/adapter package here.
7. Treat GenerateKeyResponse field numbers as persisted-data contracts: core stores the entire protobuf.
8. Distinguish raw public-API key formats from provider-private/public material encodings.
9. Verify actual optional capability support rather than assuming all generated RPCs are implemented.
10. Check go.mod has no local replace; publication's `go mod tidy` resolves the api-go release available then.

Provider requests carry opaque material plus explicit typed dispatch inputs.
Core owns the key identity, policy and chosen template; providers execute and return output.
Sign hashes a message; SignDigest signs an already-computed digest. Do not swap these semantics.
Every successful applicable response must set ProviderOutput.algorithm_output, even no_output.
GenerateKeyRequest carries only `algorithm`; core derives key provenance itself.
GenerateKeyResponse field 4 is an unreserved gap (old public_key_output); never reuse it.

## Before you commit or approve regeneration

| Cwd / command | Meaning |
|---|---|
| citius-server/proto: `buf lint --path server/provider` | Exact provider publication lint gate |
| citius-server/proto: `buf build --path server/provider` | Read-only source compile check |
| citius-server/proto: `buf breaking --against '../.git#ref=main,subdir=proto' --path server/provider` | Review check for branches; not a generated-snapshot comparison or CI gate |
| citius-server/proto: `buf generate --path server/provider` | Exact provider publication generation; writes output |
| Assembled module: `go mod tidy` then `go build ./...` | Exact upstream publication gate; changes metadata in assembled destination |
| Scratch copy of citius-server/proto: `buf generate --path server/provider`, then `diff -r ../gen/go/server/provider <provider-go>/gen/provider` | Drift check; manual only |
| citius-provider-go: `GOWORK=off GOFLAGS=-mod=readonly go build ./...` | Standalone build (no replace); not CI |
| citius-provider-go: `GOWORK=off GOFLAGS=-mod=readonly go vet ./...` | Additional check, not CI |

There is no local make ci, unit/contract test suite, depguard or forbidigo configuration.
Downstream provider tests live in citius-server; they are not this repo's CI.
Consumers build it against the api-go version their own go.mod requires, which can be
newer than the floor in this go.mod: compare `citius-core/go.mod` and `citius-server/go.mod`.
Routine publication recreates go.mod, so any local replace would be dropped.
Do not run source generation/tidy/publishing in real checkouts as read-only checks.

## Most important rules

1. **PROVGO-1:** Fix server provider sources/configuration, never generated files manually.
2. **PROVGO-2:** Preserve caas.provider.v1 and published gen/provider import paths.
3. **PROVGO-3:** Reuse exact public API types; bindings stay below core/server implementations.
4. **PROVGO-4:** Never reuse/renumber persisted GenerateKeyResponse fields or published enum values.
5. **PROVGO-5:** Preserve opaque material, typed private/public encodings and Sign/SignDigest semantics.
6. **PROVGO-6:** Return explicit provider output; validation annotations need a runtime call.
7. **PROVGO-7:** Publish only from a source tree that reproduces gen/provider and resolves without replace.
8. **PROVGO-8:** Review provider-v source releases and generated PRs; destination v tags are currently manual.
9. **R1.7:** Optional core capability interfaces, not all generated services, define actual provider support.
10. **R1.10:** Generated publication is scoped; do not commit graph artifacts or handwritten implementations.
11. **R5.5:** No message dumps containing private material/PINs/credentials; generated String methods do not redact.
12. **R6.6:** Explicit paths, no hook bypass/amend, and push only when asked.

## References

- [Compact rules](./RULES.md)
- [Contracts, architecture, checks and evidence](./references/contracts.md)
- [Source/generated disagreements and limitations](./references/findings.md)

