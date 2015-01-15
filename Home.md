Blockchain
==========

1. Bitcoin's blockchain is the first ever [organizationally decentralized and logically centralized](http://continuations.com/post/105272022635/bitcoin-clarifying-the-foundational-innovation-of) transaction log
2. It is a log, not a database, yet it can be used as a master in a master-slave design pattern, where the slave is a normal SQL or NoSQL database.
3. It is the first log that is highly temper resistant. Never before we had security as such a dominant design goal. In this age of hackers and government indiscretion the blockchain can be used as a foundation of a new software stack.

To explain the above statements:

- In the past the organizational centralization was required and with it an absolute trust that the transactions will be preserved unchanged, and will be properly sequenced and timestamped. We trust banks, government agencies and e-commerce sites among many others to provide such guarantees. Blockchain's organizational decentralization greatly reduces the trust needed and achieves these guarantees on a global scale. 

- In the past decentralized systems were hard to make compatible. But blockchain is logically centralized, which makes it a great way to achieve sharing and compatibility between applications. 

- It is much less than a database, as it does not allow efficient searching and filtering. It also does not allow data to be modified. Yet we can import  transactions from the chain into a normal database. A blockchain explorer, like blockchain.info and a commercial API, like chain.com is in fact a slave database to the blockchain.

Big problem - scalability
==================
Although the blockchain can be used today for storing any database transactions, it does not scale well. A normal bitcoin transaction has several inputs from which the bitcoins are transferred and several outputs. It does not have a space for any other data, a normal db transaction would need. So the approach used today, called meta-protocols (e.g. Mastercoin, Counterparty), encodes extra data into a bitcoin transaction in different hacky ways. One of the most popular hacks is to create 1 of N multisig transaction and encode data in the N-1 outputs. Such transactions are not prunable (as they are considered unspent) and thus they bloat the blockchain even more. Every blockchain node keeps the replica of all past transactions and the size only continues to grow. The problem is so severe that [some pools started to censor meta-protocols](https://github.com/mastercoin-MSC/spec/issues/248). 

Example
=======
Let's take an example dapp, say a clone of Airbnb, and discuss its scalability and security (they are intertwined). This dapp will have 2 main transactions: listings and negotiations messages. Listings are public, but messages are not. To make the messages private we could include only a hash of a message on a transaction, while putting an encrypted message body elsewhere outside of Ethereum nodes, say using some DHT for locating and DFS like bittorrent for storing.

This addresses security and helps with scaling. Security: the message will be readable by both the sender and receiver, but no one else. Scaling: the bulk of message storage will be outside of Ethereum nodes and the level of replications could be fine tuned, to say 100x, not all of the Ethereum nodes, which could be in the thousands.

The problem though is that the contract code can not now read the [encrypted] booking message, thus it can not check the booking dates against the listing's schedule, can not check if tenant is approved by the host, can not check that the price is matching the listing or any special offers, etc., etc.

So the contract can now only be executed on the edge nodes, that have access to the wallet which has keys to decrypt the transaction's data. This dapp requires new infrastructure, e.g. Mist browser running the EVM to execute contracts. It may also make use of Swarm for storing encrypted bodies of transactions.

How would you design such a dapp without the above infrastructure changes?﻿

Solutions
=======
1. alternative blockchain. Ethereum, [Pebble.io](http://pebble.io)
2. external storage. Tradle, Factom
3. sidechains. Blockstream

Ethereum partially solves the problem by making such transactions prunable and with a solid SPV client design (SPV allows provide decent level of verification with a limited amount of data kept on the node). Ethereum is exploring other, [more esoteric](https://www.youtube.com/watch?v=fwEsXBDFk6c) solutions. Note my comments on this youtube video. Those who want to learn more, I would refer to Vitalik's posts on scalability, [part 1](https://blog.ethereum.org/2014/09/17/scalability-part-1-building-top/), [part 2](https://blog.ethereum.org/2014/10/21/scalability-part-2-hypercubes/) and [part 3](https://blog.ethereum.org/2014/11/13/scalability-part-3-metacoin-history-multichain/).

Bitcoin blockchain is evolving, if slowly. Next release 0.10  will have [several scalability improvements](https://www.cryptocoinsnews.com/headers-first-synchronization-coming-soon-bitcoin-core/)

Tradle offers a hybrid solution = blockchain + DHT. Blockchain also can not hold a lot of data and can not do a lot of computations. The idea is to store transaction data outside the blockchain on a DHT, and keep a pointer (hash) to the data on a blockchain. The key improvement is that the transaction data is replicated only to a subset of nodes, let's say 10-50 replicas instead of thousands of blockchain nodes. The only part that is replicated to all nodes is a small transaction with a 40 byte pointer. 

Tradle uses the [kosher OP_RETURN method](https://blog.bitcoinfoundation.org/core-development-update-5/), which while not ideal, adds very little bloat to the blockchain and makes such transaction provably spent, so it does not bloat the most precious blockchain resource, called the UTXO (unspent transaction outputs).