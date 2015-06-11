# Data storage on the blockchain

There are several ways to store data on top of the Bitcoin blockchain.
#### Value
Encode data in the number of satoshis being sent to an address.

#### Fake Addresses
Encode data in the Address itself. Because the Address encodes data of your choice it cannot have been the result of a derivation from a private key (with extremely high probability) and thus any coins sent to such addresses are lost (or "burnt").

#### Vanity Addresses
Brute force through keys until you get an address that encodes your data, extremely resource intensive and impractical for anything bigger than a couple of bytes.

#### 1 of N Multisig Address
These are more complex Bitcoin addresses that require one key out of N to redeem. We can use only one key as a real key (like with a standard address) and encode 32 bytes of data in the remaining `N-1` keys.

#### OP_RETURN
OP_RETURN is a command in the Bitcoin scripting language that was specifically added to allow the inclusion of metadata on the blockchain. Currently 40 bytes of information can be added to a transaction using OP_RETURN. However, there is a live debate about the size of OP_RETURN outputs and it seems possible that the size will be increased to 80 bytes in the foreseeable future.

#### Input Sequence
This is an unused 32 bit integer .

#### Coinbase
Miners can include up to 100 bytes worth of data in a coinbase transaction.
 
## Comparison of Data Storage Methods
| Method                      | Pros                   | Cons                                          | 
| ----------------------------|------------------------|---------------------------------------------- |
| **Value**                   | Very Simple            | **Expensive**, temporary burden on the network|
| **Vanity** Address          | Simple | Resource intensive, **impractical** for more than a few bytes | 
| **Fake** Address            | Simple, 20 bytes          | Lost coins, permanent burden on the network| 
| 1 of N **Multisig** Address | `32x(N-1)` bytes    | More **complex**, temporary burden on the network|
| **OP_RETURN**               | 40 bytes, no burden on the network |                                   |
| **Sequence**                |                                    | Only 4 bytes                      |
| **Coinbase**                | Up to 100 bytes                    | Can only be used by **Miners**    |

# Colu's protocol metadata
Colu's protocol records asset metadata with OP_RETURN, and possibly with *1 of 2* or *1 of 3* multisig in case [more space is needed](encoding-scheme). 

An asset metadata is an optional JSON object that can be added to an asset transaction:

```
{
  data: {
    Asset_ID: String,
    Asset_name: String,
    Asset_Genesis: {block, tx},
    Issuer: String,
    Description: String,
    URLs: [{name,url,data_hash}],
    user_data: {}
	}
  rules: {
    fees: [{}],
    expiration: {},
    minters: [{}],
    holders: [{}]	
        }
}
```

The metadata consists of two parts:
### Data
This is static data including:
#### The Asset ID
**TODO** Add technical spec of Asset ID
#### Asset Name
A free string 
#### Asset Genesis
This field is required only upon re-issuance of an asset by a [minter](Metadata#minters), regardless of whether the asset is [locked or unlocked](Benefits#coherent-issuance-policy). 
The genesis field stores the block and transaction id of the issuance transaction.
#### Issuer
A free string describing the Asset's issuer
#### Description
A free string describing the Asset
#### URLs
An array of JSON objects, each containing a link to a torrent file that contain data about the asset.
The link includes on top of the [torrent file](Benefits#use-of-torrent-files) URL also the hash of the data, thus allowing to prove that the stored data is in fact immutable.

For example, a data field tied to an asset might be the legal contract describing the issuer's promise to redeem each unit for goods or services in the real world. Both issuers and holders of an asset can refer unambiguously to the original contract against which the asset was issued.

#### User data
A free data field to be used by the issuer

### Rules
This part of the metadata is one of novel features of Colu's metadata scheme which opens up the possibility of creating [smart contracts](http://www.fastcolabs.com/3035723/app-economy/smart-contracts-could-be-cryptocurrencys-killer-app) with colored coins.