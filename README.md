# build-chimahon

CI-only project for building a **test APK** of
[`Kayden1412/chimahon`](https://github.com/Kayden1412/chimahon) on GitHub Actions.
Nothing is cloned or built locally by this repository.

At workflow time it:

1. Clones `Kayden1412/chimahon` (selected branch, default `main`, or an
   optional tag/SHA override) with submodules,
   including the native dictionary renderer dependencies.
2. Applies every patch in `patches/`.
3. Builds the APK.
4. Uploads the installable APKs as workflow artifacts.

The build produces the usual ABI splits plus a universal APK. Only the
`arm64-v8a` and `universal` APKs are uploaded, each as its own artifact, so a
download does not include the x86 or 32-bit splits.

## Package rename

| | Package |
|---|---|
| Original Chimahon release | `app.chimahon` |
| This test build (`assembleDebug`) | `app.chimahon.test.dev` |
| This test build (`assemblePreview`) | `app.chimahon.test.beta` |

The launcher label is changed from **Chimahon** to **Chimahon Test**.
The Google Drive OAuth redirect scheme is renamed too, so it cannot collide
with the original app.

Both variants are signed with the CI debug key, so they install alongside the
original Chimahon without replacing or updating it.

## Run the workflow

1. On GitHub open **Actions** -> **Build Chimahon test APK** -> **Run workflow**.
2. Pick the source branch and task:
   - `branch` selects the branch of `Kayden1412/chimahon` (default `main`).
   - `ref` is optional; set a tag or commit SHA to override the branch.
   - `assembleDebug` (default) builds the fast, debuggable APK.
   - `assemblePreview` builds the release-like preview APK.
3. When the run finishes, download the `chimahon-test-<task>-<run>-arm64-v8a`
   artifact and install the APK from it. Use the `...-universal` artifact only
   if the arm64 build does not install.

To test a different branch, pick it from the **branch** dropdown (or add it to
the options in `.github/workflows/build.yml`). To test a tag or commit, set
**ref**.

## Notes

- No repository secrets are required for `assembleDebug` or `assemblePreview`.
- Plugin-classpath dependencies prefer Maven Central before the Gradle Plugin
  Portal, avoiding transient `plugins.gradle.org` resolution failures.
- The first run downloads the submodules (or, on older source revisions, the
  native dependencies) and can take a while.
- If the source files change so a patch no longer applies, the workflow fails
  at the **Apply build patches** step instead of silently building the
  original package name.
