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

### Tip

### Claim