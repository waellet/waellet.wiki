# Ledger Communication flow
Because extensions have limited access to browser features, there's no easy way to interact wth the Ledger Hardware wallet from the Waellet extension.
Waellet implements a workaround to those restrictions by injecting an iframe to the pages of the extension (which is hosted [here](https://waellet.com/ledger.html))

The iframe is allowed to interact with the Ledger device (since U2F requires SSL and the iframe is hosted under https) using the library from LedgerJS [hw-transport-u2f](https://github.com/LedgerHQ/ledgerjs/tree/master/packages/hw-transport-u2f) and library from [æternity ledger app api](https://github.com/aeternity/ledger-app-api) and establishes a two-way communication channel with the extension via postMessage.