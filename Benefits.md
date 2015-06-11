# Decentralization

## Use of Torrent files
some colored coins implementations store asset metadata on their servers and embed a link to that data on the Bitcoin blockchain. Colu's implementation stores asset metadata in torrent files.
There are several important advantages to this approach:
* **Decentralization**: even if our servers go down, the data is not lost & no one 'owns' your data
* **Provable immutability**: the torrent link is the hash of the metadata itself

![Using torrent files to keep metadata allows decentralization and provable immutability](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcST49YrJZnZvhg_k0yKnNPysd72j5cGbfEUZogKNSEUM2ZOzVyLrQ)

# Coherent issuance policy
Colu's protocol supports two types of Assets, locked and unlocked. 
### Locked Assets
Locked assets are an asset with a fixed amount set at the moment of issuance.

Some colored coins implementations tie an asset to an issuance address. This design choice enables anyone who holds the private key to the issuance address to issue more units of the asset. In Colu's protocol even the asset issuer cannot issue more units of his own locked asset because locked asset IDs are attached to a specific UTXO, not to an address. Thus, even if the issuers still hold the private key of the issuing address they cannot issue more assets.

An example of of a locked asset is an asset that represents ownership of a company. For example, a Venture Capital firm is interested in investing 2.5 million dollars in a startup, provided that it receives 25% control, even in face of future dilution of shares. The company can issue a locked *startup-x-to-the-moon* asset with an amount of, say, 1 million units and send 25% of the issued units to the VC firm upon receiving their investment. The VC can be completely confident that no dilution of it's shares is possible.

<a><img src="http://tommytoy.typepad.com/.a/6a0133f3a4072c970b014e8c304a9a970d-400wi" align="middle" height="200" ></a><br/>

### Unlocked Assets
Issuers of unlocked assets can keep issuing more units of their asset.

For example, a coffee shop brand issues each month 1000 units of a free-cup-of-coffee asset, each redeemable in it's stores for a free cup of coffee. Each month, 1000 extra units are issued from the same asset. 

<a><img src="http://www.icravefreebies.com/wp-content/uploads/2014/02/racetrac-free-coffee.jpg" align="middle" height="100" ></a><br/>

# Flexibility

## Metadata on every colored transaction
Some colored coins protocols allow for adding metadata to an asset only at issuance. Using our protocol metadata can be attached to any colored transaction. 
This property of our protocol is extremely useful when not all the relevant data is present at the moment of issuance.
For example, a movie theater has 500 seats. The theater can issue 500 units of a *mission-impossible-10-premiere* asset representing a ticket to the premiere of the new blockbuster in town. During the buy process of a ticket on the theater's website a client selects a seating position. Each single unit of the *mission-impossible-10-premiere* asset sent to a client's colored coin wallet already contains the metadata of the selected seat.
Another example would be adding temporary data for stocks when there some kind of an event, like restrictions, stock splits etc. 


## Support for smart contracts using a Rule Engine

**TODO**
Mark - Give an overview on why we added it etc... and we will give a link to the "how it works" that assay is writing.
Colu's protocol includes a **Rule Engine** that operates on rules that can be added in the metadata of an asset.

At first stage our rule engine will support 4 different rule that could be very powerful when combined: 

#1. Valid/Confirmed adresses

Issuing an asset with a set of rules on what addresses are allowed to hold this Asset. by default the holders rule is empty and Open.
One of the biggest debates for using a permissionless blockchain like the bitcoin blockchain as a financial instetution is the ability to control the assets in a manner that will comply with regulations like AML and KYC. 
Using this rule one would be able to issue an asset that is valid only when stored in pre defined addresses. 

Example - A private equity market issuing an asset that only accredited investor are allowed to buy and hold a specific address after a full KYC. In that case the exchange/ crowdfunding platform will verify the identity and the address by signing a transaction and match between the person and the address.
Sending or selling the asset to an un confirmed address will end in loosing the asset (the asset will become invalid in an un registered address). 
The issuer of the asset would be able to add more permissions (addresses) to the list of confirmed users using a simple transaction, adding more address to the metadata .       

#2. Asset Affiliation 

Determines if there should be a fee when an Asset is transferred and what address should receive the fee,
there could be multiple fee rules for one asset.By default the fees rule is empty and the rule is Open. 
Creating a decentralised seconderiy marketplace for specific assets like ticketing has a problematic business model for ticketing companies. When creating an asset and selling it in the market the issuer loose control over the market receiving zero fees when asset is being transferred between users. 
This rule will allow companies to use the security mechanism of the blockchain to eliminate fraud while still gaining from each transaction being made outside of the companies centralised database. 


#3.Asset Expiration

Determines the lifespan of an Asset, when expiration time is reached the asset returns to the last valid Output that has a valid expiration.by default the expiration rule is empty and Open. 
   


# Usability

## Process zero confirmation transactions
Bitcoin transaction are confirmed every 10 minutes (on average). Waiting for confirmations gives a poor user experience, especially considering current standards of responsiveness expected from web and mobile applications.
While it is true that each confirmation of a Bitcoin transaction increases our confidence in that transaction, for many real world cases that involve small amounts of money (a cup of coffee, a movie ticket, etc..) most users and merchants accept zero confirmation transactions.

Supporting zero confirmations is thus a big boon for user experience.

<a><img src="http://www.horseraceaustralia.com/wp-content/horse_racing.jpg" align="middle" height="200" ></a><br/>

**TODO**: explain why

## Support light wallets
In order to allow colored coin wallets to run on mobile devices, the protocol must be able to verify colored transactions without needing a full node. Colu's protocol supports thin (a.k.a SPV) Bitcoin wallets and can thus run on mobile devices.

<a><img src="http://blogs-images.forbes.com/antonyleather/files/2014/09/iphone-6.jpg" align="middle" height="200" ></a><br/>


TODO: write more

## Number of assets in a transaction
Colu's protocol supports more than 3 assets in a transaction
This makes transactions cheaper

Why?

## Price
Colu's protocol is cheaper for big transactions

Why exactly..