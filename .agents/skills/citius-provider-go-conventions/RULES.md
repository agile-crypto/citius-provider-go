# citius-provider-go hard rules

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