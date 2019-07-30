# Fungible tokens
This feature allows the user to add custom tokens and deploy their own Fungible tokens
## Add Fungible Token
To add Fungible Token you need to specify - address of deployed Fungible token contract, token symbol and token precision. When address is entered method `meta_info` from the contract is called. If response is return the entered address is valid Fungible token contract and the user add this token 