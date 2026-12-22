![Unitus testnet guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Testnet: Test Safely Before You Risk Coins

Use a separate data directory and keep real coins out of tests.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Get the node binaries from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> before you set up a test.

Short answer: A testnet is a separate UNITUS network for testing transactions, configuration and mining setups without real coins. Run it from a separate data directory with its own config file so it never touches your main wallet. Testnet coins have no value, and the test node never connects to the main network.

<!-- ARTICLE-BODY-BEGIN -->

## What the Unitus testnet is for

Use a testnet to try a configuration change, test a script or practise a wallet workflow before you do it with real UIS. The test network has its own chain, its own peers and its own coin supply. A transaction on the testnet cannot move coins on the main network. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md">unitus.conf guide</a> shows how the config file controls the network and data directory.

## Configure a separate testnet directory

Start the node with the testnet option and point it at a data directory that is different from your main data directory. Keep a separate config file in that folder and a separate wallet file for the test. Never copy your real wallet.dat into the test data directory, because a test build or test setup should never touch your real keys. Copy the real wallet file to a safe backup first using the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">backup steps</a>.

## Keep real coins out of tests

Testnet coins are free and have no value. Do not send real UIS to a testnet address, and do not connect the test node to your main wallet directory. When the test is done, close the test node and keep the main node on its own directory. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-setup.md">node setup guide</a> explains the normal data directory layout for the main network.

Use the binaries from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> when you build the test setup.

## FAQ
### Do testnet transactions cost real UIS?
No. Testnet coins are separate from UIS on the main network and are used only for testing.
### Can a testnet wallet file open on the main network?
The networks use different address prefixes and rules. Keep the files separate and never share one wallet.dat between the two.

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
- [configure unitus.conf](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md)
- [back up Unitus Wallet and find the data directory](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [how to set up a Unitus full node](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-setup.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
