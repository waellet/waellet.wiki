## How to interact with wallet from aepp

This guide describing the process of building Aepp that interacts with wallet.

### First we need to install sdk 
You can find guide here: https://github.com/aeternity/aepp-sdk-js#1-install-sdk

### Then we need to initialize `RpcAepp` stamp

```js
import { RpcAepp } from '@aeternity/aepp-sdk/es'

const NODE_URL = 'https://sdk-testnet.aepps.com'
const COMPILER_URL = 'https://latest.compiler.aepps.com' // required for using Contract

const = await RpcAepp({
 name: 'AEPP',
 nodes: [{ name: 'Testnet', instance: await Node({ url: NODE_URL, internalUrl: NODE_URL }) }],
 compilerUrl: COMPILER_URL,
 // call-back for update network notification
 onNetworkChange (params) {
   if (this.getNetworkId() !== params.networkId) alert(`Connected network ${this.getNetworkId()} is not supported with wallet network ${params.networkId}`)
 },
 // call-back for update address notification
 onAddressChange:  async (addresses) => {
   this.pub = await this.client.address()
   this.balance = await this.client.balance(this.pub).catch(e => '0')
   this.addressResponse = await errorAsField(this.client.address())
 },
 // call-back for update address notification
 onDisconnect (msg) {
 }
})
// Start looking for wallets
await this.scanForWallets() // Start looking for new wallets
```