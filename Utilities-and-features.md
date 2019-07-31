# Allowances
The allowances functions are based on [AEX-9 Standard](https://github.com/mradkov/AEXs/blob/master/AEXS/aex-9.md)
This standard will allow decentralized applications and wallets to handle tokens across multiple interfaces.

The most important here are transfer, balance and the Transfer event.

A standard interface allows any tokens to be re-used by other applications: from wallets to decentralized exchanges.
* The following specification is following the ERC20 standard introduced in Ethereum for fungible tokens.
* This standard is proven to be working and we think we can leverage of using it. It will also help us with interoperability and easier developers on-boarding as the main differences will be Sophia syntax related.

**There are several implementations available at the moment, which are still in develop progress but the preferred one and used is [this one](https://github.com/mradkov/aeternity-fungible-token/blob/master/contracts/fungible-token.aes).**

After deploying the contract in order to do calls, and in generally to interact with Sophia Smart Contracts is used [@aeternity/aepp-sdk/es/ae/universal](https://github.com/aeternity/aepp-sdk-js/blob/develop/docs/api/ae/universal.md)

Main functions in Waellet that are used are:
* `create_allowance` for creating allowance for `for_account`
* `transfer_allowance` for transferring tokens from `from_account` for `for_account`
* `allowance` for getting the allowed spendable amount from `from_account` for `for_account`
* `allowances` for getting all allowances for the current smart contract
Тo select the fungible token, that user wants to interact with in **Create ** and **Transfer** is also required field.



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
This feature allows the user to send given amount of tokens to website owner. When tip page is opened the url of the visited page is passed to `claim` method of the [Waellet Tipping Contract](https://github.com/waellet/waellet-contracts/blob/master/contracts/waellet-tip.aes). Sending the selected tip is also a call to the [Waellet Tipping Contract](https://github.com/waellet/waellet-contracts/blob/master/contracts/waellet-tip.aes)