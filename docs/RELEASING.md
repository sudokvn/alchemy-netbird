# Releasing

A release is a Git tag and a GitHub release with one tarball. Nothing goes to npm, and the package
stays `"private": true`.

## Create a release

These steps release `0.2.0`. For another version, replace `0.2.0` everywhere. They require Node
24, pnpm 12.15.0 and the GitHub CLI.

1. Check that `version` in `packages/alchemy-netbird/package.json` is the release version, and
   that its peer dependencies name the `@distilled.cloud/netbird` and `alchemy` versions in its
   `devDependencies`. If they do not, change them on `main` first.
2. Create a working copy on `main` and install the dependencies:

   ```sh
   jj new main
   pnpm install --frozen-lockfile
   ```

3. Run the checks, including the server tests:

   ```sh
   pnpm typecheck && pnpm lint && pnpm format:check && pnpm test && pnpm test:server
   ```

4. Build and pack the provider:

   ```sh
   pnpm release:pack
   ```

   The script deletes `release/` first, so it now contains only `alchemy.run-netbird-0.2.0.tgz`.

5. Tag `main` and push the tag:

   ```sh
   jj tag set v0.2.0 -r main
   jj git push --remote origin --tag v0.2.0
   ```

6. Create the GitHub release with the tarball:

   ```sh
   gh release create v0.2.0 --repo sudokvn/alchemy-netbird --verify-tag --title v0.2.0 \
     --generate-notes \
     release/alchemy.run-netbird-0.2.0.tgz
   ```

Never replace the tarball of a published release. A project's lockfile pins the tarball's
integrity hash, so a changed file fails its next install. Release a new version instead.

## Install a release

pnpm accepts tarball URLs only in a project's own dependencies, not in dependencies of
dependencies. The provider therefore declares the published
[`@distilled.cloud/netbird`](https://www.npmjs.com/package/@distilled.cloud/netbird) SDK, `alchemy`
and `effect` as peer dependencies, and a project installs the tarball together with its
dependencies. The provider is tested with `alchemy` 2.0.0-beta.88 and Effect 4.2.1:

```json
{
  "dependencies": {
    "@alchemy.run/netbird": "https://github.com/sudokvn/alchemy-netbird/releases/download/v0.2.0/alchemy.run-netbird-0.2.0.tgz",
    "@distilled.cloud/netbird": "1.0.0-rc.24",
    "alchemy": "2.0.0-beta.88",
    "effect": "4.2.1"
  }
}
```

Releases before 0.2.0 shipped the SDK as a second tarball. When upgrading, replace that
`@distilled.cloud/netbird` tarball URL with the npm version above. The resource type, its
attributes and the `NetBird` login are unchanged, so existing state and profiles keep working.

`pnpm install` records the integrity hash of the tarball in `pnpm-lock.yaml`. Commit the lockfile,
so that later installs fail if the tarball changes.

Then write a stack as in the [example](../README.md#example) and set up
[authentication](../packages/alchemy-netbird/README.md#authentication).
