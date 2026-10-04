# EeveeSpotifyEvolved — build-tools mirror

This repository exists for **one reason**: it mirrors the third-party build-time
dependencies that
[zbzxbg/EeveeSpotifyEvolved](https://github.com/zbzxbg/EeveeSpotifyEvolved)'s
GitHub Actions workflows download while building.

Those dependencies normally come from third-party **personal** repositories. If
one of them is ever deleted, renamed or taken down, every fork of the main
repository breaks at once, and a fork user has no way to fix it. Pinning the
exact versions here removes that single point of failure.

None of these artifacts are original work. Each is an unmodified copy of an
upstream release — see the provenance table below.

## Artifacts

These are **release assets, not files committed to git**. Committing ~20 MB of
tarballs and binaries into git would bloat every clone forever, which is exactly
the problem the main repository was just cleaned of.

| Asset | Upstream | Version | sha256 | License | Used by |
| --- | --- | --- | --- | --- | --- |
| `pyzule-rw-1.4.4.tar.gz` | [asdfzxcvbn/pyzule-rw](https://github.com/asdfzxcvbn/pyzule-rw) | v1.4.4 | `fa2ce2a9a715ef9691f77a293ad58a61a6daf170896aebf32024c0ee797fc4a4` | Unlicense | provides `cyan`, the IPA injector |
| `ipapatch.macos-arm64` | [asdfzxcvbn/ipapatch](https://github.com/asdfzxcvbn/ipapatch) | v2.1.3 | `05df2e7310b041891892cf152ce6bbd93574880bf147b96d775051fad796737f` | MIT | the patched-IPA pipeline |
| `ipapatch.macos-amd64` | same | v2.1.3 | `0577fd7af013991c4e8b24b7a05146d2dd8b0650e1d017c3c538264a34ada0b3` | MIT | local builds on Intel Macs |
| `LICENSE-ipapatch` | same | — | `367a13c004674b5a130d8b63708f45045c6200333547510bd8a3b98a70ddc144` | MIT | required by ipapatch's license |

Notes:

- The `pyzule-rw` hash was computed locally; upstream publishes no hash for its
  auto-generated tag archives.
- The two `ipapatch` hashes are the values GitHub shows on the upstream release
  page, and the workflows verify them at download time — so these two binaries
  must be re-uploaded **byte-identical**, or the build will fail.
- CI runs on Apple Silicon, so `ipapatch.macos-arm64` is the one it fetches;
  `macos-amd64` is kept for building on an Intel Mac.

## Licenses

- **ipapatch** is MIT, and MIT requires its notice to accompany copies. The
  upstream text therefore ships with the binaries as the `LICENSE-ipapatch`
  release asset, and is reproduced in `THIRD-PARTY-LICENSES.md`.
- **pyzule-rw** is released under the Unlicense (a public-domain dedication), so
  redistribution carries no conditions.
- This repository claims no rights over any artifact above, and deliberately
  ships **no root-level `LICENSE*` file**. GitHub's license detection labels the
  whole repository after a root-level `LICENSE*`, so a file named
  `LICENSE-ipapatch` would make this repository show up as "MIT" — misdescribing
  a mirror whose contents are third-party and mixed. The notices live in
  `THIRD-PARTY-LICENSES.md` instead.

## Updating

1. Download the new artifact from upstream and record its sha256.
2. Publish a new release here, keeping the same asset filenames.
3. Update the references in `EeveeSpotifyEvolved`:
   - `.github/workflows/build-ipa-with-orion.yml` — the `cyan` install line
   - `.github/workflows/build-ipa-with-orion-patched.yml` — the `cyan` install
     line, plus the `ipapatch` URL and expected sha256
   - `setup-build-ipa.sh` — both the `pipx install` and the `ipapatch` download
