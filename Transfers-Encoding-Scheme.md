The new colored coins protocol uses defines a mini scripting language that efficiently encodes the parsing a valid colored transaction to extract the exact flow of assets from inputs to outputs.

Each Transfers "program" is built out of 5 pieces of data

|Command            |Type   |Memory |Meaning|
|:-----------------:|-------|:---:|-------|
|[Skip](#skip)      |Boolean|1 bit  |0 => Stay on input after processing<br/>1 => skip to next input after processing|
|[Range](#range)    |Boolean|1 bit   |0 => **Output** size is 5 bits and understood literally<br/>1 => **Output** size is 13 bits and understood as specifying a range|
|[Percent](#percent)|Boolean|1 bit   |0 => **Amount** is understood literally<br/>1 => **Amount** is understood as percent (1 byte)
|[Output](#output)  |Integer|(**Range**=0) 5 bits<hr/>(**Range**=1) 13 bits| Specific Output index between 0..31<hr/>(**Range**=1) Range of outputs between index 0 and the specified index (maximum 8191)
|[Amount](#amount)|Integer|[1-7](Encoding Scheme) bytes<hr/>1 Byte| Number of units that are being transferred <br/> Percent of units that are being transferred