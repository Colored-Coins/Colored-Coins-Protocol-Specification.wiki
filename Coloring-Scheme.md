# Metadata storage on the Bitcoin blockchain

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
OP_RETURN is a command in the Bitcoin scripting language that was specifically added to allow developers to include metadata on the blockchain. Currently an OP_RETURN command can accommodate up to 40 bytes of information. However, there is a live debate about the size of OP_RETURN outputs and it seems possible that the size will be increased to 80 bytes in the foreseeable future.

 
### Summary Table
| Method             | Pros       |  Cons  | 
| -------------------------   |------------|------- |
| **Value**          | Very Simple  | Expensive, temporary burden on the network  |
| **Fake** Address   | Simple, up to 20 bytes | Lost coins, permanent burden on the network | 
| **Vanity** Address | Simple       | Resource intensive, impractical for more than a few bytes | 
| 1 of N **Multisig** Address | Can store up to `32x(N-1)` bytes | More complex, temporary burden on the network|
| OP_RETURN | Can store up to 40 bytes, no burden on the network |