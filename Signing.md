Introduction
==================
Decentralized systems need decentralized trust. Digital signatures may state the agreement with content, witnessing, verification of correctness, etc. Signature uses a signing key (or one of the signing keys) from the Identity object.

Attestation - signing a specific statement
==========================================
When we are signing something we are making a statement. Statements are specific to a context. For now, let's enumerate some of the scenarios. Later we will split them between the needs of the application, the laws of the land, objective and subjective:

1. Verification of identity 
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
In the organizational setting it is often require for a member to act on behalf of the the organization. On the other hand it is important to have personal accountability. Therefore the organization will entitle its members to act independently by signing their keys. Now an employee can sign with their own keys, and these keys can be revoked upon employee leaving the company or upgraded upon the promotion.
