## Code
Bitloader is implemented in two languages:
- [Java, Web Database](https://github.com/tradle/bitloader). This is a sample loader from the blockchain into a Web Database, which we developed in our prior startup. 
- [Java, MySQL](https://github.com/tradle/bitloader-mysql). This variant of bitloader is a sample that loads transactions from the blockchain into MySQL.
- [JS, NeDB](https://github.com/tradle/bitloader-nedb-js): This variant load data into NeDB, under node.js and Chrome App.

# Design  
In Tradle architecture the extended blockchain is considered a master database of all transactions and your app's database is considered a slave. To make replication happen we need two components. One will bootstrap an empty database from scratch. Let's call it bitstrapper :-). The other will receive new transactions from bitjoe and insert them in the database. Let's call it bitgetter. Together they will form a bitloader.
