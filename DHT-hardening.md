##Abstract
To us the blockchain is a logically centralized organizationally decentralized global DB. But it is limited in the type of transactions it can carry. We use the DHT to store the extended blockchain transactions thus avoiding blockchain bloat, which is created in other embedded consensus systems, like Counterparty and Mastercoin. We employ the bittorrent DHT since it has the most users (5-10M active users at any given moment). Unfortunately this so-called mainline DHT (a variant of Kademlia DHT) has known attack vectors that were not addressed. We use the blockchain to harden the DHT against the [the attacks described in S/Kademlia paper](http://www.tm.uka.de/doc/SKademlia_2007.pdf).

##Hardening techniques
1. controlling nodeid allocation for DHT nodes.
According to S/Kademlia paper, a whole set of attacks is eliminated if there is a central server that controls nodeid creation. Instead we are using the blockchain to derive the nodeid in a way that the node creator can not control: The node creator creates a blockchain tx announcing the intention to create a DHT node. When this tx is put in a block, the nodeid can be calculated: H(tx_hash, block_hash). Since block hashes cannot be predicted, the nodeid cannot be chosen by the node creator.
1. auditing DHT node creation. If every node has a corresponding blockchain transaction, this transparency is a deterrent for bad actors. Each json object contains hash of the blockchain transaction for the previous version of this object.
1. Node reputation. Each node is evaluating other nodes and may report bad actors to the blockchain. This needs to be done in a way that will not allow smearing the reputation.
1. authenticating nodes
1. encrypting all traffic
1. controlling what can be put in DHT. Ideally any value has to have a corresponding blockchain transaction, but not reveal the transaction hash to preserve.
1. creating incentives for DHT nodes for [the long term data storage](https://github.com/tradle/about/wiki/Bitkeeper-incentives).
