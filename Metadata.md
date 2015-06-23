# Metadata and Torrents

The new colored coins protocol supports adding (arbitrary amounts of) metadata to any colored transaction ([issuance](Coloring Scheme#issuance-transaction-encoding) or [transfer](Coloring Scheme#transfer-transaction-encoding)). The metadata is in plain JSON format and it's inclusion is **optional**. 

When metadata is included it is not stored directly on the blockchain but rather using torrents which give a decentralized way to share and store data. We use the new [DHT](http://www.bittorrent.org/beps/bep_0005.html) **trackerless** torrents that remove the need for a centralized host for torrent file trackers, further supporting decentralization of our protocol.

In order to account for the (somewhat theoretical) contingency that somehow the torrent data has changed, we added the possibility of recording on the blockchain also a SHA-256 hash of the metadata itself which can be checked against the data loaded from the torrent file thus verifying the metadata integrity.

The torrent 20 byte SHA1 info_hash referencing the metadata in a colored transaction is currently recorded on the blockchain using a single [OP_RETURN](Coloring Scheme#op_return) output (if 40 bytes are enough) or potentially with one additional [(1|**3**) multisignature address](Coloring Scheme#multisignature-addresses-multisig) when also the SHA-256 metadata hash is included. 

In the future when the Bitcoin network starts accepting **80** bytes OP_RETURN, we may also include both the SHA1 torrent info_hash and the SHA-256 metadata hash with a single OP_RETURN.

# Metadata Structure
Metadata support is one of the new novelties introduced by the new colored coins protocol.
There are two basic parts: [Data](Data) and [Rules](Rules), each discussed in detail in the linked sections.
Generally, the data section consists of various static data fields while the rules section encodes an extra layer of logic supported by our [rule engine](Rules) that unlocks smart contracts functionality to colored coins.

## Syntax

Currently only the following keys are recognized by the colored coins software:

```js
{
  data: {
    Asset_ID: String,
    Asset_type: String,
    Asset_name: String,
    Asset_symbol: String, // a short name like $ is to USD
    Asset_icon: {format: 'base64/URL/svg', data: String }, // format represents how to display the data of the icon i.e. {format: 'URL', data: 'http://example.com/img.png'} will get the icon from the URL and {format: 'base64', data: 'base64LNFLKNLKSDnFLWnF....'} will display the data directly as an image
    Asset_image: {format: 'base64/URL/svg', data: String },
    Asset_Genesis: {block, tx},
    Issuer: String,
    Description: String,
    URLs: [{name,url,data_hash}],
    user_data: [{key: value}] // an array of key value pairs
  },
  rules: {
    fees: [{}],
    expiration: {},
    minters: [{}],
    holders: [{}]	
  }
}
```
All the above keys are optional (except for `Asset_Genesis` in case of [re-issuance by minters](Rules#Minters)).

Moreover, even though the basic colored coins code will ignore other keys, any one can fork the colored coins [opensource code](https://github.com/colored-coins) and add supporting logic for more keys.
