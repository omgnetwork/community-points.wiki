*By the end of the guide you should know how to interact with Reddit Community Points (RCP) using MultiBaas tool provided by [Curvegrid](https://curvegrid.com/).*

### Goals

You should use this guide if you need to accomplish one of the following goals:
- Deposit Community Points (ERC20 tokens) of a given subreddit to the OMG Network.
- Mint (issue / generate) Community Points.
- Retrieve the amount of Community Points of a specific address on the OMG Network.
- Distribute a predefined amount of Community Points to a list of recipients (subreddit users).

### Prerequisites

1. Chrome or Brave browser.
2. [MetaMask](https://MetaMask.io/download.html) wallet extension with $5-$10 worth of ETH.

### Overview

Reddit Community Points represent ERC20 tokens on the Ethereum network that can be transferred to the OMG Network to provide more features and allow scaling transactions to the required number of users. The guide provided below demonstrates how subreddit moderators can interact with the OMG Network using [MultiBaas](https://docs.omg.network/3rd-party/multibaas) platform.

Currently, the demo application for Community Points Engine supports only ROCK tokens that represent `r/OMGnetwork` subreddit. However, the instructions here applied to any potential Community Points token.

MultiBaas environments:
- Ropsten: https://reddit-test.multibaas.com
- Mainnet: https://reddit-demo.multibaas.com

ROCK smart contracts:
- Ropsten: [0xd15c87e2a4c59e63caaeb089c5aff0025b5ab6fe](https://ropsten.etherscan.io/token/0xd15c87e2a4c59e63caaeb089c5aff0025b5ab6fe)
- Mainnet: [0x79dAc4C6AafF683328b9d000ffD5030c8b1E9DF2](https://etherscan.io/token/0x79dAc4C6AafF683328b9d000ffD5030c8b1E9DF2)

### 1. Create Community Points

Every ERC20 token is defined by its smart contract address. The current document doesn't demonstrate the issuance of new tokens. You can use the [MultiBaas guide](https://docs.omg.network/3rd-party/multibaas#issue-erc20-tokens) to issue ERC20 tokens that will represent your subreddit community.

If you plan to work only with ROCK tokens, the distribution contract will be set automatically, so you may skip the next step.

### 2. Add distribution smart contract

After you have the contract for your token, add it to the list of contracts to work in the MultiBaas page as follows:

![](https://i.imgur.com/HjGaKzQ.png)

After the contract appears on the list of your contracts, select it and proceed to the next section:

![](https://i.imgur.com/e709xD7.png)

### 3. Play with contract’s methods 

Each ERC20 smart contract can have multiple methods you can use to achieve certain goals. The proposed MultiBaas demo demonstrates the following methods:
- Mint: Mints a specific amount of RCP tokens
- Allowance: Shows the amount of RCP tokens that OMG Network's `ERC20 Vault` contract can spend from a specific owner address
- Approve: Approves OMG Network's `ERC20 Vault` contract to spend a specific amount of RCP tokens
- Deposit: Deposits an approved amount of RCP tokens to the OMG Network’s `ERC20 vault` contract on the rootchain to be credited the equivalent funds on the OMG Network

#### 3.1 Mint Community Points tokens

Token’s minting is a process of increasing the total supply of defined RCP token. This is usually done when the available amount of tokens is not enough to serve the entire subreddit, or there are new rules, limitations, or rewards that require creating new tokens to be distributed to the community.

To mint new tokens, scroll to the `Methods` section and select `Mint`. Next, fill the amount of tokens you need to create and click `SEND METHOD` button.  This will prompt a MetaMask popup that you need to confirm:

![](https://i.imgur.com/SspFO6W.png)

> If the `SEND METHOD` button is not active, make sure to add the public key you will use to sign RCP transactions in the top right corner. Usually, MultiBaas identifies the wallet automatically from the MetaMask. For more details, refer to step 5 in the [MultiBaas guide](https://docs.omg.network/3rd-party/multibaas#issue-erc20-tokens).

If everything is successful, you will see the following message:

![](https://i.imgur.com/99xzUkb.png)

Note, the demo application allows transaction signing with a Hardware Secure Module (HSM). The workflow will remain very similar to signing with traditional Ethereum key:

![](https://i.imgur.com/4akrCy2.png)

#### 3.2 Approve Community Points tokens for spending

Before you can use any RCP tokens on the OMG Network, you need to approve the `ERC20 Vault` contract for spending these tokens as follows:

![](https://i.imgur.com/LBh83vl.png)

This will trigger a MetaMask popup that you need to confirm. After successful approval, you'll see a confirmation message.

If you encounter some errors, make sure to check that the `ERC20 Vault` contract is linked in your MultiBaas account. For more details, refer to [the following guide](https://docs.omg.network/3rd-party/multibaas#link-omg-network-contracts).

#### 3.3. Deposit Community Points tokens to the OMG Network

After approval of the defined amount of tokens, you can deposit them to the OMG Network. Select a `Deposit` method and put the amount of tokens you approved in the previous step. This will trigger a MetaMask popup that you need to confirm. After successful approval, you'll see a confirmation message.

To verify your tokens have been deposited to the OMG Network, paste a transaction hash to one of the block explorers, such as [Etherscan](https://etherscan.io/) or paste the address of the wallet to the `Account Balance` section as follows:

![](https://i.imgur.com/hj8VRKH.png)

### 4. Distribute Community Points

Traditional Web3 wallets don't support mass-send functionality, which means you can send to one address at a time. MultiBaas allows sending tokens to hundreds of accounts simultaneously to reduce the moderator's time spent on this activity.

To distribute tokens to multiple accounts, you can create a list of recipients with their address and the amount you want to send to them:

![](https://i.imgur.com/rgJs6Rk.png)

After you compiled your list, press `DISTRIBUTE ALL` button and sign the transaction as follows:

![](https://i.imgur.com/uEae7Ce.png)

If the transaction is successful, you will see the following message:

![](https://i.imgur.com/fIr86fz.png)