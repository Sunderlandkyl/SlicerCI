# SlicerCI

The continuous integration of [3D Slicer](https://github.com/Slicer/Slicer):
the GitHub Actions workflows that build Slicer every night on Linux, macOS,
Windows and for the web, the reusable workflows that extensions and custom
applications build with, and the `nightly` release they publish to.

Slicer's sources are not here. The `Build` workflow checks them out from the
repository named by the `SLICER_REPOSITORY` repository variable (`Slicer/Slicer`
when it is not set), at the head of the `SLICER_REF` branch (the default branch
when it is not set).

| Workflow | What it does |
|---|---|
| [`build.yml`](.github/workflows/build.yml) | The nightly: builds Slicer, publishes the packages, the build trees and the prerequisites to the `nightly` release |
| [`build-application.yml`](.github/workflows/build-application.yml) | Reusable: builds Slicer or a custom application based on it. Called by `build.yml`, by Slicer for its pull requests, and by application repositories |
| [`build-prerequisites.yml`](.github/workflows/build-prerequisites.yml), [`build-web.yml`](.github/workflows/build-web.yml) | Called by `build-application.yml`: the external projects, and the WebAssembly runtime |
| [`extension-build.yml`](.github/workflows/extension-build.yml) | Reusable: builds an extension against the nightly. Called by extension repositories |
| [`extension-reconcile.yml`](.github/workflows/extension-reconcile.yml) | Builds the extensions in dependency order after a nightly, and publishes their catalog |
| [`extension-build-test.yml`](.github/workflows/extension-build-test.yml) | Checks that the nightly can be built against, with the extension templates of Slicer |

The actions are in [`.github/actions`](.github/actions), the scripts in
[`.github/scripts`](.github/scripts), and the relay of the extension webhook
(a Cloudflare worker, deployed separately) in
[`.github/extension-webhook`](.github/extension-webhook).

See [docs/github_actions.md](docs/github_actions.md).

## Calling it

A custom application:

```yaml
jobs:
  build:
    uses: Slicer/SlicerCI/.github/workflows/build-application.yml@main
    permissions:
      contents: write
      id-token: write
      attestations: write
    with:
      name: MyApp
      ci-ref: main
```

An extension:

```yaml
jobs:
  build:
    uses: Slicer/SlicerCI/.github/workflows/extension-build.yml@main
    permissions:
      contents: write
    with:
      publish: true
```

## Repository variables

| Variable | Default | Meaning |
|---|---|---|
| `SLICER_REPOSITORY` | `Slicer/Slicer` | Repository of the Slicer sources the nightly builds |
| `SLICER_REF` | its default branch | Branch of it |
| `SLICER_CI_PLATFORMS` | `linux` | Platforms built by a push or a pull request to this repository |
| `SLICER_CI_PUBLISH` | | `true`: a push publishes to the `nightly` release (bringing the CI up) |
| `SLICER_CI_QT_VERSION` | `5.15.2` | Qt version |
| `SLICER_CI_TEST_EXCLUDE` | | Regular expression of the tests not to run |
| `SLICERWEB_REPOSITORY`, `SLICERWEB_REF` | | SlicerWeb the web platform is built with |
| `MACOS_SIGNING_IDENTITY` | | Developer ID the macOS bundle is signed with |
| `SLICER_NIGHTLY_APP_ID` | | The Slicer nightly GitHub App; without it the extensions are not reconciled |
| `SLICER_EXTENSION_REFS`, `SLICER_EXTENSION_TRUSTED_FORKS`, `SLICER_EXTENSIONS_INDEX` | | See `extension-reconcile.yml` |

Secrets: `SLICER_NIGHTLY_APP_PRIVATE_KEY`, and for signing the macOS package
`MACOS_CERTIFICATE`, `MACOS_CERTIFICATE_PASSWORD`, `APPLE_API_KEY`,
`APPLE_API_KEY_ID`, `APPLE_API_ISSUER_ID`.
