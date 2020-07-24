
## Points Engine

### Developed by:
Name: title

Name: title

Name: title

Name: title

_Project tracker_: [Github project board](https://github.com/omgnetwork/community-points/projects/1)

## Table of Contents

...

## 1. Introduction

### 1.1 Overview

The main goal of the product is to give enterprise projects and software companies a means to create scalable points and rewards systems on the Ethereum network, the second largest blockchain in the industry. Due to technical limitations, the current implementation of Ethereum cannot handle the required load of the modern applications, thus a corresponding scaling solution should be introduced.

OMG Points Engine is a working proof of concept application that utilizes OMG Network as a trustless, high throughput settlement rail for community points transaction. The full demonstration consists of a working application and this document which contains details on how special mint, burn, and subscription transactions can be implemented on the network. We demonstrate a full picture of how end users can have true ownership of community points and transact them in a manner that is fast, fee-less, trustless, and usable. All with the security guarantee offered by Ethereum blockchain.

The demo application has 3 different components:
1. Points Wallet: a chrome plugin that simulates client application that demonstrates web2.0 usability
2. Points Server: a fee relayer server that absorbs transaction fees for users
3. HSM Wallet: a hardware security module signer that safely sign transactions for users.

Not included in the demo is the design blueprint for a complete implementation, smart contracts, and special transaction types.

Note: this is an abstract overview of the OMG Point Engine that can be utilized for multiple use cases, however for demonstration purposes, the application and designs here are made with Reddit integration in mind.

### 1.2 Glossary / Terminology

OPE - OMG Points Engine.

Points system - a general term for particular points, rewards, or tipping system.

OMG Network - a Layer 2 scaling solution for the Ethereum network.

Rootchain - the Ethereum network.

Childchain - the OMG Network.

Plasma - the name of a scaling solution of the OMG Network.

Smart contract - a self-executing contract that is running on a blockchain network, such as Ethereum.

Mint/minting - an event of issuing/creating new tokens on the Ethereum network.

Karma -

Burn/burning - an event of eliminating existing tokens out of circulation on the Ethereum network.

Fee Relay - a method to allow for a third party wallet application to absorb transaction fee for an end-user.

### 1.3 Product Requirements

#### User Personas

1. Customers/community members (e.g. subreddit community) - participants of a given service, network, website, portal, app, or forum who want to receive rewards, prizes, or discounts to stay more engaged.
2. Moderator or admin (e.g. subreddit moderator) - a person(s) who creates rules, coordinates users' activity, helps to solve problems within a particular service.
3. Management team (e.g. Reddit Community Points team) - a group of people who manage technical and operational requirements for a given points system.

#### User Stories

1. As a user, I can send tokens to another user via OMG Network in my browser while staying on the website (e.g. Reddit).
2. As a user, I can see the balance of my tokens in the browser while staying on the website.
3. As a user, I can view the history of transactions while staying on the website.
4. As a user, I can purchase various digital items while staying on the website.   
5. As a moderator, I can mint, distribute, and burn tokens.
6. As a management team, I can absorb transaction fees for users.
7. As a management team, I'm sure that my production service can run on the OMG Network with an expected load.
8. As a management team, I can understand how to take this design/PoC into production on the OMG Network.

### 1.4 Functional Requirements

#### Scaling

The proposed solution must simulate the following transaction types made over 5 days period:

- 100,000 point claims (minting & distributing points)

- 25,000 subscriptions

- 75,000 one-off points burning

- 100,000 transfers

#### Decentralization

The proposed solution minimizes dependency on a third-party service provider and demonstrates the ability to recover from a single point of failure.

#### Usability

The proposed solution fulfills the following usability criteria:

- Users can view their current balance and transaction history

- Transactions can be settled in seconds

- Transactions are free for end-users

#### Interoperability

The proposed solution fulfills the following interoperability criteria:

- Offers a set of extensible APIs for a third-party to build services on top in a permission-less fashion

- APIs offer interoperability with 3rd party wallet providers such as Metamask

- APIs are fully documented

- Offers a simple JavaScript client library

- The full solution is built together with a third-party application provider

#### Security

The proposed solution fulfills the following security criteria:

- Users maintain self-custody of private keys and maintain full ownership of funds

- Users may recover their points in an event of a system failure

- Invalid transactions within the system can be challenged

- 2 public and independent audits of smart contracts are available for reference

- Compatibility with public cloud Hardware Security Module via third party APIs

## 2. Proposed Solution / Design 

### 2.1 Proposed Smart Contract and Transaction Types
//ANDY's CONTENT

### 2.2 Demo Application Logic and architecture

### 2.2.1 Architecture

#### Descriptions

#### Swimlane diagrams

### 2.2.2 Server

#### Fee Relayer API

This section demonstrates a general overview of the Fee Relayer API. For more details, please refer to [Points Swagger document](https://github.com/omgnetwork/community-points/blob/master/fee-relayer/swagger/swagger.yaml).

##### Create a Relayed Transaction

```
POST /create-relayed-tx
```
Constructs a relayed transaction.

_Attributes:_
| Name   | Type                | Required | Description              |
|:------ |:------------------- |:-------- |:------------------------ |
| utxos  | [tx_input]          | Yes      | Transaction UTXOs        |
| amount | BigNum, string, int | Yes      | Amount of tokens to send |
| to     | string              | Yes      | Receiver address         |

##### Submit a Relayed Transaction

```
POST /submit-relayed-tx
```
Submits a relayed transaction.

_Attributes:_
| Name       | Type     | Required | Description                                |
|:---------- |:-------- |:-------- |:------------------------------------------ |
| tx         | tx       | Yes      | Transaction body                           |
| signatures | [string] | Yes      | A list of signatures to sign a transaction |

##### Cancel a Relayed Transaction

```
POST /cancel-relayed-tx
```
Cancels a transaction

_Attributes:_
| Name       | Type     | Required | Description                                |
|:---------- |:-------- |:-------- |:------------------------------------------ |
| tx         | tx       | Yes      | Transaction body                           |

### 2.2.3 Client

#### Views

_Main View_

The main view displays the name of the points page (e.g. subreddit), the wallet address, and the current balance of the token that represents this particular points system. A user should be able to copy the address by selecting it or clicking the copy button near the address.

Additionally, the view contains `Transfer, `History`, and `Merch` tabs that represent corresponding data or actions. By default, a selected tab is set to `Transfer`.

_Transfer View_

Each user should be able to transfer funds to another user. One should put an amount and a recipient address that can represent a username (e.g. subreddit account name) or an Ethereum address, and confirm the transaction with a `Transfer` button. The username should be searchable.

_History View_

The History View contains a list of transaction history for a token that represents a defined points system, in which the user is currently located (e.g. r/omise_go subreddit).

Each transaction item includes:
- An icon that represents sending or receiving of funds
- `Sent` or `Received` message for a corresponding transaction type
- Transaction status: `Pending` or `Confirmed`
- A wallet address of recipient or sender (depending on transaction type)
- The amount and token symbol
- The amount in USD (or another local currency)
- A copy button that copies recipient or sender (depending on transaction type)

Also, each item should be clickable and refer to a blockchain explorer of the network used during a transaction (Rinkeby, Ropsten, or Mainnet). If history becomes too long, a user should see only the first few items, and retrieve the rest by clicking on the `Load more` button. 

_Merch View_

The Merch View contains a list of digital goods (e.g. flairs) a user can purchase. Each item should have its own icon and price. Each purchase is associated with certain metadata that defines a possessed item and implies the burning of tokens (sending tokens to non-recoverable address).

_Notification Views_

An extension should notify users in the following scenarios:
- When an extension is loading
- When a user is located on unsupported points page (e.g. subreddit)
- When a user doesn't have a Metamask extension
- When a user is not logged in with the Metamask extension
- When user’s Metamask is connected to the wrong network (e.g. Ropsten, instead of Mainnet)

#### Mockups

_Main & Transfer Views_

![](https://i.imgur.com/LNhzIg9.png)

_History View_

![](https://i.imgur.com/xCC29jF.png)

_Merch View_

![](https://i.imgur.com/0HBRbNe.png)

_Notification Views_

![](https://i.imgur.com/Zyp1ng8.png)

#### Platform Consideration

It's recommended to use Chrome and Brave browsers, however, other Chromium-based browsers may work.

## 3. Further Considerations

### 3.1 Third-party services and platforms considerations

To run any OMG Network application it's required to use the following services:
- Ethereum node: to sync with the rootchain. You can run your own node or use one of the infrastructure providers, such as [Infura](https://infura.io/).
- Web3 wallet: to sign transactions. It's recommended to use [MetaMask](https://metamask.io/) browser extension.

Additionally, you may consider using [MultiBaas](https://docs.omg.network/3rd-party/multibaas) to access an intuitive administrative panel that allows the following:
- Issuing, approving, and burning ERC20 tokens
- Managing deposits, transfers, and exits on the OMG Network
- Signing transactions with a hardware security module (HSM)

### 3.2 Cost analysis

#### What is the cost to run the solution per day/month?

#### What does it cost to roll out the product? 

### 3.3 Security considerations

#### Security Model: unpacking trustlessness vs decentralization

- Definition of trustless
- How plasma chain is not decentralized, but still trust minimized

#### What are the potential threats and liabilities?

#### How will they be mitigated?

#### Do the end-users have to be concerned with data availability or monitor the chain for byzantine events?

It's recommended to run a [Watcher service](https://docs.omg.network/watcher/run-watcher-vps) for all of our clients. However, considering the fact that it requires certain DevOps skills and resources, it's not a feasible task for each end-user of this particular application.

Thus, the end-users don't have to be concerned about data availability or chain monitoring in the following scenarios:
1. The infrastructure team of defined points system runs at least one instance of a Watcher to provide data availability for their end-users.
2. The infrastructure team is capable to run their own childhchain in case the OMG Network chain becomes byzantine.

#### How to rollback services in response to mass exit?

### 3.4 Support considerations

#### How OMG handle bugs and issues

#### How to file support tickets and issues

## 4. Demo vs Production considerations

### Production Requirements for Reddit

### Production Requirements for OMG

## 5. Resources

### 5.1 Security

- Plasma Network Security
- Contracts Audits
- HSM

### 5.3 Other resources

- Load Test Results
- Tests
- Errors/Logging/Alerts
- FAQ
- User Guide
- Moderator Guide
- Deployment Guide