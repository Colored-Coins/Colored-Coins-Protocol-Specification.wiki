# Metadata storage on the Bitcoin blockchain

There are several ways to store data on top of the Bitcoin blockchain.
## Value
Encode data in the number of satoshis being sent to an address.

## Fake Addresses
Encode data in the Address itself

| Method             | Pros       |  Cons  | 
| ----------------   |------------|------- |
| Value              | Very Simple  | Expensive, temporary burden on the network  |
| Fake Address       | Simple, up to 20 bytes | Lost coins, permanent burden on the network | 
| Vanity Address     | Simple       | Resource intensive, impractical for more than a few bytes | 
| 1 of N Multisig Address | Can store up to 32x(N-1) bytes | More complex