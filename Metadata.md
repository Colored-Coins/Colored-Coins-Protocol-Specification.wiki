# Metadata and Torrents

The new colored coins protocol supports adding (potentially arbitrary amounts of) metadata to any colored transaction ([issuance](Coloring Scheme#issuance-transaction-encoding) or [transfer](Coloring Scheme#transfer-transaction-encoding)). The metadata is in plain JSON format and it's inclusion is **optional**. 

When metadata is included it is not stored directly on the blockchain but rather using the [BitTorrent Protocol](https://en.wikipedia.org/wiki/BitTorrent) which gives a decentralized way to share and store data. We use the new [DHT](http://www.bittorrent.org/beps/bep_0005.html) **trackerless** torrents that remove the need for a centralized host for torrent file trackers, further supporting decentralization of our protocol.

The BitTorrent protocol uses a SHA1 hash to reference the file that stores the actual data. This 20 byte SHA1 **info_hash** is recorded on the blockchain.

## BitTorrent, SHA1 and Security
Because SHA1 hashes are no longer considered cryptographically secure this opens up the (somewhat theoretical) possibility that a preimage attack on the torrent info_hash can cause us to load the wrong data from torrents. We provide a simple counter measure to deal with this possibility. The protocol supports recording an additional SHA-256 hash of the metadata on the blockchain. This way we can verify the torrent data integrity before using it. Including the SHA-256 hash of the metadata is optional and metadata recorded on the blockchain without the additional SHA2 for verification can be considered to be of lower security.

## Torrent Blockchain Record
The torrent 20 byte SHA1 info_hash referencing the metadata in a colored transaction is currently recorded on the blockchain using a single [OP_RETURN](Coloring Scheme#op_return) output (if 40 bytes are enough) or potentially with one additional [(1|**3**) multisignature address](Coloring Scheme#multisignature-addresses-multisig) when also the SHA-256 metadata hash is included. 

When a SHA-256 hash of the metadata is included for additional security, it is currently (as long as OP_RETURN is limited to 40 bytes) recorded on the blockchain using a [(1|2) or (1|3) multisig address](Coloring-Scheme#multisignature-addresses-multisig), depending on [circumstance](Coloring%20Scheme#data-recording-logic). 

### Torrents and 80 bytes OP_RETURN
In the future, when the Bitcoin network starts accepting **80** bytes OP_RETURN, we may include **both** the SHA1 torrent info_hash and the SHA-256 metadata hash after the OP_RETURN. In that case it may be beneficial to further compress the SHA-256 using an additional RIPEMD-160 so that also the SHA2 blockchain record size is limited to 20 bytes.

# Metadata Structure
Metadata support is one of the new novelties introduced by the new colored coins protocol.
There are two basic parts: [Static Data](Static Data) and [Rules](Rules), each discussed in detail in the linked sections.
Generally, the data section consists of various static data fields while the rules section encodes an extra layer of logic supported by our [rule engine](Rules) that unlocks smart contracts functionality to colored coins.

## Syntax

[Static Data](Static Data) goes under the **metadata** key, [Rules](Rules) go under the **Rules** key.

<pre>
{
  <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data" target="_blank">metadata</a>: {...Static data goes here...},
  <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Rules" target="_blank">rules</a>: {...Rule definitions go here...}
}
</pre>

The general metadata syntax is the following:

<pre>
{
  <b>metadata</b>: {
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data#assetid" target="_blank">assetId</a>: String,
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data#assetname" target="_blank">assetName</a>: String,
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data#assetname" target="_blank">assetGenesis</a>: String,
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data#issuer" target="_blank">issuer</a>: String,
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data#description" target="_blank">description</a>: String,
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data#urls" target="_blank">urls</a>: [
       {name: String, url: String, mimeType: String, dataHash: String },
       {name: String, url: String, mimeType: String, dataHash: String },
       ...
    ], 
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data#userdata" target="_blank">userData</a> : {
      <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data#meta" target="_blank">meta</a>: [
        {key: String, value: String, type: String},
        {key: String, value: String, type: String},
        ...
      ],
      user_key: user_value,
      user_key: user_value,
      ...
     },
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data#metadata-encryption" target="_blank">encryptions</a>: [
        {key: "user_key", pubKey: 'RSA Public Key',format:'pem|der',type:'pkcs1|pkcs8' },
        ...
    ],
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Static%20Data#issuer-verification" target="_blank">verifications</a>: {
      <b>social</b>:{
        <b>twitter</b>:{
           <b>assetID</b>: 'the asset's id',
           <b>pid</b>: 'twitter tweet id'
        },
        <b>facebook</b>:{
           <b>assetID</b>: 'the asset's id',
           <b>uid</b>: 'facebook profile/user id',
           <b>pid</b>: 'facebook post id'
        },
        <b>github</b>:{
           <b>assetID</b>: 'the asset's id',
           <b>pid</b>: 'github gist id'
        }
     },
     <b>domain</b>:{
        <b>url</b>:"https://.....",
        <b>path</b>:"assets.txt"
     },
     <b>signed</b>:{
        <b>message</b>: "We at ... verifying issuance of colored coins asset with asset ID [...].",
        <b>signed_message</b>: "-----BEGIN CMS-----...-----END CMS-----",
        <b>cert</b>: "-----BEGIN CERTIFICATE-----...-----END CERTIFICATE-----"
        }
      }
    },
  <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Rules" target="_blank">rules</a>: {
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Rules#fees" target="_blank">fees</a>: [{}],
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Rules#expiration" target="_blank">expiration</a>: {},
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Rules#minters" target="_blank">minters</a>: [{}],
    <a href="https://github.com/Colored-Coins/Colored-Coins-Protocol-Specification/wiki/Rules#holders" target="_blank">holders</a>: [{}]	
  }
}
</pre>
All the above keys are optional (except for `assetGenesis` in case of [re-issuance by minters](Rules#Minters)).

Currently, only the hyperlinked keys are recognized by the colored coins code.
However, even though the basic colored coins code will ignore other keys, any one can fork the colored coins [opensource code](https://github.com/colored-coins) and add supporting logic for more keys.

## Example
<pre>
metadata: {
    <b>assetId</b>:'LDJMbzwCBWhrrXpKS7TrCfoAWYgXQhwZg1G6R',
    <b>assetName</b>: "Time Machine",        
    <b>issuer</b>: "Dr. Emmet Brown", 
    <b>description</b>: "The flux capacitor will send us back to the future",
    <b>urls</b>: [
              {
          <b>name</b>: "imdb",
          <b>url</b>: "http://www.imdb.com/title/tt0088763/",
          <b>mimeType</b>: "text/html",
          <b>dataHash</b>: "249e3e3c77d07d8fe8984a47bbbab8c89aeb8b1dadf4e2ff47db42a3e5a1c126"
        }
              ],
    <b>encryptions</b>: [
                {
          <b>key</b>: "Undelrying Physics",
          <b>pubKey</b>: "-----BEGIN RSA PUBLIC KEY-----\nMIIBCgKCAQEA0hw6PRO9RpHRf/pdpEMfD01odzBTaheuA1JxunVTq+/X1hGSUrpRWMIM/tp8\n9DQod6K+6Bo/2CmoZxkWPOk45tbU9QE4Cb532n+MIkzsmbvmM+i49UXSqC8v44MGKTVLb7X2\nPogItSM3lqH4KpZR3cM/JDarfS1R77U/OMDZ/YECDPbcwKPdSLQHhWJ1c9cX5+0lCSDt1WXY\n4XX+hH64C+L/Ss4dMP2kpyHvbsBYpGdLu7AmcDmHtCOl2rXR1z4E0asYGiojw3PI56ATOndS\n30ABKKgQTAExjPQ24BtJYhfJ+zD5zHhztizPPfOwrID2HTfGwVTwfXinV4bpoFfwhwIDAQAB\n-----END RSA PUBLIC KEY-----\n",
          <b>format</b>: "pem",
          <b>type</b>: "pkcs1"
        }
    ],               
    <b>userData</b> :{
      <b>meta</b>: [
        {<b>key</b>: 'Weight', <b>value</b>: 50000,      <b>type</b>: 'Number'},
        {<b>key</b>: 'Model',  <b>value</b>: "Delorean", <b>type</b>: 'String'},       
             ],
      <b>technology</b>: 'flux capacitor 666',
      <b>"Undelrying Physics"</b>: 'This magnetic flux calculator calculates the magnetic flux of an object based on the magnitude of the magnetic field which the object emanates and the area of the object, according to the formula, Φ=BA, if the magnetic field is at a 90° angle (perpendicular) to the area of the object. If the magnetic field is not perpendicular to the object, then use the calculator below, which computes the magnetic flux at non-perpendicular angles. The magnetic flux is directly proportional to the magnitude of the magnetic field emanating from the object and the area of the object. The greater the magnetic field, the greater the magnetic flux. Conversely, the smaller the magnetic field, the smaller the flux. The area of the object has the same direct relationship. The greater the area of an object, the greater the flux. Conversely, the smaller the area, the smaller the magnetic flux.'
    } 
  }
</pre>
