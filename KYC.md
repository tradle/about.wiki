[KYC](http://en.wikipedia.org/wiki/Know_your_customer) - is the process that business uses to verify the identity of their client. 

On the image below we were trying to think of a model of how the client will proof his identity to be rid of going every time through the same ordeal of creating personal/company profiles to the different institutions.

##The problem/solution

The **Bank** is gathering all the information for a newly created company (takes hours :-)). 

  creates identity profiles for company and it's founders/employees signs and puts them on a blockchain, 
  links verified documents (company certificate, share distribution, non-disclosure agreements, etc.) to                  identities, signs (along with the link) them and puts them on a blockchain.

Customer has the verifying codes for all the provided docs. 

When the company decides to buy the insurance for their products or write the patents for their innovations, company should build their profile again with already the **Insurance/Patent** company. Instead of doing it traditional way (see the **Bank** paragraph) the company provides verification codes of the identity and the required documents (_verification codes that were previously created in the **Bank**_) to the next inquirer (Insurance company, Patent organization). The Insurance/Patent issuing company  can get all the needed information from a blockchain and create profile of the company without the usual ordeal.

##The design (continue with example above)

**Bank** clerk clicks on 'SIGN' button on a displayed resource that represents some document. 
JSON object gets generated for this resource and is sent to [Signing](https://github.com/tradle/about/wiki/Signing) application that is a separate application from the one where clerk views the document. Clerk reviews the JSON (raw or with some other readable tool) and signs it. Signing documents could be performed for different actions such as: received, approved, verified, etc. Client has all the signatures for all the documents.


![](http://tradle.io/KYC.jpg)