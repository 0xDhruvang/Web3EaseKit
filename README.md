# Web3EaseKit

A React prototype for connecting a wallet and interacting with a smart contract.

Start with [src/App.js](src/App.js). It renders the wallet button, the contract form and a container for notifications.

## What’s wired up

The wallet button uses Web3Modal. The form still needs a signer, a contract address and an ABI. The wallet code also uses the ethers v5 provider API while the manifest specifies v6. Resolve that mismatch before testing a connection.

The network switcher, balance display, transaction history and gas controls are ideas for later.

[Dhruvang Choudhari’s notes on the gap between connecting and signing](https://www.dhruvang.me/projects#web3easekit)
