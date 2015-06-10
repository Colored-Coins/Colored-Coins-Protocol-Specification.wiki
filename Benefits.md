## Advantages of Colu's Coloring scheme

### Use of Torrent files
some colored coins implementations store asset metadata on their servers and embed a link to that data on Bitcoin blockchain. Our implementation stores asset metadata in torrent files.
There are several important advantages to this approach:
* **Decentralization**: even if our servers go down, the data is not lost 
* The information is **provably immutable**: the torrent link is the hash of the metadata itself

### Locked/unlocked assets
Colu's protocol supports two types of Assets, locked and unlocked. 
Locked asset ID's are attached to a specific UTXO, not an address. Thus, even if the issuers still holds the private key of the issuing address they cannot issue more assets.
  
### Metadata on every colored transaction
We can attach metadata to any colored transaction. Not only when the asset is issued.

### Process zero confirmation transactions
why?

### Support light wallets
Colu's protocol supports SPV wallets

### Support for smart contracts
Colu's protocol supports adding rules in the metadata that can be used for creating smart contracts on top of Bitcoin

### 

***
*  Runs on top of the secure Bitcoin blockchain, does not require a fork in Bitcoin
*  Does not have it's own currency thus avoiding issues of centralization etc
*  More than 3 assets in a transaction

* Cheaper in big transactions
