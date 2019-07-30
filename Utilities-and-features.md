# Fungible tokens
This feature allows the user to add custom tokens and deploy their own Fungible tokens
## Add Fungible Token
To add Fungible Token you need to specify - address of deployed Fungible token contract, token symbol and token precision. When address is entered method `meta_info` from the contract is called. If response is return the entered address is valid Fungible token contract and the user can add this token. This feature use [@aeternity/aepp-sdk/es/ae/universal](https://github.com/aeternity/aepp-sdk-js/blob/develop/docs/api/ae/universal.md) to interact with Sophia Smart Contracts
``` javascript
this.sdk.contractCallStatic(FUNGIBLE_TOKEN_CONTRACT,address,'meta_info')
```
## Deploy Fungible token contract
This feature allows the user to deploy fungible token. Name, symbol and precision are needed to deploy token. After entering the required values **contract create transaction** is made which deploy the contract to the selected Aeternity network. After deploy the token is added in the list of user's tokens. Again [@aeternity/aepp-sdk/es/ae/universal](https://github.com/aeternity/aepp-sdk-js/blob/develop/docs/api/ae/universal.md) is used to deploy the contract
# Tip website
This feature allows the user to send given amount of tokens to website owner. When tip functionality is opened the url of the visited page is passed to `claim` method of the [Waellet Tipping Contract](https://github.com/waellet/waellet-contracts/blob/master/contracts/waellet-tip.aes). Sending the selected tip is also a call to the [Waellet Tipping Contract](https://github.com/waellet/waellet-contracts/blob/master/contracts/waellet-tip.aes)