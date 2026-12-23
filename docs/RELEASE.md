# Release process

`@lekoala/map-view` is a public package. Release tags use the bare version number (`0.1.1`, no `v` prefix). The maintainer publishes to npm manually; no automatic publication workflow is installed.

## Gates

Before tagging a release:

1. Use the Bun version declared in `packageManager` and a frozen lockfile install.
2. Run `bun run check:all` successfully.
3. Run the real Google smoke when the Google adapter, loader or demo credentials flow changed. Set `GOOGLE_MAPS_DEMO_KEY` in the environment or an ignored `.env` file, then run:

   ```sh
   bun run test:google
   ```

   The smoke uses the real remote SDK and simulates invocation of `gm_authFailure` after readiness; it does not deliberately send an invalid key.
4. For interaction or accessibility changes, complete the manual assistive-technology and browser-zoom checks in `ACCESSIBILITY.md`.
5. Inspect the actual `npm pack` archive. Confirm the version and exported files; test fixtures, demos, scripts, credentials, caches and SDK dependencies must not be bundled.

## Tag and publish

1. Update `package.json`, `CHANGELOG.md` and affected docs; refresh `bun.lock` with `bun install` and verify a frozen install.
2. Merge the release preparation only when CI is green on the exact commit.
3. Tag the merged commit with the bare version number and push the tag.
4. Publish from the tagged commit with `npm publish` after the tag CI is green.
