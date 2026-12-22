![unitus.conf configuration guide](assets/unitus-wallet-guide-article-banner.png)

# unitus.conf: RPC Port, P2P Port and Node Settings

Where the node settings live and which ones you may want to change.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Use the settings with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> so option names match the build.

Short answer: unitus.conf is the configuration file in the Unitus Wallet data directory. It holds settings for the node, such as peer connections and the RPC port. Close the wallet before you edit the file, keep a copy of the old file, and restart the wallet for the changes to take effect.

<!-- ARTICLE-BODY-BEGIN -->

## Find the unitus.conf file

The file sits in the same data directory as wallet.dat and debug.log. The wallet creates the data directory on first start. If unitus.conf is missing, start the wallet once, close it, and create the file in that folder. Keep the file permissions limited to your user account, because it can hold credentials for the RPC interface.

## Basic node settings that matter

Most users need only a few settings. Addnode lines list peers, as shown in the <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-addnode.md">addnode guide</a>.

The RPC port setting controls the local port the CLI uses, and the server option turns the RPC interface on. Keep the RPC bound to localhost and never expose it to the internet. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-rpc.md">RPC guide</a> explains how to connect safely.

## Protect the RPC port

Anyone who can reach the RPC port and has the credentials can control the node and move coins. Keep the port closed to the internet, use a strong random password, and do not reuse a password from another service. When you finish using the CLI, stop the server option if you do not need it. Keep a backup of the wallet file as described in the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">backup guide</a> before big changes.

Use the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> so the config option names match this guide.

## FAQ
### Where is unitus.conf on my computer?
It is in the Unitus Wallet data directory with wallet.dat, debug.log and the blockchain folders.
### Do I need to edit unitus.conf to use the wallet?
No. The desktop wallet works with its defaults. Editing the file is for peers, ports and advanced node settings.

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
- [Unitus RPC port and JSON-RPC calls](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-rpc.md)
- [add peers with addnode](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-addnode.md)
- [back up Unitus Wallet and find the data directory](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
