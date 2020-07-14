# Reddit Point on ALD

**STILL HEAVILY WIP**

This document provides potential design to have a more trust-less reddit point system leveraging the ALD (abstract layer design) of the plasma framework on OMG network.

## States Analysis
### Layer 1 generated state data to be in Layer 2

By analyzing the reddit contract and its description, we would need some of the following states to be able to be described in our layer 2 system:
- Total available point per distribution round
- Total Karma per distribution round
- Root chain timestamp for a child chain block number: we need relative time for subsciption

To enable this, we would need new vault to support "deposit" those states as a output in the OMG network.

### Layer 2 fungible token state

To keep things simple, we are going to represent as many sate as fungible token as possible. The following would be represented as a fungible tokens:
- Karma
- Subreddit Point
- Subscription

For Karma and Subreddit Point it is quite simple and standard. However, the subscription should have an expiration date. So it will need another specific output data structure to hold the expiration timestamp.

## Actions

Most actions will be represented by atomic swap of fungible tokens with some addition rules using the new states from layer 1.

### Claim

We will have a new tx type for the claim tx. The claim tx need the following inputs:
1. karma points owned by the user
1. subreddit points owned ... QQ
