## Advantages of Colu's Coloring scheme

### Use of Torrent files
some colored coins implementations store asset metadata on their servers and embed a link to that data on Bitcoin blockchain. Our implementation stores asset metadata in torrent files.
There are several important advantages to this approach:
* **Decentralization**: even if our servers go down, the data is not lost 
* The information is **provably immutable**: the torrent link is the hash of the metadata itself

### Locked assets
Asset ID's are attached to a specific UTXO, not an address. Thus, even if the issuers still holds the private key of the issuing address they cannot issue more assets.
  
### Metadata on every colored transaction
We can attach metadata to any colored transaction. Not only when the asset is issued.

***
*  Runs on top of the secure Bitcoin blockchain, does not require a fork in Bitcoin
*  Does not have it's own currency thus avoiding issues of centralization etc
*  Re-issuance, Asset lock by tying to UTXO at issuance
*  More than 3 assets in a transaction
*  Work in 0 confirmations
*  Torrents

* Possible to add metadata in a send transaction, not only at issuance, critical for use cases like movie tickets
* Smart contracts via Rule Engine
* Support for SPV wallets
* Cheaper in big transactions
