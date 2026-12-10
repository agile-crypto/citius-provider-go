# citius-provider-go

## About this repo

<!-- Owned by people. Agents propose changes by pull request (factory-knowledge skill). -->

- **Purpose:** Generated Go code (protobuf messages, gRPC and grpc-gateway) for the provider-side contract `caas.provider.v1`, the interface between citius-core/citius-server and crypto providers. The `.proto` sources live in citius-server under `proto/server/provider/`; this repo only holds generated code.
- **Layout:**
  - `gen/provider/*.pb.go` - messages for identity, key management, crypto, key establishment, random, key encodings and streaming.
  - `gen/provider/*_grpc.pb.go` - five services: `ProviderIdentityService`, `KeyOrchestrationService`, `CryptoService`, `KeyEstablishmentService`, `RandomService`.
  - `gen/provider/*.pb.gw.go` - grpc-gateway handlers for those services.
  - `go.mod`, `go.sum` - module `github.com/agile-crypto/citius-provider-go`; requires citius-api-go.
- **Build and test:** No Makefile, no tests and no `.github/` in this repo. Publication runs in citius-server: `citius-server/.github/workflows/publish-citius-provider-go.yml`, on `provider-v*` tags or manual dispatch. In `citius-server/proto/` it runs `buf lint --path server/provider` and `buf generate --path server/provider`, copies `gen/go/server/provider` to `gen/provider`, recreates `go.mod`, runs `go mod tidy` and `go build ./...`, and opens a PR here. Local, non-mutating check: `GOWORK=off GOFLAGS=-mod=readonly go build ./...` (passes at this commit). Pure Go: no cgo or OpenSSL. Regenerating needs the Buf CLI, in a citius-server checkout.
- **Uses / used by:** Uses citius-api-go (`go.mod:7`). Generated from citius-server. Used by citius-core and citius-server.
- **Pitfalls:** (hard rules: see the conventions skill's rules below)
  - Never edit `gen/provider/`: it is generated (`gen/provider/crypto.pb.go:1`) and replaced on every publication (`citius-server/.github/workflows/publish-citius-provider-go.yml:83`). Change `citius-server/proto/server/provider/` and tag `provider-v*` there (`citius-server/.github/workflows/publish-citius-provider-go.yml:17`).
  - The import path is `github.com/agile-crypto/citius-provider-go/gen/provider`. The server workflow comment says `gen/go/**` (`citius-server/.github/workflows/publish-citius-provider-go.yml:5`), but it copies to `gen/provider` (same file, line 85).
  - This is not the public `ProviderService` in api: that one is `caas.crypto.v1`; this package is `caas.provider.v1` (`citius-server/proto/server/provider/crypto.proto:3`).
  - Shared types come from citius-api-go `gen/go/types` and `gen/go/messages` (`gen/provider/crypto.pb.go:11`), and `go.mod` still pins citius-api-go `v0.1.0` (`go.mod:7`). A provider change that needs a new shared type needs a citius-api-go release first.
  - Releases are tagged by hand: there is no tag workflow here, only the `v0.1.0` tag, and the server PR text asks the reviewer to "merge and tag" (`citius-server/.github/workflows/publish-citius-provider-go.yml:124`).
- **Ask the graph:**
  - `graphify explain "KeyOrchestrationServiceServer"` (`GenerateKey`, `DestroyKey`, `ExportPublicKey` and their gateway handlers)
  - `graphify query "SignDigestRequest and ProviderOutput" --budget 1500` (provider requests and the shared `ProviderOutput` from citius-api-go)

<!-- factory-console:skills -->
## Project knowledge

- Design goals of Citius-Agent-Project: [citius-plans/DESIGN_GOALS.md](https://github.com/agile-crypto/citius-plans/blob/HEAD/DESIGN_GOALS.md). Read them before you plan, spec or review a change.
- This repo in Citius-Agent-Project: Go code generated from the provider protos (the port between core and provider backends).. Uses `citius-api-go`. Used by `citius-core`, `citius-server`.
- People own the "About this repo" section of this file, outside these markers: purpose, layout, build and test, pitfalls.
- Find your way with the code graph before grepping: `graphify update .`, then `graphify query "..."` (`code-graph` skill). `graphify-out/` is local: never commit it.
- Learned something that will still be true next month? Propose it by a small docs-only pull request: facts about this repo go in "About this repo" (outside these markers, which the console rewrites), goals and decisions in the design goals file. Agent memory holds only short working notes.

## Skills

People and agents working here use these skills, kept in `.agents/skills/`. The factory console
installs and updates them from the project's catalog by pull request; change them there, not in this repo.

- `add-algorithm`: Steps to add a cryptographic algorithm to Citius behind a template, with provider support, properties, tests and docs. Use when a card asks for a new algorithm or parameter set.
- `agilecrypto-contracts`: Use before planning, changing or reviewing a Citius interface that crosses repositories: public, provider or storage protobufs, generated bindings, SDK and C consumers, gRPC error mapping and golden rules R1–R6.
- `citius-proto-sync`: Synchronize Citius protobuf contracts, generated Go/Python binding releases and consumers after a public API, provider or storage proto change. Use to review generation, publishing order, import paths, compatibility and source/output drift.
- `citius-provider-go-conventions`: Use before updating or reviewing citius-provider-go, the generated provider-side Go protobuf/gRPC module published from citius-server. Covers public-type dependencies, opaque key material, persistence compatibility and provider release checks.
- `code-graph`: Use before grepping or reading many files in a repo: build or refresh the repo's graphify knowledge graph and ask it where something is defined, who calls it, what a change affects and how a flow runs; then read only what it points to.
- `factory-knowledge`: Use at the start of every card and whenever you are unsure what a project wants: where the project's design goals, each repo's facts and rules, the card's own history and your notes live, which one wins, and how to change what agents know (by pull request, never by memory).

## Rules

Hard rules for this repo. Each skill's `references/` folder holds the evidence and the exceptions.

### citius-provider-go hard rules

Evidence and verification limits are in `.agents/skills/citius-provider-go-conventions/references/contracts.md` and `findings.md` under that references directory.

| ID | Rule | Enforced |
|---|---|---|
| PROVGO-1 | No handwritten runtime code or manual generated edits. Change owning server provider protos/generator, then review the entire upstream regeneration. | generated headers; workflow replaces gen/ on publish; review |
| PROVGO-2 | Keep module github.com/agile-crypto/citius-provider-go, the Go directive the server workflow writes, wire package caas.provider.v1 and published gen/provider path. Source output gen/go/server/provider is only an assembly input. | upstream CI build; review |
| PROVGO-3 | Reuse citius-api-go types/messages; do not copy them or import core/server/SDK implementations into bindings. | build for cycles; dependency review, no depguard |
| PROVGO-4 | Never reuse/renumber published fields/enums, especially GenerateKeyResponse persisted by core. Keep removed numbers/names reserved; treat unreserved GenerateKeyResponse field 4 as burned. Review FILE compatibility separately. | manual Buf breaking/review; no CI gate |
| PROVGO-5 | Treat key_material as provider-interpreted opaque bytes. Keep private/public encodings distinct; zero encoding retains legacy fallback. Sign hashes a message; SignDigest takes a digest. | consumer tests; review |
| PROVGO-6 | Applicable successful responses must set ProviderOutput.algorithm_output, including no_output. Descriptors are not validation calls; check runtime boundaries and required-oneof gaps. | consumer tests/validation; review |
| PROVGO-7 | Release source tree must reproduce generated contracts and resolve dependencies without sibling replacements. Publish shared API types first: publication's go mod tidy resolves the api-go release available then. go.mod on main has no replace. | upstream clean assembly/build; manual regen diff; review |
| PROVGO-8 | Source provider-v* or dispatch publishes generated/ref PRs; no provider auto-tag template is installed. After reviewed merge, destination tag drops provider- prefix. Do not assert nightly drift checks. | source CI; manual tag/review |
| R1.7 | provider.Backend and optional capability interfaces belong to core; unsupported generated services are not automatically supported capabilities. | consumer tests/review |
| R1.10 | gen/provider commits are the upstream generated-only publication exception. Never stage graphify-out/ or handwritten implementations. | review |
| R5.5 | Never log opaque/private material, credentials or PINs. Generated String/protojson/gateway output does not supply secret redaction. | review |
| R6.6 | Stage explicit paths; no bypass/amend; push only when asked. This module has no local make ci or tracked hooks suite. | review |

More rules: `.agents/skills/add-algorithm/RULES.md`, `.agents/skills/agilecrypto-contracts/RULES.md`.
<!-- /factory-console:skills -->
