![Unitus RPC guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus RPC Port and JSON-RPC Calls

Connect a local tool to your node without exposing it.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


The RPC interface ships with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: The Unitus node exposes a JSON-RPC interface on a local port, and unitus-cli uses it to read balances and send commands. Keep the RPC port bound to localhost, use a strong password and never forward the port from your router. Enable the server option in unitus.conf, restart the node and connect with unitus-cli.

<!-- ARTICLE-BODY-BEGIN -->

## Enable the Unitus RPC port safely

Open unitus.conf in the data directory and add the server option, your RPC user and a strong random RPC password. Keep the RPC port setting at its local default unless another program already uses it. Save the file, close the wallet and start it again. Do not open the RPC port in your firewall and do not map it on your router, because the RPC interface can spend coins.

## Connect with unitus-cli

Run unitus-cli with the same user, password and port that you set in unitus.conf, or let it read the same configuration file. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-cli.md">Unitus CLI guide</a> lists the common commands for balances, addresses and transactions. If the client reports a connection error, check that the node is running and that the config file is in the data directory used by the node.

## Common node calls

Use `getblockcount` to read the current height, `getblockchaininfo` to see sync progress and `getpeerinfo` to list connected peers. Wallet calls such as `getbalance` and `getnewaddress` work when the node has a wallet loaded. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md">unitus.conf guide</a> explains each setting.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-daemon.md">unitusd guide</a> shows how to run the node without the desktop window.

Get the node and CLI from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">official Unitus Wallet release page</a>.

## FAQ
### Is it safe to open the RPC port for remote access?
No. Exposing the RPC port to another network gives that network control of the node and the wallet. Use a local connection or a secure tunnel that you control.
### Does the RPC port work with a desktop wallet open?
Yes. unitus-cli talks to the running node, so the RPC interface works while the desktop wallet is open.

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
- [configure unitus.conf](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md)
- [run unitusd without the desktop window](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-daemon.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
