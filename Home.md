# Filecoin Community Resources
This page lists resources, tooling, and other community projects to aid in installing, using & building on Filecoin.

  - [1. Installation](#1-installation)
  - [2. Network Status](#2-network-status)
  - [3. APIs & Developer Tools](#3-apis--developer-tools)
  - [4. Mining](#4-mining)
  - [5. Wallets](#5-wallets)

## 1. Installation

Resources for setting up Filecoin and connecting to a network.

#### Chain Sync Snapshots

- [May 27th 2020 lotus chain snapshot .car file](https://filecoin-chain-snapshot.s3.us-east-2.amazonaws.com/chain.car) and import using CLI `lotus daemon --import-chain xxx.car`
- [lotus chain snapshots from Textile](https://lotus-archives.textile.io/) - for faster node syncing (not recently updated)

#### Shared Devnets
  - The main testnet was reset / upgraded on June 18th
  - In addition there is a Devnet with smaller 512 MB sectors supported (vs. 32 GB sectors) for developers to try out
       - Deployed code is under branch `interopnet (bead3bf); tag interop.6.16.0`
       - Faucet: https://t01000.miner.interopnet.kittyhawk.wtf
       - Slack [announcement](https://filecoinproject.slack.com/archives/CPFTWMY7N/p1592345686054100)

#### Local Devnets (on your local machine)
   - https://lotu.sh/en+setup-local-dev-net
   - https://docs.textile.io/powergate/devnet/#run-from-docker-image<br/>
    (has a mocked sectorbuilder for faster API usage and deal confirmation)


#### Containers & Virtualization

- [Docker examples](https://github.com/filecoin-project/lotus/tree/master/tools/dockers/docker-examples) 
- https://github.com/PatHoo/filecoin-k8s
- https://github.com/cgwyx/lotus-interopnet-local

- Multi-node hosting
  - [Instructions](https://paper.dropbox.com/doc/Filecoin-Node-Hosting--Atd0D60WzK8JAEM~xodT7h1HAQ-7RBPjls1Bz6WLkT634NEN)
  - https://github.com/openworklabs/filecoin-chart
  - https://github.com/openworklabs/filecoin-docker

#### Simple Clients
- [Starling CLI](https://starlingstorage.io/overview.html) - a user-friendly command-line client in Node.js. Designed for digital preservation storage, with REST API.
- Web client (to come)

## 2. Network Status

Tools and resources to check status & details for the network & chain.

#### Network Stats
- [Testnet Stats Dashboard](https://stats.testnet.filecoin.io/) - uses Grafana + InfluxDB

#### Block Explorers

- [Filscan.io](https://filscan.io)
- [Filscout.io](https://filscout.io)
- [Filplorer](https://filplorer.com/)

#### Chain database

- [lotus-chainwatch](https://github.com/filecoin-project/lotus/tree/master/cmd/lotus-chainwatch) - Postgres database of chain data

## 3. APIs & Developer Tools

#### API Clients
- [js-lotus-client](https://github.com/filecoin-shipyard/js-lotus-client) - current WIP
- [js-filecoin-api-client](https://github.com/filecoin-shipyard/js-filecoin-api-client) - API client for go-filecoin (compatible with 0.5.7; updates to come)
- [JSON RPC Engine](https://www.npmjs.com/package/@openworklabs/lotus-jsonrpc-engine) | [Responses sample](https://documenter.getpostman.com/view/4872192/SWLh5mUd?version=latest) - a convenience library for interacting with the lotus implementation's JSONRPC API.

#### Additional Tools
- [Powergate](https://docs.textile.io/powergate/) - helper tools for checking miner reputation, making and watching deals, and more

#### REST Clients
- [Starling REST API](https://github.com/smalldata-industries/starling-api) - RESTful API that simplifies storing data

## 4. Mining
- [Hactar](https://www.hactar.app/) - analytics for your Filecoin miner node

## 5. Wallets

Tools for sending and receiving FIL tokens.

#### Wallets

- [Ledger integration library](https://github.com/Zondax/ledger-filecoin/) - for developers of wallets or applications wishing to integrate with the Ledger hardware device
- [Glif web wallet](https://github.com/openworklabs/filecoin-web-wallet) (in progress) - web wallet built with Next.js that supports sending & receiving FIL from a Ledger device
- Mobile wallets (to come)

#### Signing Tools

- [Filecoin Signing Tools](https://github.com/zondax/filecoin-rs) (in progress) - a Rust/WASM/JSONRPC service for sending signed messages to the network