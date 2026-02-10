# CI and Releases

Two GitHub Actions workflows handle testing and packaging.

## CI workflow (`ci.yml`)

Runs on every push to any branch and on pull requests. Uses `macos-14` runners.

Steps:

1. Check out the code.
2. Print the Xcode and Swift versions for debugging.
3. Run `swift test` and pipe output to a log file. If the log contains any line matching `warning:` or `error:`, the job fails. This is stricter than the default Swift test behavior, which exits 0 on warnings.
4. Run `swift build -c release` with the same warning-as-error treatment.

The zero-warnings policy means new code can't introduce deprecation warnings or compiler diagnostics without failing CI.

## Package workflow (`package.yml`)

Runs on pushes to `main`, on version tags (`v*`), and on manual dispatch. Produces a signed, notarized `.app` bundle.

### Build and bundle

Same test and build steps as CI. After the release binary is compiled, the workflow assembles the `.app` bundle inline (mirroring what `scripts/build-app.sh` does locally). The `CFBundleVersion` is set to the GitHub Actions run number, so each build gets a unique build version even if `CFBundleShortVersionString` stays at `1.0`.

### Signing

The workflow installs the Developer ID Application certificate from a base64-encoded GitHub secret into a temporary keychain. It then runs `codesign --force --deep --options runtime --timestamp --sign` against the app bundle.

After signing, it verifies with both `codesign --verify` and `spctl --assess` to confirm the bundle passes Gatekeeper checks.

### Notarization

The signed bundle is archived with `ditto` into a zip, submitted to Apple's notary service via `xcrun notarytool submit --wait`, and then stapled with `xcrun stapler staple`. The final zip is re-created from the stapled bundle.

### Release publishing

On `main` pushes, the workflow force-updates a `current` tag and publishes the zip as a prerelease asset on the `current` release. This gives users a stable URL for the latest build.

On `v*` tags, it creates a versioned release with auto-generated release notes.

### Required secrets

Six repository secrets are required for the signing and notarization steps. The workflow validates that all six are present before attempting to sign, and fails with a clear error if any are missing.

- `DEVELOPER_ID_APP_CERT_BASE64` -- the `.p12` certificate, base64-encoded
- `DEVELOPER_ID_APP_CERT_PASSWORD` -- the password used when exporting the `.p12`
- `DEVELOPER_ID_APP_IDENTITY` -- the full codesign identity string (e.g., `Developer ID Application: Name (TEAMID)`)
- `APPLE_API_KEY_ID` -- App Store Connect API key ID
- `APPLE_API_ISSUER_ID` -- App Store Connect API issuer ID
- `APPLE_API_PRIVATE_KEY` -- full contents of the `.p8` key file

### Cleanup

The temporary signing keychain and certificate file are deleted in an `always()` step, so they don't persist on the runner even if the job fails.
