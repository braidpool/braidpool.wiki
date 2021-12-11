
Miners TeraHashCoins (THCs) have to be swapped with a market makers
BTC. We show that atomic swaps impact the THC blockchain and not the
bitcoin blockchain.

This document ignore the exchange rate and presents a solution
using Atomic Swaps.

# Atomic Swap Background #

For context, atomic swaps [described
here](https://bitcointalk.org/index.php?topic=193281.msg2224949#msg2224949)
work as described below in the [Atomic Swap
Construction](#atomic-swap-construction) section.

In our case A will be the market maker and B will the miner and to
support multiple THC UTXOs B includes all the UTXOs they want to spend
in the input of v THCs in step 7.

# Scalability Concerns #

Miners will have many THC UTXOs that need to be swapped for a single
BTC UTXO. For example, if THC UTXO are generated at the rate of one
ever 10 seconds, each miner will have about 8640 THC UTXOs per day. To
swap two weeks worth of THC UTXOs we need to swap 120,960 THC UTXOs
with a single BTC UTXO.

Each input into a spending transaction require 36 bytes, for two weeks
worth of UTXOs we need 120,960 * 36 bytes or around 4.35MB.

The requirement of transaction over 4MB is on the THC blockchain and
not on the the bitcoin blockchain.

With 1000 miners we will need 4GB of swap transactions every two
weeks. Along with the space requirement for normal THC
blocks. However, this is not a show stopper as we can prune the
blockchain to keep one to two months of data. The prune is easy to
handle because we don't want to allow transactions of THCs more than
one or two difficulty adjustment periods anyway.

## Space Required On Bitcoin Blockchain ##

If we do scheduled swaps every two weeks then then bitcoin blockchain
has a predictable blockspace requirement from braidpool.

Each two weeks, for N miners there will be a atomic swap transaction,
that requires two transactions (Steps 6 and 13
[below](#atomic-swap-construction)). This leads to block space
requirement of N * (size(TX1) + size(TX3)).

Size TX1 has a lower bound of (input size + three times size of
pubkey + size of hashlock), i.e. lower bound of approximately 3 * 20
or 60 bytes. We leave out the hash lock as we can use PTLC to avoid
any block space requirement for the commitment based lock. This
approximately comes to 60kB per week per 1000 miners.

TODO(kp): Work out the precise transaction sizes using opcodes.

We should stagger these over a few days so that we don't have a block
space requirement in a single block.

# Comparing Single Use Seals Method #

Single use seals require two bitcoin transactions for each batch of
shares. Atomic swap also requires two bitcoin transactions.

The difference is the space required for each of these
transactions. The atomic swap requires three public keys on the
funding transactions and one signature when spending it. While seals
require a single public key and a single signature. So atomic swaps do
require more bitcoin blockchain space than the seals method.


### Atomic Swap Construction ###

1. A picks a random number x
2. A creates TX1: "Pay w BTC to <B's public key> if (x for H(x) known and signed by B) or (signed by A & B)"
3. A creates TX2: "Pay w BTC from TX1 to <A's public key>, locked 48 hours in the future, signed by A"
4. A sends TX2 to B
5. B signs TX2 and returns to A
6. A submits TX1 to the network
7. B creates TX3: "Pay v THCs to <A-public-key> if (x for H(x) known
   and signed by A) or (signed by A & B)"
8. B creates TX4: "Pay v THCs from TX3 to <B's public key>, locked 24 hours in the future, signed by B"
9. B sends TX4 to A
10. A signs TX4 and sends back to B
11. B submits TX3 to the network
12. A spends TX3 giving x
13. B spends TX1 using x
