# Ledger Communication flow
Because extensions have limited access to browser features, there's no easy way to interact wth the Ledger Hardware wallet from the Waellet extension.
Waellet implements a workaround to those restrictions by injecting an iframe to the pages of the extension (which is hosted [here](https://waellet.com/ledger.html))

The iframe is allowed to interact with the Ledger device (since U2F requires SSL and the iframe is hosted under https) using the library from LedgerJS [hw-transport-u2f](https://github.com/LedgerHQ/ledgerjs/tree/master/packages/hw-transport-u2f) and  [æternity ledger app api](https://github.com/aeternity/ledger-app-api) library and establishes a two-way communication channel with the extension via postMessage.

The flow goes like this:
1. Iframe is injected in the extension
2. When extension need to request ledger postmessage to the iframe is send. Also message listener is registered in the extension to wait response from the iframe
3. The iframe handles the request and sends postmessage to the extension (parent window)
4. Promise is resolved with the data  send from the ledger device