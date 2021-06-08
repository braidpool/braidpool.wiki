## About ##

This file captures high level system components and their requirements
for an MVP of a decentralised mining pool for bitcoin. The
decentralised mining pool has the specific objectives of:

1. Reducing variance for miners.
2. Enable a product that can be used to build a futures market for
   hedging any variance still left.


## System Components ##

The minimal set of system components for an MVP are:

### P2P Network ###

A peer to peer network where:

1. Miners exchange compact blocks they are working to find solutions
   for.
2. Miners broadcast the shares they found.
3. Hubs observe the work done by miners.
4. Futures counter parties can receive 'transfers' of TH Coins from.


### DAG Subsystem ###

A DAG of shares built by nodes to use for computing rewards.

This DAG can also be used by miners to observe rates and difficulty at
which shares are produced by other miners.

TODO: Depending on the rewards rules we chose in the end, we will
require some constraints on the DAG.

###  Reward Rules ###

We want the rewards rules to be incentives compatible as described by
[Schrijvers et
al.](https://link.springer.com/chapter/10.1007/978-3-662-54970-4_28)

There are two ideas under discussion.

1. Bob's approach of using cohorts and determine difficulty along the
   edges in the DAG.
2. Kulpreet's simpler idea of using DAG traversal to distribute rewards
   using PPS described here
   https://github.com/kulpreet/braidpool-proposal/blob/main/proposal.pdf Bob
   was suggesting this might not be PPS, but PPLNS. So that is a
   caveat.

TODO: Kulpreet to understand and document Bob's reward rules.

TODO: Decide on the rewards rules system to use.

### Hubs for Rewards Payouts ###

Miners register with payment hubs who actively monitoring the shares
DAG.

Miners are to be paid using the payment channels scheme described by
Belcher. in his [bitcoin talk
post](https://bitcointalk.org/index.php?topic=2135429.0).

If a miner has registered with a hub before a bitcoin block is found,
the hub will include the miner in the rewards payouts. Otherwise the
miner's shares are not used in computing the reward.

Bob: We discussed other alternatives here, for example, LN channels or
swapping TH coin for bitcoin. But I am leaning on the side of trying
to avoid building a full blown blockchain.

TODO: Should we bring any other payment scheme into discussion here?

### Tera Hash Coin and a Futures Market ###

One of the goals of the decentralized mining pool is to allow miners
to have an option to sell their shares for a agreed upon price on an
agreed up on date if their profits from mining blocks is lower than
expected.

We want to provide the ability for miners to 'deliver' TH Coins to a
market maker.

Given DAG of shares described in this document, we now have publicly
available and verifiable shares. [TeraHashCoin] describes a possible
solution to deliver TH Coins, building on [Single Use
Seals](https://petertodd.org/2017/scalable-single-use-seal-asset-transfer)
ideas.
