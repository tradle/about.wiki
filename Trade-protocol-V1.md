WARNING: this document is not complete yet

This protocol defines how objects are put on the blockchain and into the extra storage, e.g. DHT + bittorrent. The protocol is blockchain agnostic. That said, we provide specific bindings to every blockchain.

## Putting object on bitcoin
Bitcoin blockchain provides [limited metadata space in OP_RETURN](https://blog.bitcoinfoundation.org/core-development-update-5/).
An OP_RETURN is used to put the word "Tradle" followed by a hash of the object in the DHT
```
Tradle semantic_version tx_type hash
```
or
```
Tradle semantic_version tx_type encrypted_hash 
```
Where [semantic_version](http://semver.org/) is 3 bytes: major version, minor version, patch number
Where tx_type is defined in [TransactionData.types](https://github.com/tradle/bitjoe-js/blob/master/lib/transactionData.js)
_Note that there is no space between tokens above, it is used here only for clarity_

## Object
Every [Object](https://github.com/tradle/about/wiki/Objects-on-chain) has these properties:
```
/** 
 *  All properties starting with "_" are object metadata. See [metadata](...)
 *  Stringified JSON must have properties in alphabetical order (json-stable-stringify)
 *  TBTC = bitcoin testnet (3)
 *  BTC  = bitcoin
 *  ETH  = Ethereum
 *  TETH = Ethereum testnet
 *  FTM  = Factom
 *  TFTM = Factom testnet
 *  We will need to define a registry of blockchains later.
**/
{
  "_type": "tradle.food.Jellybean:original_hash:current_hash",
  "_network": "TBTC" 
}
```
## Versions
Each object points to a previous object version and the blockchain transaction that created previous version. Each object also specifies the latest observed block height, to aid in finding the tx that created it. It would be cool to point to the tx itself, but this would create a circular dependency in calculating a tx hash.
```json
{
  "_prev": "hash"
  "_prev_tx": "tx_hash"
  "_height": 323018
}
```

## Identity
Identity is a special type of object. It's main purpose is to create a [continuity of actions](https://github.com/tradle/about/wiki/Identity) for people, organizations, devices, programs. Continuity is achieved by signing objects with Identity's "verify" private key. Prior to the first Identity object, the [Identity model](tradle.base.Identity) needs to be put on chain.
```
/** 
 * Identity objects include the general object metadata, like _network, _height, etc. (not repeated here for succinctness)
 * Identity is used to sign and encrypt objects.
 * The "verify" public key is used to verify objects signed by this identity's "verify" private key.
 * Sender uses the "encrypt" public key to encrypt objects, so that the owner of this identity could decrypt them.
 * _Sig is generated from a hash of the Identity object (minus _sig property itself) and a "verify" private key. 
 * Name is optional, and can be real person's name, an alias, company name, etc. 
 * Uniqueness of the name is not enforced, make sure to verify the Identity object before using it.
 * address is a bitcoin address, ethereum address, i.e. an address on a network specified above.
**/
{
  "_sig": "...signature of this object ...",
  "_type": "tradle.base.Identity:original_hash:current_hash",
  "name": "Jo Jo",
  "address": "mvKXWXidparr7DQdnX4EkEAy5wN5aH1f9L",
  "encrypt": "024289801366bcee6172b771cf5a7f13aaecd237a0b9a1ff9d769cabc2e6b70a34",
  "verify": "0291a8e280faa818fd61d9661f4c4ad47cc6d868c9679c378ce8439fe8042b2169"
}
```

## Recognizing object sent to you
Your node needs a mechanism to understand which transactions are sent to you and from you to others.
Lookup is done by the recipient's blockchain address.
## Encryption
## Light client
## DHT Validation rules
1. Objects size is limited to 7k. Our primary goal is to create a global transaction log, not a file storage. For a distributed file storage look at maidsafe, storj, IPFS and other projects. In the future we plan support for files as object attachments.
1. DHT can 

## Media files
Media files like images, video, PDFs, etc. can be put in the DHT but they must be associated with some object. The model for the object must have a property with the type as one of the known [mime types](http://www.iana.org/assignments/media-types/media-types.xhtml).
This is not implemented yet as we need to design the validation rules to prevent spam and the incentives model.