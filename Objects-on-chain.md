Blockchain is like bare metal, it is efficient, cold and monotonous. Let's enliven it with evolving objects. 

##Versions
Blockchain is immutable, so for the objects to evolve they need versions. New objects point to a prior version of themselves, and they to their prior version of themselves, thus all the way till the genesis object. We use object's hash for such pointers.

##Types
Objects are differentiated by their types. Types are special kinds of objects that let us understand what objects mean. Types allow objects to have many attributes/properties, and for us to understand the meaning of these attributes, e.g. name, location, creator, price, etc.

##Identity
One special type of object is [Identity](https://github.com/tradle/about/wiki/Identity). We have the Identity to denote who changes other objects. The Identity is important in [decentralized markets](https://github.com/tradle/about/wiki/B2B-as-unmarketplace) and in [Enterprise applications](https://github.com/tradle/about/wiki/Enterprise), and especially in financial settings where the law requires money handlers to [verify user's identity](https://github.com/tradle/about/wiki/KYC).

##Links
Objects point to other objects and these links are like the URLs of the Web of the past. Objects live on-chain and thus an Object Identifier contains a chain protocol, like bitcoin: or ethereum: and an id of the object on this chain. The id of the object consists of a hash of its version 0, and a hash of the current version, e.g. bitcoin:hash0:hash25. This way it has a permanent, immutable id and also a changing id. A reference to a changing id is important for contractual relationships to indicate the exact state when the agreement was made.

##Slinky
A [slinky](https://github.com/tradle/about/wiki/Slinky) is a special kind of a link that is an observation made on some objects. These links can take form of a review, an attestation of a validity of someone's Identity, an attestation of vendor's products or the machinery capable of making these products. Slinkies can also connect two objects, like a product and an accessory. Why is this needed? In centralized market an owner of that market, like Amazon, provides such services, in a decentralized market, or an [un-market](https://github.com/tradle/about/wiki/B2B-as-unmarketplace), it is up to its users to become service providers. 

##Storage
Objects are fat and do not fit on chain, thus the chain itself only keeps secure references to object bodies, which are kept in a [scalable trust-reduced immutable storage](https://github.com/tradle/about/wiki/DHT-hardening). 

##Scripts
Objects change state and this change needs to be governed. We have scripts that govern this change. Some scripts are executed on-chain by miners and others off-chain by the client nodes. The reasoning for this divide is privacy. If the transaction is encrypted, the script (often called contract) must be executed off-chain. Running scripts off-chain [challenges the notion of consensus](https://github.com/tradle/about/wiki#transaction-validation-off-chain). 