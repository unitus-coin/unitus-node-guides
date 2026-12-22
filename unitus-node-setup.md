![Unitus full node setup guide](assets/unitus-wallet-guide-article-banner.png)

# How to Run a UNITUS Full Node and Wallet

Install the node, check peers and keep it online.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Download the full node from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> page.

Short answer: Unitus Wallet is a full node and a desktop wallet in one program. Install the current release for your system, start the wallet, wait for the blockchain to sync and check that it has peer connections. Keep the computer online so the node stays current, and update the release when a new version is published.

<!-- ARTICLE-BODY-BEGIN -->

## Install the Unitus full node wallet

Download the installer for Windows, macOS or Linux from the release page, verify its checksum and run it. Unitus Wallet ships with the desktop window unitus-qt, the daemon unitusd and the command-line client unitus-cli. On first start the wallet creates the data directory and starts the node. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-full-node.md">Unitus full node guide</a> explains what the node does while it runs.

## Open the ports and read the node status

The node needs outbound connections to find peers. Allow the wallet through your firewall if the system asks, and check the peer count and block height in the wallet status view. If the node shows no peers, the <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md">unitus.conf guide</a> shows the settings file.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-peers.md">peer troubleshooting guide</a> lists the first fixes. Keep the default RPC port closed to the internet.

## Keep the node online and updated

A full node works best when it stays connected, because a node that is often offline falls behind and has to catch up each time it starts. Keep the computer awake and the disk from filling up. When a new release appears on the release page, back up the wallet file, close the old version and install the new build. Check the release notes for changes to the data directory or the node settings.

Get the installer from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> and check the checksum before you run it.

## FAQ
### Can I run Unitus in Docker?
Yes, if you prefer containers. Keep the data directory and unitus.conf on a mounted volume and expose only the ports you need. Do not expose the RPC port to the internet.
### Does running a node mine coins?
No. A full node checks and relays blocks. Mining needs a miner program connected to a pool or a solo node.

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
- [what a Unitus full node does](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-full-node.md)
- [configure unitus.conf for your node](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md)
- [fix Unitus node peer connections](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-peers.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
