# build-chimahon

CI-only project for building a **test APK** of
[`Kayden1412/chimahon`](https://github.com/Kayden1412/chimahon) on GitHub Actions.
Nothing is cloned or built locally by this repository.

At workflow time it:

1. Clones `Kayden1412/chimahon` (any branch, default `main`, or an optional
   tag/SHA override). If you pass multiple comma- or space-separated branches,
   the first is the base and changes from each extra branch are applied as
   patches on top. Then initializes submodules, including the native dictionary
   renderer dependencies.
2. Applies every patch in `patches/`.
3. Runs the selected task: builds the APK, or runs release unit tests.
4. Uploads the installable APKs (or the unit test report) as workflow artifacts.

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

Both variants are signed with a cached CI debug keystore (`~/.android/debug.keystore`),
so they install alongside the original Chimahon and can be updated in place
without uninstalling as long as the cache entry is still present.

## Run the workflow

1. On GitHub open **Actions** -> **Build Chimahon test APK** -> **Run workflow**.
2. Enter the source branch(es) and task:
   - `branch` accepts any branch of `Kayden1412/chimahon` (default `main`).
     To combine multiple fixes in one build, enter comma- or space-separated
     branches (e.g. `main, fix/novel-last-read-sort, fix/anime-library-pager-crashes`).
     The first branch is checked out as the base and each additional branch's
     diff from its merge-base is applied as a patch.
   - `ref` is optional; set a tag or commit SHA to override the base branch.
   - `assembleDebug` (default) builds the fast, debuggable APK.
   - `assemblePreview` builds the release-like preview APK.
   - `testReleaseUnitTest` runs `./gradlew testReleaseUnitTest` and uploads
     the report as `chimahon-test-report-<run>`. No APK is built.
3. When the run finishes, download the `chimahon-test-<task>-<run>-arm64-v8a`
   artifact and install the APK from it. Use the `...-universal` artifact only
   if the arm64 build does not install. For `testReleaseUnitTest`, download
   `chimahon-test-report-<run>` instead.

To test any branch, type its name into the **branch** field. To test a tag or
commit, set **ref**.

## Notes

- No repository secrets are required for `assembleDebug`, `assemblePreview`,
  or `testReleaseUnitTest`.
- Plugin-classpath dependencies prefer Maven Central before the Gradle Plugin
  Portal, avoiding transient `plugins.gradle.org` resolution failures.
- The first run downloads the submodules (or, on older source revisions, the
  native dependencies) and can take a while.
- If the source files change so a patch no longer applies, the workflow fails
  at the **Apply build patches** step instead of silently building the
  original package name.
