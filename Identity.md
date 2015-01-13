## Introduction
When in the past we built a supply chain management system we had to deal a lot of issues with identities. 
- we needed to record actions of the individuals that represented some organizations. Sometimes one individual was a contact for a couple of organizations.
- people got married and changed names
- same person would move to work for another company
- we had to have a list of organizations that everyone recognized. Quite often names people used were short names or abbreviations of organizations that were unique only in a limited context.
- some organizations were more like places, e.g. sea ports and had multiple companies associated with them
- often a company would change a name
- other times it would get purchased
- sometimes a company would be referred by the name of its parent company, and vice verse a parent would be referred by the name of its local subsidiary

Therefore the identity system must be very flexible and allow evolution of identities

##Design
_here is a preliminary identity design we are working on right now_

1. we provide no uniqueness of names, unlike the domain registrars, social networks, namecoin, onename.io, etc. There is no uniqueness of names in real life either. Instead the identity is just a hash of a [json] object that contains a public key. Identity object can not be modified directly, but a new version of it can be created, pointing to a previous version. The owner of the identity object can optionally connect it with the real life credentials, e.g. the social account, internet domain, email, etc. by proving the proof of ownership of that account the way onename.io does it, the way Google Analytics does it, etc. This allows a spectrum of identities from fully anonymous to fully disclosed and verified. This also allows a person to have multiple identities, for work, for social, for gaming, for interest-specific forums. To simulate OAUTH2, a new site-specific identity can be created and signed with person’s other identity.
2. a collection of identity objects on the blockchain are equivalent to a key management server.
3. one pub keys is not enough. We actually need one for signing, another for encryption, etc.
4. we also need to use sub-keys, like in PGP, so that the master key can be revoked, if compromised or expired

Think of the identity hash as a bitcoin address, it is indeed public. So to assert anything with this identity you need to sign the object you are creating or changing with the identity’s private key. Specifically it is a private key that corresponds to a public key that you published in your identity’s object (json). The signature is not placed on the bitcoin transaction, as OP_RETURN has only 40 bytes. The signature is added to a [json] object that is modified with this identity.

There is a whole other issue of identity theft that needs to be addressed. Just a short note here as this is a big subject: If the private key to identity object is stolen, the true owner of the identity needs to have a way to change the key. One approach to that would be to use the private key of the bitcoin transaction that created the first version of the identity object. Another way could be to prove the ownership of other public keys on the identity object, like the one used for encryption (PGP key management suggests a separate key for each purpose, signing, encryption, etc.). Other non-automatic ways could include a trusted third-party, social proof, etc.
