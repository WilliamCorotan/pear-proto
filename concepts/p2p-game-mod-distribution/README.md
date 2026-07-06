# P2P Game And Mod Distribution

## Problem

Indie studios and mod communities distribute large builds, patches, maps, and asset packs. Bandwidth costs, slow mirrors, broken links, and fragmented launchers make distribution harder than it should be.

## Target Users

- indie game studios
- modding communities
- private game server operators
- creators distributing large asset packs
- game jam and early-access communities

## Pear Core Usage

- Hyperdrive stores versioned builds, mods, maps, and asset folders.
- Hypercore tracks release metadata and update history.
- Hyperswarm enables peer-assisted download and seeding.
- Pear distribution and `pear://` links provide stable app or launcher delivery.
- Blind peers or dedicated seeders keep important releases available.

## Why Now

Game builds and mods keep getting larger, while small studios and communities still rely on centralized hosting, ad-heavy mirrors, or platform-specific stores.

## MVP Scope

Build a desktop launcher for one game or community that can:

- publish a release artifact
- download from peers and seeders
- verify artifact integrity
- manage installed versions
- update to a selected release channel

Out of scope for MVP:

- payments marketplace
- anti-cheat
- social network features
- universal package manager

## Differentiation

The product reduces centralized bandwidth pressure and gives communities a durable distribution path for large files without requiring every creator to operate infrastructure.

## Monetization

- paid publisher tools
- managed seeders for studios
- community hosting plans
- optional marketplace or discovery listing later

## Risks

- trust and malware protection must be designed early
- game platform policies may limit some distribution use cases
- peer-assisted downloads need a good UX when peer count is low

## Validation Plan

Partner with one small game or mod community and measure whether peer-assisted distribution reduces hosting pain while keeping install and update flows simple.

