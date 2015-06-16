An asset metadata is an **optional** JSON object that can be added to an asset transaction and is stored in [Torrent files](Benefits#use-of-torrent-files).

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
All the above keys are optional (except for `Asset_Genesis` in case of [re-issuance by minters](Rules#Minters)).

Moreover, even though the basic colored coins code will ignore other keys, any one can fork the colored coins [opensource code](https://github.com/colored-coins) and add supporting logic for more keys.

The metadata consists of two parts: [Data](Data) and [Rules](Rules).
