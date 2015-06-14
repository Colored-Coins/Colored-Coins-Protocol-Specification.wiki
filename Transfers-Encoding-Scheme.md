The new colored coins protocol uses the following encoding scheme assets transfer

This encoding defines a mini scripting language that efficiently encodes the process of parsing a valid colored transaction to extract the exact flow of assets from inputs to outputs.

Each Transfers "program" is built out of 5 pieces of data

|Command|Bits |Meaning|
|:-----:|:---:|-------|
|Skip   |1    |0 => Stay on input after processing<br/>1 => skip to next input after processing|
|range  |1    |0 => Output size is 5 bits and understood literally<br/>1 => Output size is 13 bits and understood as specifying a range|

