# Provider bindings: contracts, architecture and checks

Destination snapshot: HEAD `22269fc` (main, tag v0.1.0); canonical-source checkout `citius-server@99a6034` (main).
A scratch regeneration from that source matched gen/provider byte for byte.

## Public Go surfaces

Module `github.com/agile-crypto/citius-provider-go`, Go 1.26, one published package
`gen/provider` named provider. Sources specify `caas.provider.v1` and the same
published Go path. This is distinct from northbound caas.crypto.v1.ProviderService.
Evidence: `citius-provider-go/go.mod:1`; `citius-server/proto/server/provider/identity.proto:3`.

| Source family | Surface | Evidence |
|---|---|---|
| identity.proto | ProviderIdentityService: GetInfo, GetCapabilities; provider identity/configuration/capability messages | `citius-server/proto/server/provider/identity.proto:27`; `citius-server/proto/server/provider/identity.proto:112` |
| key_management.proto | KeyOrchestrationService: GenerateKey, DestroyKey, ExportPublicKey | `citius-server/proto/server/provider/key_management.proto:99` |
| crypto.proto | CryptoService: Sign, Verify, SignDigest, VerifyDigest, Encrypt, Decrypt, GenerateMac, VerifyMac, Digest, Xof | `citius-server/proto/server/provider/crypto.proto:423` |
| key_establishment.proto | KeyEstablishmentService: Wrap/Unwrap/Derive/Agreement/Encapsulate/Decapsulate | `citius-server/proto/server/provider/key_establishment.proto:227` |
| random.proto | RandomService: GenerateRandom and SeedRandom | `citius-server/proto/server/provider/random.proto:57` |
| key_encoding.proto | Separate PrivateKeyEncoding/PublicKeyEncoding enums and legacy zero fallback | `citius-server/proto/server/provider/key_encoding.proto:28`; `citius-server/proto/server/provider/key_encoding.proto:51` |
| streaming.proto | Message definitions only; no Streaming service/RPCs | `citius-server/proto/server/provider/streaming.proto:17`; `citius-server/proto/server/provider/streaming.proto:85` |

The earlier generated-only key_context.pb.go (KeyContext/KeyConstraints) is not on main.

Current canonical provider sources define five services and **23 unary RPCs**.
Generated gateway files exist for the five services due to generate_unbound_methods=true;
provider protos themselves carry no public HTTP annotations.
Generated version assertions require protobuf/gRPC runtime compatibility.
Evidence: `citius-server/proto/buf.gen.yaml:15`;
`citius-provider-go/gen/provider/crypto.pb.gw.go:1`;
`citius-provider-go/gen/provider/identity_grpc.pb.go:19`.

## Dependency direction and Boundary mapping

Provider bindings import public citius-api-go `types` and `messages`, plus stdlib,
protobuf, validation descriptors, gRPC and gateway. No domain implementation is here.
Confirmed with go list under GOWORK=off/GOFLAGS=-mod=readonly.
Evidence: `citius-provider-go/gen/provider/key_management.pb.go:9`; `citius-provider-go/go.mod:5`.

Core uses these exact proto types in provider.Backend/optional capability ports.
Server providers import them for direct in-process implementations; gRPC adapters
can forward the same messages. Key lookup, policy, request conversion and cross-context
orchestration are not generated-module responsibilities.
Evidence: `citius-core/provider/backend.go:31`; `citius-core/provider/backend.go:58`;
`citius-core/provider/backend.go:79`; `citius-server/internal/provider/software/provider.go:13`.

Boundary-inspired pattern here is the provider transport layer beneath core ports.
Repository/KMS/four-field wrapping, per-request factories, domain errors with op and
event/audit pipelines belong in core/server, not these generated stubs.
The storage proto is separate, but persisted key_material embeds the entire
GenerateKeyResponse, so its provider field numbers are ALSO storage compatibility.
Evidence: `citius-core/service/key/key_orchestrator_impl.go:432`; `citius-core/proto/store/key.proto:38`.
There are no local depguard/forbidigo rules, linter config or enforcing hooks here.

