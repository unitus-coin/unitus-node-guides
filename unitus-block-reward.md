![Unitus block reward guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Block Reward and Emission Schedule

How new UIS is issued and when a miner can spend it.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


The full node that enforces the reward rules is in <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: Unitus started with a fair launch in 2014 and pays miners for every block they find. The first 2,000 blocks raised the reward from 1 UIS to 100 UIS per block. After that the reward falls by 1% every 10,080 blocks, roughly seven days, until it reaches a floor of 2 UIS per block. Check the explorer for current figures.

<!-- ARTICLE-BODY-BEGIN -->

## The Unitus block reward schedule

The reward schedule is part of the network rules that every node enforces. The first 2,000 blocks, about 33 hours, raised the reward from 1 UIS to 100 UIS per block. After that the reward falls by 1% every 10,080 blocks, roughly one week, and the decline compounds. The floor is 2 UIS per block, which the project documentation places around June 2022 at block 3,933,199. Miners also receive the fees of the transactions in the block.

## Maturity and spending mined UIS

A mined block needs 180 confirmations before the reward can be spent, which is about three hours at one block a minute. Until then the coins appear in the wallet as immature. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md">reward maturity guide</a> explains how to read immature balances.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-calculator.md">mining calculator guide</a> shows which figures come from the chain and which come from assumptions.

## Check reward and supply on chain

Emission figures come from the project documentation, so confirm them against a block explorer before you rely on them for a calculation. The explorer shows the current reward and the total issued, and those are the figures to trust. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-explorer.md">Unitus explorer guide</a> shows how to read a block and check the reward that a miner received.

Run the node from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> so the reward rules are current.

## FAQ
### Does Unitus use proof of stake?
No. UNITUS is a proof-of-work network. Proof of stake was proposed in 2018, and a December 2019 statement said it was not implemented.
### Does the project take a cut of mining rewards?
No. Unitus is a fair-launch project with no premine and no developer fee on mining rewards.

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
- [when mined UIS becomes spendable](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md)
- [how to read the Unitus mining calculator](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-calculator.md)
- [check transactions in the Unitus explorer](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-explorer.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
