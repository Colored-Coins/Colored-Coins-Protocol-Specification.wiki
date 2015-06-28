# Data
This part of the metadata includes optional static data fields. Currently the colored coins implementation recognizes the following keys:

## Asset ID
Including the [Asset ID](Asset ID) is optional but can expedite processing.
## Asset Type
A general "category" of the asset
## Asset Name
A free string 
## Asset Symbol
A short name for the asset like $ is for USD currency
## Asset Icon
Asset icon to display, format represents how to display the data of the icon 
example:
```js 
{format: 'URL', data: 'http://example.com/img.png'}
```
will get the icon from the URL
```js
{format: 'base64', data: 'base64LNFLKNLKSDnFLWnF....'}
```
will display the data directly as an image
## Asset Image
Image associated with asset formatting is the same as Asset Icon
## Asset Genesis
This field is required only upon re-issuance of an asset by a [minter](Rules#minters), regardless of whether the asset is [locked or unlocked](Benefits#coherent-issuance-policy). 
The genesis field stores the block and transaction ids of the issuance transaction.
## Issuer
A free string describing the Asset's issuer
## Description
A free string describing the Asset
## URLs
An array of JSON objects, each containing a link to file (hosted on some remote server) containing data about the asset.
The link includes 
* Name
* File URL 
* SHA-256 hash of the data (to allow data verification).

For example, consider a legal contract describing the issuer's promise to redeem each unit for goods or services in the real world. 
That legal document file can be hosted on the issuer's company website and linked using the URL data field. A hash of the document can be stored as well to ensure that the issuer (or otherwise host of the data) did not alter it.
Both issuers and holders of an asset can thus refer unambiguously to the original contract against which the asset was issued.

## User data
Array of ```{key,value,type}``` objects is expected in order to allow client side to display said data, however this field will accept any object in it.  
  
Current data Types that will be parsed on client side display:  
```String, Number, Boolean, Date, Image, URL, Email```  
if a Type is not specified parser should default to the JSON datatype (String, Number or Boolean)

Examples:

```js
{key: "user_name", value: "username", type: "String"}
```
```js
{key: "birthday", value: "01/01/1970", type: "Date"}
```