## Rule catalog and security

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| PROVGO-1 | Fix source/config, never output; no handwritten implementation packages | `citius-provider-go/gen/provider/crypto_grpc.pb.go:1`; `citius-server/.github/workflows/publish-citius-provider-go.yml:3` | review |
| PROVGO-2 | Preserve module/wire namespace and published gen/provider; server staging path differs | `citius-provider-go/go.mod:1`; `citius-server/proto/server/provider/crypto.proto:3`; `citius-server/.github/workflows/publish-citius-provider-go.yml:85` | build/review |
| PROVGO-3 | Share public API type identity and keep dependencies below domain/server implementations | `citius-provider-go/gen/provider/key_management.pb.go:11`; `citius-core/provider/backend.go:31` | dependency review |
| PROVGO-4 | Never reuse/renumber persisted GenerateKeyResponse fields; preserve enum/field compatibility; field 4 is an unreserved gap | `citius-server/proto/server/provider/key_management.proto:35`; `citius-core/service/key/key_orchestrator_impl.go:432`; `citius-server/proto/buf.yaml:7` | manual breaking/review |
| PROVGO-5 | Opaque bytes, typed dispatch, distinct private/public encoding and legacy zero fallback; distinguish Sign from SignDigest | `citius-server/proto/server/provider/key_management.proto:30`; `citius-server/proto/server/provider/key_encoding.proto:29`; `citius-server/proto/server/provider/crypto.proto:113` | consumer tests/review |
| PROVGO-6 | Explicit output, including no_output; runtime validation required; oneof comments alone are not constraints | `api/proto/messages/metadata.proto:282`; `citius-core/service/key/provider_output.go:19`; `citius-server/internal/provider/software/reqvalidate.go:48`; `citius-server/proto/server/provider/crypto.proto:48` | consumer validation/tests; review |
| PROVGO-7 | Source/output must agree and published deps must resolve without sibling replace; public API first | `citius-provider-go/go.mod:7`; `citius-server/.github/workflows/publish-citius-provider-go.yml:86`; `citius-server/.github/workflows/publish-citius-provider-go.yml:96` | upstream clean assembly/build; manual regen diff; review |
| PROVGO-8 | Respect provider-v* trigger, generated PR and manual destination tag; no nightly universal drift gate | `citius-server/.github/workflows/publish-citius-provider-go.yml:17`; `citius-server/.github/workflows/publish-citius-provider-go.yml:108`; `citius-server/.github/workflows/publish-citius-provider-go.yml:124` | source CI; review/manual release |
| R1.7 | Core Backend and optional interfaces define real capabilities, not generated method existence | `citius-plans/GOLDEN_RULES.md:22`; `citius-core/provider/backend.go:58`; `citius-core/provider/backend.go:79` | consumer tests/review |
| R1.10 | Generated publication commits gen/provider; source repo and graph artifacts remain separate | `citius-plans/GOLDEN_RULES.md:25`; `citius-server/.github/workflows/publish-citius-provider-go.yml:112` | review |
| R5.5 | Never log private/opaque bytes or secret configuration; no generated redaction exists | `citius-plans/GOLDEN_RULES.md:70`; `citius-provider-go/gen/provider/key_management.pb.go:98`; `api/proto/types/implementation.proto:276` | review |
| R6.6 | Explicit staging, no bypass/amend, requested push; use actual upstream checks | `citius-plans/GOLDEN_RULES.md:81`; `citius-server/.github/workflows/publish-citius-provider-go.yml:92` | review |

GenerateKeyResponse.key_material may be raw bytes or a provider-interpreted handle;
private/public halves carry distinct encodings. Missing encoding uses legacy fallback,
not automatic rejection. ProviderOutput describes operation artifacts, not key serialization.
The provider must set an explicit no_output for generation; core adds version/API metadata.
Evidence: `citius-server/proto/server/provider/key_management.proto:28`;
`citius-server/proto/server/provider/key_encoding.proto:12`;
`citius-server/proto/server/provider/key_management.proto:44`.

Generated messages contain secret material and ordinary String methods.
Gateway helpers deserialize/forward requests; they do not supply authorization,
secret redaction, constant-time behavior or FIPS certification.
SeedRandom mixes entropy and accepted=false may be a valid result, not an error.
Evidence: `citius-provider-go/gen/provider/crypto.pb.gw.go:43`;
`citius-server/proto/server/provider/random.proto:28`.

Protovalidate is explicitly called in software and OpenSSL provider boundaries;
constraints are not automatically executed by stubs or generated getters.
Core requires successful provider output. Current provider scope_params oneofs
lack required annotations despite REQUIRED comments; the public API ones have them.
Evidence: `citius-server/internal/provider/software/reqvalidate.go:48`;
`citius-server/internal/provider/openssl/reqvalidate.go:47`;
`citius-core/service/key/provider_output.go:20`;
`citius-server/proto/server/provider/crypto.proto:225`;
`api/proto/messages/encryption.proto:25`.

