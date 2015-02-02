##Abstract
To us the blockchain is a logically centralized organizationally decentralized global DB. But it is limited in the type of transactions it can carry. We use the DHT to store the extended blockchain transactions thus avoiding blockchain bloat, which is created in other embedded consensus systems, like Counterparty and Mastercoin. We employ the bittorrent DHT since it has the most users (5-10M active users at any given moment). Unfortunately this so-called mainline DHT (a variant of Kademlia DHT) has known attack vectors that were not addressed. We use the blockchain to harden the DHT against the [the attacks described in S/Kademlia paper](http://www.tm.uka.de/doc/SKademlia_2007.pdf).

## Controlling nodeid allocation for DHT nodes
According to S/Kademlia paper, a whole set of attacks is eliminated if there is a central server that controls nodeid creation. Instead we are using the blockchain to derive the nodeid in a way that the node creator can not control: The node creator creates a blockchain tx announcing the intention to create a DHT node. When this tx is put in a block, the nodeid can be calculated: H(tx_hash, block_hash). Since block hashes cannot be predicted, the nodeid cannot be chosen by the node creator.

## Auditing DHT node creation
If every node has a corresponding blockchain transaction, this transparency is a deterrent for bad actors.

## Node reputation
Each node is evaluating other nodes and may report bad actors to the blockchain. This needs to be done in a way that will not allow smearing the reputation.

##Authenticating nodes
Each node is identified with a public key and is signing each message with its private key.

##Encrypting all traffic
All traffic is encrypted with the help of shared secret.

##Controlling what can be put in DHT
Ideally any value has to have a corresponding blockchain transaction, but not reveal the transaction hash to preserve privacy/anonymity. We use two techniques.

**Link to a previous blockchain transaction**. Each object stored in the DHT contains the hash of the blockchain transaction for the previous version of this object. This is necessary for SPV (but may not be sufficient).

**Link to a blockchain transaction that created this object**. Each object can point to the transaction on the blockchain that created it. To break the circular dependency object must include the whole tx body and calculate tx hash later on, with a small trick. We store tx body with empty OP_RETURN (as we do not know it yet). When we need to calculating tx hash we set a correct OP_RETURN. Below is a more formal algo:

  1. To store object A:
    1. Calculate infoHash I of A
    1. Create blockchain transaction T with the OP_RETURN set to I
    1. Create new object A' by appending T to A
    1. Calculate infoHash I' of A'
    1. Create T' with OP_RETURN = I'
    1. Publish T' on the blockchain, and store I'->A' in the DHT

  1. Given I' and A', to locate T' on the blockchain:
    1. Split A' into A and T
    1. Replace the OP_RETURN in T to I' to get T'
    1. Calculate the transaction hash of T' and look it up in the blockchain
 
##Incentives for DHT nodes 
To provide [long term data storage](https://github.com/tradle/about/wiki/Bitkeeper-incentives) nodes need incentives. 
