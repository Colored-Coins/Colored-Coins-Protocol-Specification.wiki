In this section we describe how the new colored coins protocol encodes asset issuance and transfer.
# Generalities
The new colored coins protocol uses 3 sets of Bitcoin OP_CODES to manipulate assets on top of the Bitcoin blockchain.
* **OP_RETURN** outputs
* **1 out of 2 multisig** addresses *(optional)*
* **1 out of 3 multisig** addresses *(optional)*

## OP_RETURN
In general, the Bitcoin network accepts transactions with at most one OP_RETURN output of the form
```
 OP_RETURN <data>
```
where the data is currently limited to 40 bytes (but it is quiet possible that the in the near future 80 bytes will be allowed).

There are cases where we need **more than 40 bytes of data**. In those cases we use an extra multisig output to encode the remaining data.

## 1 out of N multisig
In general Bitcoin allows **m out of N** multisignature addresses with `m<N` such that `m` signatures are needed in order to redeem the script.
Multisignature addresses were not devised to be a way for encoding data on the blockchain, and have several [disadvantages](Data Storage) in that regard. 
Since we use this construct as a way trick to encode data In order for us not to put a permanent burden on the memory of nodes in the Bitcoin network we use multisig addresses of the form **1** out of N. This way we can encode our data in the available N


# Issuance OP_RETURN



| Bytes required|Description                  |Comments|
| :----: |-------------------------------------|------------------|
| 2      | Protocol Identifier                 | `0x4343` ASCII representation of the string CC ("Colored Coins")
| 1      | Version Number                      | Currently `0x01`
| 1      | Colored Coins [OP_CODEs](#op-codes) |  
| 20     | SHA1 Torrent Hash (*optional*)           | Only when metadata is included
| 32     | SHA256 of [metadata](Metadata) (*optional*)     | Allows for torrent metadata verification
| 1-7    | [Amount](#amount) of issued units   | Encoded with the [Precision Encoding Scheme](Encoding Scheme)
| 2-10   | [Transfer](#transfer)               | Describing assets flow from inputs to outputs in the transaction
| 1      | [Issuance Flag](#issuance-flag)     | In fact only 4 bits are used

## Amount
A signed integer ranging from `1..10,000,000,000,000,000 (10^16)` encoded with our [Precision Encoding Scheme](#Encoding Scheme).

## Transfer


## Issuance Flag
Only 4 bites are actually used at the moment.
* The first 3 bits describe the divisibility of the asset
* The last bit designates whether the asset is [locked](Benefits#locked-assets) or [unlocked](Benefits#unlocked-assets)