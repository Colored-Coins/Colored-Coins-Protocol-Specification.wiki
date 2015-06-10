# Metadata storage on the Bitcoin blockchain

There are several ways to store data on top of the Bitcoin blockchain.
## Value
Encode data in the number of satoshis being sent to an address.

## Fake Addresses
Encode data in the Address itself

| Method             | Pros         |  Cons  | Comments |
| ----------------   |:------------:|-----:  |-----:  |
| Value              | Simple       | Expensive, temporary burden on network  |
| Fake Address       | Simple       | Money is lost, permanent burden on network | up to 20 bytes |
| Vanity Address     | Simple       | Resource intensive, impractical for more than a few bytes |