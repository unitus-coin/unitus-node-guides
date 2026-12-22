![Unitus block time guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Block Time and Difficulty Adjustment

One block a minute overall, with five algorithms sharing the work.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Every node built from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> enforces the timing rules.

Short answer: The UNITUS network targets one block a minute overall, and each of the five algorithms targets one block every five minutes. Difficulty adjusts after every block for each algorithm, so the timing stays close to target when mining power moves. The design keeps one algorithm from dominating the chain.

<!-- ARTICLE-BODY-BEGIN -->

## One block a minute across five algorithms

UNITUS uses Argon2d, Yescrypt, Lyra2REv2, Skein and X11. Each algorithm has its own block target of five minutes, and together they aim for one block a minute on the network. A miner chooses which algorithm to work on based on the hardware available. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md">mining algorithms guide</a> compares the five and the hardware that fits each one.

## Difficulty adjustment after every block

Each algorithm adjusts its difficulty after every block it finds. When more miners join an algorithm, the difficulty rises so blocks keep arriving near the target time. When miners leave, the difficulty falls. This is why the time between blocks can vary from minute to minute while the long-run rhythm stays steady. The node checks the difficulty rule for every block it receives.

## What block time means for confirmations

The one-minute target sets the pace for confirmations. Mined rewards need 180 confirmations before they can be spent, which works out to about three hours at one block a minute. Ordinary payments can be treated as final after fewer confirmations depending on the amount. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md">reward maturity guide</a> explains the maturity rule.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-explorer.md">explorer guide</a> shows how to watch confirmations arrive for a transaction.

Keep the node current with the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">Unitus Wallet release files</a> so the timing rules are enforced correctly.

## FAQ
### Why do some blocks take longer than a minute?
Block times are random around the target. The five algorithms and the difficulty adjustment keep the average close to the target over time.
### Does every algorithm find blocks at the same rate?
Each algorithm targets one block every five minutes, so over time their counts stay roughly equal.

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
- [compare the Unitus mining algorithms](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md)
- [Unitus mining rewards and maturity](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md)
- [read block details in the explorer](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-explorer.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
