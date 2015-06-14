# Issuance OP_RETURN

In this section we describe how the new colored coins protocol uses the OP_RETURN Bitcoin OP_CODE to encode asset issuance and transfer.
In general, the Bitcoin network accepts transactions with at most one OP_RETURN output of the form
```
 OP_RETURN <data>
```
where the data is currently limited to 40 bytes (but it is quiet possible that the in the near future 80 bytes will be allowed).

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