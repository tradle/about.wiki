## Code
Bitloader is implemented in two languages:
- [Java](https://github.com/tradle/bitloader): meant to work on the server side
- [JavaScript](https://github.com/tradle/bitloader-js): to work in a Chrome App and Node.js, both on the server and in node-webkit. 

# Design  
In Tradle architecture the extended blockchain is considered a master database of all transactions and your app's database is considered a slave. To make replication happen we need two components. One will bootstrap an empty database from scratch. Let's call it bitstrapper :-). The other will receive new transactions from bitjoe and insert them in the database. Let's call it bitgetter. Together they will form a bitloader.

This implementation writes to our Lablz Web Database, which is not open source yet. It was easier for us to make it work with Lablz as we could instantly start using it in our existing apps. Since this component is open and is very small, you can fork it to make your own bitcloader, whether into your choice of NoSQL, the MySQL, Quickbooks, Salesforce, Oracle or anything you need.