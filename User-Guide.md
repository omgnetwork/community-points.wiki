*By the end of the guide you should know how to interact with Reddit Community Points (ROCK tokens) browser extension.*

### Goals

You should use this guide if you need to accomplish one of the following goals:
- Receive ROCK tokens on the OMG Network
- View the balance of your ROCK tokens on the OMG Network in your browser
- View the history of ROCK transactions
- Purchase Flair with ROCK

### Prerequisites

1. [Chrome](https://www.google.com/chrome/) or [Brave](https://brave.com/download/) browser.
2. [MetaMask](https://docs.omg.network/3rd-party/metamask) extension.

### Reddit Wallet Setup

Before you can interact with ROCK tokens, you need to install a Reddit Wallet browser extension that allows making transactions on the OMG Network.

To install the client, use the following steps:

#### 1. Download the latest release of the wallet. 

Due to time constraints, the demo application wasn't published on the Chrome Web Store, so you need to download and install the extension manually. You can find and download the latest release from [the official repository](https://github.com/omgnetwork/community-points/releases). The file needed will have `Release_RELEASE_VERSION_NAME.zip` name where `RELEASE_VERSION_NAME` is the name of the latest stable release (e.g. `v1.0.0`).

![](https://i.imgur.com/EAZf4W0.png)

#### 2. Enable developer mode.

To install applications that haven't been published to the Chrome Web Store yet, you need to enable developer mode. First, go to the extensions settings:

![](https://i.imgur.com/AGdQWrS.png)

Then, toggle the `Developer mode` button as follows:

![](https://i.imgur.com/ZzXMNr4.png)

#### 3. Add application files.

Each Chrome extension consists of a specific set of files (e.g. scripts, images, HTML files) that make the application running. Thus, to add the application manually, you need to add these files to your local extensions. You can drag and drop the files directly to your browser or click the `Load unpacked` button and select the folder with the downloaded unarchived files:

![](https://i.imgur.com/mtDzAht.png)

If everything is successful, you will see a new extension in your browser.

![](https://i.imgur.com/zH5EQde.png)

Note: You may want to pin the extension to your toolbar for easy access.

### Transfers

#### 1. Open a subreddit that supports Reddit Community Points. 

You can interact with ROCK only on supported subreddits. For this particular demo, these include: [`r/OMGnetwork`](https://www.reddit.com/r/OMGnetwork/). If a selected subreddit doesn't support ROCK, you will see the following message:

![](https://i.imgur.com/UIdT8jY.png)

#### 2. Open the Wallet Client.

There are two ways to open the Wallet Client:
- Open the page settings with the right-click menu and select the `Reddit Wallet`.
- Click the Wallet Client icon in the pinned extensions in the right corner of your browser.

#### 3. Connect with the MataMask.

When you open the wallet the first time, you'll be prompted to connect with the MetaMask. Click the `Connect` button in the opened popup as follows:

![](https://i.imgur.com/6eAsn6f.png)

If you can't see it, select the MetaMask icon in the top corner of your browser. Make sure to select a Mainnet environment in the MetaMask first:

![](https://i.imgur.com/8jwHiCI.png)

After establishing the connection, you'll see the following application:

![](https://i.imgur.com/DFl1wMy.png)

If you're using a Brave browser, you may have to enable MetaMask as your Web3 provider for using Dapps as follows: 

![](https://i.imgur.com/TV7MofN.png)

#### 4. Publish your mainnet ETH address.

If you want to make your Reddit username available and searchable to others, you need to add it to the corresponding [subreddit thread](https://www.reddit.com/r/OMGnetwork/comments/i0hn9r/ox/) as follows:

![](https://i.imgur.com/md6jjJv.png)

The limitation is set due to inability to link your ETH address with your Reddit username directly in the profile settings. Production implementation of the application implies the latter part to be added by the Reddit development team.

#### 5. Receive ROCK tokens

After you post your ETH address, one of the moderators will send you a few ROCK tokens you can use to make transfers with other users.

#### 6. Create a transaction.

To send the ROCK tokens, fill the amount and the recipient's Reddit username (linked to their Ethereum address), and click `Transfer` as follows:

![](https://i.imgur.com/srxOA8K.png)

#### 7. Confirm a transaction.

The transaction will prompt a confirmation in MetaMask and will be placed in the wallet's history. Note, you won't be able to make another transaction until your current transaction hasn't changed the status to `Confirmed`. This time is required to create a new block on the OMG Network and can take a few seconds.

![](https://i.imgur.com/7BFoogu.png)

After the transaction is confirmed, you will see the status change from `Pending` (yellow) to `Confirmed` (green).

### Flair Purchase

One of the ways to interact with the current demo is to buy flair. According to [Reddit mods](https://mods.reddithelp.com/hc/en-us/articles/360010541651-User-Flair#:~:text=Reddit%20Help,of%20knowledge%20someone%20may%20have.), user flair is a special tagging system that creates a visual flag next to the community member's username. It can be used to distinguish trusted community members or highlight specialized areas of knowledge someone may have.

To purchase a flair, open the `Merch` tab, select the desired flair, and click `BUY FLAIR`. This will prompt a popup in your MetaMask extension that you need to confirm. If the purchase is successful, you'll become the owner of a particular flair.

![](https://i.imgur.com/ddbDiFI.png)