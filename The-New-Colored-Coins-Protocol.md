In this section we describe how the new colored coins protocol encodes asset issuance and transfer.
# Generalities
The new colored coins protocol uses 2 types of Bitcoin OP_CODES to manipulate assets on top of the Bitcoin blockchain.
* [OP_RETURN](#op_return) outputs
* [Multisignature](#multisignature-addresses-multisig) addresses *(optional)*

### OP_RETURN
In general, the Bitcoin network accepts transactions with *at most one* OP_RETURN output of the form
```
 OP_RETURN <data>
```
where the data is currently limited to 40 bytes (but it is quiet possible that in the near future 80 bytes will be allowed).

There are cases where we need **more than 40 bytes of data**. In those cases we use an extra multisig output to encode the remaining data.

### Multisignature Addresses (multisig)
In general Bitcoin allows **m out of N** multisignature addresses with `m<N` such that `m` signatures are needed in order to redeem the script.

Multisignature addresses are not meant to be used for encoding data on the blockchain and have several [disadvantages](Data Storage#1-of-n-multisig-address) in that regard. 
Since we do not want to put a permanent burden on the memory of nodes in the Bitcoin network we use multisig addresses of the form **1** out of N. This way we can quickly spend that single UTXO (so that miners can remove it from the list of UTXOs) and use the remaining `N-1` public key slots (32 bytes each) to encode data. 

# Issuance Transaction Encoding

| Bytes required|Description   xxxxxxxxxxxxxxxxxxxx                |Comments|Stored in|
| :----: |-------------------------------------|--------|-------|
| 2      | Protocol Identifier                 | `0x4343` ASCII representation of the string CC ("Colored Coins")| OP_RETURN |
| 1      | Version Number                      | Currently `0x01`| OP_RETURN |
| 1      | Colored Coins **Issuance** [OP_CODEs](Colored Coins OP_CODEs)| | OP_RETURN |
| 20     | SHA1 Torrent Hash (*optional*)           | Only when metadata is included| OP_RETURN<br/> or Torrent |
| 32     | SHA256 of [metadata](Metadata) (*optional*)| Only when metadata is included<br/>Allows for torrent metadata verification| Torrent|
| 1-7    | [Amount](#amount) of **issued units**   | Encoded with the [Precision Encoding Scheme](Encoding Scheme)|OP_RETURN|
| 2-10   | [Transfers](Transfers Encoding Scheme)| Describing assets flow from inputs to outputs in the transaction|OP_RETURN|
| 1      | [Issuance Flag](#issuance-flag)     | In fact only 4 bits are used| OP_RETURN|

# Transfer Transaction Encoding

| Bytes required|Description                   |Comments|Stored in|
| :----: |-------------------------------------|--------|:-------:|
| 2      | Protocol Identifier                 | `0x4343` ASCII representation of the string CC ("Colored Coins")|OP_RETURN|
| 1      | Version Number                      | Currently `0x01`|OP_RETURN|
| 1      | Colored Coins **Transfer** [OP_CODEs](Colored Coins OP_CODEs) |OP_RETURN|
| 20     | SHA1 Torrent Hash (*optional*)      | Only when metadata is included |OP_RETURN<br/>or Torrent|
| 32     | SHA256 of [metadata](Metadata) (*optional*)| Only when metadata is included<br/>Allows for torrent metadata verification|Torrent|
| 2-9   | [Transfers](Transfers Encoding Scheme) | Describing assets flow from inputs to outputs in the transaction|OP_RETURN|

## Amount

The number of issued units. A signed integer ranging from `1..10,000,000,000,000,000 (10^16)` encoded with our [Precision Encoding Scheme](#Encoding Scheme).

`Relevant only in the case of an issuance transaction`

## Issuance Flag

This flag specifies some extra information about a newly issued asset (Only 4 bits are actually used at the moment)
* The first 3 bits describe the divisibility of the asset
* The last bit designates whether the asset is [locked](Benefits#locked-assets) or [unlocked](Benefits#unlocked-assets)

`Relevant only in the case of an issuance transaction`

## OP_CODE
The [Issuance](#issuance_op_return) or [Transfer](#transfer_op_return) [OP_CODE](Colored Coins OP_CODEs)