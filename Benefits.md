## Advantages of Colu's Coloring scheme

## Use of Torrent files
some colored coins implementations store asset metadata on their servers and embed a link to that data on the Bitcoin blockchain. Colu's implementation stores asset metadata in torrent files.
There are several important advantages to this approach:
* **Decentralization**: even if our servers go down, the data is not lost 
* The information is **provably immutable**: the torrent link is the hash of the metadata itself

![Using torrent files to keep metadata allows decentralization and provable immutability](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcST49YrJZnZvhg_k0yKnNPysd72j5cGbfEUZogKNSEUM2ZOzVyLrQ)

## Coherent issuance policy
Colu's protocol supports two types of Assets, locked and unlocked. 
### Locked Assets
Locked assets are an asset with a fixed amount set at the moment of issuance.

Some colored coins implementations tie an asset to an issuance address. This design choice enables anyone who holds the private key to the issuance address to issue more units of the asset. In Colu's protocol even the asset issuer cannot issue more units of his own locked asset because locked asset IDs are attached to a specific UTXO, not to an address. Thus, even if the issuers still hold the private key of the issuing address they cannot issue more assets.

An example of of a locked asset is an asset that represents ownership of a company. For example, a Venture Capital firm is interested in investing 2.5 million dollars in a startup, provided that it receives 25% control, even in face of future dilution of shares. The company can issue a locked asset with an amount of, say, 1 million units and send 25% to the VC firm upon receiving the investment. The VC can be completely confident that no dilution of it's shares is possible.

![Venture capital investment as an example for locked asset](http://tommytoy.typepad.com/.a/6a0133f3a4072c970b014e8c304a9a970d-400wi)

### Unlocked Assets
Issuers of unlocked assets can keep issuing more units of their asset.

For example, a coffee shop brand issues each month 1000 units of a free-cup-of-coffee asset, each redeemable in it's stores for a free cup of coffee. Each month, 1000 extra units are issued. 
 
![Free coffee coupon as an example of an unlocked asset](http://www.icravefreebies.com/wp-content/uploads/2014/02/racetrac-free-coffee.jpg)  

## Metadata on every colored transaction
We can attach metadata to any colored transaction. Not only when the asset is issued.

## Process zero confirmation transactions
why?

## Support light wallets
Colu's protocol supports SPV wallets
TODO: write more

## Support for smart contracts
Colu's protocol supports adding rules in the metadata that can be used for creating smart contracts on top of Bitcoin
TODO: expand 

## Number of assets in a transaction
Colu's protocol supports more than 3 assets in a transaction
This makes transactions cheaper

Why?

## Price
Colu's protocol is cheaper for big transactions

Why exactly..