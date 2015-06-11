| Bytes required|Description                  |Comments|
| :----: |------------------------------------|------------------|
| 2      | Protocol Identifier                | 0x4343 (representing the string CC in ASCII)
| 1      | Version Number                     | Currently 0x01
| 1      | Colored Coins [OP_CODE](#op-codes) | 
| 20     | Torrent Hash           |
| 32     | SHA256 of metadata     |
| 1-7    | Amount of issued units |
| 2-10   | Transfer |
| 1      | |
