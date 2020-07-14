# Design

## High level introduction
This design is based on the feature set of current OMG network V1 and build upon that. A high level description of how we do reddit community point in here is that subreddit owner would trigger the minting of the subreddit point on the root chain (Layer 1) via distribution contract and then deposit that into OMG network (Layer 2). Reddit users could bring the Karma token (ERC20) to claim the subreddit point. The reddit/subreddit server would calculate the claiming rate according to the distribution rate of each round and provide the OMG network transaction (unsigned) to the user. Both user and the subreddit owner would sign the transaction afterward and submit it to OMG network.

## Actors
- Reddit: this should have an ethereum address that represents the Reddit itself. It is responsible in minting and distribute Karma tokens to the users in Plasma.
- Reddit users: this are the users on the reddit. Each of them should have an ethereum address. They will use the private key of the address to sign both root chain and Plasma transactions.
- Subreddit owner: this is a representative of the owner of the subreddit. It should be responsible on moving the distribution to next round on the root chain and mint the monthly subscription point.

## Servers/Services
- Reddit Server
- OMG network:
  - child chain
  - watcher/watcher-info

Reddit server is responsible for the followings:
1. Handle "claim" transaction in Plasma. It should generate the correct atomic swap transaction that acts as a "claim" transaction with the distribution rate of the Karma token provide by the user to claim.
1. Handle "subscribe" transaction in Plasma. It should generate the correct atomic swap transaction that acts as the "subscribe" transaction.
1. Act as "gas station" of the OMG network. Provide the fee input for the reddit users.

In this demo we are simplifying things so we treat all above responsibility into a single service. It could, however, be separated to different services if needed.

To read more on the OMG network services please check our documentation: https://docs.omg.network

## Contracts

In our design for the demo, we are going to have the following contracts:
- Distribution
- Subreddit Point
- Karma token
- Subscription Token

### Distribution contract
This is the contract that holds the main logic to decide how many subreddit points should be distributed on each round. This contract would mint the subreddit point according to the formula in this contract.

For each round, we would record the `baseSupply` and `availablePoints`. `baseSupply` is an integer that would decrease a certain percentage on each round. The `availablePoints` is the amount of points that can be distributed on a certain round. `availablePoints` would be `baseSupply` plus 50% of the burned points on the previous round.

### Subreddit Point
This is an ERC20 contract for the subreddit point. It should enable the `Distribution contract` to mint the point on each round.

### Karma Token
This is a representative of Karma. It is an ERC20 token that can be distributed by Reddit to users on OMG network. Users can use the received Karma to create "Claim" transaction to receive subreddit point.

### Subscription Token
Instead of having a expiration date on each subscription, we use a simpler design where there would be subscription token representing the subscription status of a certain time period. For instance, there can be a subscription token representing the subscription of January 2020. Proof of ownership of the token shows the subscription status.

This simplify the timing issue on Layer 1 and Layer 2. Also, this enable the possibility of using an ERC20 token to represent subscription and do it on our current OMG network.

## User Flow

![Reddit community point user flow](https://i.imgur.com/NTjmbnl.jpg)

#### Initiate next distribution round

This flow would be initiated by the subreddit owner. It should call the `Distribution` contract to start the next round. Inside the `Distribution` contract, it will auto call the `SubredditPoint` contract to mint the token according to the total available points of next round.

#### Distribute Karma to user

Reddit should from time to time (or on demand) mint Karma token (ERC20) on the root chain and deposit it to the OMG network. Reddit should send the karma to the reddit users according to their activities on reddit.

#### User Claiming subreddit point

With the Karma given by the reddit, user can ask for an atomic swap transaction as the claim of the subreddit point. The server generating the transaction would provide the transaction with the subreddit points according to the percentage of the amount Karma and the total Karma of the distribution round.

After the transaction is generated, both the user and reddit (server) would sign the transaction then submit it to the OMG network.

#### User subscribes to a periodical (eg. monthly) subscription

Subreddit owner would deploy and mint the subscription token contract every certain period. After that, the subscription token would be deposit to OMG network. For user to subscribe, the user can ask for an atomic swap transaction that swap the subreddit point to the subscription token.