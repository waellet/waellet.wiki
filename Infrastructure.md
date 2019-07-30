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
3. The mnemonic phrase is showed and the user have to write down the phrase
4. Then the user need to confirm the phrase by entering it in the same order
5. After entering the correct order of the phrase, seed (private key) is generated from the mnemonic
6. The private key is encrypted with the entered password from step 1 
7. Encrypted private key is stored in the storage of the extension
8. A flag in the storage is raised, which indicates that the user is logged in


# Authentication workflow

# Import workflow