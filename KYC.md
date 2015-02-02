[KYC](http://en.wikipedia.org/wiki/Know_your_customer) - is the process that business uses to verify the identity of their client. 

##The problem and discussed solution

_**Example**_

The **Bank** is gathering all the information for a newly created company (takes hours :-)) and based on it: 

1. creates identity profiles for company and it's founders/employees signs and puts them on a blockchain, 
1. signs documents and puts them on a blockchain.
1. links verified documents (company certificate, share distribution, non-disclosure agreements, etc.) to                  identities and puts this on a blockchain.

The last statement of signing is what we call attestations. Attestations could be of different kinds. It depends on the level of clearance of the clerk and the document itself. Attestation - as of now - has three components:
*  WHO - the company/clerk who is signing
*  ACTION - such as received, verified, approved etc.
*  DOCUMENT- profile link

**Client has the attestations for all provided documents.**

When the company decides to buy the insurance for their products or write the patents for their innovations, company should build their profile again with already the **Insurance/Patent** company. Instead of doing it traditional way (see the **Bank** paragraph) the company provides the identity hash and attestations for the the required documents (_verification codes that were previously created in the **Bank**_) to the next inquirer (Insurance company, Patent organization). The Insurance/Patent issuing company  can get all the needed information from a blockchain and create profile of the company without the usual ordeal.

##The design (the how to)

On the image below we were trying to scribble :-) the idea of the model of how the client will prove his identity ones it was created somewhere and thus be rid of going every time through the same ordeal of creating personal/company profiles in the different institutions.

**Bank** clerk clicks on 'SIGN' button on a displayed resource that represents some document. 
JSON object gets generated for this resource and is sent to [Signing](https://github.com/tradle/about/wiki/Signing) application that is a separate application from the one where clerk views the document. Clerk reviews the JSON (raw or with some other readable tool) and signs it. Signing documents could be performed for different actions such as: received, approved, verified, etc. Client has all the signatures for all the documents.


![](http://tradle.io/KYC.jpg)