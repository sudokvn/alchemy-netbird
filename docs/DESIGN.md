# Design

This document explains how the provider is built and why. The package README describes how to use
it: [`@alchemy.run/netbird`](../packages/alchemy-netbird/README.md).

The repository follows the layout of `sudokvn/alchemy-proxmox`: an Alchemy provider that calls
only the official distilled SDK, as Alchemy's own providers do.

## Toolchain and packaging

Node 24, TypeScript 7, Effect 4.2.1, vitest and pnpm 12.15.0. Dependencies are pinned exactly:
`@distilled.cloud/netbird` 1.0.0-rc.24 (the official published SDK, which brings
`@distilled.cloud/core` 1.0.0-rc.24), `alchemy` 2.0.0-beta.88 and, for the server tests,
`@alchemy.run/test` 2.0.0-beta.88. The peer dependency on `effect` is `~4.2.0`, the range that
Alchemy and the SDK declare. Inside the repository, the package exports its TypeScript sources;
`prepack` compiles them into `lib/`, and `publishConfig.exports` points the packed package there.

pnpm refuses tarball sources in dependencies of dependencies, so the provider declares the SDK,
`alchemy` and `effect` as peer dependencies, and a project installs the tarball together with
`@distilled.cloud/netbird` from npm. One copy of Alchemy and Effect in a project keeps the
service keys of the provider and the stack identical.

## The SDK

The provider builds on the published
[`@distilled.cloud/netbird`](https://www.npmjs.com/package/@distilled.cloud/netbird) SDK, which
distilled generates from NetBird's OpenAPI description. The SDK speaks token-authenticated JSON
REST without a response envelope: the token is a `Redacted` personal access token sent as
`Authorization: Token <token>`, the base URL defaults to NetBird Cloud and must be an HTTPS
origin without a path, and typed error classes are matched by status. Where NetBird's description
and its servers disagree, the SDK corrects the model: rule `sources` and `destinations` come back
as `null` when a rule uses a single peer, as do `source_posture_checks` on self-hosted servers
and group `peers` and `resources`. Secrets the description does not mark, such as personal access
tokens, are returned as `Redacted` values.

The SDK's own credential layers, `fromApiToken` and `CredentialsFromEnv`, check the token and the
URL when the layer is built and fail with a `ConfigError`. The provider re-exports them as
`NetBird.Credentials`, but `providers()` uses its own layer, which resolves the Alchemy login on
first use. Building the providers therefore never needs a configured login.

The provider imports the generated operations from `@distilled.cloud/netbird/netbird`, and the
`Credentials` and `Retry` modules from `@distilled.cloud/netbird/Credentials` and
`@distilled.cloud/netbird/Retry`.

## The provider

**One resource.** `NetBird.Policy` manages one access policy with one rule, the shape the NetBird
dashboard creates. Groups, peers, networks and DNS are not managed. Updating a group replaces its
whole membership, and a group resource that left membership alone would empty the group on its
first update; managing groups therefore means managing their members, which is a separate step.

**Names, not IDs.** Declarations name groups and peers. Every reconcile lists both and resolves
the names; a missing or ambiguous name fails before anything is written. NetBird accepts unknown
group IDs and silently drops them, which would leave a rule without a source, so the provider also
compares every response with the declaration and fails on a difference.

**Comparisons.** `desiredState` (from props) and `observe` (from a response) produce the same
shape, with group names sorted and ports sorted and deduplicated. `diff` compares declarations;
`reconcile` compares the live policy with the declaration and writes only when they differ. The
attributes are the observed shape, so `alchemy drift` shows dashboard edits.

**Never replaced.** Every change is an update in place, including a new name, so a policy never
disappears for a moment. Alchemy creates new policies before it deletes removed ones.

**Ownership.** NetBird policies have no labels or tags, and NetBird allows duplicate names. The
provider marks nothing. A policy found by name without state is returned as `Unowned`, so taking
it over needs `--adopt`, and the provider refuses duplicate names. Adoption must not change access:
it refuses a policy whose `enabled`, endpoints, direction, protocol or ports differ, both in `read`
(so `plan --adopt` shows it) and in `reconcile`. It may rename the rule and change descriptions.
Both also resolve the declared names first, so a matching policy whose group or peer name is
missing or shared is refused, although adopting it would write nothing.
For the same reason the provider implements no `list`, and `alchemy unsafe nuke` deletes nothing.

**Unsupported settings.** A policy with posture checks, several rules, a disabled rule, port
ranges, a `drop` action, SSH user mappings or a network resource as an endpoint is refused, because
writing it would drop those settings.

**Creates are not retried.** The SDK retries transient failures. A create is the exception: if
NetBird stored it before a connection failed, a retry would add a second policy with the same
name, which the provider would then refuse to adopt.

**Login.** The provider registers a stored Alchemy login, so the token can live in an
`alchemy profile`. `NETBIRD_API_TOKEN` and `NETBIRD_API_URL` take precedence and are read through
Effect `Config`, so a stack's `secrets` can supply them. The server address is part of the login,
because a self-hosted server is a different account.

## Testing

The server tests run against a real NetBird server in a local Podman pod, not against a fake:
the silent dropping of unknown IDs and the `null` lists were found that way. NetBird Cloud is
tested only read-only (plans and exports), because there is no test account.
