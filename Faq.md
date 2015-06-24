In this section we provide answers to some frequently asked questions about the colored coins protocol.

# Colored Micropayment Channels?
A [Micropayment channel](https://bitcoin.org/en/developer-guide#micropayment-channel) is a mechanism that allows two parties to be engaged in a contract that gets updated every so often without continuously transmitting (relatively) costly transactions to the Bitcoin network. Micropayment channels are established using a deposit to a [2 of 2 multisignature](Coloring%20Scheme#multisignature-addresses-multisig) address (and making use of the the Bitcoin [NLockTime](https://en.bitcoin.it/wiki/NLockTime) parameter). Basically there are:
* A time delayed **refund** transaction: returning all the funds back to the client after a set time (say 1 day) if the service provider fails to respond.
* A continuous exchange of signed standard (i.e. non-delayed) transactions which send incrementally more to the service provider at the expense of the client. 

The primary use case is for transacting small amount of money for continuous services like video or music streaming or an internet connection.
 
Because colored coins run on top of the Bitcoin network, colored micropayment channels can be implemented in exactly the same way if the transactions (i.e. the delayed refund transaction and the continuously updated payment transactions) are colored transactions transferring units of an asset instead of bitcoins.

Note also that using our [rule engine](Rules) and particularly the [expiration](Rules#expiration) feature we can also implement micropayments without relying on the [standard technology](https://bitcoinj.github.io/working-with-micropayments) described above.