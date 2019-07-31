All transactions in transaction history are fetched from Aeternity Middleware. 
There several types of transaction supported in Waellet
* Spend Tx
* Contract Create Tx
* Contract Call Tx
* Name Claim Tx
* Name Preclaim Tx
* Name Update Tx

In transactions history page there are several things that happens in the background
* Polling interval which checking for new transactions
* Action watching for changes in the selected public address
* Action watching for changes in network
* Action watching for changes in selected token

All this actions leads to updating the list of transactions

There is different filters that can be applied in transactions history page