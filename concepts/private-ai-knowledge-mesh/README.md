# Private AI Knowledge Mesh

## Problem

Teams want AI search, assistants, and shared knowledge workflows over private documents, but many do not want to upload sensitive files and embeddings into a central SaaS platform.

## Target Users

- law firms, accounting firms, healthcare-adjacent teams, and consultancies
- security-conscious startups and engineering teams
- distributed teams with private internal documents

## Pear Core Usage

- Hyperdrive stores document trees and source files.
- Hyperbee stores metadata, tags, access state, and index references.
- Hypercore logs track ingestion, edits, and assistant interactions.
- Hyperswarm syncs trusted devices and team spaces.
- Bare workers run background indexing, embedding, and model orchestration.
- Blind peers optionally keep encrypted project cores reachable.

## Why Now

Organizations want useful AI over internal knowledge, but privacy, vendor lock-in, and compliance concerns slow adoption of centralized tools. Local models and small specialized models make private workflows more practical.

## MVP Scope

Build a desktop-first team workspace that can:

- import folders of documents
- index files locally
- replicate documents and metadata between invited peers
- run local semantic search or connect to a user-selected model provider
- show answer provenance from local files

Out of scope for MVP:

- full enterprise identity management
- general-purpose chat replacement
- browser-wide data capture
- centralized hosted search

## Differentiation

The product is not just "AI search." It is a private knowledge mesh where the data, indexes, and collaboration history are owned by the team and replicated between trusted devices.

## Monetization

- paid desktop app per team
- managed blind-peer availability service
- enterprise support for local model and compliance deployments

## Risks

- local indexing quality may lag mature cloud tools
- permissions and document revocation are difficult in replicated systems
- buyers may still prefer familiar SaaS identity and admin controls

## Validation Plan

Interview privacy-sensitive teams that already restrict document uploads. Test whether they will accept a local-first desktop workflow if it gives them usable AI search without centralizing documents.

