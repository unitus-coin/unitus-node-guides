![Unitus blockchain size guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Blockchain Size and Disk Space Needs

Plan storage before the first sync so the node never runs out of space.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Install the node from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> page before the first sync.

Short answer: A Unitus full node stores the whole blockchain, and the data directory grows over time. Make sure the drive that holds the data directory has plenty of free space before the first sync. Keep the wallet file out of the space calculation, because wallet.dat is small and irreplaceable.

<!-- ARTICLE-BODY-BEGIN -->

## How the blockchain grows over time

Every block on the UNITUS network adds to the chain, and one block is produced roughly every minute across the five algorithms. The node stores all of those blocks in the data directory. New blocks keep arriving while the node runs, so the free space you need at installation is not the final figure. Check the current chain size from an official source or the explorer before you pick a drive.

## Plan disk space before the first sync

Leave generous free space on the drive that holds the data directory. A nearly full drive can stop the sync or crash the node during validation, as the troubleshooting guide explains. Use a local disk rather than a network share, because validation reads and writes blocks constantly. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-bootstrap.md">bootstrap guide</a> explains how a trusted chain copy reduces the download time.

The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md">sync guide</a> describes how the first start behaves on a fresh node.

## Manage space without deleting the wallet

You can move the data directory to a larger drive or reindex the chain when disk space gets tight, but never delete files you cannot identify. Some files look unnecessary and hold the blockchain or the wallet. Copy wallet.dat to a safe place with the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">backup steps</a> before any disk change.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-setup.md">node setup guide</a> covers the install and the folder layout.

Use the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> for the node and check the checksum before you start.

## FAQ
### Can I store the data directory on an external drive?
Yes, if the drive is fast enough and stays connected. A drive that disconnects during validation can stop the node.
### How much space should I reserve?
Reserve more than the current chain size so the chain can grow for a long time. Check the current size before you buy or partition a drive.

<!-- ARTICLE-BODY-END -->

## How to install Unitus Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe">unitus-wallet-v0.14.2.4-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg">unitus-wallet-v0.14.2.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip">unitus-wallet-v0.14.2.4-linux.zip</a>.
2. Extract the archive with your archive tool.
3. Open a terminal in the folder with the extracted files.
4. Make the program file executable: `chmod +x <program-file>`.
5. Start the program: `./<program-file>`.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```bash
sha256sum unitus-wallet-v0.14.2.4-linux.zip
```


## Related guides
- [speed up the download with a bootstrap](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-bootstrap.md)
- [how the Unitus Wallet sync works](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md)
- [back up Unitus Wallet before disk changes](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
