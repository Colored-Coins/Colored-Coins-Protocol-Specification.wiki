The new colored coins protocol uses defines a mini scripting language that efficiently encodes the parsing of a valid colored transaction to extract the exact flow of assets from inputs to outputs.
Each Transfers command "program" is built out of 5 pieces of data (3 booleans and two integers):

## Commands

|Command            |Type   |Memory |Meaning|
|:-----------------:|-------|:---:|-------|
|[Skip](#skip)      |Boolean|1 bit  |0 => Stay on input after processing<br/>1 => skip to next input after processing|
|[Range](#range)    |Boolean|1 bit   |0 => **Output** size is 5 bits and understood literally<br/>1 => **Output** size is 13 bits and understood as specifying a range|
|[Percent](#percent)|Boolean|1 bit   |0 => **Amount** is understood literally<br/>1 => **Amount** is understood as percent (1 byte)
|[Output](#output)  |Integer|5 bits (Range=0)<hr/>13 bits (Range=1)| Specific Output index between 0..31<hr/>(**Range**=1) Range of outputs between index 0 and the specified index (maximum 8191)
|[Amount](#amount)|Integer|[1-7](Encoding Scheme) bytes (Percent=0)<hr/>1 Byte (Percent=1)| Number of units to be transferred <hr/> Percent of units to be transferred

Note that the total memory requirement for encoding the Skip+Range+Percent+Output of each transfer instruction is exactly 1 or 2 bytes (depending on whether Range is 0 or 1). Therefore, each transfer instruction requires between 2 to 9 bytes, depending on the transfer amount.

## Rules

The rules of the the Transfers program are as follows:
* Begin with the first asset of the first input in the transaction
* Range
 * **0** move the specified amount of the currently processed asset to the output in the index specified in *Output*. The maximal index is 31.
 * **1** move the specified amount of the currently processed asset to all outputs in the range of indices from 0 all the way to the index specified in *Output*. The maximal index is 8191.
* Process each asset type (a.k.a color) until it is exhausted

## Examples
* We have 3 assets of types `A, B, C`
* The first input in our transaction has **10** units of asset `A` and **12** units of asset `B`
* The second input has **100** units of asset `C`

The following chain of instructions
```
 0 0 0 0 3    0 0 0 1 7    0 0 1 1 50    1 0 0 2 3    0 1 0 49 2
```
means:
 
1. `0 0 0 0 3` Transfer 4 units of asset `A` from the first input to the first output (index 0). **Stay** on first input.
1. `0 0 0 1 7` Transfer the remaining 7 units of asset `A` from the first input to the second output (index 1). **Stay** on first input.
1. `0 0 1 1 50` Transfer 6 units of asset `B` to second output. 6 units because 6 is 50% of 12 and we are now processing asset `B` because the previous instructions exhausted asset `A` in the first input. **Stay** on first input.
1. `1 0 0 2 3` Transfer 3 units of asset `B` to the third output (index 2). **Skip** to second input.
1. `0 1 0 49 2` Transfer 2 units of asset `C` from the second input to all outputs, starting from the first output all the way to the 50th output (index 49).

