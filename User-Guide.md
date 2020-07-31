*By the end of the guide you should know how to interact with Reddit Community Points (RCP) browser extension.*

### Goals

You should use this guide if you need to accomplish one of the following goals:
- Receive RCP tokens on the OMG Network
- View the balance of your RCP tokens on the OMG Network in your browser
- View the history of RCP transactions
- Purchase Flairs (digital items)

### Prerequisites

1. [Chrome](https://www.google.com/chrome/) or [Brave](https://brave.com/download/) browser.
2. [MetaMask](https://docs.omg.network/3rd-party/metamask) extension.
3. Basic understanding of [Ethereum](https://ethereum.org/en/) blockchain.

### Reddit Wallet Setup

Before you can interact with RCP tokens, you need to install a Reddit Wallet browser extension that allows making transactions on the OMG Network.

To install the client, use the following steps:

#### 1. Download the latest release of the wallet. 

Due to time constraints, the demo application wasn't published on the Chrome Web Store, so you need to download and install the extension manually. You can find and download the latest release from [the official repository](https://github.com/omgnetwork/community-points/releases). The file needed will have `Release_RELEASE_VERSION_NAME.zip` name where `RELEASE_VERSION_NAME` is the name of the latest stable release (e.g. `v1.0.0`).

![](https://i.imgur.com/EAZf4W0.png)

#### 2. Enable developer mode.

To install applications that haven't been published to the Chrome Web Store yet, you need to enable developer mode in your browser.

![](https://i.imgur.com/SdP709a.png)

#### 3. Add application files.

Each Chrome extension consists of a specific set of files (e.g. scripts, images, HTML files) that make the application running. Thus, to add the application manually, you need to add these files to your local extensions. You can drag and drop the files directly to your browser or click the `Load unpacked` button and select the folder with the downloaded unarchived files:

![](https://i.imgur.com/mtDzAht.png)

If everything is successful, you will see a new extension in your browser.

![](https://i.imgur.com/5WjEfHo.png)

Note: You may want to pin the extension to your toolbar for easy access.

### RCP Transfers

#### 1. Open a subreddit that supports Reddit Community Points. 

You can interact with RCP only on supported subreddits. For this particular demo, these include: [`r/OMGnetwork`](https://www.reddit.com/r/OMGnetwork/). If a selected subreddit doesn't support RCP, you will see the following message:

![](https://i.imgur.com/UIdT8jY.png)

#### 2. Open the Wallet Client.

There are two ways to open the Wallet Client:
- Open the page settings with the right-click menu and select the `Reddit Wallet`.
- Click the Wallet Client icon in the pinned extensions in the right corner of your browser.

![](https://i.imgur.com/6eAsn6f.png)

#### 3. Connect with the MataMask.

When you open the wallet the first time, you'll be prompted to connect with the MetaMask. Click the `Connect` button in the opened popup. If you can't see it, select the MetaMask icon in the top corner of your browser.

After establishing the connection, you'll see the following application:

![](https://i.imgur.com/DFl1wMy.png)

#### 4. Publish your ETH address.

If you want to make your Reddit username available and searchable to others, you need to add it to the corresponding [subreddit thread](https://www.reddit.com/r/OMG_test_yolo/comments/ho07gz/romg_test_yolo_lounge/). This limitation is set due to inability to link your ETH address with your Reddit username directly in the profile settings. Production implementation of the application implies the latter part to be added by the Reddit development team.

#### 5. Create a transaction.

To send the RCP tokens, fill the amount and the recipient's Reddit username (linked to their Ethereum address), and click `Transfer` as follows:

![](https://i.imgur.com/srxOA8K.png)

#### 6. Confirm a transaction.

The transaction will prompt a confirmation in MetaMask and will be placed in the wallet's history. Note, you won't be able to make another transaction until your current transaction hasn't changed the status to `Confirmed`. This time is required to create a new block on the OMG Network and can take a few seconds.

![](https://i.imgur.com/7BFoogu.png)

After the transaction is confirmed, you will see the status change from `Pending` (yellow) to `Confirmed` (green).

### RCP Flare Purchase

One of the ways to interact with the current demo is to buy flairs. According to [Reddit mods](https://mods.reddithelp.com/hc/en-us/articles/360010541651-User-Flair#:~:text=Reddit%20Help,of%20knowledge%20someone%20may%20have.), user flair is a special tagging system that creates a visual flag next to the community member's username. It can be used to distinguish trusted community members or highlight specialized areas of knowledge someone may have.

To purchase a flair, open the `Merch` tab, select the desired flair, and click `BUY FLAIR`. This will prompt a popup in your MetaMask extension that you need to confirm. If the purchase is successful, you'll become the owner of a particular flair.

![](https://i.imgur.com/ddbDiFI.png)