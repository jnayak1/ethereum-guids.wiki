##Ways to store data on Ethereum Blockchain:

1. Transaction with data attached
2. Create contract with data embedded
3. Create contract, send transactions to the contract with data attached

##Why Use Contract?

Let's say a file is updated. This means its hash has changed. The old hash will always be available at the transaction that put it on the blockchain. This transaction cannot be changed. To distribute the updated hash, all we could do is put a new transaction on the blockchain with the new hash. However, with this method, other users would have to search the entire Blockchain to see how many times the hash has been updated.
Unlike transactions, contracts are mutable. Contracts have their own memory, which can store GUIDs and their corresponding hashes. The hashes in the contract can then be updated. The contract can keep track of how many times the file has been updated.
