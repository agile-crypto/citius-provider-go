# Provider bindings: contracts, architecture and checks

Evidence describes `main` of citius-provider-go and of the canonical source, citius-server.
Check source/output agreement with a scratch regeneration (see Verification).

## Public Go surfaces

Module `github.com/agile-crypto/citius-provider-go` (Go directive in go.mod), one published package
`gen/provider` named provider. Sources specify `caas.provider.v1` and the same
published Go path. This is distinct from northbound caas.crypto.v1.ProviderService.
Evidence: `citius-provider-go/go.mod`; `citius-server/proto/server/provider/identity.proto`.

| Source family | Surface | Evidence |
|---|---|---|
| identity.proto | ProviderIdentityService: GetInfo, GetCapabilities; provider identity/configuration/capability messages | `citius-server/proto/server/provider/identity.proto` (`ProviderInfo`, `ProviderIdentityService`) |
| key_management.proto | KeyOrchestrationService: GenerateKey, DestroyKey, ExportPublicKey | `citius-server/proto/server/provider/key_management.proto` (`KeyOrchestrationService`) |
| crypto.proto | CryptoService: Sign, Verify, SignDigest, VerifyDigest, Encrypt, Decrypt, GenerateMac, VerifyMac, Digest, Xof | `citius-server/proto/server/provider/crypto.proto` (`CryptoService`) |
| key_establishment.proto | KeyEstablishmentService: Wrap/Unwrap/Derive/Agreement/Encapsulate/Decapsulate | `citius-server/proto/server/provider/key_establishment.proto` (`KeyEstablishmentService`) |
| random.proto | RandomService: GenerateRandom and SeedRandom | `citius-server/proto/server/provider/random.proto` (`RandomService`) |
| key_encoding.proto | Separate PrivateKeyEncoding/PublicKeyEncoding enums and legacy zero fallback | `citius-server/proto/server/provider/key_encoding.proto` (`PrivateKeyEncoding`, `PublicKeyEncoding`) |
| streaming.proto | Message definitions only; no Streaming service/RPCs | `citius-server/proto/server/provider/streaming.proto` (`StreamingSignInitRequest`, `StreamingVerifyFinalRequest`) |

The earlier generated-only key_context.pb.go (KeyContext/KeyConstraints) is not on main.

Canonical provider sources define five services; every RPC is unary.
Generated gateway files exist for the five services due to generate_unbound_methods=true;
provider protos themselves carry no public HTTP annotations.
Generated version assertions require protobuf/gRPC runtime compatibility.
Evidence: `citius-server/proto/buf.gen.yaml` (`plugins["buf.build/grpc-ecosystem/gateway:v2.26.0"].opt`);
`citius-provider-go/gen/provider/crypto.pb.gw.go`;
`citius-provider-go/gen/provider/identity_grpc.pb.go`.

## Dependency direction and Boundary mapping

Provider bindings import public citius-api-go `types` and `messages`, plus stdlib,
protobuf, validation descriptors, gRPC and gateway. No domain implementation is here.
Confirmed with go list under GOWORK=off/GOFLAGS=-mod=readonly.
Evidence: `citius-provider-go/gen/provider/key_management.pb.go`; `citius-provider-go/go.mod`.

Core uses these exact proto types in provider.Backend/optional capability ports.
Server providers import them for direct in-process implementations; gRPC adapters
can forward the same messages. Key lookup, policy, request conversion and cross-context
orchestration are not generated-module responsibilities.
Evidence: `citius-core/provider/backend.go` (`Backend`);
`citius-core/provider/backend.go` (`Signer`); `citius-server/internal/provider/software/provider.go`.

Boundary-inspired pattern here is the provider transport layer beneath core ports.
Repository/KMS/four-field wrapping, per-request factories, domain errors with op and
event/audit pipelines belong in core/server, not these generated stubs.
The storage proto is separate, but persisted key_material embeds the entire
GenerateKeyResponse, so its provider field numbers are ALSO storage compatibility.
Evidence: `citius-core/service/key/key_orchestrator_impl.go` (`keyOrchestrator.generateAndPersistKey`); `citius-core/proto/store/key.proto` (`KeyVersion.key_material`).
There are no local depguard/forbidigo rules, linter config or enforcing hooks here.

