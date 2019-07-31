The extension support different Aeternity networks. Network can be switched from upper left button in menu when user is logged in. Switching networks leads to reinitialize SDK, because url, internalUrl and network id of the network are changes. 
Switching networks also leads to change in balances, transactions, tokens, registered AENS and all network based things.

To add custom network user have to enter node name and node url

Every network in the extension is described with the following properties: 

**Example**
``` json
Mainnet: {
	"url": "https://sdk-mainnet.aepps.com",
	"internalUrl": "https://sdk-mainnet.aepps.com",
	"networkId": "ae_mainnet",
	"middlewareUrl": "http://mdw.aepps.com/",
	"explorerUrl":"https://testnet.explorer.aepps.com"
}
```