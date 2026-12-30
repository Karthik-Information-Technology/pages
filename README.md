# Karthik Information Technology — public pages

Served at https://karthik-information-technology.github.io/pages/ (GitHub Pages, `main` branch, root).

## POSNXTGEN update feeds

| Platform | Appcast | Signature |
|---|---|---|
| Windows terminal | `posnxtgen/windows/appcast.xml` | `posnxtgen/windows/appcast.xml.signature` |
| Android Salesman | `posnxtgen/android/appcast.xml` | `posnxtgen/android/appcast.xml.signature` |

- Format: Sparkle RSS appcast as read by [NetSparkleUpdater](https://github.com/NetSparkleUpdater/NetSparkle)
  (`sparkle:version`, `sparkle:os`, `sparkle:edSignature`, `sparkle:releaseNotesLink`).
- Binaries are attached to GitHub Releases of this repo, tagged `posnxtgen-client-vX.Y.Z`
  (the client source repo is private, so downloads must live here).
- Every binary and each `appcast.xml` is signed with Ed25519. The apps embed the public key and
  refuse unsigned or tampered feeds and downloads. The private key never lives in a repository.

**Do not edit the appcasts by hand.** Editing changes the bytes and breaks the `.signature`, so clients
stop seeing updates. Publish with `scripts/release.sh` in the POSNXTGEN-Client repo, which builds,
signs, creates the release, rewrites the appcasts and pushes this repo.

`.nojekyll` keeps GitHub Pages from running Jekyll over the files.
