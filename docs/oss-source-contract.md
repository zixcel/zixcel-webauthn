# OSS source contract: zixcel/zixcel-webauthn

Build WebAuthn ceremony options and interpret browser evidence for a caller-owned identity flow.

## Responsibility boundary

Own the named reusable integration/data mechanism. Product roles/UI and operational approvals stay with consumers; transport/custody reuse managed Crowsi components where capabilities fit. Planning-only APIs must remain clearly distinguished from implemented external operations.

Same-function managed packages take priority when their actual capabilities fit. Do not add an unrelated dependency merely to connect organizations. Preserve upstream LICENSE/NOTICE and immutable release/history evidence; unused compatibility sources belong in Git history, not the supported API.

## Package ownership

| Manifest | Package | Distribution policy |
| --- | --- | --- |
| `package.json` | `@zixcel/webauthn` | npm candidate; verify official version/provenance |

Manifest versions and publish flags are declarations, not proof of published availability. Public npm exports and Rust implementation/docs belong to the manifests above; generated dist and sibling checkouts are not source-of-truth implementations.

## Source completion criteria

1. The documented purpose, public exports, validators/schema and actual implementation agree. Remove only confirmed-unused aliases, schemas and compatibility adapters after checking consumers; a shared field name does not imply a shared trust responsibility.
2. Runtime and official dependency resolution work from an independent checkout with committed locks. No local sibling artifact, private registry or ambient owner credential is required for the OSS source path.
3. Supported behavior has reproducible examples/playground and functional tests, including invalid input and relevant failure/cancellation/replay/tenant boundaries. A policy-only CI or planning fixture does not prove external effects.
4. CI runs the declared functional acceptance without disguising skipped/unavailable checks as success. Changed public package bytes receive a new reviewed release; immutable old versions are never overwritten.
5. License/NOTICE, security reporting, usage and the actual supported/unsupported scope stay in the owning repository. The owner operates independently of a central private management checkout.
6. Source acceptance, artifact/registry acceptance and production deployment are separate records. This document defines the target; it does not declare unexecuted tests, unreleased APIs or live-account validation completed.

## Existing verification entrypoints

- [.github/workflows/node.yml](../.github/workflows/node.yml)
- [.github/workflows/oss-policy.yml](../.github/workflows/oss-policy.yml)
- [.github/workflows/prepare-npm-artifact.yml](../.github/workflows/prepare-npm-artifact.yml)

Use the package scripts/owner CI above and the repository README for exact commands. When schema files exist, their canonical validator and consumer must be checked together; deleting a definition on a text search alone is insufficient.

## Acceptance record

Inventory baseline source: `860bb1f66b21b3f31410718192b52644c165b875`. This baseline records observed files and declared interfaces, not a completed audit. Subsequent source changes are accepted at their exact commit with test evidence. Production hosting, account login, secret custody installation and data migration remain outside source-only acceptance.

## Owned source and acceptance map

[oss-source-map.json](oss-source-map.json) is the tracked map of package
interfaces, declared commands, schemas, functional test sources, examples and CI
jobs. It keeps each responsibility attached to its actual physical source owner.
Public exports are supported only within this repository's responsibility boundary;
a filename or schema declaration does not grant product or cloud authority.

| Package | Canonical manifest | Responsibility/interface |
| --- | --- | --- |
| `@zixcel/webauthn` | [package.json](../package.json) | Browser WebAuthn options and binary evidence for an explicit authenticator profile |

For source acceptance, run each applicable functional CI job with the committed
locks from an independent checkout. Match public entrypoints to their test/example
sources in the map; test the relevant invalid input and failure boundary as well as
the normal path. Policy-only, skipped and credential-dependent jobs do not establish
functional coverage. Release jobs establish artifact acceptance only when actually
run at the reviewed commit. A source-only/example repository must not be presented
as a complete external service or a released package.

Schema definitions in the map remain owned by their canonical validator and
consumers. An absent schema file means no separate schema file is declared; it does
not mean the runtime interface has no validation. Do not introduce another common
schema solely to mirror an implementation type.


## WebAuthn shared Rust OSS policy canary

`OSS policy / repository-policy` uses the immutable shared repository-security
source at [`39a04b515950173bb51c3289fe49b025e81b9789`](https://github.com/zixcel/zixcel-repository-security/commit/39a04b515950173bb51c3289fe49b025e81b9789).
The compatibility entry is `check-oss-policy --topology-v1 --root ROOT`:
`topology-v1` names the shared legacy-checker profile, not a dependency on the
Topology product. ROOT is the WebAuthn checkout. The WebAuthn legacy entry,
modules and regression tests have the same policy behavior as this profile:
Apache-2.0, required community files, root npm/Cargo/Python manifest declarations,
tracked local/generated data rejection and exact vendor archive exceptions.
Declared-license/source-file overrides remain ignored by this entry; child
manifests are not recursively added to its scope.

The transition oracle applies the existing 87-case shared regression corpus to
WebAuthn's own Python entry, also under Python optimization. It requires identical
permit/deny, exit codes and stdout. Exactly three malformed JSON/TOML cases use
fixed stderr (`Invalid package.json`, `Invalid OSS policy JSON`,
`Invalid manifest TOML`), still rejecting with exit 1 and empty stdout; the
remaining 84 cases require byte-exact output. See the pinned shared
[diagnostic contract](https://github.com/zixcel/zixcel-repository-security/blob/39a04b515950173bb51c3289fe49b025e81b9789/docs/topology-policy-diagnostics.md).

The job builds with Rust 1.97.1 and the committed shared lock, audits that lock
with warnings denied using checksum-pinned cargo-audit, runs the shared CLI
regression test and Clippy with warnings denied, then checks this checkout.
The two checkouts disable persisted credentials. Existing triggers, required
check identity and contents-read permission are preserved; the policy timeout
increases from five to ten minutes for the pinned source build. Its build target
is initialized at runtime through GITHUB_ENV. No mutable source ref or external
binary publication is required.

Only the dedicated OSS-policy Python entry, modules, tests, mypy requirements
and policy-specific Dependabot pip entry are removed. The npm release plan,
archive binding, stage notification Python programs and their tests remain.
Version-tag and manual npm publication triggers, artifact preparation,
reconciliation, package manifests/locks and browser-package verification remain
owned by WebAuthn and unchanged. This is not complete Python retirement, a
package release, deployment or proof that hosted CI has passed.

The source map is regenerated from WebAuthn's own declared workflow files.
Local parity and package checks are transition evidence; the exact hosted
policy and Typed browser package checks must be verified before adoption,
including the ten-minute policy budget and public shared-source/download path.
