# Rules
This part of the metadata is one of novel features of the new colored coins protocol which opens up the possibility of creating [smart contracts](http://www.fastcolabs.com/3035723/app-economy/smart-contracts-could-be-cryptocurrencys-killer-app) with colored coins.

The current implementation of the colored coins protocol supports 4 kinds of rules:
* [Fees](#fees)
* [Expiration](#expiration)
* [Minters](#minters)
* [Holders](#holders)

Each one of the above 4 rule types accepts a JSON object (or objects) with two keys
* params: Specifying relevant parameters to be discussed below
* Inheritance: Specifying how this rule is inherited upon transferring the asset