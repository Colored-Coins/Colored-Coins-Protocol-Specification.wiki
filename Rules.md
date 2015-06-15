Rules
This part of the metadata is one of novel features of the new colored coins protocol which opens up the possibility of creating [smart contracts](http://www.fastcolabs.com/3035723/app-economy/smart-contracts-could-be-cryptocurrencys-killer-app) with colored coins.

The current implementation of the colored coins protocol supports 4 kinds of rules:
* [Fees](#fees)
* [Expiration](#expiration)
* [Minters](#minters)
* [Holders](#holders)

Each one of the above 4 rule types accepts a JSON object (or objects) with two keys
* **params**: Specifying relevant parameters to be discussed below
* **Inheritance**: Specifying how this rule is inherited upon transferring the asset. The inheritance flag can accept the numbers `1`, `2` or `3`. Basically, the inheritance rules are less strict (giving more freedom to the new recipient of the asset) as the number increases.

# Fees
This rules specifies a list of fees. Each fee is a JSON object specifying an [Amount](Number Encoding) and a Bitcoin address
```
 {Amount:x, Bitcoin_Address:y}
```
to which we must **pay the amount on every transfer of the asset**.

**TODO** are we talking about satoshis or about asset units? is the address a Bitcoin address

The Fees rule can accept an array of JSON objects each specifying the following parameters:
## params
* **amount**: The amount of units of the relevant asset that must be payed to the address
* **address**: The Bitcoin address to which the amount must be transfered

## Inheritance
In what follows we refer by "fee" to an {amount:x ,address:y} object that can be added to the Fees array 
* 0: The new recipient of the asset cannot add {fees
* 1: The new recipient of the asset can add more fees, but only of inheritance level 0
* 2: The new recipient of the asset can add more fees without restriction