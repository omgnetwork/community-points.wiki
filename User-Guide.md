*By the end of the guide you should know how to make Reddit Community Points (RCP) transaction using a Chrome-based extension.*

#### Goals

You should use this guide if you need to accomplish one of the following goals:
- Receive RCP tokens on the OMG Network.
- View the balance of your RCP tokens on the OMG Network in your browser.
- View the history of RCP transactions.
- Burn RCP tokens in your browser.

#### Prerequisites

1. [Chrome](https://www.google.com/chrome/?brand=CHBD) browser.
2. [Metamask](https://metamask.io/download.html) wallet extension.
3. Basic understanding of Ethereum blockchain.

#### Metamask Setup

Metamask is an Ethereum wallet that can hold ETH and different ERC20 tokens. It is required to interact with the OMG Network's solution for Reddit Community Points.

After installing the Metamask extension, you will be prompted to get started. Follow the instructions and create your first wallet by clicking on `Create a Wallet` button.

![](https://i.imgur.com/LkVjIaU.png)

Then, agree with the privacy policy and generate a secure password you will use to work with the application.

The last step is to save and verify your backup phrase. This is a mechanism to make sure you can always restore your funds if you lose access to the laptop or mobile device where the wallet is currently used.

![](https://i.imgur.com/6qlq7fy.png)

Make sure to save this phrase in a secure place offline, and never share it with anybody. After you copied the secret words, you'll need to enter them in the exact sequence as they were presented to you before.

As a result, you can finally access your first Ethereum wallet.

![](https://i.imgur.com/Gl1wuvA.png)

#### Reddit Wallet Setup

Before you can interact with RCP tokens, you need to install a Reddit Wallet Client that will allow making transactions on the OMG Network.

To install the extension, use the following steps:

1. Download the latest release of the [Reddit Wallet Client](https://github.com/omgnetwork/community-points/releases) by the OMG Network and unpack it. The file that you need will have `Release_RELEASE_VERSION_NAME.zip` name where `RELEASE_VERSION_NAME` is the name of the latest stable release (e.g. `v1.0.0`).
2. Enable Developer mode in your Chrome browser as follows:

![](https://i.imgur.com/SdP709a.png)

3. Click the `Load unpacked` button and select the unpacked folder that contains application files.

![](https://i.imgur.com/mtDzAht.png)

If everything is successful, you will see a new extension in your browser.

![](https://i.imgur.com/5WjEfHo.png)

#### RCP Transfers

To send RCP tokens, open a subreddit that supports Reddit Community Points. For this particular demo, the supported subreddits include: `omise_go`. If a selected subreddit doesn't support RCP, you will see the following message:

![](https://i.imgur.com/uhXizJo.png)

If a subreddit supports the RCP, you can open a wallet by opening the page settings or clicking the wallet's icon as follows:

![](https://i.imgur.com/BGYqxxi.png)

When you open the Reddit Wallet Client the first time, you'll be prompted to connect with the Metamask. Click the `Connect` button in the opened pop up. If you can't see it, select the Metamask icon in the top corner of your browser.

After establishing the connection, you'll see the following application:

![](https://i.imgur.com/UUnYT7S.png)


To send the RCP tokens, fill the amount and the recipient's Reddit username (linked to their Ethereum address), and click `Transfer` as follows:

![](https://i.imgur.com/ZGpUfGx.png)

The transaction will prompt a confirmation in Metamask and will be placed in wallet's history:

![](https://i.imgur.com/eXPyP0L.png)

After the transaction is confirmed, you will see the status change from `Pending` (yellow) to `Confirmed` (green).