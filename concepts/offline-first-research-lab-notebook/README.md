# Offline-First Research Lab Notebook

## Problem

Research teams need reliable lab notes, experiment files, instrument logs, analysis outputs, and provenance. Existing systems can be expensive, cloud-dependent, or poorly suited for labs with mixed devices and intermittent connectivity.

## Target Users

- academic research labs
- biotech and hardware R&D teams
- field research groups
- student research cohorts
- independent scientific collectives

## Pear Core Usage

- Hypercore stores append-only experiment and audit logs.
- Hyperbee indexes samples, protocols, projects, tags, and timestamps.
- Hyperdrive stores datasets, images, instrument exports, and notebooks.
- Autobase supports multiwriter collaboration between lab members.
- Hyperswarm replicates data across lab machines and field devices.
- Blind peers keep encrypted lab cores reachable outside working hours.

## Why Now

Labs increasingly need reproducibility and data provenance, but many still rely on shared drives, ad hoc spreadsheets, and centralized notebook tools that do not fit every workflow.

## MVP Scope

Build a lab notebook workspace that can:

- create projects and experiments
- attach files and observations
- keep a tamper-evident activity history
- sync between lab members
- export a project bundle for review or archival

Out of scope for MVP:

- regulatory compliance certification
- instrument-specific integrations
- full LIMS replacement
- advanced analysis execution

## Differentiation

The product is a local-first research record where raw files and structured experiment history travel together, with peer replication instead of cloud-only access.

## Monetization

- lab or institution license
- paid setup and training
- managed availability nodes
- archival and backup service

## Risks

- labs vary widely in workflow and terminology
- regulated markets require heavy validation
- large datasets may need storage policy controls early

## Validation Plan

Start with academic or small R&D labs that are not locked into enterprise ELN systems. Validate whether provenance, local ownership, and simple project export solve an urgent enough problem.

