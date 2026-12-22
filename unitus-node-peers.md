![Unitus node peer troubleshooting guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Node Not Connecting: Fix Peers and Firewall

Find out why the node has no peers and restore the connection.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Start with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> before you change node settings.

Short answer: A Unitus node that shows no peers cannot sync. Check the internet connection and the firewall first, then confirm that the node is allowed to make outbound connections. If the peer list is empty, add a few working peers to unitus.conf and restart the node.

<!-- ARTICLE-BODY-BEGIN -->

## Why a Unitus node loses its peers

Nodes find each other over the internet and exchange addresses. A firewall can block the connections, a router can drop them, or the known peers can go offline. A node that was offline for a long time starts with an old peer list. When the peer count stays at zero, the block height stops moving and the wallet looks stuck.

## Check the firewall and network path

Confirm that the computer has a working internet connection and that the firewall allows the wallet to connect to the network. If your network blocks outbound traffic, allow the wallet process or use another connection. Check the debug log for connection errors, because the first error usually names the address or the port that failed. Run the newest node build from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the official Unitus Wallet release page</a> before you change peer settings.

## Add peers and restart the node

Add a few working peers to unitus.conf with addnode lines, then close and restart the wallet. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-addnode.md">addnode guide</a> shows the exact syntax.

Read the <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md">unitus.conf guide</a> to find where the configuration file lives on your system.

After the restart, watch the peer count and block height. If the sync is still stalled, the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-not-syncing.md">Unitus Wallet sync fix guide</a> covers the next checks.

## FAQ
### How many peers should a Unitus node have?
Even a small number of working peers is enough to sync. A steady peer count and a rising block height show that the node is connected.
### Does opening a port help?
You can allow inbound connections on the P2P port if you want to help the network, but outbound connections are enough for your own sync.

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
- [add peers with addnode](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-addnode.md)
- [configure unitus.conf](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md)
- [fix a stalled Unitus Wallet sync](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-not-syncing.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
