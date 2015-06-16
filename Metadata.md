# [Metadata](Metadata) and Torrent Files

The new colored coins protocol supports adding (arbitrary amounts of) metadata to any colored transaction ([issuance](Coloring Scheme#issuance-transaction-encoding) or [transfer](Coloring Scheme#transfer-transaction-encoding)). Including metadata is **optional**. 

When metadata is included it is not stored directly on the blockchain but rather in torrent files which give a decentralized way to share and store data. We use the new [DHT](http://www.bittorrent.org/beps/bep_0005.html) **trackerless** torrents that remove the need for a centralized host for torrent file trackers, further supporting decentralization of our protocol.

In order to account for the (somewhat theoretical) contingency that somehow the torrent data has changed, we added the possibility of recording on the blockchain also a SHA-256 hash of the metadata itself which can be checked against the data loaded from the torrent file thus verifying the metadata integrity.

The torrent 20 byte SHA1 info_hash referencing the metadata in a colored transaction is currently recorded on the blockchain using a single [OP_RETURN](Coloring Scheme#op_return) output (if 40 bytes are enough) or potentially with one additional [(1|**3**) multisignature address](Coloring Scheme#multisignature-addresses-multisig) when also the SHA-256 metadata hash is included. 
In case the Bitcoin network starts accepting **80** of data after the OP_RETURN command, we may also include both the SHA1 torrent info_hash and the SHA-256 metadata hash using a single OP_RETURN.




# Metadata Structure
The following JSON keys are recognized by the new colored coins protocol:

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
All the above keys are optional (except for `Asset_Genesis` in case of [re-issuance by minters](Rules#Minters)).

Moreover, even though the basic colored coins code will ignore other keys, any one can fork the colored coins [opensource code](https://github.com/colored-coins) and add supporting logic for more keys.

The metadata consists of two parts: [Data](Data) and [Rules](Rules).
