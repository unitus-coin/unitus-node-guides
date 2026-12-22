![Unitus addnode guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus addnode: How to Find and Add Peers

Put working peer addresses into unitus.conf and reconnect.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Use <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> when you change the peer list.

Short answer: Add peers to Unitus by placing one addnode line per address in unitus.conf inside the data directory. Close the wallet, edit the file, save it and start the wallet again. Then check the peer count and block height to confirm that the node connected.

<!-- ARTICLE-BODY-BEGIN -->

## Where addnode lines go in unitus.conf

The unitus.conf file sits in the Unitus Wallet data directory. Each line uses the form addnode followed by the peer address and port. Put one peer on each line and keep the rest of your settings unchanged. If the file does not exist yet, start the wallet once so it creates the data directory, then close the wallet before you add the file.

## Find working Unitus peers

Use peer addresses from official project channels and the current release notes. Do not copy addresses from random posts or messages. A peer that worked months ago may be offline now, so keep more than one line and remove addresses that never connect. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-peers.md">peer troubleshooting guide</a> explains how to tell an offline peer from a blocked connection.

## Restart and confirm peer connections

Close Unitus Wallet completely, save the edited unitus.conf and start the wallet again. Open the node status and watch the peer count and block height. If the count does not rise, review the syntax in the <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md">unitus.conf guide</a> and check the port.

A bootstrap copy of the chain can shorten the catch-up after the peers connect, as described in the <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-bootstrap.md">bootstrap guide</a>.

Get the node from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> so the config options match this guide.

## FAQ
### Do I have to restart the node after editing unitus.conf?
Yes. The node reads unitus.conf at startup, so close the wallet, save the file and start it again.
### Can I add many peers at once?
Add a few working peers first. A short list that connects is better than a long list of dead addresses.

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
- [fix Unitus node peer connections](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-peers.md)
- [unitus.conf node settings](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md)
- [speed up the blockchain download with bootstrap](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-bootstrap.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
