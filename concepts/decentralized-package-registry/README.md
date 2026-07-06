# Decentralized Package Registry

## Problem

Engineering teams rely on centralized registries and artifact stores for packages, binaries, model files, and internal tools. Outages, supply-chain concerns, bandwidth costs, and disconnected environments make this fragile.

## Target Users

- engineering platform teams
- security-sensitive startups
- air-gapped or semi-connected teams
- AI teams distributing model artifacts
- internal tools teams

## Pear Core Usage

- Hyperdrive stores package tarballs, binaries, model files, and release artifacts.
- Hyperbee indexes package names, versions, checksums, channels, and metadata.
- Hypercore logs publish history and provenance.
- Hyperswarm replicates artifacts inside trusted networks.
- Blind peers or seeders keep critical artifacts available.
- Pear distribution can ship internal tools through stable links.

## Why Now

Software supply-chain resilience is a board-level concern, and teams increasingly distribute large internal artifacts such as models and build outputs.

## MVP Scope

Build a private artifact registry that can:

- publish named artifacts with versions
- download and verify artifacts
- replicate packages between trusted peers
- expose a simple CLI
- support release channels

Out of scope for MVP:

- full npm protocol compatibility
- public registry federation
- vulnerability scanning
- enterprise SSO

## Differentiation

The product gives teams a private, peer-replicated artifact layer that can keep working even when a central registry is unavailable.

## Monetization

- enterprise developer-tool license
- managed seeders
- CI integration support
- security and provenance add-ons

## Risks

- compatibility expectations can expand quickly
- package ecosystem trust rules are complex
- teams may prefer existing artifact managers unless resilience is urgent

## Validation Plan

Validate with teams that already maintain mirrors, internal package registries, or large model artifact stores. Start with a narrow generic artifact CLI before targeting ecosystem-specific package protocols.

