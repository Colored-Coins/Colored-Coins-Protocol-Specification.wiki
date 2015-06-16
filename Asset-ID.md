The asset ID is an immutable identifier of an asset that is created at issuance and is derived from the issuance transaction.

There are two types of Asset IDs corresponding to the two types of assets supported by  the new colored coins protocol supports: [locked](Benefits#locked-assets) and [unlocked](Benefits#unlocked-assets).

## Unlocked Asset IDs
Unlocked asset IDs look similar to Bitcoin addresses, except instead of starting with the number **1** start with the capital letter **U**.

An unlocked Asset ID is derived from the **public key** of the **first input in the issuance transaction** similar to the way that a [Bitcoin address is derived from a public key](https://en.bitcoin.it/wiki/Technical_background_of_version_1_Bitcoin_addresses).
The difference is that instead of padding the network version `0x00` which gives the prefix 1 to standard Bitcoin addresses, we pad with `0x44` which ensures the asset ID has the prefix `U`.

In detail, the process is
```
pk = PUBLIC KEY of first UTXO in issuance transaction
extended_ripemd = `0x44`+RIPEMD-160(SHA-256(pk))
checksum = first 4 bytes of SHA-256(SHA-256(extended_ripemd))
Unlocked Asset ID = Base58check(extended_ripemd+checksum)
```
where `+` means concatenation.

An example of such an address is 
```
UN5VtibjhzPBet9HVi8bJLAnZUvGDyP7bN
```
## Locked Asset IDs
Locked asset IDs look similar to Bitcoin addresses, except instead of starting with the number **1** start with the capital letter **L**.

A Locked Asset ID is derived in a similar way, except we use the **transaction ID** and **index** of the **first input in the issuance transaction** instead of the public key.
Instead of padding with `0x44` we pad with `0x30` which ensures the asset ID has the prefix `L`.

In detail, the process is
```
txid = Transaction ID of first UTXO in the issuance transaction 
idx = Index of first UTXO in the issuance transaction 
extended_ripemd = `0x30`+RIPEMD-160(SHA-256(txid+'-'+idx))
checksum = first 4 bytes of SHA-256(SHA-256(extended_ripemd))
Locked Asset ID = Base58check(extended_ripemd+checksum)
```
where as before `+` means concatenation.

An example of such an address is 
```
LKKSCYdyWP7fJDMZ1KUDbpj3yPmQ22MQrv
```
## Comments

### Asset IDs and Bitcoin Confirmations
Note that both asset ID types make no reference to a Bitcoin block and hence are meaningful even at zero confirmations.
Thanks to that, and to our [coloring scheme](Coloring Scheme) we can perform [issuance and transfer](Coloring Scheme#issuance-transaction-encoding) of an asset in the same transaction.

### Unlocked
Since an unlocked asset ID points to a Bitcoin Address (via the underlying public key), all assets that originate from that Bitcoin address are considered the same. We can thus perform more than one issuance transactions (provided we own the corresponding private key) and issue more units of that asset, which is why it is unlocked.

### Locked
Since locked asset IDs reference a transaction id, any attempt to issue more of that asset will necessarily generate a new asset ID, so this specific asset can only be issued once, which is why it is locked.

### Lock status and the [Rules Engine](Rules Engine)
Since the new colored coins protocol supports an extra layers of rules it is possible to override the locked status by declaring [Minters](Asset Metadata#minters) in the [Metadata](Asset Metadata)