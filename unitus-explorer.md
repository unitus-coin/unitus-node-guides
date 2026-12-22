![Unitus block explorer guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Block Explorer: How to Check Transactions

See blocks, transactions and rewards on the chain yourself.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Create your transactions in <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> and check them in the explorer.

Short answer: A block explorer is a website that shows the UNITUS chain: blocks, transactions, addresses and rewards. Use it to confirm that a transfer arrived, to check how many confirmations it has and to verify block rewards. The explorer is a view of public chain data, not a wallet, so it never needs your keys.

<!-- ARTICLE-BODY-BEGIN -->

## What a unitus block explorer shows

The explorer lists the newest blocks, each with its height, time and the algorithm that found it. Open a block to see its transactions and the reward paid to the miner. Open a transaction to see its inputs, outputs and the number of confirmations. Address pages show the public history of an address, which is safe to share, unlike the wallet file or passphrase.

## Look up a transaction step by step

Copy the transaction ID from the wallet history and paste it into the explorer search box. Check that the amount and the destination address match what you sent. If the transaction is missing, check the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-transaction-rejected.md">rejected transaction guide</a>, because a transfer that failed never reached the chain.

For a payment you received, get the address from the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-receive.md">receiving guide</a> and open the address page to see incoming transfers.

## Confirm rewards and balances on chain

Use the explorer to verify figures you read elsewhere, including the block reward and the total supply. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-block-reward.md">block reward guide</a> explains the emission schedule, and the explorer is the place to check the current reward and total issued. Address pages show the public balance history of an address, but the private balance of your wallet comes only from your synced node.

Send and receive from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> and use the explorer to check every result.

## FAQ
### Is the block explorer a wallet?
No. The explorer only reads public chain data. Keep your keys and passphrase inside Unitus Wallet.
### Can I hide my address from the explorer?
Public chain data is visible to anyone who knows the address. Use a new address for each purpose to keep your activity separate.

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
- [fix a rejected Unitus Wallet transaction](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-transaction-rejected.md)
- [create a receiving address in Unitus Wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-receive.md)
- [Unitus block reward and emission schedule](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-block-reward.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
