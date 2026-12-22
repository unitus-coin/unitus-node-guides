![Unitus bootstrap guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Bootstrap: Speed Up the Blockchain Download

Use a trusted chain copy to cut the first sync time.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Install <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> before you bootstrap a node.

Short answer: A bootstrap is a copy of the blockchain that you place in the data directory so the node does not download every block from peers. Use a bootstrap only from an official source, stop the wallet first and verify the file. After the node starts, it validates the chain and catches up with the remaining blocks.

<!-- ARTICLE-BODY-BEGIN -->

## When a bootstrap helps the blockchain download

The first sync downloads and checks every block, which can take a long time on a slow connection. A bootstrap replaces most of that download with a local copy. It does not skip validation: the node still checks the blocks it loads. Use a bootstrap when the first sync is slow or when you rebuild a node after a disk change.

## Prepare the data directory first

Close Unitus Wallet completely and back up the wallet file. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">backup guide</a> shows how to copy wallet.dat and where the data directory is.

Keep a note of the blockchain size before you start, as described in the <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-blockchain-size.md">blockchain size guide</a>, so you can confirm that the new copy fits on the drive.

## Verify and start the node

Copy the bootstrap into the data directory as the source instructions describe, then start the wallet. Watch the block height and peer count while the node validates the copy. If the height does not move, check the <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-peers.md">peer connections</a>.

The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md">sync guide</a> explains how to tell a validating node from a stalled one.

Start from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">latest Unitus Wallet release</a> and confirm the checksum before you copy a bootstrap.

## FAQ
### Can I use any blockchain copy as a bootstrap?
No. A modified chain copy can make your node reject blocks or follow the wrong data. Use only a copy that comes from an official project source.
### Does a bootstrap delete my wallet?
No. The bootstrap only replaces blockchain data. Your wallet file stays in the data directory, but a backup before you start is still the safe habit.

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
- [Unitus blockchain size and disk space](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-blockchain-size.md)
- [back up Unitus Wallet before a rebuild](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [fix Unitus node peer connections](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-peers.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
