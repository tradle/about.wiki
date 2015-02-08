We dream of connections, of understanding, but the blockchain is like a bare metal, it is efficient, cold and monotonous. Let's enliven it with the evolving objects. 

##Introduction
**Versions**. Blockchain is immutable, so for objects to evolve they need versions. New objects point to a prior version of themselves, till the genesis object. We use object's hash to for such pointers.

**Types**. Objects are differentiated by their types. Types are special kinds of objects that let us understand what objects mean.

**Scripts**. Objects change state and this change needs to be governed. We have scripts that govern change. Some scripts are executed on-chain by miners, and others off-chain by the client nodes.

**Identity**. One special type of objects is [Identity](https://github.com/tradle/about/wiki/Identity). We have Identity to denote who changes objects. 

**Links**. Objects point to other objects and these links are like the URLs of the Web of the past. Objects live on-chain and thus an Object Identifier (OI) is a chain protocol, like bitcoin: or ethereum: and an id of the object on this chain. Id of the object consists of a hash of its version 0, and a hash of the current version, e.g. bitcoin:hash0:hash25

**Storage**. Objects are fat and do not fit on chain, chain itself only keeps the secure reference to the object's body, which is kept in a [scalable trust-reduced immutable storage](https://github.com/tradle/about/wiki/DHT-hardening). 

##