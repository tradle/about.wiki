##Status
Below are the tasks that need to be completed for the version 1.0

1. setup the bitkeeper on tradle.io
1. demo app dev tools (modeling, ui generation)
    1. we will not release these tools to developers in version 1.0, only the demos. But will release them in the next version.
1. make current apps recorded on video, available for testing, with instructions on how to install Chrome apps: 
    - KYC
    - inventory replenishment 
    - service management

##Roadmap
1. developer convenience: put all resources in an app on chain - currently it's only classes that implement OnChain interface
  1. Design for removing OnChain
    1. Augment all resources with _blockNum, _sigHash, _txId
1. architecture: reverse master->slave relationship to where blockchain is a master. Currently the database is the master and blockchain is used to save all resources that implement OnChain interface. 
  1. handle blockchain reorg. Transactions on blockchain are sometimes rolled back. 
1. architecture: create a wallet with user-account management. Today we are using Tradle server for account management, which requires login/registration. This will require to harmonize the wallets we already have. We have two wallets now - for creating blockchain transactions, which does not have a UI, and a UI for sandboxing keys used in user initiated attestations
1. files/attachments on chain. headers with mime types and lengths for sections of object
1. redesign our UI package, Urbini
    1. support native mobile app mode based on [React Native](https://code.facebook.com/videos/786462671439502/react-js-conf-2015-keynote-introducing-react-native-/).
    1. redesign Urbini into separate modules: blockchain-sync, db-sync (possibly with the use of [Facebook Relay](https://facebook.github.io/react/blog/2015/02/20/introducing-relay-and-graphql.html)), asset loading with Service Workers (instead of the current mix of LocalStorage, IndexedDB and some really gnarly workarounds for the browser's Appcache deficiencies), etc.
    1. use jxcore for node.js on mobiles
1. Allow bitkeeper to save everything to S3 (AWS account will be managed by the user).
1. provide app dev tools:
    1. modeling as java classes
    1. modeling as javascript classes
    1. UI for model creation
1. create blockchain+tradle explorer on tradle.io
1. bitkeeper: save everything to S3 (AWS account will be managed by Tradle). Next version will allow setting up your own AWS S3 account, and later versions will support more clouds.
1. bitloader: add support to LevelUP/LevelDOWN