Current Go capability discovery is SupportedAlgorithms() []string, not the fully
typed GetCapabilities RPC model; no automatic complete provider support follows.
Evidence: `citius-core/provider/backend.go:129`; `citius-core/provider/backend.go:134`.

## Generation and publication: exact sequence

1. Source server tag provider-v* or workflow_dispatch; dry_run defaults true. Main
   server pushes and ordinary v* tags do not trigger this workflow.
2. Checkout server to citius-server; setup Buf with GITHUB_TOKEN.
3. In citius-server/proto run `buf lint --path server/provider`, then
   `buf generate --path server/provider` using the server's shared remote-plugin template.
4. Setup Go 1.26. Dry-run copies staged output to a temporary citius-provider-go-dryrun/gen/provider directory.
5. Publication checks out agile-crypto/citius-provider-go using CITIUS_PROVIDER_GO_DEPLOY_TOKEN.
6. Replace gen tree; copy citius-server/gen/go/server/provider to destination gen/provider.
7. Recreate go.mod as module github.com/agile-crypto/citius-provider-go with go 1.26;
   run go mod tidy and go build ./.... Tidy picks the latest api-go release at that time.
8. Open/update generated/SOURCE_REF branch and PR to main, recording SOURCE_SHA.
9. Human reviews/merges, then tags destination SOURCE_REF with provider- removed.
   No provider tag-generated-release template is installed by this workflow.

Evidence: `citius-server/.github/workflows/publish-citius-provider-go.yml:17`;
`citius-server/.github/workflows/publish-citius-provider-go.yml:41`;
`citius-server/.github/workflows/publish-citius-provider-go.yml:54`;
`citius-server/.github/workflows/publish-citius-provider-go.yml:71`;
`citius-server/.github/workflows/publish-citius-provider-go.yml:79`;
`citius-server/.github/workflows/publish-citius-provider-go.yml:92`;
`citius-server/.github/workflows/publish-citius-provider-go.yml:108`;
`citius-server/.github/workflows/publish-citius-provider-go.yml:124`.
The provider workflow has no explicit deploy-token-presence guard like api's workflows.
It does not regenerate public API copies or install a drift/provenance verification workflow.
Remote plugin versions are partly unpinned; generated headers are not reproduction proof.
Evidence: `citius-server/proto/buf.gen.yaml:3`; `citius-server/proto/buf.gen.yaml:16`.

The server Makefile's `proto` target is broader: buf generate --path server, including
server-local storage protos. Provider publication uses --path server/provider only.
The obsolete API sync helper rewrites go_package to server/gen/go/api; do not use it
unchanged for canonical public-type dependencies.
Evidence: `citius-server/Makefile:194`; `citius-server/Makefile:199`;
`citius-server/proto/scripts/update_api_proto.py:119`.

## Verification and tests

At 22269fc: source lint/build and FILE breaking against server main passed.
Destination build/vet with GOWORK=off GOFLAGS=-mod=readonly passed standalone;
go.mod has no replace, so this resolves the published api-go v0.1.0.
A scratch `buf generate --path server/provider` from server 99a6034 diffed empty
against gen/provider. Remote plugins are partly unpinned, so rerun this per release.
There are zero _test.go files or local CI/lint/hook configuration in the tracked destination.

Actual consumer tests: `citius-server/internal/provider/contract_test.go:27` checks
output for software/loopback; `citius-server/internal/provider/software/reqvalidate_test.go:18`
checks rejected requests. These are downstream evidence, not destination CI.
Core sends GenerateKeyRequest with Algorithm only and infers extractability itself.
Evidence: `citius-core/service/key/key_orchestrator_impl.go:410`;
`citius-core/service/key/key_provenance.go:27`.

## Versioning

Source tags are provider-vX.Y.Z; destination tags are vX.Y.Z; wire namespace remains
caas.provider.v1. Source workflow permits manual dry-run without a tag.
The only destination tag is v0.1.0, and it points at main HEAD 22269fc.
No remote server provider-tag list or publication-run outcome was verified.
Destination requires citius-api-go v0.1.0 with no replace; core/server
use api-go v0.3.0 and provider-go v0.1.0, so consumers build it against v0.3.0.
Publish newly needed public types first,
then rebuild/release provider bindings, then update/test consumers.
Evidence: `citius-provider-go/go.mod:7`;
`citius-core/go.mod:8`; `citius-core/go.mod:9`; `citius-server/go.mod:10`.