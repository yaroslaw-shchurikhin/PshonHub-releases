# PshonHub — releases

Public release channel of **PshonHub**. This repository contains only release packages. PshonHub checks it through the GitHub Releases API (Settings → Обновления) and installs new versions with `pshonhub-updater`.

## Packages

| Platform | File |
| --- | --- |
| macOS arm64 | `PshonHub-X.Y.Z-macos-arm64.zip` |
| Windows x86_64 | `PshonHub-X.Y.Z-windows-x86_64.zip` |
| Linux x86_64 | `PshonHub-X.Y.Z-linux-x86_64.tar.gz` |

Download from [Releases](../../releases/latest).

## Integrity

Every release has `SHA256SUMS` and GitHub asset digests. PshonHub verifies the SHA-256 before it installs an update. On macOS it also checks that the new bundle has the same code signature as the installed one.
