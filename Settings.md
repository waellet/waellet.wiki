# General settings
## Register Name
With AENS user can be recognized not by public key, but with name similar to domain name. 
With Register Name feature user can claim name for the particular account. The process of registering name is:
1. Name Preclaim Transaction with the selected name is send to the network
2. After preclaiming name, name claim transaction is send. This transaction reserve the name, but the name is not registered yet. 
3. After the claim transaction is mined the user have to sign name update transaction which finalize registration of the name. 
Because claim transactions can be slow, after sending claim transaction an interval is started that check if the transaction is mined. When the transaction is mined signing update transaction is required

All registered AENS names are fetched from the [Aeternity Middleware](https://github.com/aeternity/aepp-middleware)
## Language change
Feature to change the language of the extension. All language strings are saved in language json file with the corresponding keys
# Advanced settings
## Export keystore
This feature allows the user to export the encrypted private key (keystore)
# Security & Privacy
## Privacy Data
From this section all connected hosts by `Aepp.request.connect()` can be removed. This will lead to requesting connection from all Aepps over again.
## Reveal Private Key
Private key in plain text can be exported from here. The user need to specify the password with which the private key is encrypted. When password is entered the encrypted private key saved in the storage is decrypt with the given password