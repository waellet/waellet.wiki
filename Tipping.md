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

![image](https://user-images.githubusercontent.com/13139371/71557447-043b4e80-2a4f-11ea-9314-6936b6283fd6.png)
![image](https://user-images.githubusercontent.com/13139371/71557454-259c3a80-2a4f-11ea-927f-be648d2178cf.png)

![image](https://user-images.githubusercontent.com/13139371/71557470-61370480-2a4f-11ea-91b9-f4edf358ec45.png)
![image](https://user-images.githubusercontent.com/13139371/71557498-a65b3680-2a4f-11ea-8dc9-2358644ec4ef.png)

![image](https://user-images.githubusercontent.com/13139371/71557520-defb1000-2a4f-11ea-84c0-f756f6619b6f.png)

### Claim