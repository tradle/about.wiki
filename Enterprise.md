Introduction
============
Blockchain is a new data structure that Enterprise will adopt sooner or later as it has the unique properties not found today in Databases, File Systems, Message Queues, etc.

Private blockchains 
===================
How will private chains will be secured? For example, the CEO may decide to adjust history and there is not much stopping him, since he controls all the mining. One approach is the periodic checkpoints sent to the blockchain. Anything else?

I am discussing private chains with prospects, so my interest is not superficial and theoretical. I see the benefits for the organization in using the private chain as another form of internal database, with better security properties. It can also be used where a service bus product would be today, to facilitate integration, conformance, monitoring, audit. Private chain can also, via a two way peg, be connected to the main chain, achieving a form of public/private network divide that routers created for us in the early stages of the Internet development. Anything else on the benefits side that I missed?
Buy what is lost with private chains is non-repudiation of transactions, as PoW can now be manipulated, by the company itself, hackers and the governments. Checkpointing with the main chains is a good start, but is not enough. I am interested in discussing possible solutions to the problem.

1) I would not be surprised if herd mentality ends up being the main unspoken motivation to get rolling with a project, after all we are all excited about bitcoin and sometimes irrationally so.

2) Yea, blockchain could be a suboptimal MQ Series, a slower append only persistent wire that has a lot of ready-made tools for audit and security analysis (ecosystem argument). As blockchain ecosystem grows all kinds of data transformation tools will appear (e.g. we are working on such). Inside blockchain could be tuned to be less PoW intensive and to cut blocks faster. Besides, the variations of PoS or a hybrid PoW + PoS scheme are emerging which could use the fact that inside, as you say, all network participants can have clear identities, unlike on the public bitcoin’s blockchain.

3) the argument ‘let’s harden internal IT as if it worked outside the firewall’ makes a ton of sense to me. We need to construct a lot of hoops for hackers to jump through, as permitter defense is not holding up anymore. And we need to make our systems anti-fragile. The blockchain data structure is a good tool, other P2P tools can be used too. Also, the blockchain has initiated a renaissance of crypto tech, like multisig, payment channels., HD wallets, hot-cold storage, and other innovations in key management.
Let’s milk this cow a bit:

– security credentials on-chain, any new clearances on-chain, supported with cryptographic signatures
– identities for equipment, places, people, network nodes, etc. on-chain
– resource allocations on-chain, so that hackers would not be able to use the same resource too many times without detection
– pervasive compartmentalization: store data on-chain encrypted with per-transaction keys. Store only what is necessary for the immediate access in a decrypted form (on encrypted drives) in a database (sort of like cold and hot wallets). When homomorphic encryption matures even DB records could be encrypted.
– hardened authentication techniques, e.g. bitauth, air-gapped via QR codes, etc.
– deterministic software production, some methods are used by bitcoin core devs, others can be found in gitchain project
– make some transactions anonymous so that hacker could not sniff their way around (e.g. Tor, ZeroCash).
– zero knowledge proofs for credentials and computation correctness
– use other P2P tech that proved to operate in presence of massive attacks, like DHT and bittorrent
– harden those P2P technologies with the use of the blockchain (some ideas in S/Kademlia)
– security scripts for the above features run on-chain, so would be harder to bypass
– verify requests based on a chain of prior activities instead of a naked access token (drawing inspiration from bitcoin’s cumulative DMMS, as described in a sidechains whitepaper). Each network participant will incorporate either a full node or an SPV client instead of trusting the access token.

I would submit a 5) to your list, economic software design, inspired by the blockchain:
New organizational structures will emerge that will make inside/outside much less clear. These clear boundaries started to erode with the extranets in the 90s, then with the multi-tenant cloud platforms, and lately with the smartphones and the IoT. As we move forward we will see value chains where participants have multiple roles and affiliations. We will be designing token based systems that produce gains for any participants, internal or external.