The extension support different Aeternity networks such as the mainnet, testnet or a local network of user's choice. A network can be switched from the upper left button in menu when user is logged in.

Switching networks is reinitializing the SDK as the `url`, `internalUrl` and `networkId` properties of the network are changed with the new client setup.
Switching networks also leads to change in balances, transactions, tokens, registered AENS names and all network related information.

To add custom network user have to enter node name and node url.

Every network in the extension is described with the following properties: 

**Example**
```javascript
"Mainnet": 
{
  "url"           : "https://sdk-mainnet.aepps.com",
  "internalUrl"   : "https://sdk-mainnet.aepps.com",
  "networkId"     : "ae_mainnet",
  "middlewareUrl" : "http://mdw.aepps.com/",
  "explorerUrl"   : "https://explorer.aepps.com"
}
```