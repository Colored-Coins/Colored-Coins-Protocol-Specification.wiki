An asset metadata is an **optional** JSON object that can be added to an asset transaction.
All asset metadata are stored in [Torrent files](Benefits#use-of-torrent-files).

# Structure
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
All the above keys are optional.
Moreover, even though the basic colored coins code will ignore other keys, any one can fork the colored coins [opensource code](https://github.com/colored-coins) and add supporting logic for more keys.

The metadata consists of two parts: [Data](#data) and [Rules](#rules).

# Data
This part of the metadata includes optional static data fields. Currently the colored coins implementation recognizes the following keys:

## The Asset ID
Including the [Asset ID](Asset ID) is optional but can expedite processing.
## Asset Name
A free string 
## Asset Genesis
This field is required only upon re-issuance of an asset by a [minter](Metadata#minters), regardless of whether the asset is [locked or unlocked](Benefits#coherent-issuance-policy). 
The genesis field stores the block and transaction ids of the issuance transaction.
## Issuer
A free string describing the Asset's issuer
## Description
A free string describing the Asset
## URLs
An array of JSON objects, each containing a link to a torrent file that contain data about the asset.
The link includes 
* Name
* [Torrent file](Benefits#use-of-torrent-files) URL 
* SHA-256 hash of the metadata (verifying that the torrent data is correct).

For example, a data field tied to an asset might be the legal contract describing the issuer's promise to redeem each unit for goods or services in the real world. Both issuers and holders of an asset can refer unambiguously to the original contract against which the asset was issued.

## User data
A free data field to be used by the issuer

# Rules
This part of the metadata is one of novel features of the new colored coins protocol which opens up the possibility of creating [smart contracts](http://www.fastcolabs.com/3035723/app-economy/smart-contracts-could-be-cryptocurrencys-killer-app) with colored coins.

