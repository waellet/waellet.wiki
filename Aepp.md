[Soon to be **deprecated** in favor of [AEX2](https://github.com/aeternity/AEXs/blob/master/AEXS/aex-2.md) RPC communication]
---

When a webpage is opened the extension is injecting an `Aepp` object in it. Using this object, you can communicate with the extension - send AE, calling contract methods, etc
In order for a webpage (assuming but not limited to decentralized application) wants to interact with the waellet extension it needs to perform 2 steps.

## Aepp.request.connect

First, the page should ask the user for confirmation and authorization of the connection.
Example call for connection authorization:

**Example**

```javascript
Aepp
.request
.connect()
.then(result => console.log(result))
```

**Result (promise):**

if the connection is canceled:

```json
{
  "error": {
    "code": 1,
    "data": {
      "request": {}
    },
    "message": "Connection canceled"
  },
  "id": "0effd9f9-0521-4788-9818-ed7d86b0d9b2",
  "jsonrpc": "2.0",
  "method": "aeppMessage",
  "resolve": true
}
```

if the connection is established:
```json
{
  "id": "452d74d1-a25f-4635-b497-6b5165714108",
  "jsonrpc": "2.0",
  "message": "Connection established",
  "method": "aeppMessage",
  "resolve": true
}
```
## Aepp.request.sign
The page can invoke a transaction signature request from the user like so:

| Param | Type | Default |
| --- | --- | --- |
| [options] | `Object` | <code>{}</code> |
| options.recipientId | `String` |  |
| options.amount | `Int` |  |

**Example**

```javascript
Aepp
.request
.sign({
  recipientId: "ak_2DDLbYBhHcuAzNg5Un853NRbUr8JVjZeMc6mTUpwmiVzA4ic6X",
  amount: 0.01
})
.then(result => console.log(result))
```

**Result (promise):**

if the transaction is successful:

```json
{
  "id": "b6d75a54-111d-4835-88f3-ba5ff4399285",
  "jsonrpc": "2.0",
  "method": "aeppMessage",
  "params": {
    "blockHash": "mh_2WciMwpAMjcC9mwyoP9hUvwJMR8yhGNQdErJxf4WPxcR5n4A8V",
    "blockHeight": 116966,
    "hash": "th_4rA8txtFUfqxnCCWyepVxUSJ2vr9NETchXN3yP9JcWeCAqVm7",
    "tx": {
      "amount": "1000000000000000",
      "fee": 17900000000000,
      "nonce": 699,
      "payload": "ba_Xfbg4g==",
      "recipientId": "ak_2dY7HSsxH3yGL5j7mNvYYjFGTZwqtLNyoLSSaymn1wLKFSneeQ",
      "senderId": "ak_2dY7HSsxH3yGL5j7mNvYYjFGTZwqtLNyoLSSaymn1wLKFSneeQ",
      "type": "SpendTx",
      "version": 1
    }
  },
  "resolve": true
}
```

If the transaction failed appropriate error message is returned

```json
{
  "error": {
    "code": 1,
    "data": {},
    "message": "Transaction rejected by user"
  },
  "id": "b2f48ff8-38a5-496f-8332-486f91a454c4",
  "jsonrpc": "2.0",
  "method": "aeppMessage",
  "resolve": true
}
```

# Contract interaction

There are two methods available for interacting with а smart contract: `contractCallStatic` and `contractCall`. The first method is used to call non-stateful methods (doesn't modify the state of the contract, or in other words - read-only) and the second is used to call stateful methods (modify the state of the contract, in other words, they are persisting some data on-chain).

## Aepp.request.contractCallStatic

| Param | Type | Default |
| --- | --- | --- |
| [options] | `Object` | <code>{}</code> |
| options.source | `String` |  |
| options.address | `String` |  |
| options.method | `String` |  |
| [options.params] | `Array` |  |

**Example**

```javascript
Aepp
.request
.contractCallStatic({
  source: "Contract Source Code",
  address: "Deployed contract address",
  method: "Contract method",
  params: []
})
.then(result => console.log(result))
```

**Result (promise):**

If the call succeeded, the result object is returned with the information about the transaction. In `decoded` property is the decoded value from `result.returnValue`
```json
{
    "decoded": "None",
    "id": "ec21c7f0-2375-4c43-bcd5-5a87259f10f5",
    "method": "aeppMessage",
    "resolve": true,
    "result": {
        "callerId": "ak_2dY7HSsxH3yGL5j7mNvYYjFGTZwqtLNyoLSSaymn1wLKFSneeQ",
        "callerNonce": 701,
        "contractId": "ct_Ko4EJYi8iL6U49hpEVdink5oosztBoj3gMfskZAvd28k24wP1",
        "gasPrice": 1000000000,
        "gasUsed": 2199,
        "height": 117018,
        "log": [],
        "returnType": "ok",
        "returnValue": "cb_AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAE/6D2E="
    }
}
```

If the call failed appropriate error message is returned
```json
{
  "error": {
    "code": 1,
    "data": {
      "request": {}
    },
    "message": "Invalid contract interface"
  },
  "id": "f00ac8d0-e122-458b-abf6-637d04b12a19",
  "jsonrpc": "2.0",
  "method": "aeppMessage",
  "resolve": true
}
```

## Aepp.request.contractCall

| Param | Type | Default |
| --- | --- | --- |
| [options] | `Object` | <code>{}</code> |
| options.source | `String` |  |
| options.address | `String` |  |
| options.method | `String` |  |
| [options.params] | `Array` |  |
| [options.options] | `Object` | <code>{fee, ttl, gas, amount, deposit }</code> |

**Example**

```javascript
Aepp
.request
.contractCall({
  source: "Contract Source Code",
  address: "Deployed contract address",
  method: "Contract method",
  params: [],
  options: { amount: 1000000000000000000 }
})
.then(result => console.log(result))
```
**Result (promise):**

The responses in this method are the same as in `contractCallStatic` method.

## Aepp.get.address

To get the current active address one could request it like this:

```javascript
Aepp
.get
.address()
.then(result => console.log(result))
```

**Result (promise):**
```javascript
{ 
   "address": "ak_2dY7HSsxH3yGL5j7mNvYYjFGTZwqtLNyoLSSaymn1wLKFSneeQ",
   "id": null,
   "jsonrpc": "2.0",
   "method": "aeppMessage",
   "resolve": true
}
```
# Aepp communication workflow

The communication between an Aepp and the Waellet goes as follows:
1. The content script is injected in every web page (`inject.js`).
2. The content script exposes the Aepp object in the window object of every web page (`aepp.js`).
3. When method from the Aepp object is called, post message with data is sent to the content script, then a message listener is registered which is waiting for a response. All of the Aepp methods return Promise. The promise is resolved when message listener fires. Every Aepp method invocation contains unique identifier.
4. In the content script, there is a message listener which listen for messages from Aepp. When receiving a message from Aepp, the content script sends message to the background script `background.js`. The content script is waiting for a response from the background script.
5. In background script based on the method, a popup is opened and the connection between the background script and the popup is established. Also in background script listener for messages from popup is registered.
6. When some action in popup happens - e.g. tx confirm, tx reject, the popup sends the data to the background script.
7. In background script message listener fires and resolves the send message from the content script
8. In content script when send message action is resolved, the method which invoked the request receives post message
9. In the Aepp method, message listener is fired and if the received request identifier match the created identifier when the method was created, then the Promise is resolved.