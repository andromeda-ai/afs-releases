# afs-releases

Public builds of `afs-mount`, the client that mounts an Andromeda storage volume on your own machine. This repository holds release files only.

Each release has `afs-mount` for macOS arm64 and Linux x86_64, plus `SHA256SUMS.txt`. Download the file for your machine, check it, make it executable and put it on your `PATH`:

```sh
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
chmod +x afs-mount-macos-arm64 && mv afs-mount-macos-arm64 /usr/local/bin/afs-mount
```

Then mount with the Andromeda CLI: `andromeda storage mount <dir> --dataset <id>`. On a Mac without macFUSE, add `--frontend nfs`.
