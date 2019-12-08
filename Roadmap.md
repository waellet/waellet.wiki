This is the roadmap of features we plan to include in the waellet extension.

Note: The roadmap is still work-in-progress and could be not up-to-date with the recent developments.

## What's been done so far

<details close>
<summary>Research phase</summary>
<br>

- [x] research MetaMask
- [x] research other open-source browser wallets/extensions
- [x] plan and reason the work further
</details>

<details close>
<summary>Alpha release</summary>
<br>

- [x] create a simple extension
- [x] connect to aeternity blockchain via the SDK in the extension
- [x] generate wallet functionality
- [x] basic user interface showing the address balance
- [x] sign a transaction (spendtx)
- [x] receive UI (QR code)
</details>

<details close>
<summary>First beta release</summary>
<br>

- [x] generate multiple addresses
- [x] feature to import private key/seed phrase
- [x] switch between different networks (eg. testnet, mainnet)
- [x] switch between accounts
</details>

<details close>
<summary>Release v1</summary>
<br>

- [x] bugfixing and improvements after testing
- [x] transaction history
- [x] tx history filtering
- [x] UI/UX improvements
</details>

<details close>
<summary>Further improvements</summary>
<br>

- [x] fungible token balances
- [x] AENS naming system integration
- [x] contracts and accounts
</details>

## Planned and working on

<details closed>
<summary>Aepps integration</summary>
<br>

- [x] `Aepp{}` object injection
- [x] AEX-2 Compatibility (compatible with sdk-js v7.0.0)
  - [ ] new interface for `aepp` and `wallet` requests via postMessage [work in progress]
- [ ] Support more operations
- [ ] Oracle/State channels/GA interactions
- [ ] Events log request
- [ ] Events queries and filtering.
- [ ] Utilities
- [ ] Modules
</details>

<details closed>
<summary>Tipping</summary>
<br>

- [ ] Oracle dispute mechanism [could later be standardized as an **AEX**] - while working on the oracle service used for the domain verification in waellet-tip smart contract, we found an issue with the trustworthiness of the information provided by the oracle. There could be malicious oracles involved and furthermore oracles not acting maliciously could be misled by network manipulation such as router/ISP DNS. We got into the issue further and decided to implement a dispute mechanism allowing other participants to start a dispute against the information presented by an oracle if they think it could be biased/forged/modified. More info and implementation details will be available in the waellet documentation. [work in progress]

- [x] functionality to tip a website
- [x] functionality to claim ownership over a website
- [ ] tip a twitter tweet [work in progress]
- [ ] tipping button - `Pæy` & `Tip` button snippets (allowing people to embed payment and tip requests)- Develop payment and tipping code snippets and embeddable buttons that creators of digital content can embed into their webpages requesting payment or receiving donations in AE.
- [ ] Tip with a custom token (allow tips with fungible/non-fungible tokens) - Besides aeons, the tipping functionality should also be upgraded to supporting multiple tokens such as AEX-9 compatible fungible tokens as well as non-fungible tokens for its operation.
- [ ] AENS tipping support
</details>

<details closed>
<summary>Oracles</summary>
<br>

Oracles as first-objects in the protocol layer are one of the unique features that aeternity offers its users. We want to lower the gap of using them via waellet.

- [ ] Register an oracle - Waellet will provide an easy way for registering an oracle.
- [ ] Operate an oracle - After registering an oracle one should also operate it - provide data for the requested queries. Depending on the registered oracle, waellet will give its users/oracle operators the ability to answer queries.
- [ ] Query an oracle - It should be pretty easy for one to query an oracle.
- [ ] Curated list of available oracles (handy while development) - This will allow for users to see a list with the available registered oracles as well as the details needed for their usage, such as fee, query format, answer format, etc.
- [ ] Contract-based oracle rating registry - We want to develop a smart contract-based rating board where every user of an oracle can provide feedback.
</details>

<details closed>
<summary></summary>
<br>


</details>

<details closed>
<summary></summary>
<br>


</details>

## Further down the road

<details closed>
<summary>More future improvements</summary>
<br>

- [ ] social recovery
- [ ] key allowances
- [ ] multi factor auth
- [ ] batch transactions
</details>

<details closed>
<summary>Interoperability</summary>
<br>

Interface for integration with decentralized exchanges. 
We plan to evolve waellet to be more compatible with different standards in order to acquire deeper interoperability with different blockchain networks, making it a one-stop wallet for every blockchain operation.

- [ ] integration with [WeiDex](https://weidex.market).
</details>

<details>
<summary>UI/UX Improvements</summary>
<br>

- [ ] Coloring scheme
- [ ] Components customization
- [ ] Gernerally better user experience
- [ ] Port to desktop app (electron)
</details>