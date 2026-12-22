![unitusd daemon guide](assets/unitus-wallet-guide-article-banner.png)

# unitusd vs unitus-qt: Daemon and Desktop Wallet

Run the node in the background or use the desktop window.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Both programs come with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: unitus-qt is the desktop wallet window with the full node inside it. unitusd is the same node software without a window, which you start in a terminal and control with unitus-cli or RPC. Use unitus-qt for everyday wallet work and unitusd on a machine that should run the node without a desktop interface.

<!-- ARTICLE-BODY-BEGIN -->

## When to run unitusd instead of unitus-qt

Use unitusd on a server, a dedicated node computer or any machine where you do not want a window open. Use unitus-qt on a laptop or desktop where you send and receive UIS and like a visual interface. Never run both programs on the same data directory at the same time. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-cli.md">Unitus CLI guide</a> shows the commands you need to drive the daemon and the wallet from a terminal.

## Start and stop the daemon safely

Start unitusd from a terminal or a service file, and stop it with the stop command or a clean shutdown signal. Let the node finish writing blocks before you close the machine, because a sudden power loss can slow the next start. The daemon reads the same unitus.conf file as the desktop wallet. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-cli.md">CLI guide</a> lists the wallet calls.

Read the <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-rpc.md">Unitus RPC guide</a> to see the local connection settings and port.

## Use unitus-cli with the daemon

With unitusd running, unitus-cli can read the balance, create addresses and send transactions over the local RPC port. Keep the RPC port closed to the internet and protect it with a strong password. Check the node and wallet status with the status and info calls before you send coins, and wait for the block height to match the network. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-setup.md">node setup guide</a> covers the first start.

Download unitusd and unitus-cli from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">official Unitus Wallet release page</a> and check the checksum before you run them.

## FAQ
### Can I switch from unitus-qt to unitusd?
Yes. Close the desktop wallet completely, then start unitusd with the same data directory and configuration file.
### Does unitusd have a wallet?
Yes. The daemon can load the wallet file, and unitus-cli talks to it. The desktop window is not required.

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
- [use unitus-cli commands](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-cli.md)
- [Unitus RPC port and JSON-RPC calls](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-rpc.md)
- [how to set up a Unitus full node](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-setup.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
