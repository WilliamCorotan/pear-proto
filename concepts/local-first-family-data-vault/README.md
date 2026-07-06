# Local-First Family Data Vault

## Problem

Families store important photos, records, passwords, medical files, legal documents, and emergency information across cloud drives, email accounts, phones, and paper folders. Access is fragile when accounts are lost, vendors change terms, or a family member becomes unavailable.

## Target Users

- households managing shared records
- families caring for older relatives
- privacy-conscious consumers
- digital estate planners
- expats or families split across countries

## Pear Core Usage

- Hyperdrive stores documents, photos, and vault folders.
- Hyperbee stores metadata, trusted contacts, labels, and access rules.
- Hypercore logs record changes and recovery events.
- Hyperswarm syncs trusted family devices.
- Blind peers provide encrypted availability for backups and recovery.
- Bare shared core enables future desktop and mobile clients.

## Why Now

Consumers increasingly understand that important personal data should not live in one platform account. Families need private sharing and recovery workflows without becoming IT administrators.

## MVP Scope

Build a private family vault that can:

- create shared vault spaces
- add documents and photos
- invite trusted family devices
- mark emergency records
- replicate encrypted data across devices

Out of scope for MVP:

- password manager replacement
- legal digital estate automation
- photo library editing
- cloud-drive migration tooling

## Differentiation

The product focuses on family-owned data continuity. Pear makes trusted-device replication and optional blind-peer backup part of the core experience.

## Monetization

- consumer subscription for managed blind-peer availability
- one-time desktop app purchase
- family plan
- partnerships with estate planners or elder-care services

## Risks

- consumer onboarding must be extremely simple
- recovery flows are high-stakes
- users may expect cloud-like convenience without understanding P2P availability

## Validation Plan

Interview families that already share emergency folders, elder-care documents, or estate records. Validate whether a narrow emergency-document vault is compelling before expanding into full personal data storage.

