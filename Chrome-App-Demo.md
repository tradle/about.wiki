download Tradle's signing app  

[Signy](https://raw.githubusercontent.com/tradle/chromanoid/master/build/signy.crx)

download two Tradle on-chain app builds with auto-logged in users:

  [Tradle Jane - representative of * Bank](https://raw.githubusercontent.com/tradle/chromeapp/master/build/jane.crx)  
  [Tradle Kate](https://raw.githubusercontent.com/tradle/chromeapp/master/build/kate.crx)

open URL [chrome://extensions](chrome://extensions) in Google Chrome

drag & drop the 3 downloaded apps one by one onto the page to install

Setup Signy:

![Setup Signy](https://raw.githubusercontent.com/wiki/tradle/about/Signy.gif)

1. Launch Signy
1. Click **Accounts**
1. Type "Jane" in the text field, click **+** to add an account with alias "Jane"
1. Click **Generate new mnemonic**
1. Store the generated mnemonic in a safe place
1. Click **Save**
1. Close Signy

Perform an attestation on chain

1. Launch Tradle Jane and Tradle Kate
1. In Tradle Kate
  1. To add documents 
     1. Click on Profile in menu
     1. Click on My Documents on profile page
     1. Choose file
  2. To send a verification request
     1. Click on Profile in menu
     1. Click on My Documents on profile page
     1. Click on radio button 
     1. Click Submit button
     1. Choose as a verifying organization with the icon like 
![image with the bank in magenta circle](http://tradle.io/wf/dev/kyc/FinancialOrganization/538DD850505610CCD5C939E66FF694A8/thumbnail/safeBank1.jpg_80-80_thumbnail.jpg)
     1. And Submit in the popup to complete the action.
1. In Tradle Jane:
  1. Open the menu and click Profile
  1. Click Received ...
  1. Choose a document to verify
  1. Click **Verify**. At this point, Signy should open and ask you to sign the document as Jane
  1. Paste or type in Jane's mnemonic and click **Sign**
  1. Click **Send**
  1. Tradle Jane should see a dialog congratulating her on a successful signing