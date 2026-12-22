![Unitus full node explainer](assets/unitus-wallet-guide-article-banner.png)

# What Is a Unitus Full Node and Why Run One?

A node that checks every block itself, inside your wallet.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Get the node from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> page.

Short answer: A Unitus full node is a program that downloads the whole UNITUS blockchain and checks every block against the consensus rules. Unitus Wallet includes a full node, so your balance does not depend on a third-party server. Run the node on your own computer for independence, privacy and a healthy network.

<!-- ARTICLE-BODY-BEGIN -->

## What a Unitus full node checks

The node validates each block and transaction against the rules of the network. It checks the proof of work, the block time target, the difficulty for each algorithm, the reward schedule, the 180-confirmation maturity period and the 0.01 UIS minimum fee. Because the code is forked from Bitcoin Core 0.14.2, parts of the validation logic follow that design. The node also relays blocks and transactions to its peers.

## Why run your own node

A full node lets you verify your own balance and transactions without trusting anyone else. It also helps keep the network healthy by relaying blocks. Unitus Wallet runs the node and the wallet together, so you do not need a second program. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-setup.md">Unitus full node setup guide</a> shows the steps from download to first sync.

## How the full node uses your computer

A full node stores the whole blockchain, so the data directory grows over time and needs free disk space. The first sync takes time and uses your connection and CPU. After the sync, the node keeps up with new blocks and uses little of the machine. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-blockchain-size.md">blockchain size guide</a> helps you plan disk space.

The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md">sync guide</a> explains how the first download of the chain works.

Install the node from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">latest Unitus Wallet release</a> before you follow these steps.

## FAQ
### Does Unitus Wallet need an internet connection?
Yes. The node connects to peers to download blocks and relay transactions. Without a connection it can open the wallet but cannot sync or send.
### Is a full node the same as mining?
No. A full node validates blocks. A miner creates new blocks and needs miner software connected to a pool or a solo node.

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
- [how to run a Unitus full node](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-setup.md)
- [Unitus blockchain size and disk space](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-blockchain-size.md)
- [how long the Unitus Wallet sync takes](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
