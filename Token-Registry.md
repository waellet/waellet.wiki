# Token Registry

This is a system smart contract which is publicly available for everyone to use.

The TokenRegistry contract will be used for displaying all the tokens available on aeternity blockchain with the relevant information - `total_supply`, `balances`, `owners`, `meta_info`, etc.

The waellet will be auto fetching the user balances without the need of manually entering the address for each contract.

# Contract interface and implementation

```javascript
contract Token =
  record meta_info =
    { name : string
    , symbol : string
    , decimals : int }
    
  entrypoint meta_info : () => meta_info
  entrypoint total_supply : () => int
  entrypoint owner : () => address
  entrypoint balances : () => map(address, int)
  entrypoint balance : (address) => option(int)
  entrypoint transfer : (address, int) => ()

contract TokenRegistry =
  record state = { tokens: map(Token, Token.meta_info) }
 
  stateful entrypoint init() = { tokens = {} }
  
  stateful entrypoint add_token(token : Token) : () =
    put(state{ tokens[token] = token.meta_info() })

  entrypoint get_all_tokens() : map(Token, Token.meta_info) = state.tokens

  entrypoint get_token_meta_info(token : Token) : Token.meta_info = token.meta_info()
  entrypoint get_token_balances(token : Token) : map(address, int) = token.balances()
  entrypoint get_token_balance(token : Token, account: address) : option(int) = token.balance(account)
  entrypoint get_token_owner(token : Token) : address = token.owner()
  entrypoint get_token_total_supply(token : Token) : int = token.total_supply()
```

Source code: [waellet/token-registry](https://github.com/waellet/waellet-contracts/blob/master/contracts/token-registry.aes)

# Contract addresses

| Network | Contract address |
| :--- | :--- |
| Mainnet | ct_UAzV9RcXEMsFcUCmrPN4iphbZroM7EHk3wvdidDYgZGGBo3hV |
| Testnet | ct_UAzV9RcXEMsFcUCmrPN4iphbZroM7EHk3wvdidDYgZGGBo3hV |
