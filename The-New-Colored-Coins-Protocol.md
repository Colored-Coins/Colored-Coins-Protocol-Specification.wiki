In this section we describe how the new colored coins protocol encodes asset issuance and transfer.
# Generalities
The new colored coins protocol uses 2 types of Bitcoin OP_CODES to manipulate assets on top of the Bitcoin blockchain.
* [OP_RETURN](#op_return) outputs
* [Multisignature](#multisignature-addresses-multisig) addresses *(optional)*

### OP_RETURN
In general, the Bitcoin network accepts transactions with at most one OP_RETURN output of the form
```
 OP_RETURN <data>
```
where the data is currently limited to 40 bytes (but it is quiet possible that in the near future 80 bytes will be allowed).

There are cases where we need **more than 40 bytes of data**. In those cases we use an extra multisig output to encode the remaining data.

### Multisignature Addresses (multisig)
In general Bitcoin allows **m out of N** multisignature addresses with `m<N` such that `m` signatures are needed in order to redeem the script.

Multisignature addresses are not meant to be used for encoding data on the blockchain and have several [disadvantages](Data Storage#1-of-n-multisig-address) in that regard. 
Since we do not want to put a permanent burden on the memory of nodes in the Bitcoin network we use multisig addresses of the form **1** out of N. This way we can quickly spend that single UTXO (so that miners can remove it from the list of UTXOs) and use the remaining `N-1` public key slots (32 bytes each) to encode data. 

# Issuance OP_RETURN

| Bytes required|Description                  |Comments|
| :----: |-------------------------------------|------------------|
| 2      | Protocol Identifier                 | `0x4343` ASCII representation of the string CC ("Colored Coins")
| 1      | Version Number                      | Currently `0x01`
| 1      | Colored Coins [OP_CODEs](#op-codes) |  
| 20     | SHA1 Torrent Hash (*optional*)           | Only when metadata is included
| 32     | SHA256 of [metadata](Metadata) (*optional*)| Allows for torrent metadata verification
| 1-7    | [Amount](#amount) of issued units   | Encoded with the [Precision Encoding Scheme](Encoding Scheme)
| 2-10   | [Transfer](#transfer)               | Describing assets flow from inputs to outputs in the transaction
| 1      | [Issuance Flag](#issuance-flag)     | In fact only 4 bits are used

## Amount
A signed integer ranging from `1..10,000,000,000,000,000 (10^16)` encoded with our [Precision Encoding Scheme](#Encoding Scheme).

## OP_CODES
1 byte is used for designation a colored coins OP_CODE. This set of OP_CODES are only recognized by colored coins software and should not be confused with [Bitcoin OP_CODES](https://en.bitcoin.it/wiki/Script) (such as OP_RETURN).
Half of that byte is reserved for Colored Coins OP_CODES, the other half left open for custom OP_CODES that may be added by users (e.g. in forks of colored coins opensource software).
In particular
* The first 128 bits `0x00-0x7F` are Colored Coins OP_CODES
 * 0x01-0x0F represent **Issuance** OP_CODES
 * 0x10-0x1F represent **Transfer** OP_CODES
* The last 128 bits `0x80-0xFF` are custom OP_CODES

The table below lists the (currently available) Colored Coins OP_CODES 
* The **I**/**T** column refers to whether this is an **Issuance** or a **Transfer** OP_CODE)
* The **D** column designates whether any metadata was stored at all 
* The **M** column designates whether a multisignature address was used in addition to OP_RETURN

| Hex   |Meaning|I/T|D|M|Comment|
| :---: |-------|---|---------|---------|-------|
| `0x00`            | Undefined
| `0x01`            | All metadata in OP_RETURN| I | &#10004; | &#10005; |
| `0x02`            | SHA256 of metadata in 1 of **2** multisig| I| &#10004; | &#10004; |
| `0x03`            | Both SHA1 Torrent Hash + SHA256 of metadata in 1 of **3** multisig |I|&#10004; |&#10004;|
| `0x04`            | SHA1 Torrent Hash in OP_RETURN<br/>No SHA256 of metadata|I|&#10004;|&#10004;|Low Security
| `0x05`            | No Metadata, cannot add [rules](Metadata#rules)| I|&#10005;|&#10005;|Locked
| `0x06`            | No Metadata, can add [rules](Metadata#rules)| I|&#10005;|&#10005;|Unlocked
| `0x10`            | All metadata in OP_RETURN|T| &#10004; | &#10005; |
| `0x11`            | SHA256 of metadata in 1 of **2** multisig|T| &#10004; | &#10004; |
| `0x12`            | Both SHA1 Torrent Hash + SHA256 of metadata in 1 of **3** multisig |T|&#10004; |&#10004;|
| `0x13`            | SHA1 Torrent Hash in OP_RETURN<br/>No SHA256 of metadata|T|&#10004;|&#10004;|Low Security
| `0x14`            | SHA1 Torrent Hash in OP_RETURN<br/>No SHA256 of metadata<br/>No rules in metadata|T|&#10004;|&#10004;|Low Security, Ignore rules if exist
| `0x15`            | No Metadata|T|&#10005;|&#10005;|




## Transfer


## Issuance Flag
Only 4 bites are actually used at the moment.
* The first 3 bits describe the divisibility of the asset
* The last bit designates whether the asset is [locked](Benefits#locked-assets) or [unlocked](Benefits#unlocked-assets)