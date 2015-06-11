| Bytes required|Description                  |Comments|
| :----: |-------------------------------------|------------------|
| 2      | Protocol Identifier                 | `0x4343` (representing the string CC in ASCII)
| 1      | Version Number                      | Currently `0x01`
| 1      | Colored Coins [OP_CODEs](#op-codes) |  
| 20     | Torrent Hash (*optional*)           | SHA1
| 32     | SHA256 of metadata (*optional*)     | SHA256 of the metadata to verify torrent data 
| 1-7    | Amount of issued units              | Encoded with our [Precision Encoding Scheme](#encoding-scheme)
| 2-10   | [Transfer](#transfer)               |
| 1      | [Issuance Flag](#issuance-flag)     | 
