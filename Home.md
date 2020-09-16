# Filecoin Community Resources
This page lists resources, tooling, and other community projects to aid in installing, using & building on Filecoin.

  - [1. Installation](#1-installation)
  - [2. Network Status](#2-network-status)
  - [3. APIs & Developer Tools](#3-apis--developer-tools)
  - [4. Mining](#4-mining)
  - [5. Wallets](#5-wallets)

## 1. Installation

Resources for setting up Filecoin and connecting to a network.

#### Current Testnet
  - See https://docs.filecoin.io/build/onboard-testnet/#join-the-testnet for more info

#### Shared Devnets
  - Visit [network.filecoin.io](https://network.filecoin.io) for info on all Filecoin networks
  - Storage app testing is possible on the current **Testnet** with [these miners auto-accepting storage deals](https://docs.filecoin.io/build/onboard-testnet/#join-the-testnet)
  - **Nerpa** is a devnet for developers that has smaller 512MB sectors that can seal in ~25 min
     - for udpates join [#fil-net-nerpa](https://filecoinproject.slack.com/archives/C016VJSJNTH) channel in [Filecoin Community Slack](filecoin.io/slack)
  - **Butterfly** is a devnet for protocol engineers testing latest code and may be reset at any time

#### Local Devnets (on your local machine)
   - https://lotu.sh/en+setup-local-dev-net
   - https://docs.textile.io/powergate/devnet/#run-from-docker-image<br/>
    (has a mocked sectorbuilder for faster API usage and deal confirmation)


#### Containers & Virtualization
  - Docker Hub images:
    - https://hub.docker.com/r/openworklabs/lotus
    - https://hub.docker.com/r/ognots/lotus
    - https://hub.docker.com/r/textile/lotus

#### Multi-Node endpoint hosting scripts 
  - For running a scalable node cluster of remote JSON RPC API endpoints
  - [Instructions](https://paper.dropbox.com/doc/Filecoin-Node-Hosting--Atd0D60WzK8JAEM~xodT7h1HAQ-7RBPjls1Bz6WLkT634NEN)
  - https://github.com/openworklabs/filecoin-chart
  - https://github.com/openworklabs/filecoin-docker

## 2. Network Status

Tools and resources to check status & details for the network & chain.

#### Network Stats
- [Testnet Stats Dashboard](https://stats.testnet.filecoin.io/) - uses Grafana + InfluxDB

#### Block Explorers

- [Filscan.io](https://filscan.io)
- [Filscout.io](https://filscout.io)
- [Filplorer](https://filplorer.com/)
- [1475 Explorer](https://1475ipfs.com/#/blockBrowser)
- [Filfox](https://filfox.io/)

#### Chain database

- [lotus-chainwatch](https://github.com/filecoin-project/lotus/tree/master/cmd/lotus-chainwatch) - Postgres database of chain data

## 3. APIs & Developer Tools

#### API Clients
- [js-lotus-client](https://github.com/filecoin-shipyard/js-lotus-client) - current WIP - or try Powergate below
- [JSON RPC Engine](https://www.npmjs.com/package/@openworklabs/lotus-jsonrpc-engine)
- [lotus JSON RPC Postman sample](https://documenter.getpostman.com/view/4872192/SWLh5mUd?version=latest) - focuses on calls needed for wallets only
- [filecoin-ruby](https://github.com/subvisual/filecoin-ruby) - interface to lotus Filecoin in Ruby

#### Additional Tools
- [Powergate](https://docs.textile.io/powergate/) - tools for making / watching deals, fast retrieval and more

#### REST Clients
- [Starling REST API](https://github.com/smalldata-industries/starling-api) - RESTful API that simplifies storing data

#### Simple Clients
- [Starling CLI](https://starlingstorage.io/overview.html) - a user-friendly command-line client in Node.js. Designed for digital preservation storage, with REST API.
- Filecoin Client (to come)

## 4. Mining
- [Filecoin Discover Store](https://store.filecoin-discover.com/) ([more info](https://filecoin.io/blog/offline-data-transfer-for-large-scale-data/))
- [Mining Benchmarks](https://filecoin-benchmarks.on.fleek.co/)
- [Hactar](https://www.hactar.app/) - analytics for your Filecoin miner node

## 5. Wallets

Tools for sending and receiving FIL tokens.

#### Wallets

- [Glif web wallet](https://github.com/openworklabs/filecoin-web-wallet) (in progress) - web wallet that supports sending & receiving FIL, also integrated with a Ledger HW device (uses filecoin-signing-tools lib below)
- Filecoin has been [merged with](https://github.com/trustwallet/wallet-core/pull/811) [Trust Wallet](https://trustwallet.com/) and this will likely be available at mainnet
- [FilSnap MetaMask Plugin](https://filsnap.netlify.app/) - MetaMask has a new plugin system called [Snaps](https://github.com/MetaMask/metamask-snaps-beta/wiki) currently still in beta that developers can try out
- A [Filecoin lightwallet example is in a new Filecoin JS library in progress here](https://github.com/Digital-MOB-Filecoin/filecoin.js)

#### Signing Tools

- [Filecoin Signing Tools](https://github.com/Zondax/filecoin-signing-tools) - a pure JS or Rust/WASM/JSONRPC library for creating signed messages apart from a node
    - (Also available on npm at [@zondax/filecoin-signing-tools](https://www.npmjs.com/package/@zondax/filecoin-signing-tools))
    - Supports [Ledger hardware device integration](https://github.com/Zondax/ledger-filecoin/)
    - Support for payment channels is also being added

#### Coming 

- A [Filecoin MetaMask SNAP Plugin](https://github.com/NodeFactoryIo/filecoin-metamask-snap) is currently in development
