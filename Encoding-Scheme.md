# Colu's Precision Encoding Scheme

Colu's protocol is using the following encoding scheme in order to encode the integral amount of an asset's units.
This scheme was devised with the intention of favoring round numbers, since it is anticipated that in most use cases an asset will be issued (or reissued) in round number amounts.

## Technical explanation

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