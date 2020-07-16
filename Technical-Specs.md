
## Community Points Engine

### Developed by:
Name: title
Name: title
Name: title
Name: title

_Created on_: date

_Last updated_: date

_Project tracker_: [Github project board](https://github.com/omgnetwork/community-points/projects/1)

## Table of Contents

...

## 1. Introduction

### 1.1 Overview

a. Problem

b. Value Proposition

c. Summary

OMG: Community Points Engine is a working proof of concept application that utilizes OMG Network as a trustless, high throughput settlement rail for community points transaction. The full demonstration consists of a working application and this document which contain details on how special mint, burn and subscription transactions can be implemented on the network. We demonstrate a full picture of how end users can have true ownership of community points and transact them in a manner that is fast, fee-less, trustless and usable. All with the security guarantee offered by Ethereum blockchain.

The demo application have 3 different components:
1. Points Wallet: a chrome plugin that simulates client application that demonstrates web2.0 usability
2. Points Server: a gas relayer server that absorbs transaction fees for users
3. HSM Wallet: a hardware security module signer that safely sign transactions for users.

### 1.2 Glossary / Terminology

OPE - OMG Points Engine.

Points system - a general term for a particular points, rewards, or tipping system.

OMG Network - a Layer 2 scaling solution for the Ethereum network.

Rootchain - the Ethereum network.

Childchain - the OMG Network.

Plasma - the name of a scaling solution of the OMG Network.

Smart contract - a self-executing contract that is running on a blockchain network, such as Ethereum.

Mint/minting - an event of issuing/creating new tokens on the Ethereum network.

Burn/burning - an event of eliminating existing tokens out of circulation on the Ethereum network.

Fee Relay - a method to allow for a third party wallet application to absorb transaction fee for an end user.

### 1.3 Product Requirements

#### Goals

The main goal of the product is to give enterprise projects and software companies a means to create scalable points and rewards systems on the Ethereum network, the second largest blockchain in the industry. Due to technical limitations, the current implementation of Ethereum cannot handle the required load of the modern applications, thus a corresponding scaling solution should be introduced.

The OMG Network fixes this problem with a free browser extension that users can interact with to send tokens to each other. The extension offers an intuitive wallet client that performs the core functionality of making transactions for a particular points system (e.g. [Community Points by Reddit](https://www.reddit.com/community-points)).

#### User Personas

1. Customers/community members (e.g. subreddit community) - participants of a given service, network, website, portal, app, or forum who want to receive rewards, prizes, or discounts to stay more engaged.
2. Moderator or admin (e.g. subreddit moderator) - a person(s) who creates rules, coordinates users' activity, helps to solve problems within a particular service.
3. Management team (e.g. Reddit Community Points team) - a group of people who manage technical and operational requirements for a given points system.

#### User Stories

1. As a user, I can send tokens to another user via OMG Network in my browser while staying on the website (e.g. Reddit).
2. As a user, I can see the balance of my tokens in the browser while staying on the website.
3. As a moderator, I can mint, distribute, and burn tokens.
4. As a management team, I can absorb transaction fees for users.
5. As a management team, I'm sure that my production service can run on the MG Network with an expected load.
6. As a management team, I can understand how much work is left to ship a product into production on the OMG Network.

### 1.4 Functional Requirements

#### Scaling

The proposed solution must simulate the following transaction types made over 5 days period:

- 100,000 point claims (minting & distributing points)

- 25,000 subscriptions

- 75,000 one-off points burning

- 100,000 transfers


#### Decentralization

The proposed solution minimizes dependency on a third-party service provider and Demonstrate ability to recover from single point of failure.

#### Usability

the proposed solution fulfills the following usability criteria:

- users can view their current balance and transaction history

- transactions can be settled in seconds

- transactions are free for end users

#### Interoperability

the proposed solution fulfills the following interoperability criteria:

- offers set of extensible APIs for third party to build services on top in a permission-less fashion

- APIs offer interoperability with 3rd party wallet providers such as Metamask

- APIs are fully documented

- offers a simple JavaScript client library

- the full solution is built together with third party application provider.

#### Security

the proposed solution fulfills the following security criteria:

- users maintain self-custody of private keys and maintain full ownership of funds

- users may recover their points in an event of a system failure

- invalid transactions within the system can be challenged

- 2 public and independent audits of smart contracts are available for reference

- compatibility with public cloud Hardware Security Module via third party APIs.

### 1.5 Non-goals

### 1.6 Assumptions

## 2. Proposed Solution / Design 

### 2.1 Proposed solution description

### 2.2 Pros and cons of the proposed  solution

a. Pros

b. Cons

### 2.3 Business Logic

a. API changes

b. Flowcharts - ?

c. Error states

d. Failure scenarios

e. Limitations

### 2.4 Architecture

a. Swimlane diagrams

b. Smart contracts

c. Server

d. Client

### 2.5 Presentation Layer

a. User requirements

b. UX changes

c. UI changes

d. Wireframes with descriptions

e. Mobile concerns

f. Web concerns

g. Error handling

### 2.6 Test Plan

a. How do tests meet the requirements?

b. Unit tests - ?

c. Integration tests

### 2.7 Monitoring and Alerting Plan - ?

a. Logging plan and tools

b. Monitoring plan and tools

c. Metrics to be used to measure health

d. Alerting plan and tools

## 3. Further Considerations

### 3.1 Third-party services and platforms considerations

a. CurveGrid MultiBaas

b. Ethereum node

### 3.2 Cost analysis

a. What is the cost to run the solution per day/month?

b. What does it cost to roll out the product? 

### 3.3 Security considerations

a. What are the potential threats and liabilities?

b. How will they be mitigated?

c. How to rollback services under byzantine conditions?

### 3.4 Support considerations

a. How will the support team get across information to users about common issues they may face while interacting with the changes?

b. How will we ensure that the users are satisfied with the solution and can interact with it with minimal support?

c. Who is responsible for the maintenance of the solution?

### Demo vs Production considerations

## 4. Success Evaluation

### 4.1 Impact

a. Security impact

b. Performance impact

c. Cost impact

d. Impact on other components and services

### 4.2 Metrics

a. List of metrics to capture

b. Tools to capture and measure metrics

## 5. Resources

### 5.1 Security

- Plasma Network Security
- Contracts Audits
- HSM

### 5.3 Other resources

- Load Test Results
- FAQ
- User Guide
- Moderator Guide
- Deployment Guide