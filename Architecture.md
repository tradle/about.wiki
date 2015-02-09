Not many realize that the externalization of transactions is the biggest value of bitcoin. Bitcoin is a first public transaction log. Wouldn't it be cool if we could extend it to be the transaction database log? This is what we are doing here. 

##Mission
Tradle's mission is to externalize world's transactions to the blockchain. Why? Because it will allow us to write millions of apps on top of the blockchain, apps that will replace match.com and saleforce.com, and apps that have not been possible before, like a safety net for Craigslist. 

This will help Internet grow into an open commercial network, perhaps it will be called the Tradenet. 

## Approach
We are building Tradle in the open. We are talking about it on Twitter @tradles and at many meetups. We will soon help organize hackathons around it.

Tradle follows the microservices pattern, popularized by the Netflix: small focused components running as separate processes. Each can be easily rewritten in your favorite language and replaced, as long as it implements the same wire protocol (in fact java-based bitkeeper, will soon have an alternative based on bittorrent-dht on node.js)

##Components
Each component has its own repository: 

1. http://github.com/urbien/bitjoe, see also [bitjoe wiki](https://github.com/urbien/tradle/wiki/Bitjoe)
2. http://github.com/urbien/bitkeeper, see also [bitkeeper wiki](https://github.com/urbien/tradle/wiki/Bitkeeper)
3. http://github.com/urbien/urbini, a mobile web framework that helps us create nice UI for our apps. We have worked on it for over a year and you are welcome to use it in your blockchain apps. You can see a working a demo of an IFFTT-style [inventory replenishing sample blockchain app](http://tradle.io/app/Restaurant), that uses Urbini. We [pre-recorded a video](https://www.youtube.com/watch?v=afSppZiCBAI) for this app to show you how it works.
4. https://github.com/urbien/bitloader, see also [bitloader wiki](https://github.com/urbien/tradle/wiki/Bitloader). This is a sample loader from a chain into an application-specific DB. This sample loads into a Web Database (which we developed in our prior startup). You can fork this variant of bitloader to load into your own DB, like MySQL, NoSQL, etc.

bitjoe is the server that is supposed to be be run by every business (or by an average Joe entering the global commerce scene). It is a gateway to the extended blockchain network. It receives a transaction via a RESTful request, sends this transaction's hash to the bitcoin network and sends the transaction body to the bitkeeper network. In the future transactions will be packed into sidechain blocks and only the block hash will go to bitcoin blockchain. We often use the term chain to mean a bitcoin chain extended with this new ability to store any kind of transactions. This chain is a shared medium between businesses and people, and this sharing opens up opportunities for new unseen before apps.

Bitkeeper is a server that is run by those who want to make money on fees for hosting transactions. Initially it is expected to be run by every businesses entering this network. At its current design Bitkeeper uses a distributed file system (DFS) to store transactions as files. In the future all requests to Bitkeepers will go onto a keeperchain, a sidechain of the bitcoin's blockhain. One of our experimental designs goes further and eschews DFS by putting transactions directly onto a sidechain.