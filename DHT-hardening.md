##Abstract
To us the blockchain is a logically centralized organizationally decentralized global DB. But it is limited in the type of transactions it can carry. We use the DHT to store the extended blockchain transactions thus avoiding blockchain bloat, which is created in other embedded consensus systems, like Counterparty and Mastercoin. We employ the bittorrent DHT since it has the most users (5-10M active users at any given moment). Unfortunately this so-called mainline DHT (a variant of Kademlia DHT) has known attack vectors that were not addresses. We use the blockchain to harden the DHT against the [the attacks described in S/Kademlia paper](http://www.tm.uka.de/doc/SKademlia_2007.pdf).

##Hardening techniques
1. controlling nodeid allocation for DHT nodes.
According to 
1. authenticating nodes
1. encrypting all traffic
1. controlling what can be put in DHT. Ideally any value has to have a corresponding blockchain transaction, but not reveal the transaction hash to preserve.
1. creating incentives for DHT nodes for [the long term data storage](https://github.com/tradle/about/wiki/Bitkeeper-incentives).
