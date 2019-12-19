This is our vision for the waellet development further combined with our efforts contributing to the whole aeternity ecosystem.

This document aims to outline what development, improvements, and additional features we want to implement in the waellet and the vision we have for it in the future.

Note: The roadmap is still work-in-progress and could be not up-to-date with the recent developments. Please also keep in mind that for every new feature we implement tests and documentation should also be developed and maintained, so the maintenance of this steadily becomes incremental after every new feature - be patient.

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

<details open>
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

<details open>
<summary>AENS</summary>
<br>

- [x] Preclaim name
- [x] Claim name
- [x] List active auctions
- [x] Bid for name
- [ ] Transfer name
- [ ] Set pointer
- [ ] Extend name
- [ ] Watch/notify auction
- [ ] Keep track of your AENS names (expiring dates etc.) - after introducing this change for the AENS names it will become harder for one to track which of their AENS names expire when, so waellet is planned to provide a nice interface for keeping track of this.
- [ ] Sub AENS names support - AENS will also give the ability to use sub-names in the future (similar to sub-domains), so we will develop an interface for using them (such as assigning them to address/contract/oracle, etc.)
</details>

<details open>
<summary>Fungible tokens</summary>
<br>

Deployment of a mint/burn-able tokens (or any other from the extensions - see aex9) - Deploy different AEX-9 standard supported fungible-token (e.g. token with fixed `total_supply`, mint/burn-able token, token with allowances, and more token extensions.)

- [x] deploy aex9 token (currently only full with mint and burn)
- [x] FT contract registry
  - [x] AEVM support
  - [x] FATE support
- [x] interface for mint
- [x] interface for burn
- [x] add a token from address
- [x] add a token to the FT registry contract
- [ ] interface for customizing extensions
- [x] extract FT logic to library for reuse
- [ ] simplifying the token deployment
</details>

<details open>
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

<details open>
<summary>State channels</summary>
<br>

- [x] Open a channel directly trough the browser extension
- [ ] State channel parameters and customization
- [ ] List open channels
- [ ] Rejoin a channel - when opening a channel a `secret` and `channel_id` is given to the user, there should be some mechanism allowing easy rejoining without compromising the security
- [ ] Select custom node for opening SC
            
**Note: Currently the node which is currently waellet connected to is used for SC operations. the future performance is dependant on the light-client implementation
         
</details>

<details open>
<summary>Oracles</summary>
<br>

Oracles as first-objects in the protocol layer are one of the unique features that aeternity offers its users. We want to lower the gap of using them via waellet.

- [ ] Register an oracle
- [ ] Operate an oracle - After registering an oracle one should also operate it - provide data for the requested queries. Depending on the registered oracle, waellet will give its users/oracle operators the ability to answer queries.
- [ ] Query an oracle - It should be pretty easy for one to query an oracle.
- [ ] Curated list of available oracles (handy while development) - This will allow for users to see a list with the available registered oracles as well as the details needed for their usage, such as fee, query format, answer format, etc.
- [ ] Contract-based oracle rating registry - We want to develop a smart contract-based rating board where every user of an oracle can provide feedback.
</details>

<details open>
<summary>Governance Voting integration</summary>
<br>

- [ ] Voting proposals - develop an interface and integrate the governance vote proposals. Allow users to create polls/votes with all the additional details needed.
- [ ] Voting delegations - The emergence of these governance votings will require more time to be spent casting votes and making decisions by the users, so this will allow for the user to delegate their vote to somebody else to do this on their behalf.
</details>

<details open>
<summary>Generalized accounts (GA)</summary>
<br>

- [ ] Functionality/ability to switch to generalized account - we will provide a set of pre-defined generalized accounts templates for usage where no custom and more complex logic is required. We will handle the most wide-spread cases such as Auth and more. 
- [ ] Deploy custom GA functionality - provide the flexibility to deploy a custom GA functionality while switching your account to GA.
- [ ] Pre-defined library with simple GAs to reuse
</details>

## Further down the road

<details open>
<summary>Security audit</summary>
<br>

We need to pass through a security audit and fix the security findings if any.
</details>

<details open>
<summary>More future improvements</summary>
<br>

- [ ] social recovery
- [ ] key allowances
- [ ] multi factor auth
- [ ] batch transactions
</details>

<details open>
<summary>Interoperability</summary>
<br>

Interface for integration with decentralized exchanges. 
We plan to evolve waellet to be more compatible with different standards in order to acquire deeper interoperability with different blockchain networks, making it a one-stop wallet for every blockchain operation.

- [ ] integration with [WeiDex](https://weidex.market).
</details>

<details open>
<summary>UI/UX Improvements</summary>
<br>

- [ ] Coloring scheme
- [ ] Components customization
- [ ] Gernerally better user experience
- [ ] Port to desktop app (electron)
</details>