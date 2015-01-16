## Code
Together bitjoe and bitkeeper answer a question "How transactions are kept in the public space yet fully secure?"

Bitkeeper is implemented in two languages:
- [Java](https://github.com/tradle/bitkeeper): meant to work on the server side
- [JavaScript](https://github.com/tradle/bitkeeper-js): to work in a Chrome App and Node.js, both on the server and in node-webkit. It provides an optional [RESTful API](https://github.com/tradle/bitkeeper-server-js) and a [client JS api](https://github.com/tradle/bitkeeper-client-js) which issues RESTful requests for you.


## Reasoning for running bitkeepers on their own sidechain

- payments - allows to record payments to keepers
- incentives - e.g. incentive to process requests fast - keepers that first saved all transactions and genned the blockhash gets a bit more than the copies
- audit: 
   * what keep requests were made
   * what access permission was given, when and by whom
   * record audit checks for files availability
- scalability - collect the whole block of keep transactions and put only its hash on blockchain chain
- cheaper - pay a bitcoin transaction fee per block of keeper transactions
- coordination - SLA requested, may be performed, possibly mechanism for more payments if more than 1000 gets

## problems/questions 
   keeperchain is a message queue to keepers, but they do not know where the data is. But if keeperchain and dht are run by the same guy, he can correlate dht requests and keerchain new tx
