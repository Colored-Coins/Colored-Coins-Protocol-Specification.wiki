In this section we describe how the new colored coins protocol encodes asset issuance and transfer, loosely referred to as "coloring" bitcoins.

# &#10075;Coloring&#10076; Bitcoin Transactions
The new colored coins protocol uses two types of Bitcoin OP_CODES to store asset manipulation instructions  on top of the Bitcoin blockchain.
* [OP_RETURN](#op_return) outputs
* [Multisignature](#multisignature-addresses-multisig) addresses *(optional)*

### OP_RETURN
Soon after the advent of Bitcoin, users started to look for [ways to embed data on the Bitcoin Blockchain](Data Storage Methods), some of which were less than ideal from the Bitcoin network's perspective. To accommodate that need, support for a new OP_CODE was added. This OP_CODE called [OP_RETURN](http://bitzuma.com/posts/op-return-and-the-future-of-bitcoin/) was especially designed for storing **small** amounts of arbitrary data on the Bitcoin blockchain.

At the moment of writing, the Bitcoin network accepts transactions with *at most one* OP_RETURN output of the form
```
 OP_RETURN <up to 40 bytes of arbitrary data>
```
where the data is currently limited to 40 bytes (but it is quiet possible that in the near future 80 bytes will be allowed).

All asset manipulation data is [stored](#asset-manipulating-transactions) after the OP_RETURN command. However, since the protocol supports adding arbitrary amounts of [metadata](Metadata) stored in [Torrent files](Benefits#use-of-torrent-files) we may need extra room to store the SHA1 torrent info_hash and (optionally) the SHA-256 of the metadata itself to allow verification of the torrent data.
In those cases we encode the remaining data in an extra multisig output.

### Multisignature Addresses (multisig)
In general Bitcoin allows [**m out of N** multisignature addresses](http://bitcoin.stackexchange.com/questions/3718/what-are-multi-signature-transactions) with `m<N` such that `m` signatures are needed in order to redeem the script.

Multisignature addresses are not meant to be used for encoding data on the blockchain and have several [disadvantages](Data Storage Methods#1-of-n-multisig-address) in that regard. 
Since we do not want to put a permanent burden on the memory of nodes in the Bitcoin network we use multisig addresses of the form **1** out of N. This way we can quickly spend that single UTXO (so that miners can remove it from the list of UTXOs) and use the remaining `N-1` public key slots (32 bytes each) to encode data. 
In what follows we use the following shorthand notation to denote 1 out of N multisig addresses: 
```
(m|N) = m out of N mulitisig address
```

# [Metadata](Metadata) and Torrent Files

The new colored coins protocol supports adding (arbitrary amounts of) metadata to any colored transaction ([issuance](#issuance-transaction-encoding) or [transfer](#transfer-transaction-encoding)). This metadata is not stored directly on the blockchain but rather in torrent files which give a decentralized way to share and store data. We use the new [DHT](http://www.bittorrent.org/beps/bep_0005.html) **trackerless** torrents that remove the need for a centralized host for torrent file trackers, further supporting decentralization of our protocol.

In order to account for the (somewhat theoretical) contingency that somehow the torrent data has changed, we added the possibility of recording on the blockchain also a SHA-256 hash of the metadata itself which can be checked against the data loaded from the torrent file thus verifying the metadata integrity.

The torrent 20 byte SHA1 info_hash referencing the metadata in a colored transaction is recorded on the blockchain using a single [OP_RETURN](#op_return) output (if 40 bytes are enough) or potentially with one additional [(1|**3**) multisignature address](#multisignature-addresses-multisig) when also the SHA-256 metadata hash is included. 

Note that the inclusion of metadata is optional.

### Data Recording logic
In particular, we start by trying to fit everything into the 40 bytes available after the OP_RETURN command (in the future, hopefully, 80 bytes).
* **Without metadata** there is always have enough room to fit all asset manipulation instructions after the OP_RETURN.
* **With metadata** we always have the SHA1 torrent info_hash that needs to be recorded on the blockchain.
 * If SHA-256 of the metadata is not required for verification, the SHA1 torrent info_hash is always encoded inside the OP_RETURN.
 * If a SHA-256 of the metadata is required, there cannot be enough room for it **and** the SHA1 torrent info_hash inside the 40 bytes OP_RETURN and therefore the SHA-256 hash must go into a multisig address.
  * If we have enough room left within the available 40 bytes in the OP_RETURN of the SHA1 torrent info_hash then we use a (1\|**2**) multisig address for storing the SHA-256 of the metadata.
  * Otherwise, we **cannot** fit the SHA1 torrent info_hash into the OP_RETURN then both the SHA-256 of the metadata and the SHA1 torrent info_hash are encoded in a (1\|**3**) multisig address.


# Asset Manipulating Transactions
The new colored coins protocol implementation uses two types of asset manipulation transactions:
### Issuance (and transfer) transactions
In an issuance transaction a new asset is created and many of the asset's attributes are being determined.
Optionally, we can also transfer assets during an issuance transaction (even assets created in that very transaction).
### Transfer only transactions
A transaction where only asset transfer occurs, no issuance.

## Issuance Transaction Encoding

| Bytes|Description              |Comments|Stored in|
| :----: |-------------------------------------|--------|-------|
| 2      | Protocol Identifier                 | `0x4343` ASCII representation of the string CC ("Colored Coins")| OP_RETURN |
| 1      | Version Number                      | Currently `0x01`| OP_RETURN |
| 1      | **Issuance** [OP_CODEs](OP_CODEs)| | OP_RETURN |
| 20     | SHA1 Torrent Hash | (*optional*), only when metadata is included| OP_RETURN<br/> or (1\|**3**) Multisig |
| 32     | SHA256 of [metadata](Metadata) |(*optional*), only when metadata is included<br/>Allows for torrent metadata verification| (1\|**2**) or (1\|**3**) Multisig|
| 1-7    | [Amount](#amount) of **issued units**   | Encoded with the [Precision Encoding Scheme](Encoding Scheme)|OP_RETURN|
|2-9 (per<br/>instruction)| [Transfer](Transfer Encoding) instruction| Encoding the flow of assets from inputs to outputs |OP_RETURN|
| 1      | [Issuance Flag](#issuance-flag)     | At the moment only 4 bits are used| OP_RETURN|

## Transfer Transaction Encoding

| Bytes |Description                   |Comments|Stored in|
| :----: |-------------------------------------|--------|:-------:|
| 2      | Protocol Identifier                 | `0x4343` ASCII representation of the string CC ("Colored Coins")| OP_RETURN |
| 1      | Version Number                      | Currently `0x01`| OP_RETURN |
| 1      | **Transfer** [OP_CODEs](OP_CODEs)| | OP_RETURN |
| 20     | SHA1 Torrent Hash | (*optional*), only when metadata is included| OP_RETURN<br/> or (1\|**3**) Multisig  |
| 32     | SHA256 of [metadata](Metadata) |(*optional*), only when metadata is included<br/>Allows for torrent metadata verification| (1\|**2**) or (1\|**3**) Multisig|
| 2-9 (per<br/>instruction)| [Transfer](Transfer Encoding) instruction| Encoding the flow of assets from inputs to outputs |OP_RETURN|

#### Amount

The number of issued units. A signed integer ranging from `1..10,000,000,000,000,000 (10^16)` encoded with our [Precision Encoding Scheme](#Encoding Scheme).

`Relevant only in the case of an issuance transaction`

#### Issuance Flag

This flag specifies some extra information about a newly issued asset. At the moment only 4 bits are used (the remaining four reserved for future uses)

* The first 3 bits describe the divisibility of the asset
* The last bit designates whether the asset is [locked](Benefits#locked-assets) or [unlocked](Benefits#unlocked-assets)

`Relevant only in the case of an issuance transaction`

#### OP_CODE
The [Issuance](#issuance_op_return) or [Transfer](#transfer_op_return) [OP_CODE](OP_CODEs)s to be executed during the processing of the transaction.

### Asset processing capacity per transaction
Note that the amount of assets that can be transferred in one transaction varies according to a number of parameters.
For example, if we have no metadata and all transfers use the minimum of 2 bytes, we may process up to 18  transfer instructions in a single *transfer* transaction and up to 17 (provided the issued amount can be encoded with 1 byte) in a single *issuance* transaction. 

In fact, the theoretical limit is much higher, due to our novel [encoding of transfer instructions](Transfer Encoding) which sends all unaccounted assets to the last output (similar to how miners fee work in Bitcoin). With this encoding, special cases can *in principle* be construed where 1 transfer transaction processes an unlimited amount of assets, determined only by the asset content of the inputs.