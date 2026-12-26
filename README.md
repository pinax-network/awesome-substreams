![awesome-substreams](https://user-images.githubusercontent.com/550895/217890452-86ae6388-6570-4393-8d82-cedf5e783e0e.png)

<!-- omit from toc -->
# Awesome Substreams [![awesome-badge](https://awesome.re/badge-flat.svg)](https://awesome.re) [![LICENSE](https://img.shields.io/github/license/pinax-network/awesome-substreams?color=blue)](LICENSE)

Carefully curated list of awesome Substreams resources. **If you find the list helpful, please make sure to ⭐ star it!**

Substreams is a powerful blockchain indexing technology, developed for **The Graph** Network.

> Substreams enables developers to write Rust modules, composing data streams alongside the community, and provides extremely high-performance indexing by virtue of parallelization, in a streaming-first fashion.

Missing something, or found a dead link? See [contributing](contributing.md).

<!-- omit from toc -->
## Contents

- [Getting Started](#getting-started)
- [Tools](#tools)
- [Modules and Packages](#modules-and-packages)
- [Sinks](#sinks)
- [Endpoints](#endpoints)
- [Firehose](#firehose)
- [SDKs](#sdks)
- [Protobuf](#protobuf)
- [Data Products Built on Substreams](#data-products-built-on-substreams)
- [AI Agent Skills](#ai-agent-skills)
- [Learning](#learning)
  - [Articles](#articles)
  - [Videos](#videos)
  - [Tutorials and Challenges](#tutorials-and-challenges)
  - [Learning Rust](#learning-rust)
- [Social](#social)

## Getting Started

- [Substreams Documentation](https://docs.substreams.dev/) - Official documentation: concepts, how-to guides and reference.
- [Substreams on The Graph](https://thegraph.com/docs/en/substreams/introduction/) - Substreams in The Graph's documentation.
- [Develop Your Own Substreams](https://docs.substreams.dev/how-to-guides/develop-your-own-substreams) - Step-by-step guide to a first Substreams package.
- [Substreams-Powered Subgraphs](https://thegraph.com/docs/en/substreams/sps/introduction/) - Use a Substreams package as the data source of a subgraph.
- [Substreams Template](https://github.com/streamingfast/substreams-template) - Starting point for a new Substreams project.
- [The Graph](https://thegraph.com/) - The Graph is an indexing protocol for querying blockchain data.

## Tools

- [Substreams CLI](https://github.com/streamingfast/substreams) - Build, run, test, package and sink Substreams. `substreams init` scaffolds a new project.
- [Substreams Codegen](https://github.com/streamingfast/substreams-codegen) - The code generation behind `substreams init`.
- [Substreams Registry](https://substreams.dev/) - Discover, share and reuse published Substreams packages.
- [Substreams Browser](https://substreams.vercel.app/) - Explore Substreams data in the browser.
- [Foundational Store](https://github.com/streamingfast/substreams-foundational-store) - Multi-backend key-value store for data shared between Substreams modules.

## Modules and Packages

> Substreams packages you can use directly or build on.

- [Substreams Foundational Modules](https://github.com/streamingfast/substreams-foundational-modules) - Pre-cached modules with commonly used data for many chains. Depend on them instead of re-reading full blocks.
- [Substreams Chain Modules](https://github.com/streamingfast/substreams-chain-modules) - Higher-level datasets across chains: DEX, stablecoins, prediction markets, tokenized assets.
- [Substreams EVM](https://github.com/pinax-network/substreams-evm) - Pinax EVM packages (DEX, transfers, balances) for Ethereum, Base, BSC, Polygon, Arbitrum One, Optimism, Avalanche and Tron EVM, with ClickHouse and Postgres sinks.
- [Substreams SVM](https://github.com/pinax-network/substreams-svm) - Pinax Solana packages for SPL tokens, DEX and AMM, NFT and staking programs.
- [Substreams Solana IDLs](https://github.com/pinax-network/substreams-solana-idls) - Type-safe Solana IDLs and instruction/event decoders for Substreams modules.
- [Substreams Tron](https://github.com/pinax-network/substreams-tron) - Pinax Substreams for Tron.
- [Substreams Raw Blocks](https://github.com/pinax-network/substreams-raw-blocks) - Raw blockchain data shaped for `substreams sink postgres`, one table per data type.
- [Substreams Antelope](https://github.com/pinax-network/substreams-antelope) - Substreams for Antelope chains (EOS, WAX, Telos and others).
- [Substreams Hypercore](https://github.com/pinax-network/substreams-hypercore) - Substreams for Hyperliquid's Hypercore.
- [Pinax Substreams](https://github.com/pinax-network/substreams) - Collection of Substreams built by Pinax.
- [Messari Substreams](https://github.com/messari/substreams) - Messari's Substreams for DeFi protocols, ENS, ERC20, ERC721 and more.
- [ERC-20 Balance Changes](https://github.com/streamingfast/substreams-erc20-balance-changes) - ERC-20 balance changes for EVM chains.

## Sinks

> Send Substreams output to a database, file or service.

- [SQL Sink](https://docs.substreams.dev/how-to-guides/sinks/sql) - `substreams sink postgres` and `substreams sink clickhouse`, built into the Substreams CLI since v1.20.2. Replaces `substreams-sink-sql`.
- [Sink Overview](https://docs.substreams.dev/how-to-guides/sinks) - All sinks described in the documentation.
- [Sink Examples](https://github.com/streamingfast/substreams-sink-examples) - Sink examples in several programming languages to bootstrap your own.
- [Files Sink](https://github.com/streamingfast/substreams-sink-files) - Write Substreams output to files (JSON, CSV, and more).
- [KV Sink](https://github.com/streamingfast/substreams-sink-kv) - Write Substreams output to a key-value store and serve it.
- [MongoDB Sink](https://github.com/streamingfast/substreams-sink-mongodb) - Write Substreams output to MongoDB.

## Endpoints

> Providers serving Substreams.

- [Chains and Endpoints](https://docs.substreams.dev/reference-material/chain-support/chains-and-endpoints) - Supported chains and their endpoints, from the Substreams documentation.
- [Pinax](https://pinax.network/products/substreams) - Substreams endpoints for many chains at `<chain>.substreams.pinax.network:443`, authenticated with an API key from [app.pinax.network](https://app.pinax.network).

## Firehose

> Firehose extracts blockchain data into flat files and streams it. Substreams runs on top of it.

- [Firehose Documentation](https://firehose.streamingfast.io/) - Firehose concepts, operation and chain integration.
- [Firehose Core](https://github.com/streamingfast/firehose-core) - Chain-agnostic Firehose stack that all chain integrations plug into.
- [Firehose Ethereum](https://github.com/streamingfast/firehose-ethereum) - Ethereum and EVM chains.
- [Firehose Solana](https://github.com/streamingfast/firehose-solana) - Solana.
- [Firehose NEAR](https://github.com/streamingfast/firehose-near) - NEAR.
- [Firehose Bitcoin](https://github.com/streamingfast/firehose-bitcoin) - Bitcoin.
- [Firehose Tron](https://github.com/streamingfast/firehose-tron) - Tron, as native and EVM-compatible blocks.
- [Firehose Stellar](https://github.com/streamingfast/firehose-stellar) - Stellar.
- [Firehose Starknet](https://github.com/streamingfast/firehose-starknet) - Starknet.
- [Firehose Cosmos](https://github.com/streamingfast/firehose-cosmos) - Cosmos (Tendermint) chains.
- [Firehose Antelope](https://github.com/pinax-network/firehose-antelope) - Antelope chains (EOS, WAX, Telos and others).
- [Firehose Beacon](https://github.com/pinax-network/firehose-beacon) - Ethereum consensus layer (Beacon chain), with blobs embedded since Deneb.
- [Monad Firehose Tracer](https://github.com/streamingfast/monad-firehose-tracer) - Firehose tracer for Monad.
- [EVM Firehose Tracer](https://github.com/streamingfast/evm-firehose-tracer-go) - Shared Firehose tracer for EVM clients.

## SDKs

### Rust

- [Substreams Rust](https://github.com/streamingfast/substreams-rs) - The core Rust crates for writing Substreams modules.
- [Substreams Ethereum](https://github.com/streamingfast/substreams-ethereum) - Ethereum block model, helpers and ABI encoding/decoding.
- [Substreams Solana](https://github.com/streamingfast/substreams-solana) - Solana block model and helpers.
- [Substreams Antelope](https://github.com/pinax-network/substreams-antelope) - Antelope block model and helpers.
- [Substreams Sink Rust](https://github.com/streamingfast/substreams-sink-rs) - Rust crates for building sinks.

### Go

- [Substreams Sink (Go)](https://github.com/streamingfast/substreams/blob/develop/sink/README.md) - Go library for building sinks, now part of the Substreams repository.

### JavaScript

- [Substreams JS](https://github.com/substreams-js/substreams-js) - TypeScript library for consuming Substreams in browsers, Node.js and other runtimes (`@substreams/core`).
- [Substreams Node](https://github.com/substreams-js/substreams-node) - Event-based Substreams consumer for Node.js and browsers (`@substreams/node`).
- [substreams-sink](https://github.com/pinax-network/substreams-sink) - JavaScript/TypeScript toolset for building sinks.

### Python

- [substreams_firehose](https://github.com/pinax-network/substreams_firehose) - Extract blockchain data from gRPC endpoints, powered by Firehose and Substreams.

## Protobuf

### Blocks

- Ethereum - [`sf.ethereum.type.v2.Block`](https://github.com/streamingfast/firehose-ethereum/blob/develop/proto/sf/ethereum/type/v2/type.proto)
- Solana - [`sf.solana.type.v1.Block`](https://github.com/streamingfast/firehose-solana/blob/develop/proto/sf/solana/type/v1/type.proto)
- NEAR - [`sf.near.type.v1.Block`](https://github.com/streamingfast/firehose-near/blob/develop/proto/sf/near/type/v1/type.proto)
- Bitcoin - [`sf.bitcoin.type.v1.Block`](https://github.com/streamingfast/firehose-bitcoin/blob/develop/proto/sf/bitcoin/type/v1/type.proto)
- Antelope - [`sf.antelope.type.v1.Block`](https://github.com/pinax-network/firehose-antelope/blob/develop/proto/sf/antelope/type/v1/type.proto)
- Beacon - [`sf.beacon.type.v1.Block`](https://github.com/pinax-network/firehose-beacon/blob/main/proto/sf/beacon/type/v1/type.proto)
- Tron - [`sf.tron.type.v1.Block`](https://github.com/streamingfast/firehose-tron/blob/main/proto/sf/tron/type/v1/block.proto)
- Stellar - [`sf.stellar.type.v1.Block`](https://github.com/streamingfast/firehose-stellar/blob/main/proto/sf/stellar/type/v1/block.proto)
- Starknet - [`sf.starknet.type.v1.Block`](https://github.com/streamingfast/firehose-starknet/blob/main/proto/sf/starknet/type/v1/block.proto)
- Cosmos - [`sf.cosmos.type.v1.Block`](https://github.com/graphprotocol/proto-cosmos/blob/main/sf/cosmos/type/v1/type.proto)

### Sink Formats

- [EntityChanges](https://github.com/streamingfast/substreams-sink-entity-changes) - [`sf.substreams.sink.entity.v1`](https://github.com/streamingfast/substreams-sink-entity-changes/blob/develop/proto/sf/substreams/sink/entity/v1/entity.proto), used by Substreams-powered subgraphs.
- [DatabaseChanges](https://github.com/streamingfast/substreams-sink-database-changes) - [`sf.substreams.sink.database.v1`](https://github.com/streamingfast/substreams-sink-database-changes/blob/develop/proto/sf/substreams/sink/database/v1/database.proto), used by the SQL sinks.
- [KVOperations](https://github.com/streamingfast/substreams-sink-kv) - [`sf.substreams.sink.kv.v1`](https://github.com/streamingfast/substreams-sink-kv/blob/develop/proto/substreams/sink/kv/v1/kv.proto), used by the KV sink.

## Data Products Built on Substreams

- [Pinax API](https://app.pinax.network/docs/api) - Formerly the Token API. Token balances, transfers, holders, swaps and NFTs over REST, built on Substreams by Pinax.
- [Ethereum Blobs](https://github.com/pinax-network/eth-blobs) - Substreams, subgraph, sink and REST API for Ethereum blob data.

## AI Agent Skills

- [Substreams Skills](https://github.com/streamingfast/substreams-skills) - Agent skills (Claude Code plugin) for developing, testing and deploying Substreams.
- [Token API Skills](https://github.com/graphprotocol/token-api-skills) - Task-focused agent skills for the Token API.

## Learning

### Articles

- [Parallel Indexing Of Blockchain Data With Substreams](https://messari.notion.site/Parallel-Indexing-Of-Blockchain-Data-With-Substreams-28e1da982a54459b9f928e88777aea9b)
- [Substreams: Massively Faster Indexing Performance for Subgraphs](https://thegraph.com/blog/substreams-parallel-processing/)
- [Substreams: Unlocking Lightning-Fast Indexing of Blockchain Data](https://subgraphdev.hashnode.dev/substreams-unlocking-lightning-fast-indexing-of-blockchain-data)
- [Tips and Tricks for Developing Substreams](https://streamingfastio.medium.com/tips-and-tricks-for-developing-substreams-94cfc4cacbaa)
- [Unveiling Substreams.dev: A comprehensive hub to discover, build, deploy, and share Substreams](https://streamingfastio.medium.com/unveiling-substreams-dev-a-comprehensive-hub-to-discover-build-deploy-and-share-substreams-2545c758200e)
- [ERC-20 Balance Changes Substreams](https://streamingfastio.medium.com/erc-20-balance-changes-substreams-73f1b6730c80)
- [Turbocharging the Uniswap v3 Subgraph with Substreams](https://streamingfastio.medium.com/turbocharging-the-uniswap-v3-subgraph-with-substreams-f0d71bd7e47e)

### Videos

- [Indexing Improvements via Substreams by Sebastian Siemssen](https://www.youtube.com/watch?v=Nn6k7A-TjVE)
- [Introducing Substreams by Alexandre Bourget](https://www.youtube.com/watch?v=qWxffTKpciU)
- [Introducing The Graph Substreams for High-Performance Indexing by Alexandre Bourget](https://www.youtube.com/watch?v=K-nhC2FCB5k&t=506s)
- [Advocating for Firehose and Substreams by Matthew Darwin of Pinax](https://youtu.be/dzCbJ2fpckA)
- [Substreams and Subgraph Quickstart by Yaro Shkvorets of Pinax](https://www.youtube.com/watch?v=sLXbMKeWKM4)
- [How Substreams Unlock High-Speed, Composable Indexing](https://youtu.be/rGkS4D97aFE)
- [Substreams Demystified: A Practitioner's Guide to High-Performance Blockchain Indexing](https://www.youtube.com/watch?v=fogh2D-vpzg) - House of Web3.
- Substreams Unleashed Demo Series
  - [Substreams for Google Sheets with Étienne Donneger](https://youtu.be/fwLLolKvjHs)
  - [Substreams powered open-source NFT Hub with Mathieu Lefebvre](https://youtu.be/oIgYJxwAihs)
  - [Introducing the Substreams-Sink-Library with Charles Morin](https://youtu.be/DZ_0Mt49OLo)
  - [Substream Sink Library: Revolutionizing Data Routing with Charles Morin](https://www.youtube.com/watch?v=OIwcN8TL5d4)
  - [DappLooker: Pioneering Substreams for Cutting-Edge Blockchain Analytics](https://youtu.be/hMe99qR_cqE)
  - [Spyglass Analytics Unleashing the Power of Substreams](https://youtu.be/iGEfhpLl66A)
- StreamingFast Substreams Tutorials
  - [Substreams Tutorial - Understanding Substreams](https://youtu.be/gVqGCqKVM08)
  - [Substreams Tutorial - Sink events from an Ethereum smart contract to an SQL database](https://youtu.be/QbV3DFzKkdM)

### Tutorials and Challenges

- [Scaffold-ETH Substreams Challenge](https://github.com/BenPope95/scaffold-eth-substreams-challenge) - Build, deploy and query a Substreams-powered subgraph, aimed at developers new to Substreams.

### Learning Rust

- [Rustlings](https://rustlings.rust-lang.org/) - Small exercises to get you used to reading and writing Rust code.
- [The Rust Programming Language](https://doc.rust-lang.org/book/) - The official Rust book.
- [Effective Rust](https://www.lurklurk.org/effective-rust/) - 35 specific ways to improve your Rust code.
- [Rust Tutorial #1 - Introduction To Rust Programming](https://www.youtube.com/watch?v=T_KrYLW4jw8&list=PLzMcBGfZo4-nyLTlSRBvo0zjSnCnqjHYQ)
- [No Boilerplate](https://www.youtube.com/@NoBoilerplate) - Fast technical videos.

## Social

- [The Graph](https://x.com/graphprotocol) - The Graph protocol.
- [StreamingFast](https://x.com/streamingfastio) - Core developers of Firehose and Substreams.
- [Pinax](https://x.com/PinaxNetwork) - Firehose and Substreams provider and core developer.
- [Messari](https://x.com/MessariCrypto) - Crypto market intelligence; early Substreams adopter.
