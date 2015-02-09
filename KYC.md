Know Your Customer or [KYC](http://en.wikipedia.org/wiki/Know_your_customer) is the regulation that requires financial institutions to verify the identity of their clients. The intent of this law is to make it harder for the bad guys to use financial services. Yet, if this process was cheaper, more iterative, and if the results could be shared by independent [un-market](https://github.com/tradle/about/wiki/B2B-as-unmarketplace) participants could use it to create a safer commerce environment. It could work in a way similar to mutual key signing in a [Web of Trust](https://github.com/tradle/about/wiki/Signing).

##Compliance, shared data
Banks spend a lot of resources to comply with the KYC/AML (AML - Anti Money Laundering). For KYC the customer provides the data and bank collects and verifies them to be potentially shared with the regulators later. A shared database, such as the blockchain, seems like the best tool for the job.

Let's see how this might work. Suppose a startup is opening a bank account. A Bank is gathering the information and: 

1. Customer creates a public company [identity](https://github.com/tradle/about/wiki/Identity) on the blockchain.
1. Customer puts incorporation, state registration and other documents, requested by the bank, on the blockchain.
1. Customer gives the bank permission to view the documents (permission recorded on the blockchain).
1. Bank verifies company documents and signs them on the blockchain.
1. Bank signs the company Identity on the blockchain.

The last 2 steps are variants of an attestation, containing:

*  WHO - the company/clerk who is making a statement, and signing it
*  ACTION - such as received, verified, approved etc.
*  LINK to the object, like Person, Document, etc.
*  a digital signature

At this point the customer has the attestations for all provided documents and his company identity.

Could the results of this mandatory process be useful to the customer? It appears, they may be even more useful than they are for the bank.

Suppose in the above scenario the startup decides to buy insurance coverage for their employees or may be apply for the loan with another bank or on a loan marketplace, like the Lending Club. Startup will need to fill out most of the same information again. Instead of doing it the traditional way, the startup will just need to give permission to access this information on the blockchain. As a side benefit this creates a permanent record of a permissions grant and will serve as a deterrent for the information leaks. This is sharp contrast with how we fill out numerous forms today and later do not have a trace of who we shared our sensitive information with.

Attestations are [special links](https://github.com/tradle/about/wiki/Objects-on-chain#slinky) created by a person saying something about another person, company, or a document. [Signed statements like this](https://github.com/tradle/about/wiki/Signing) are indispensable in a [decentralized marketplace](https://github.com/tradle/about/wiki/B2B-as-unmarketplace).

##The how to  ![](http://tradle.io/howTo.png)

On the image below we were trying to scribble :-) the idea of the model of how the client will prove his identity ones it was created somewhere and thus be rid of going every time through the same ordeal of creating personal/company profiles in the different institutions.

**Bank** clerk clicks on 'SIGN' button on a displayed resource that represents some document. 
JSON object gets generated for this resource and is sent to [Signing](https://github.com/tradle/about/wiki/Signing) application that is a separate application from the one where clerk views the document. Clerk reviews the JSON (raw or with some other readable tool) and signs it with his/her level of clearance. If needed the document bubbles up to the next level and next. 


![](http://tradle.io/KYC.jpg)