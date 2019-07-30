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
8. A flag in the storage is raised, indicating that the user is logged in

_For deriving public keys from the created private key [Aeternity HD wallet library](https://github.com/aeternity/hd-wallet-js) is used_

# Authentication workflow

If there is an encrypted private key present in the browser storage:

1. User is already logged in:
- A flag is raised in the browser storage, indicating that the user is logged in.
- When opening the extension the user is redirected directly to account page.
2. User is not logged in, or the flag equals `false` or is there is no flag in the storage.
- The user is prompted to enter the password used to encrypt the private key.

On user password entry, an attempt to decrypt the encrypted keystore object (containing the public/private keypair) stored in the browser is made. 
* If it's decrypted successfully, it means that the user entered the correct password, and extension redirects the user to account page.
* If the keystore is not decrypted successfully with the entered password, authentication is not possible and the user cannot unlock this wallet.

```
        +---------------------+
        |                     |
        |  storage            |
        |                     |
        |    +-----------+    |
        |    | encrypted |    |
        |    | keypair   |    |
        |    +-----------+    |
        |          |          |
        |          |          |
        |          |          |
        |          |          |
        |          v          |
        |    +-----------+    |
        |    |   logged  |    |
     +------ Y   in      N ------+
     |  |    |   flag    |    |  |
     |  |    +-----------+    |  |
     |  |                     |  |
     |  +---------------------+  + <-----+
     |                           |       |
     v                           |       |
+---------+   correct      +-----v----+  |
| account |   password     | password |  |
| page    | <------------- Y prompt   N -+
|         |                |          |
+---------+                +----------+

```

# Import workflow
## Import from private key
## Import from keystore.json
## Import from seed phrase

_For encrypt and decrypt the private key [argon browser library](https://github.com/antelle/argon2-browser) and Aeternity SDK keystore are used_