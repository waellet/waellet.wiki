# Used APIs

## Aeternity SDK

## Aeternity Middleware

## https://etherscamdb.info/api/
This API is used to detect phishing and scammy websites. When visiting webpage request to API is made with the host of the  visited page. If the API returns response that this host is marked as scammy, the extension redirect to page which explains the possible security risks of visiting this page and allowing the user to continue at own risk

## https://www.coingecko.com/en/api



# Generating waellet worflow
When user install extension for first time or delete the data of the extension, there is option to generate new waellet.
The workflow of generating wallet is:
1. Enter password with which you can access your wallet after logout, encrypt and decrypt your private key
2. After entering password 12 word mnemonic phrase is generated using [bip39 library](https://www.npmjs.com/package/@aeternity/bip39)

# Authentication workflow

# Import workflow