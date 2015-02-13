WARNING: this document is not complete yet

This protocol defines how objects are put on the blockchain and into the DHT. 

## Putting object on chain
An OP_RETURN is used to put a string Tradle followed by a hash of the object in the DHT
```
Tradle hash
```
or
```
Tradle encrypted_hash 
```
## Identity
Identity is a special type of object. It's main purpose is to publish a public key which senders will use to encrypt objects before sending them to you. It also publishes a public key by which others can verify objects modified by you. Identity:
```
/** 
 *  TBTC = bitcoin testnet (3)
 *  All properties starting with "_" are object metadata, _sig isn't part of signature calculation
 *  Prior to signing, stringified JSON must have properties in alphabetical order (json-stable-stringify)
 *
**/
{
  "_sig": "...signature of this object (minus _sig) with verify.privateKey...",
  "_type": "tradle.base.Identity",
  "_type_version": "...hash of tradle.base.Identity model object...",
  "_blockHeight": 323018,
  "_network": "TBTC",
  "name": "Jo Jo",
  "tbtc_address": "",
  "encrypt": "024289801366bcee6172b771cf5a7f13aaecd237a0b9a1ff9d769cabc2e6b70a34",
  "verify": "0291a8e280faa818fd61d9661f4c4ad47cc6d868c9679c378ce8439fe8042b2169"
}
```

## Recognizing object sent to you
Your node needs a mechanism to understand which transactions are sent to you and from you to others.
Lookup is done by the recipient's bitcoin address.
## Versions
Each objects points to a previous object version and a transaction that created previous version. Object also points to a block with the blockchain transaction that created this object.
```json
{
  _prev: hash
  _prev_tx: tx_hash
  _block: block_height
}
```
## Encryption
## Light client
## DHT Validation rules
1. Objects size is limited to 7k. Our primary goal is to create a global transaction log, not a file storage. For a distributed file storage look at maidsafe, storj, IPFS and other projects. In the future we plan support for files as object attachments.
1. DHT can 

## Media files
Media files like images, video, PDFs, etc. can be put in the DHT but they must be associated with some object. The model for the object must have a property with the type as one of the known [mime types](http://www.iana.org/assignments/media-types/media-types.xhtml).
This is not implemented yet as we need to design the validation rules to prevent spam and the incentives model.