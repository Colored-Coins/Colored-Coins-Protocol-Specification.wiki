# Colored Coins Precision Encoding Scheme

The new colored coins implementation uses a precision encoding scheme in order to encode the integral amount of an asset's units during issuance and transfer.
This scheme was devised with the intention of favoring round and small numbers, since it is anticipated that in most use cases an asset will be issued (or reissued) in with either small or round number amounts.
More specifically, the amount of bytes required to store an integer depends on the Mantis and the Exponent, i.e. the non-zero number (Mantis) and exponent required to express this number in "scientific form"
```
Number = Mantis X 10^(Exponent)
```
For example 
* The number `300 million` ==>  `3x10^8` 
* The number `333 million` ==>  `333x10^6` 
* The number `300 million and one` ==> `333000001` (no exponent). 

With this scheme 
* The least amount of memory (1 byte) is used when storing small numbers (0..31) 
* Next in line (requiring 2 bytes) are round numbers, namely numbers that require no more than 2 non zero digits to express with full precision (e.g. 33 trillion or 99 but not 666).
Consult the [table](#technical-details) below to see how much memory is allocated according to the breakup into Mantis and Exponent 

## Technical details

In the following table we list the amount of bytes used in order to encode a number in the specified range.

The number is represented using a Mantis and an Exponent
```
Number=2^(Mantis bits) X 10^(2^(Exponent bits))
```

| Bytes  | Number                                 |Max Precision Digits|Mantis Bits|Exponent Bits| 
| :----: |----------------------------------------|:------------------:|:---------:|:-----------:|
| 1      | 1-31                                   | 1                  | 5         | 0           | 
| 2      | 32-99                                  | 2                  | 9         | 4           |
| 3      | 100-99,999                             | 5                  | 17        | 4           |
| 4      | 100,000-9,999,999                      | 7                  | 25        | 4           |
| 5      | 10,000,000-9,999,999,999               | 10                 | 34        | 3           |
| 6      | 10,000,000,000-999,999,999,999         | 12                 | 42        | 3           | 
| 7      | 1,000,000,000,000-9,999,999,999,999,999| 16                 | 54        | 0           |

**TODO**
Add derivation