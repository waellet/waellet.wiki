In the extension there is 3 types of accounts - hdwallet accounts, leger accounts and airgap accounts. 
In the account page there is info about the selected account - public key, account balance, fiat rate in USD and EUR of the balance, latest 3 transactions.

When visiting Account page polling interval is started which fetch data for transaction on every 2500ms. When selecting different account all information in Account page is change corresponding to the selected account.

All accounts in Waellet are derived from the derivation path:

`m/44H/457H/${account_index}H/0H/${address_index}H`


# Manage Accounts
In manage accounts user can derive new public keys from the private key. User also can set names to the accounts. All added accounts are saved in the storage. 
## Deriving accounts from same private key for HdWallet accounts
For deriving accounts [hd wallet](https://github.com/aeternity/hd-wallet-js) library is used.

Three methods from this library are used
* `generateHDWallet` with this method by given private key Hd Wallet object is created
``` javascript
export const generateHdWallet = (seed) => {
    
    if(typeof seed == 'string' ) {
        seed = Buffer.from(seed,'hex');
    }

    return generateHDWallet(seed);
}
```
* `getKeyPair` and `derivePathFromKey`
``` javascript
export const getHdWalletAccount = (wallet, accountIdx = 0) => {
    
    if(wallet.chainCode.constructor !== Uint8Array) {
        wallet = JSON.parse(JSON.stringify(wallet));
        wallet = {
            chainCode:new Uint8Array(new Uint8Array(Object.values(wallet.chainCode))),
            privateKey:new Uint8Array(new Uint8Array(Object.values(wallet.privateKey)))
        }
    }
    
    const keyPair = getKeyPair(derivePathFromKey(`${accountIdx}h/0h/0h`, wallet).privateKey);

    return {
        ...keyPair,
        idx:accountIdx,
        address: Crypto.aeEncodeKey(keyPair.publicKey)
    };
}
```
## Adding Ledger account
When clicking Add Ledger Account button from account menu, if there are no ledger accounts in the wallet, page with Ledger setup is displayed. At the end of the page button for adding Ledger account is present. When click the button method `getAddress` from LedgerBridge class is called. This method request access from Ledger device for given account. To add the requested account, confirmation from Ledger device is required. 

If there are ledger accounts added, when clicking Add Ledger Account button, directly confirmation from Ledger device is required
## Adding AirGap account

# Send
From Account page Send functionality can be accessed. To send tokens to someone the public key/registered name of the recipient have to be specified. There is option for quick choose subaccount address. After entering recipient, amount have to selected. If recipient is name, not public key method `getNameEntryByName` is called to retrieve the public key of this name.
``` javascript
let address = await this.sdk.api.getNameEntryByName(this.data.tx.recipientId)
```
Depending of the type of the account which send the token the following 3 workflows are possible:
## Hdwallet Account 
When click the Send button, the extension redirects to sign transaction page. From this page user can confirm or reject the prepared transaction. Also there is option to select custom fee amount. The max fee amount is the max reasonable fee amount. 

The min fee of the transaction is calculated based on the connected network, send amount, transaction type, sender, recipient, etc..

After clicking confirm if everything goes right the transaction is send to the network
## Ledger Account
When click the Send button, the extension redirects to sign transaction page. From this page user can confirm or reject the prepared transaction. Also there is option to select custom fee amount. The max fee amount is the max reasonable fee amount. 

The min fee of the transaction is calculated based on the connected network, send amount, transaction type, sender, recipient, etc..

After clicking confirm transaction request send to ledger. When transaction is confirmed from the Ledger, signed tx is returned to the extension. The extension send the signed transaction to the network. If transaction confirmation fails, appropriate error message is shown.

For more info about Ledger communication [click here](https://github.com/waellet/waellet/wiki/Ledger-Communication)

## AirGap Account
With predefined access for using the browser camera users can scan qr code to sign transaction with their AirGap Account in another offline device.

**Exception: Camera is currently unavailable in Mozilla Firefox browser.**

When click the Send button, the extension redirects to sign transaction page. From this page user can confirm or reject the prepared transaction. Also there is option to select custom fee amount. The max fee amount is the max reasonable fee amount. 

The min fee of the transaction is calculated based on the connected network, send amount, transaction type, sender, recipient, etc..

After clicking confirm transaction the user is redirected to page where is generated qr code with the transaction details. With the AirGap Scanner user has to scan this qr code. Next step is to scan the AirGap generated qr code for confirmation with the extension camera. That's how signed tx is returned to the extension. The extension send the signed transaction to the network. If transaction confirmation fails, appropriate error message is shown.
The url for the qr codes are Crypto encoded. 

For more info about AirGap functions - _utils/airGap.js_

For generating the qr code is used [qrcode.vue library](https://www.npmjs.com/package/qrcode.vue)
For scanning the qr code is used [vue-qrcode-reader library](https://github.com/gruhn/vue-qrcode-reader)
## Send when selected token is not AE
When the selected token is some fungible token, the send flow is a bit different. Transaction which is made for send fungible token is not send tx, but contract call tx. Method `transfer` from fungible token contract is called