## Rule catalog and security

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| PROVGO-1 | Fix source/config, never output; no handwritten implementation packages | `citius-provider-go/gen/provider/crypto_grpc.pb.go`; `citius-server/.github/workflows/publish-citius-provider-go.yml` (`name`) | review |
| PROVGO-2 | Preserve module/wire namespace and published gen/provider; server staging path differs | `citius-provider-go/go.mod`; `citius-server/proto/server/provider/crypto.proto`; `citius-server/.github/workflows/publish-citius-provider-go.yml` (`publish.steps["Assemble citius-provider-go module tree"].run`) | build/review |
| PROVGO-3 | Share public API type identity and keep dependencies below domain/server implementations | `citius-provider-go/gen/provider/key_management.pb.go`; `citius-core/provider/backend.go` | dependency review |
| PROVGO-4 | Never reuse/renumber persisted GenerateKeyResponse fields; preserve enum/field compatibility; field 4 is an unreserved gap | `citius-server/proto/server/provider/key_management.proto` (`GenerateKeyRequest`); `citius-core/service/key/key_orchestrator_impl.go` (`keyOrchestrator.generateAndPersistKey`); `citius-server/proto/buf.yaml` (`breaking.use`) | manual breaking/review |
| PROVGO-5 | Opaque bytes, typed dispatch, distinct private/public encoding and legacy zero fallback; distinguish Sign from SignDigest | `citius-server/proto/server/provider/key_management.proto` (`GenerateKeyRequest`); `citius-server/proto/server/provider/key_encoding.proto` (`PrivateKeyEncoding`); `citius-server/proto/server/provider/crypto.proto` (`VerifyResponse`) | consumer tests/review |
| PROVGO-6 | Explicit output, including no_output; runtime validation required; oneof comments alone are not constraints | `api/proto/messages/metadata.proto` (`ProviderOutput`); `citius-core/service/key/provider_output.go` (`requireProviderOutput`); `citius-server/internal/provider/software/reqvalidate.go` (`validateRequest`); `citius-server/proto/server/provider/crypto.proto` (`SignRequest`) | consumer validation/tests; review |
| PROVGO-7 | Source/output must agree and published deps must resolve without sibling replace; public API first | `citius-provider-go/go.mod`; `citius-server/.github/workflows/publish-citius-provider-go.yml` (`publish.steps["Assemble citius-provider-go module tree"].run`, `publish.steps["go mod tidy and build"].run`) | upstream clean assembly/build; manual regen diff; review |
| PROVGO-8 | Respect provider-v* trigger, generated PR and manual destination tag; no nightly universal drift gate | `citius-server/.github/workflows/publish-citius-provider-go.yml` (`on.push.tags`, `publish.steps["Open PR against citius-provider-go"].run`) | source CI; review/manual release |
| R1.7 | Core Backend and optional interfaces define real capabilities, not generated method existence | `citius-plans/GOLDEN_RULES.md`; `citius-core/provider/backend.go` (`Backend`, `Signer`) | consumer tests/review |
| R1.10 | Generated publication commits gen/provider; source repo and graph artifacts remain separate | `citius-plans/GOLDEN_RULES.md`; `citius-server/.github/workflows/publish-citius-provider-go.yml` (`publish.steps["Open PR against citius-provider-go"].run`) | review |
| R5.5 | Never log private/opaque bytes or secret configuration; no generated redaction exists | `citius-plans/GOLDEN_RULES.md`; `citius-provider-go/gen/provider/key_management.pb.go` (`GenerateKeyResponse.KeyMaterial`); `api/proto/types/implementation.proto` (`ProviderRequirements`) | review |
| R6.6 | Explicit staging, no bypass/amend, requested push; use actual upstream checks | `citius-plans/GOLDEN_RULES.md`; `citius-server/.github/workflows/publish-citius-provider-go.yml` (`jobs.publish.steps["go mod tidy and build"]`) | review |

GenerateKeyResponse.key_material may be raw bytes or a provider-interpreted handle;
private/public halves carry distinct encodings. Missing encoding uses legacy fallback,
not automatic rejection. ProviderOutput describes operation artifacts, not key serialization.
The provider must set an explicit no_output for generation; core adds version/API metadata.
Evidence: `citius-server/proto/server/provider/key_management.proto` (`GenerateKeyRequest`);
`citius-server/proto/server/provider/key_encoding.proto`;
`citius-server/proto/server/provider/key_management.proto` (`GenerateKeyResponse`).

Generated messages contain secret material and ordinary String methods.
Gateway helpers deserialize/forward requests; they do not supply authorization,
secret redaction, constant-time behavior or FIPS certification.
SeedRandom mixes entropy and accepted=false may be a valid result, not an error.
Evidence: `citius-provider-go/gen/provider/crypto.pb.gw.go` (`request_CryptoService_Sign_0`);
`citius-server/proto/server/provider/random.proto` (`GenerateRandomResponse`).

Protovalidate is explicitly called in software and OpenSSL provider boundaries;
constraints are not automatically executed by stubs or generated getters.
Core requires successful provider output. Current provider scope_params oneofs
lack required annotations despite REQUIRED comments; the public API ones have them.
Evidence: `citius-server/internal/provider/software/reqvalidate.go` (`validateRequest`);
`citius-server/internal/provider/openssl/reqvalidate.go` (`validateRequest`);
`citius-core/service/key/provider_output.go` (`requireProviderOutput`);
`citius-server/proto/server/provider/crypto.proto` (`EncryptRequest`);
`api/proto/messages/encryption.proto` (`EncryptRequest`).

