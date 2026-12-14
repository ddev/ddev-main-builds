# ddev-main-builds

Signed builds of the latest commit on [ddev/ddev](https://github.com/ddev/ddev) `main`. The `main-build.yml` workflow in ddev/ddev publishes them as the assets of the [`main` release](https://github.com/ddev/ddev-main-builds/releases/tag/main) after each push to `main`.

Download one with:

```bash
ddev utility download-ddev --head
```

or install it with [`install_ddev_head.sh`](https://raw.githubusercontent.com/ddev/ddev/main/scripts/install_ddev_head.sh). Neither needs a GitHub token.

Each asset name ends with the short SHA of its commit, such as `ddev-linux-amd64-abc1234.zip`. `checksums.txt` lists the current assets and their SHA-256 sums. The release notes give the full commit SHA and the workflow run.

This repository holds no code. Please report issues and send pull requests to [ddev/ddev](https://github.com/ddev/ddev).
