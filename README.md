![Unitus node guides banner](assets/unitus-wallet-guide-hub-banner.png)

# Unitus Node Guides: Full Node Setup, Config, Peers and RPC

Step-by-step guides for running a UNITUS (UIS) full node with Unitus Wallet.

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


> Run your own node, read its status and keep it connected.

## What this guide set solves

A full node checks every block and transaction on the UNITUS network against the rules. The Unitus Wallet desktop application includes a full node, and the same node can run as the unitusd daemon or be controlled with unitus-cli. This guide set explains what the node does, how to set it up on your computer, where the configuration file lives and how to read its status. UNITUS is a proof-of-work network with five algorithms and a one-minute block target overall. The node validates the chain, stores it on disk and talks to peers over the internet. These guides cover the first sync, the blockchain size and disk space, peer connections through addnode and unitus.conf, the RPC port and JSON-RPC calls, the difference between unitusd and the desktop window, the block reward schedule, block time and difficulty, the testnet and the block explorer. Each guide starts with the answer, then the steps, then the next action. Start from the current release so the node uses the chain rules the network follows today.

## Node setup and control guides

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-setup.md">full node setup guide</a> walks through running a UNITUS node and wallet on a computer you control.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-full-node.md">full node explainer</a> explains what a full node does and why you would run one.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-daemon.md">daemon and desktop explainer</a> compares unitusd and the unitus-qt window.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md">unitus.conf guide</a> explains the configuration file, the RPC port and the P2P port settings.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-rpc.md">RPC guide</a> explains the local RPC port and common JSON-RPC calls.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-testnet.md">testnet guide</a> explains how to test safely before you use coins on the main network.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-explorer.md">explorer guide</a> explains how to check transactions, blocks and addresses in a block explorer.

## Peers and sync guides

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-peers.md">peer connection fix guide</a> explains why a node loses peers and how to restore the connection.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-addnode.md">addnode guide</a> shows how to find peers and add them to the configuration.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-bootstrap.md">bootstrap guide</a> explains how to speed up the blockchain download with a trusted chain copy.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-blockchain-size.md">blockchain size guide</a> explains disk space needs and how to plan for the growing chain.

## Network facts guides

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-block-reward.md">block reward guide</a> explains the emission schedule and the 2 UIS floor.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-block-time.md">block time guide</a> explains the one-minute target, the five-minute per-algorithm target and difficulty adjustment.

## Common problems and quick fixes

A node that shows no peers cannot sync. Check the internet connection and the firewall first, then add peers through unitus.conf and restart. A node that runs out of disk space stops validating, so keep free space on the drive that holds the data directory. A wallet that shows a stalled height needs the peer count checked before any rescan. When a setting does not take effect, confirm the exact spelling and location of unitus.conf. For every problem, start from the release linked in the downloads block above.

## Questions people ask

### Do I need a separate computer to run a Unitus node?
No. The Unitus Wallet desktop app runs a full node on the same computer as the wallet. A dedicated computer can stay online longer and leaves the wallet machine free.

### Is the RPC port open to the internet?
No. The RPC port is local and configurable, and the default setup keeps it closed to the internet. Only open it to the local machine or a trusted network you control.

## About and license

These guides are part of the Unitus Wallet project and follow the current release and the network rules. The main application lives in [unitus-wallet](https://github.com/unitus-coin/unitus-wallet), and the companion guides cover the wallet and mining. The software is governed by the open-source license in the unitus-wallet repository; read the license file before you redistribute it.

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