Current Go capability discovery is SupportedAlgorithms() []string, not the fully
typed GetCapabilities RPC model; no automatic complete provider support follows.
Evidence: `citius-core/provider/backend.go` (`AlgorithmCapabilityProvider`).

## Generation and publication: exact sequence

1. Source server tag provider-v* or workflow_dispatch; dry_run defaults true. Main
   server pushes and ordinary v* tags do not trigger this workflow.
2. Checkout server to citius-server; setup Buf with GITHUB_TOKEN.
3. In citius-server/proto run `buf lint --path server/provider`, then
   `buf generate --path server/provider` using the server's shared remote-plugin template.
4. Setup Go at the workflow's pinned version. Dry-run copies staged output to a temporary citius-provider-go-dryrun/gen/provider directory.
5. Publication checks out agile-crypto/citius-provider-go using CITIUS_PROVIDER_GO_DEPLOY_TOKEN.
6. Replace gen tree; copy citius-server/gen/go/server/provider to destination gen/provider.
7. Recreate go.mod as module github.com/agile-crypto/citius-provider-go with the workflow's Go version;
   run go mod tidy and go build ./.... Tidy resolves the api-go release available at that time.
8. Open/update generated/SOURCE_REF branch and PR to main, recording SOURCE_SHA.
9. Human reviews/merges, then tags destination SOURCE_REF with provider- removed.
   No provider tag-generated-release template is installed by this workflow.

Evidence: `citius-server/.github/workflows/publish-citius-provider-go.yml` (`on.push.tags`);
`citius-server/.github/workflows/publish-citius-provider-go.yml` (`jobs.publish.steps["buf lint"]`);
`citius-server/.github/workflows/publish-citius-provider-go.yml` (`jobs.publish.steps["Assemble citius-provider-go module tree (dry run only)"]`);
`citius-server/.github/workflows/publish-citius-provider-go.yml` (`jobs.publish.steps["Checkout citius-provider-go"]`);
`citius-server/.github/workflows/publish-citius-provider-go.yml` (`jobs.publish.steps["Assemble citius-provider-go module tree"]`);
`citius-server/.github/workflows/publish-citius-provider-go.yml` (`jobs.publish.steps["go mod tidy and build"]`);
`citius-server/.github/workflows/publish-citius-provider-go.yml` (`publish.steps["Open PR against citius-provider-go"].run`);
`citius-server/.github/workflows/publish-citius-provider-go.yml` (`publish.steps["Open PR against citius-provider-go"].run`).
The provider workflow has no explicit deploy-token-presence guard like api's workflows.
It does not regenerate public API copies or install a drift/provenance verification workflow.
Remote plugin versions are partly unpinned; generated headers are not reproduction proof.
Evidence: `citius-server/proto/buf.gen.yaml` (`plugins["buf.build/protocolbuffers/go"]`, `plugins["buf.build/grpc-ecosystem/openapiv2"]`).

The server Makefile's `proto` target is broader: buf generate --path server, including
server-local storage protos. Provider publication uses --path server/provider only.
The obsolete API sync helper rewrites go_package to server/gen/go/api; do not use it
unchanged for canonical public-type dependencies.
Evidence: `citius-server/Makefile` (target `proto`);
`citius-server/proto/scripts/update_api_proto.py`.

## Verification and tests

Before a release, run source lint/build and FILE breaking against server main, then a
scratch `buf generate --path server/provider` and diff it against gen/provider.
Remote plugins are partly unpinned, so rerun this per release.
Destination build/vet with GOWORK=off GOFLAGS=-mod=readonly is standalone because go.mod has no replace.
No _test.go files or local CI/lint/hook configuration are tracked in the destination.

Actual consumer tests: `citius-server/internal/provider/contract_test.go` (`TestBackends_alwaysSetProviderOutput`) checks
output for software/loopback; `citius-server/internal/provider/software/reqvalidate_test.go` (`TestProviderMethods_rejectRequestsViolatingCELConstraints`)
checks rejected requests. These are downstream evidence, not destination CI.
Core sends GenerateKeyRequest with Algorithm only and infers extractability itself.
Evidence: `citius-core/service/key/key_orchestrator_impl.go` (`keyOrchestrator.generateAndPersistKey`);
`citius-core/service/key/key_provenance.go`.

## Versioning

Source tags are provider-vX.Y.Z; destination tags are vX.Y.Z; wire namespace remains
caas.provider.v1. Source workflow permits manual dry-run without a tag.
List destination tags with `git ls-remote --tags`; tagging is manual (step 9).
No publication-run outcome was verified.
The destination go.mod requires an api-go floor with no replace; core/server require
their own, possibly newer, api-go version, so consumers build provider-go against that.
Publish newly needed public types first,
then rebuild/release provider bindings, then update/test consumers.
Evidence: `citius-provider-go/go.mod`;
`citius-core/go.mod`; `citius-server/go.mod`.