## Browser Extension FAQ

### I encounter "Number of non-empty inputs should match signatures count. Remove redundant signatures" error. What does it mean?

All transactions that happen on the OMG Network use the UXTO-based model for keeping track of balances on the network. Whenever a user initiates a transfer, the wallet gathers unspent outputs (UTXO) and uses them as the inputs to construct a transaction. You may think of UTXO as the cash banknotes that you have in your wallet, and inputs as the banknotes that you take from your wallet and use to pay for your groceries. Typically, you combine several banknotes to pay for things and if the total sum of your banknotes is more than the total amount you need to pay, you receive change. The same concept applies to the UTXO model, you receive change in the form of new UTXO for both transaction UTXO and fee UTXO.

The more transactions you send, the more change you receive in a form of new UTXOs. Thus, when you see this error, the extension is trying to cover the transfer amount with more than 3 UTXOs. You need to merge some UTXOs so the extension can use less-than-3 UTXO to cover the amount. We are limited to 3 UTXOs since the 4th UTXO is reserved for the fee UTXO, and the OMG Network only supports 4 inputs.

Note, it is recommended to constantly merge all your UTXOs in your Plasma Wallet so you have the least amount of UTXO possible. The merge transactions are free because they benefit the network.

At the moment the extension doesn't support merging automatically. However, you can do that in the Web Wallet as follows:

1. Open the OMG Web Wallet and connect to the Ethereum account you're using to interact with the Community Points extension:

![](https://i.imgur.com/9PUomLU.png)

2. Press the `Merge` button and select several UTXO that you want to combine. This will prompt a MetaMask popup for confirmation:

![](https://i.imgur.com/qwUXg70.png)

Note, you can select only 4 UTXO.

3. Sign a transaction and wait for a few seconds. You'll receive a confirmation message if everything was successful:

![](https://i.imgur.com/91ZDET0.png)

This problem will be fixed with the next release so users won't have to use a Web Wallet.