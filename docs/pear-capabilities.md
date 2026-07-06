# Pear Capabilities

These notes summarize the Pear capabilities this concept repo is built around, based on the Pear documentation at `https://docs.pears.com/llms-full.txt`.

## Runtime And App Model

Pear is a peer-to-peer runtime, development, and deployment platform for desktop, mobile, and terminal applications. A strong Pear product should avoid depending on a central application server for its core value.

Useful product implications:

- apps can be shared with stable `pear://` links
- application bytes and metadata still need availability from peers or seeders
- Pear fits products where private data can live on user devices first
- a small hosted layer can focus on availability, onboarding, or support instead of owning all application state

## Networking

Pear apps commonly use Hyperswarm and HyperDHT for peer discovery and encrypted peer connections. Peers join topics and replicate data directly when available.

Useful product implications:

- collaboration can happen between devices without routing through a SaaS backend
- rooms, projects, teams, or artifacts can map to swarm topics or related discovery keys
- availability must be designed explicitly because offline peers cannot serve data

## Storage

Pear's ecosystem includes append-only and local-first storage primitives:

- Hypercore for append-only logs
- Hyperbee for key/value indexes
- Hyperdrive for file trees and content bundles
- Corestore for managing groups of cores
- Autobase for multiwriter collaboration patterns

Useful product implications:

- audit history and sync provenance are natural fits
- files and structured metadata can be replicated together
- products can prioritize local reads and resilient sync over request/response APIs

## Availability

Pear documentation separates data availability from application availability. A peer-to-peer product must ensure at least one online source can provide the needed cores or app bundle.

Useful product implications:

- simple deployments can use `pear seed pear://<app>`
- production products may offer managed blind peers
- blind peers can replicate encrypted cores without interpreting plaintext
- paid availability infrastructure is a natural monetization path

## Cross-Platform Core

Bare can run the same JavaScript core across desktop, mobile, terminal, or native app shells. The UI can change by platform while protocol, replication, storage, and domain logic stay shared.

Useful product implications:

- early MVPs can start on desktop or terminal
- mobile support can reuse the same peer-to-peer core
- a typed RPC boundary should separate native UI shells from the shared core when products mature

## Product Selection Heuristic

Pear is most useful when at least three of these are true:

- users need ownership or privacy for sensitive data
- work must continue under weak or intermittent connectivity
- central hosting cost or platform risk is painful
- content or app distribution has large bandwidth pressure
- teams need collaboration without trusting a single service operator
- offline local data is more important than global real-time indexing

