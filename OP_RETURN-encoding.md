# Issuance OP_RETURN

The output of the form 
```
 OP_RETURN <data>
```

| Bytes required|Description                  |Comments|
| :----: |-------------------------------------|------------------|
| 2      | Protocol Identifier                 | `0x4343` (representing the string CC in ASCII)
| 1      | Version Number                      | Currently `0x01`
| 1      | Colored Coins [OP_CODEs](#op-codes) |  
| 20     | Torrent Hash (*optional*)           | SHA1
| 32     | SHA256 of metadata (*optional*)     | SHA256 of the metadata to verify torrent data 
| 1-7    | [Amount](#amount) of issued units   | Encoded with the [Precision Encoding Scheme](Encoding Scheme)
| 2-10   | [Transfer](#transfer)               | Describing assets flow from inputs to outputs in the transaction
| 1      | [Issuance Flag](#issuance-flag)     | In fact only 4 bits are used

## Amount
A signed integer ranging from `1..10,000,000,000,000,000 (10^16)` encoded with our [Precision Encoding Scheme](#Encoding Scheme).

## Transfer


## Issuance Flag
Only 4 bites are actually used at the moment.
The first 3 bits describe the divisibility of the asset
The last bit designates whether the asset is [locked](Benefits#locked-assets) or [unlocked](Benefits#unlocked-assets)