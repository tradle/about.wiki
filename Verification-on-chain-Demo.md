## Why Chrome App?
Apps below are [Chrome Apps](https://www.google.com/chrome/webstore/apps-create.html) so you need to open this document in Chrome (Chrome Apps are native apps made with the web tech). The reason we use Chrome App and not just the plain browser app, which would be simpler, is because we need to talk directly to the P2P networks, like bitcoin, ethereum and the DHT network. This type of setup is the most secure as the keys never leave the machine and there is no intermediary in the connectivity to the P2P networks. 

Alternatively, we are working on a different deployment scenario, which requires a trust in a cloud service, that interfaces with the P2P networks, but the keys are still generated and kept on the client machine. This trust model is less secure, but more convenient.

## Demo Apps
The demo is split into 3 apps. Kate App represents a customer, Jane App represents an agent at a company. And Signy app is a keys holder app. Download Tradle's signing app by clicking the link below (make sure you are running Chrome browser).

[Signy](https://chrome.google.com/webstore/detail/signy/oeeccobiadbijgkfchdaidacmpkonhmh)

Download two variants of the same Tradle app, one variant with Jane user baked into it, another with Kate.

  [Tradle Jane - representative of * Bank](https://chrome.google.com/webstore/detail/tradle-jane/mdemnfamnpjacheflfpbeoegofpkbmjo)  
  [Tradle Kate](https://chrome.google.com/webstore/detail/tradle-kate/mcbgabjhbndmpnbcjkdclmejbapadaim)

Go to Apps in Chrome. Top left corner bookmarks bar has 'Apps' link, or just use this url: chrome://apps/
On that page click on Signy.

## Setup Signy:
Signy is a separate app that keeps signing keys compartmentalized from the rest of the applications. 

![Setup Signy](https://raw.githubusercontent.com/wiki/tradle/about/Signy.gif)

1. Launch Signy
1. Click **Accounts**
1. Type "Jane" in the text field, click **+** to add an account with alias "Jane"
1. Click **Generate new mnemonic**
1. Store the generated mnemonic in a safe place
1. Click **Save**
1. Close Signy

##Perform an attestation on chain

1. Launch Tradle Jane and Tradle Kate
1. In Tradle Kate
  1. To add documents 
     1. Click on Profile in menu
     1. Click on My Documents on profile page
     1. Click on choose file (above the submit button)
  2. To send a verification request
     1. Click on Profile in menu
     1. Click on My Documents on profile page
     1. Click on radio button 
     1. Click Submit button
     1. Choose 'Safe money' as a verifying organization 
     1. And Submit in the popup to complete the action
1. In Tradle Jane:
  1. Click 'Requests to sign' (if there are no documents listed, open 'Tradle Kate' app and create verification requests according to the instructions above)
  1. Choose first document in a list to verify
  1. Click **Verify**. At this point, Signy should open and ask you to sign the document as Jane
  1. Paste or type in Jane's mnemonic and click **Sign**
  1. Click **Send**
  1. Tradle Jane should see a dialog congratulating her on a successful signing