This protocol defines how objects are put on the blockchain and into the DHT. 

## On blockchain transaction
OP_RETURN containing
```
Tradle hash
```
or
```
Tradle encrypted_hash 
```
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