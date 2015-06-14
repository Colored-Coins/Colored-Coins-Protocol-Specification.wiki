# Colored Coins Encoding Scheme

## Introduction
The new colored coins implementation uses a precision encoding scheme for encoding the integral amount of an asset's units during issuance and transfer.
This scheme supports numbers with up to **16 significant digits** and favors **round** and **small** numbers, since it is anticipated that in most use cases an asset will be issued (or reissued) in either small or round number amounts.


## Technical Details

Specifically, the amount of bytes required to store an integer depends on the Mantis and the Exponent, i.e. a number without trailing zeros (Mantis) and exponent required to express this number in "scientific form"
```
Number = Mantis X 10^(Exponent)
```
For example 
* The number `300 million` ==>  `3x10^8` 
* The number `333 million` ==>  `333x10^6` 
* The number `300 million and one` ==> `333000001` (no exponent). 

In this scheme 
* Any integer in the range `0-10,000,000,000,000,000 (10^16)` can be represented with full precision. 
* The least amount of memory (1 byte) is used when storing small numbers (0..31) 
* Next in line (requiring 2 bytes) are round numbers, namely numbers that require no more than 2 non zero digits to express with full precision (e.g. `10^16` or 33 trillion or 99 but not 666).
In the following table we list the amount of bytes used to store a number based on the number of significant digits required to express it in full precision.

The number is represented using a Mantis and an Exponent
```
Number=2^(Mantis bits) X 10^(2^(Exponent bits))
```

| Bytes  | Max Precision Digits |Mantis Bits|Exponent Bits| 
| :----: |:--------------------:|:---------:|:-----------:|
| 1      | 1-31 (actual numbers)| 5         | 0           | 
| 2      | 2                    | 9         | 4           |
| 3      | 5                    | 17        | 4           |
| 4      | 7                    | 25        | 4           |
| 5      | 10                   | 34        | 3           |
| 6      | 12                   | 42        | 3           | 
| 7      | 16                   | 54        | 0           |

The derivation of the data in this table is straightforward (you can use [these few lines of ruby code](https://gist.github.com/assafshomer/88053ae92db4446f23a1) to reproduce it)

Given