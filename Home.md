# Filecoin Community Resources
This page lists resources, tooling, and other community projects to aid in installing, using & building on Filecoin.

  - [1. Join a Network](#1-join-a-network)
  - [2. Network Status](#2-network-status)
  - [3. APIs & Developer Tools](#3-apis--developer-tools)
  - [4. Mining](#4-mining)
  - [5. Wallets](#5-wallets)

## About the Protocol
- [Filecoin Specification](https://spec.filecoin.io/)
- [Filecoin Docs](https://docs.filecoin.io)
- [Engineering Filecoin's Economy](https://filecoin.io/2020-engineering-filecoins-economy-en.pdf) - see page 12 for the Fil+ verified data program that earns 10x in miner rewards
- [Filecoin Youtube channel](https://www.youtube.com/channel/UCPyYmtJYQwxM-EUyRUTp5DA)

## 1. Join a Network

Resources for setting up Filecoin and connecting to a network.

  - [network.filecoin.io](https://network.filecoin.io) - network overview
  - [mainnet status](https://filecoin.statuspage.io/)

Node Implementations
  - [Lotus](https://github.com/filecoin-project/lotus) - _**Recommended**_ - most advanced implementation and [security audited](https://spec.filecoin.io/#section-intro.implementations-status) 
  - Other implementations in progress:
     - [Fuhon](https://github.com/filecoin-project/cpp-filecoin) - C++
     - [Forest](https://github.com/ChainSafe/forest) - Rust
     - [Venus](https://github.com/filecoin-project/venus) (formerly go-filecoin)

#### Testnet
  - See [**Join the Network** in Filecoin Docs](https://docs.filecoin.io/build/onboard-testnet/#join-the-testnet) for more info

#### Shared Devnets
  - [**network.filecoin.io**](https://network.filecoin.io)
      - list of all current Filecoin networks including devnets optimized for testing
      - **Calibration** is the largest testnet
      - **Nerpa** is a devnet for developers with smaller 512MB sectors that can seal in ~25 min - [#fil-net-nerpa-announce](https://filecoinproject.slack.com/archives/C016VJSJNTH) in [Filecoin Slack](filecoin.io/slack) 
      - **Butterfly** is a devnet for protocol engineers testing latest code and may be reset at any time - [#fil-net-butterfly-announce](https://filecoinproject.slack.com/archives/C016VJSJNTH) in [Filecoin Slack](filecoin.io/slack)

#### Local Devnets (on your local machine)
   - See [**Run a Local Devnet** in Filecoin Docs](https://docs.filecoin.io/build/local-devnet/)
   - Or [Textile's Local Devnet with mocked sectorbuilder](https://docs.textile.io/powergate/localnet/#localnet-with-lotus-client)
       - has a mocked sectorbuilder for faster API usage and deal confirmation


#### Containers & Virtualization
  - Docker Hub images:
    - https://hub.docker.com/r/openworklabs/lotus
    - https://hub.docker.com/r/ognots/lotus
    - https://hub.docker.com/r/textile/lotus

#### Multi-Node endpoint hosting scripts 
  - For running a node cluster of Lotus JSON RPC API endpoints
  - https://github.com/openworklabs/filecoin-chart (k8 cluster)
  - https://github.com/openworklabs/filecoin-docker

#### Filecoin RPC Proxy Cache

  - [filecoin-rpc-proxy](https://github.com/protofire/filecoin-rpc-proxy) - cache any [JSON RPC API](https://docs.filecoin.io/reference/lotus-api/) request to reduce request load

## 2. Network Status

Tools and resources to check status & details for the network & chain.

#### Network Stats
- [Network Stats Dashboard](https://stats.testnet.filecoin.io/) - uses Grafana + InfluxDB

#### Block Explorers

- [Filfox](https://filfox.io/)
- [Filscan.io](https://filscan.io)
- [Filscout.io](https://filscout.io)
- [Filplorer](https://filplorer.com/)
- [1475 Explorer](https://1475ipfs.com/#/blockBrowser)

--

- [Calibration Testnet Filscan](https://calibration.filscan.io/)

#### Chain Data & Monitoring

- [SpaceGap](https://spacegap.github.io/)
  - shows storage proof deadlines and sector details for the top 50 miners
- [Filstats.com](https://filstats.com) - general statistics about deals
- [Filstats.io](https://filstats.io) - node telemetry monitoring - add your node!
- [Sentinel](https://github.com/filecoin-project/sentinel) & [Sentinel-Visor](https://github.com/filecoin-project/sentinel-visor) - large network historical data monitoring infrastructure
- [Slate-Sentinel API](https://sentinel.slate.host/)
- [GraphQL Explorer for Filecoin Chain](https://node.glif.io/service/statediff/graphql.html) - see Docs tab for query info
- [Statediff](https://node.glif.io/space07/statediff/rpc/)
  - Uses [filecoin-project/statediff](https://github.com/filecoin-project/statediff) to explore and compare changes to Filecoin chain state
  - Also see [keyko-io/filecoin-verifier-tools](https://github.com/keyko-io/filecoin-verifier-tools) for a JS tool for the state HAMT
- [Gasoline](https://nikkolasg.github.io/gasoline/)
  - Shows the distribution of gas and Tx types in average from the last epochs

#### Chain Ingest Tools
- [Sentinel-Visor](https://github.com/filecoin-project/sentinel-visor) - has custom hooks into the VM of Lotus for parsing chain data
- https://www.npmjs.com/package/filecoin-chaininfo - deals only with data extraction and it can be used by any application
- More links coming soon


#### Storage Status
- [**Filecoin Storage Stats**](https://storage.filecoin.io/)
- [Filstats.com](https://filstats.com/) - general statistics about deals 
- [CID Checker at filecoin.tools](https://filecoin.tools)
  - Shows information about stored CIDs
- [Deals list at filfox.io](https://filfox.info/en/deal)

#### Core Dev Calls (Monthly)
- https://github.com/filecoin-project/tpm - for agenda, notes and recordings


## 3. APIs & Developer Tools

#### API Clients
- [filecoin.js](https://github.com/filecoin-shipyard/filecoin.js) - actively developed higher-level JS library for Lotus JSON RPC API with many convenience features
- [js-lotus-client](https://github.com/filecoin-shipyard/js-lotus-client) - lower-level JS library fo Lotus JSON RPC API
- [lotus JSON RPC Postman sample](https://documenter.getpostman.com/view/4872192/SWLh5mUd?version=latest) - shows wallet calls only
- [filecoin-ruby](https://github.com/subvisual/filecoin-ruby) - interface to lotus Filecoin in Ruby

#### Additional Tools
- [**Powergate**](https://docs.textile.io/powergate/) - leverages IPFS alongside Filecoin for hot storage and retrieval + storage deal helpers deals and more - **_recommended_**

#### Developer Tools
- [js-rle](https://github.com/willscott/js-rle) - RLE+ Spec. Learn about [rle-bitset-encoding in the Filecoin Spec](https://spec.filecoin.io/#section-appendix.data_structures.rle-bitset-encoding)


#### REST Clients
- [Starling Storage REST API + CLI](https://github.com/smalldata-industries/starling-api) - RESTful API + Node.js CLI that simplifies storing data for preservation use cases - visit [Starlingstorage.io](https://starlingstorage.io/)

#### Storage Client Applications
- [**Slate**](https://slate.host/) - **_recommended_**
    - a file-sharing client and network to collect, organize, and link files together 
    - listed on [Product Hunt here](https://www.producthunt.com/posts/slate-f195dcdd-18e2-4dc2-8c70-45208ccbb862)

#### Ecosystem Projects
[Filecoin Ecosystem Map](http://ipfs.io/ipfs/QmQhjHgWzaW7obwDzBnTErQvAJY6cbKu5WUKXBzYPjuxto)
[Awesome Filecoin](https://www.awesomefilecoin.com/) - awesome projects on Filecoin

#### Grant Programs and Accelerators
- [Filecoin Dev Grants](https://filecoin.io/grants) - on-going quarterly waves for open source projects + RFPs
   - now funded by the [Filecoin Foundation](https://fil.org)
- [Huobi-Filecoin Incubation Center](https://filecoin.io/blog/huobi-launches-filecoin-incubation-center/)
- [Filecoin Frontier Accelerator with LongHash](https://filecoin.io/blog/filecoin-frontier-accelerator/) - closed Nov 15, 2020
- [Filecoin Launchpad Accelerator](https://consensys.net/blog/press-release/filecoin-launchpad-accelerator-powered-by-tachyon/) - Fall 2020
- [Apollo - Gitcoin x Filecoin](https://gitcoin.co/blog/apollo/#:~:text=APOLLO%20will%20run%20from%20August,using%20Filecoin%20and%20Web3%20ecosystem) - Summer 2020

Also keep a look out for upcoming Hackathons. Previous ones involving Filecoin included [EthOnline](https://ethonline.org/), [HackFS](https://hackfs.com/), [Spark University Hackathon](https://filecoin.io/blog/spark-university-hackathon/)...


## 4. Mining

#### Dashboards and Reputation Systems
- [SpaceGap](https://spacegap.github.io/)
  - shows storage proof deadlines and sector details for the top 50 miners
- [Codefi Miner Reputation System](https://www.storage.codefi.network/) - best miners, their asking price, deals they’ve completed

#### Miner Tools
- [Filgas.io](https://fgas.io/) - real-time Filecoin mining gas queries
- [Mining Benchmarks](https://filecoin-benchmarks.on.fleek.co/)
- [Lotus Farcaster](https://github.com/s0nik42/lotus-farcaster) - Prometheus, Grafana and Python monitoring dashboard
- [Hactar](https://www.hactar.app/) - analytics for your Filecoin miner node

#### Storage Client / Miner Programs
- [Slingshot Competition](https://slingshot.filecoin.io/) - currently in Phase 2 to store [these curated datasets](https://github.com/filecoin-project/slingshot/blob/master/datasets.md)
- [Filecoin Plus Verified Data Program](https://github.com/filecoin-project/filecoin-plus-client-onboarding) - to incentivize useful storage on Filecoin with a social trust network for verified data. Clients can apply to Notaries to receive DataCap, which can be used to incentivize Miners at 10x to their quality adjusted power - increasing their probability of winning block rewards.


- [Filecoin Discover Store](https://store.filecoin-discover.com/)
    - where Storage miners can buy hard drives with offline data filled with important datasets - ([blog post](https://filecoin.io/blog/offline-data-transfer-for-large-scale-data/))
- [Miner X Fellowship](https://docs.google.com/document/d/1iqZ2xV5tlOJMrPQAg7V1XJQZz6CF1LYDHkwRGtoV5-g/edit) - to support and learn from small-to-medium miner experience

## 5. Wallets

Tools for sending and receiving FIL tokens.
- _Wallets that have had 3rd party security audits of their open source code by a reputable auditor are **recommended**._

- [Ledger HW wallet in Filecoin Docs](https://docs.filecoin.io/get-started/lotus/ledger/#setup-your-ledger-device) - **recommended** - the Ledger Live UI does not have Filecoin support yet but Ledger HW can be used with these Docs + either the Glif web wallet at [Glif.io](Glif.io) or a Lotus node.

- [Glif web wallet](https://github.com/openworklabs/filecoin-web-wallet) - **recommended** - security-audited web wallet that supports sending & receiving FIL, also integrated with a Ledger HW device (uses [filecoin-signing-tools lib](https://github.com/Zondax/filecoin-signing-tools) below) 

- [FilSnap MetaMask Plugin](https://filsnap.netlify.app/) - MetaMask has a new plugin system called [Snaps](https://github.com/MetaMask/metamask-snaps-beta/wiki) currently still in beta that developers can try out
- A [Filecoin lightwallet example is in the Filecoin.js library](https://github.com/filecoin-shipyard/filecoin.js)

#### Other Wallets & Multi-currency Wallets with Filecoin support

(We do **not** know if the wallets below have been security audited so _**please verify these for security and use at your own discretion**_.)
- [Trust Wallet](https://trustwallet.com/) - [open source](https://github.com/trustwallet/wallet-core) on Github, official mobile wallet of Binance
- [ImToken](https://token.im/)
- [MathWallet](https://mathwallet.org/)
- [FilWallet.ai](https://filwallet.ai/)

#### Remote Signing Tools

- [Filecoin Signing Tools](https://github.com/Zondax/filecoin-signing-tools) - a pure JS or Rust/WASM/JSONRPC library for creating signed messages apart from a node
    - (Also available on npm at [@zondax/filecoin-signing-tools](https://www.npmjs.com/package/@zondax/filecoin-signing-tools))
    - Supports [Ledger hardware device integration](https://github.com/Zondax/ledger-filecoin/) and payment channels ([paych demo example](https://github.com/mgoelzer/zondax-pch-demo))

