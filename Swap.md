# Problem #

If Alice the miner, sends shares to the market maker, Bob, the market
maker might not send back the BTC at the agreed up on rate.

# Solution #

We need to do an Atomic Swap here, but with both users on Bitcoin.

1. Alice creates a preimage (S) and sends it to Bob.
2. Alice creates a smart contract that:
   1. Pays Bob if Bob reveals the preimage (S), or
   2. Pays Alice after a timeout (T).
3. Alice generates an address A_{swap}
3. Similarly, Bob creates a smart contract that:
   1. Pays Alice if Alice reveals the preimage (S), or
   2. pays Bob after timeout (T/2).

# Alice then spends from the Shares Seal transaction into the address created from #

== From TeraHashcoin.md === 

An atomic swap can be executed by two parties, Alice and Bob,
executing the following steps:

1. Alice generates a secret X and sends a hash of the secret to Bob.
1. Alice spends the required amount into Alice's contract
   transaction. Alice's contract transaction can be spent by Bob if it
   knows the X or by Alice after 48 hours.
1. Similarly, Bob spends a different required amount into Bob's
   contract transaction which can be spent by Alice if it knows X or
   by Bob after 24 hours.
1. Alice redeems coins from Bob's contract transaction by revealing X
   as part of the spending transaction.
1. Bob is now aware of X and redeem from Alice's contract transaction.


== Won't work as we can't spend Share Seal into a contract address ==

To provide atomic delivery of a Miner's shares, the Market Maker takes
on the role of Alice and the Miner takes on the role of Bob above. The
order of roles is important as the Miner doesn't want to spend the
Share Seal until it can see that the Market Maker has committed to
sending the BTC to the miner. If the miner bails out, then Market
Maker can get their BTC back, but if the market maker bails out, then
the miner's Share Seal is spent and therefore miner doesn't have
unspent shares anymore.

TODO: Embed image of how in the reversed roles miner's shares get
spent. There should be two cases in the image.

In this setup, the market maker first spends 

and spends the Share Seal UTXO to generate the
contract transaction. The market maker, Bob in the setup above, has to
still complete the atomic transaction to make sure that Alice can not
double spend the shares by entering into an atomic swap with another
market maker.

If the market doesn't complete the atomic swap, then the miner will
spend from the contract transaction such that it even if Share Seal is
spent the miner can still deliver the shares just like the buyer could
have spent them.

== End Won't Work ==
