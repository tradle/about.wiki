Introduction
==================
Decentralized apps need a way for Identities to affirm their actions. Digital signatures are used to state the agreement with the content, witnessing the action, verification of correctness, etc. Technically signature is produced from an on-chain object and the Identity's signing key. Signature becomes another property of that object. Note that the Identity is usually a person, but could also be a device or a program.

Attestation
===========
When we are signing something we are making a statement. Statements are context-specific. For now, let's enumerate some of the scenarios. Later on we will split them between the needs of the application, the laws of the land, objective and subjective statements, etc.

1. Verification of identity (web of trust)
  - I confirm the identity of another person or organization. This verification can have levels of verification:
    - automatic, verifying the identity, based on the ownership of social accounts, number of followers, ownership of the domains, email confirmation, phone number confirmation (code is delivered via SMS or a programmed voice call), automatic background checks.
    - manual, verifying the identity with phone calls, emails, photos, etc.
    - manual, verifying the identity with on-site visit, etc.
    - manual, verifying the legal status of the company
2. Verification of operations/actions
  - e.g. machinery (like done on Alibaba)
  - assets under management, reserves
  - sources of funds, legality of fund movements
  - the officers of the company
  - tax documents
3. I acknowledge that I was informed of ...
4. Witnessing
5. I agree with ...

Hierarchy of trust
==================
In the organizational setting it is often require for a member to act on behalf of the organization. On the other hand it is important to have personal accountability. Therefore the organization will entitle its members to act independently by signing their keys. Now an employee can sign with their own keys, and these keys can be revoked upon employee leaving the company or upgraded upon the promotion.

Security considerations
=======================
Signing should be a separate application, ideally in a container that cuts off all access to the internet. This application should have a very specific and recognizable user interface, so that to give user a pause and to communicate the air of importance. It can use design elements used by printed certificates.

It should have 3 key elements - a text that is being signed, an action that signing indicates (witnessing, verification, agreement) and an action button/link/manual signature area. Text that is being signed will have two viewing options - formatted and raw (full json object with a signature text and with a link to a transaction on a blockchain that recorded the action). 

Signing app
===========
It is important to separate out the storage of signing keys into a separate app, assuming many other apps will need signing functionality. This way the app's source code can be easier to review and trust. This way each app will not need to implement the functionality for signing, much like the argument to have wallets as separate apps. Also, the UI for the signing process needs to be consistent across apps, so that it would be harder to spoof.