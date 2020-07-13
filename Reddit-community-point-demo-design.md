# Design

## High level introduction
This design is based on the feature set of current OMG network V1 and build upon that. A high level description of how we do reddit community point in here is that subreddit owner would mint the subreddit point on the root chain (Layer 1) and then deposit that into OMG network (Layer 2). Reddit users could bring the Karma token to claim the subreddit point. The reddit/subreddit server would calculate the claiming rate according to the distribution rate of each round and provide the OMG network transaction (unsigned) to the user. Both user and the subreddit owner would sign the transaction afterward and submit it to OMG network.

## Actors
- Reddit
- Reddit users
- Subreddit owner

## Servers/Services
- Reddit Server
- OMG network:
  - child chain
  - watcher/watcher-info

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