*By the end of the guide you should know how to issue, distribute, and burn tokens that represent your subreddit community.

### Goals

You should use this guide if you need to accomplish one of the following goals:
- Mint (issue / generate) Reddit Community tokens (ERC20) for a given subreddit.
- Deposit Reddit Community tokens to the OMG Network.
- Distribute Reddit Community tokens to selected users of a given subreddit community.
- Burn (destroy) Reddit Community tokens (ERC20) for a given subreddit.

### Prerequisites

1. [Chrome](https://www.google.com/chrome/) browser. Chromium-based browsers may work too.
2. [Metamask](https://metamask.io/download.html) wallet extension with $5-$10 worth of ETH.
3. Basic understanding of Ethereum blockchain.

### MultiBaas

Traditionally, minting and managing ERC20 tokens involves help from a blockchain engineer that understands smart contracts. However, the goal of the OMG Network is to eliminate this barrier and deliver a product that can be used by any enterprise client. 

That's why we partnered with [Curvegrid](https://www.curvegrid.com/) to provide an easy solution for software companies that plan on working with the Ethereum blockchain and the OMG Network. Curvegrid platform offers a rich REST API for developers, as well as an intuitive administrative panel to manage various smart contracts for regular users.

This guide demonstrates how a subreddit moderator can use the latter option to manage ERC20 tokens.

### Issue Tokens

As a subreddit moderator, you can generate ERC20 tokens with the name of your subreddit. This will allow rewarding your community for specific activities and achievements.

> Note, token creation is not free, you will need to pay a small fee. Make sure to have a few dollars worth of ETH in your wallet beforehand.

To generate new tokens, you can use MultiBaas tool provided by [Curvegrid](https://www.curvegrid.com/) as follows:

1. [Create](https://console.curvegrid.com/signup) a Curvegrid account.
2. Select `CONTRACTS -> Contracts` menu and choose `Mlti Token` contract:

![](https://i.imgur.com/lfjKkTM.png)

3. Select `DEPLOY / LINK CONTRACT`:

![](https://i.imgur.com/l1kEZYj.png)

4. Fill the parameters for your new token.

The values of the Parameters have the following descriptions:
- Label - an internal label inside of the Curvegrid panel of the current contract. You may leave a default option or change it to the name of your token.
- Owner - a public address (public key) of the owner of the Ethereum wallet that will issue and manage the tokens later.
- Name - the name of your token. It may correspondent with a subreddit name (e.g. Pics), however, you can pick any other name that is more aligned with your community.
- Symbol - a short symbol of your token, usually it's 3-5 capitalized characters (e.g. PICS or PCS).
- Decimals - token's precision after a comma. You can put up to 18 decimal points (used by default). We do recommend to use this option only if you're planning to send smaller amounts of tokens (e.g if you put 2 decimals, you will have a chance to send 4.25 tokens).

![](https://i.imgur.com/1SBiZzY.png)

5. Select an address to sign your transaction.

When you're using MultiBaas the first time, you need to add a public key of the Metamask wallet you will use to sign all of the transactions for your token. If you haven't set up a Metamask wallet yet, feel free to use [this guide](https://docs.omg.network/).

> NOTE: need to move the Metamask guide to the dev portal first.

To sign a transaction, click `select an address` on the right side of the `DEPLOY` button. This will automatically offer a public key of the currently used Metamask wallet. If the address is correct, press the `+` button as follows:

![](https://i.imgur.com/CqBGwqt.png)

Then, add a label for your wallet (e.g. admin, moderator, core, etc):

![](https://i.imgur.com/8A5I3Fi.png)

6. Deploy the contract.

Finally, select the address that you've just added, and click the `DEPLOY` button as follows:

![](https://i.imgur.com/NYqYnwp.png)

This will prompt a Metamask popup. Press `Confirm` and wait for a few seconds:

![](https://i.imgur.com/uyuuuqw.png)

If a transaction is successful, you will see the following confirmation message:

![](https://i.imgur.com/LkqV8ji.png)

7. Verify the result.

Congratulations, you've just created your first ERC20 token. To verify that the token was created, copy the contract address and paste it into [Etherescan](https://etherscan.io). 

8. Change the total supply of your token.

The last step is to change the total supply of your token. First, select Mlti Token contract on the left sidebar and choose your token as follows:

![](https://i.imgur.com/46uT5DO.png)

Then, scroll to the `Mint` method, enter the number of tokens you want to issue, and click `SEND METHOD`. This will prompt a Metamask pop up that you need to confirm:

![](https://i.imgur.com/H3VJQxu.png)

After confirming a transaction, you will see the following confirmation message:

![](https://i.imgur.com/BytAkFw.png)

To verify that the total supply was changed, copy a transaction hash to the [Etherscan](https://etherscan.io/), and select the token name to view its details as follows:

![](https://i.imgur.com/bnKfRsC.png)

You can also check the total supply in the Curvegrid account of the Mlti Token page:

![](https://i.imgur.com/HLon1on.png)

### Deposit Tokens to the OMG Network

To distribute tokens to your subreddit community, you need to deposit them from the Ethereum to the OMG Network first. You may follow the [Web Wallet Quickstart](https://docs.omg.network/wallet/quick-start-webwallet#13-make-an-erc20-deposit) to achieve that.

Note, the contract name is a contract name of the token you've created above. You can find it in the `Mltitoken` details page:

![](https://i.imgur.com/AQ1ZEhK.png)

### Distribute Tokens

...

### Burn Tokens

Burning tokens event takes a defined number of tokens out of circulation. The procedure is similar to tokens' issuing. 

First, open the `Mltitoken` page and select your token. Then, enter the number of tokens to burn, and press `SEND METHOD`. This will prompt a Metamask popup that you need to confirm:

![](https://i.imgur.com/sPqDhsE.png)

After confirming a transaction, you will see the following confirmation message:

![](https://i.imgur.com/WIfnYSK.png)

You can verify the result by checking token's details on [Etherscan](https://etherscan.io/) or your Curvgrid page:

![](https://i.imgur.com/0gJnpgw.png)