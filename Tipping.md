# Tipping

One of the features waellet allows is sending value to any URL on the web. This is done using smart contracts and oracles in on aeternity blockchain.

## Architecture

```text
           +-----------------+
           |                 |
+----------+   waellet       +-----------+
|          |                 |           |
|          +-----------------+           |
|                                        |
|    +------------------------------+    |
|    |                              |    |
|    |  tipping contract            |    |
|    |                              |    |
|    |  +----------+  +----------+  |    |
|    |  | tip()    |  | claim()  |  |    |
+------->          |  |          <-------+
     |  +----------+  +----+-----+  |
     |                     |        |
     +------------------------------+
                           |
                           |
                           v
                      +----+-----+
                      |          |
                      |  oracle  |
                      |          |
                      +----------+

```

## Workflow

Waellet is calling the tip jar smart contract's methods in order to provide this decentralized (semi-trusted) value transferring in a simple manner as possible.

When user wants to send value to a given URL the `tip()` method is being called passing the given value, URL and optionally a note:

```sophia
  payable stateful entrypoint tip (url: string, note: option(string)) : unit =
    put(state{ tips[(url, size(url))] = new_tip(url, note),
               tips_flat[url = 0] @ n = n + 1 })
    Chain.event(TipReceived(Call.caller, Call.value, url))
```

When a user wants to claim

### Tip




In order to send value in the form of a tip to a given URL, you need to go to the `Utilities > Tip website` and scroll to the `Send a tip` section.

![image](https://user-images.githubusercontent.com/13139371/71557447-043b4e80-2a4f-11ea-9314-6936b6283fd6.png)

Add the amount that you want to send and optionally put a tip-note in the text field.

![image](https://user-images.githubusercontent.com/13139371/71557454-259c3a80-2a4f-11ea-927f-be648d2178cf.png)

![image](https://user-images.githubusercontent.com/13139371/71557470-61370480-2a4f-11ea-91b9-f4edf358ec45.png)
![image](https://user-images.githubusercontent.com/13139371/71557498-a65b3680-2a4f-11ea-8dc9-2358644ec4ef.png)

![image](https://user-images.githubusercontent.com/13139371/71557520-defb1000-2a4f-11ea-84c0-f756f6619b6f.png)

### Claim

In order to claim tips for certain URL one needs to provide public key somewhere in the DOM of the page for this URL.

The waellet extension will verify whether a public key is present there and if it is matching the current logged account making the Claim button active.

The Claim button is initiating a contract call to the tipping contract's `claim()` method - which will verify and transfer the tips value.