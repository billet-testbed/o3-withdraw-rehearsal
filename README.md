# A rehearsal, not a release of billet

This repository exists to rehearse how [billet](https://github.com/billet-dev/billet) withdraws a published release: its signed `stable` channel is pointed back at an earlier one. Nothing here is meant to be installed. billet's own releases are in its own repository.

`scripts/withdraw-release.sh`, `scripts/advance-release-channel.sh`, `scripts/verify-release-attestation.sh`, `.github/workflows/withdraw-release.yml` and the `withdraw` job of `.github/workflows/release.yml` are what is rehearsed. The release job builds one small Linux package from billet's public source with `change.patch` applied. `v1.0.0` is the release gone back to and `v1.1.0` the one withdrawn.

The code is billet's, under the license in `LICENSE`.
