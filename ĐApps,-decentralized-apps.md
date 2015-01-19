Web apps live in the cloud, DApps live on the chain
===========
You may have noticed that software architectures evolve in a spiral fashion. We seem to inevitably revisit old ideas in a new light. Web Apps centralized client-server apps and made the management, deployment and most importantly, the sharing between users much easier. Then the mobile apps moved a lot of code and data back to the client side, yet most mobile apps are still cloud-based, and therefore are still centralized. Decentralized apps are more resilient, and most importantly, they do not require a trusted service provider, which can be hacked or coerced. 

DApps talk to P2P networks, most important of them today is the blockchain. Tradle DApps are also bittorrent clients talking to each other to exchange messages and data, specifically focused on transactional data, and not the movies :-)

Tradle DApps use local DB to quickly paint the UI and they sync this DB (bidirectionally) with the blockchain and the bittorrent network. In fact Tradle integrated blockchain with the bittorrent so tightly that we usually call this combination - a chain. DApps live on a chain. Chain is robust and does not belong to any company or country. But it is also quite slow, so local DB is a buffer that compensates for that.

Why not just a web site or a mobile app? 
========================================
When a new system of beliefs or a thought framework arises, as it happened with the bitcoin blockchain today, we must revisit our old assumptions. So we start with a question, why our current system, which we heavily invested into, is bad and we must spend time and money to re-learn what we know and rewrite what we coded. So why blockchain-based, so called DApps are better than our normal web sites and mobile apps? What's wrong with them?

1. Site steals the relationships. Successful marketplaces change the power structure in the industry. Stubhub.com is one example how ticket brokers lost their relationships with customers. Many marketplaces fail to grow due to the fear of this happening.
2. Site creates a barrier to data portability. It is good for the site's growth, but is not good for it's users. Site can offer an API to solve this problem, but ...
3. Site API is often subpar. API rarely matches all the features of the site, because the site wants to be sticky! Quite often API is just read-only.
4. API creates a conflict of interest for the site. API is never a level playing field, as third-party apps become competitors:
- Facebook Platform promised a level playing field, later reversed.
- Twitter changed their API to eliminate third-party front-end apps.
5. Site concentrates data. This makes life much easier for the hackers. This year we witnessed mass scale breaches. Site also creates an entity to which the governments will come with their data demands. This increases the cost of site's operations, creates a conflict with site's users, and in some countries even puts users' lives in danger.

Why blockchain? 
===============
_Answers assume a blockchain extended by Tradle_

1. Removes the conflict of interest in accounting. Blockchain provides an independent immutable record of operations. This might be the biggest invention since double entry accounting.
2. Blockchain security is highly compartmentalized. Practically every transaction has different keys. Central systems can be built this way, but usually are not, presuming they work behind the firewalls. We believe enterprises will soon use such technology as they can not rely on the perimeter defense anymore.
3. Proof of uniqueness. Blockchain's global consensus mechanism is used now for proving the ownership of money. But it can be coerced into an ownership record of any property, digital or physical. For example, it can be used to know who owns an event ticket.
4. Censorship resilient. Great Chinese Firewall blocks many US sites, but the blockchain is China-proof, Turkey-proof, thus creating a truly global market.
5. Programmable commerce. Semantic Web failed, but in its cleaner blockchain incarnation it may very well become the foundation for global programmable commerce.
6. Ownership of data. Blockchain robs the apps of their current power source and, if this model dominates, it will lead to a disruption of the biggest internet properties.
7. Distributed systems are more resilient. Distributed systems are built with an assumption of dynamic membership and constant failures. Bitcoin full nodes and bittorrent are the examples.

What challenges does the blockchain present?
===================================
Well, it rips the database from out of the app's belly, and puts it into the open. This database is very slow (7 TPS) and sometimes reverses the last several blocks to a different sequence of transactions (re-org). So challenges for syncing with the blockchain are numerous. I am working on this chapter to identify them and offer the solutions we have developed and others we are working on. To Be Continued ...

Research topics
===============
Blockchains validate transactions by executing scripts those transactions carry or scripts uploaded upfront (i.e. Ethereum). Invalid transactions do not get into the chain. Unfortunately if transaction needs to be private and the data on it is encrypted, the script can not be written to validate it and transaction will be recorded in the block, while validation will have to be done on the edge of the network. This creates a possibility of a network split (fork). It also makes creating SPV clients almost impossible, and thus one needs to run and maintain a full node for clients offload their validation to. This makes server-less apps impossible. If we could create a generic method of confirming validation of transactions, this problem might be solved. That means if I sent you an order and you accepted it, after running validation on it, you could theoretically create the next transaction to 'mark' the validation of a prior transaction.
