The new colored coins protocol uses defines a mini scripting language that efficiently encodes the parsing a valid colored transaction to extract the exact flow of assets from inputs to outputs.

Each Transfers "program" is built out of 5 pieces of data

|Command            |Type   |Memory |Meaning|
|:-----------------:|-------|:---:|-------|
|[Skip](#skip)      |Boolean|1 bit  |0 => Stay on input after processing<br/>1 => skip to next input after processing|
|[Range](#range)    |Boolean|1 bit   |0 => **Output** size is 5 bits and understood literally<br/>1 => **Output** size is 13 bits and understood as specifying a range|
|[Percent](#percent)|Boolean|1 bit   |0 => **Amount** is understood literally<br/>1 => **Amount** is understood as percent (1 byte)
|[Output](#output)  |Integer|5 bits<hr/>13 bits|(**Range**=0) Specifies an output index between 0..31<hr/>(**Range**=1) Apply the same action to all outputs up to the specified index (maximum 8191)
|[Amount](#amount)|Integer|[1-7](Encoding Scheme) bytes<hr/>1 Byte| Number of units that are being transferred <br/> Percent of units that are being transferred