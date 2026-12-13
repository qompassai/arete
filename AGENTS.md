# AGENTS.md

## What this repo is

Arete is a library of fixes for Salesforce and Salesforce Field
Service, prepared for submission to TDS through the TRIS (Technology
Request Information Sheet) process.

Each fix is authored and verified outside TDS systems, packaged here
as a self-contained, evidence-carrying unit, and submitted through
TRIS for review. A fix is applied to a TDS org only after approval,
through the normal change process. Nothing in this repository
connects to, runs against, or contains data from any TDS system.

## Layout

- `salesforce/` — Salesforce platform fixes: Apex, Lightning Web
  Components, flows, AgentScript agents, and related
  configuration/metadata.
- `field-service/` — Salesforce Field Service fixes: the Field
  Service mobile app, scheduling, work orders and service
  appointments, and related configuration.
- `tris/` — the TRIS worksheet for this library, at
  `tris/WORKSHEET.md`, in the same format as the worksheets of the
  other Qompass AI products submitted through TRIS.
- `nist/` — present in the root listing; see its contents before
  relying on it.
- `flake.nix` — fleet-pinned reproducible dev environment; its
  devShell provides `git` and is exposed as a flake check. No build,
  test, or run entry point beyond that is shown in the evidence.

## Per-fix convention

One folder per fix, inside its track, named for the problem it
solves. Every fix folder contains all three of:

1. **Problem statement** — what is wrong, where it shows up, and how
   it was observed.
2. **The change** — the complete fix: source, metadata, or
   configuration, ready to review as-is.
3. **Test / verification evidence** — how the fix was verified (tests
   run, scratch-org results, before/after evidence), sufficient for
   a reviewer to reproduce the result.

A fix that cannot carry all three does not belong here yet.

## Content rules

This repository is public by design. Contents are generic and
publishable only:

- No TDS data, org identifiers, internal hostnames, ticket numbers,
  or customer information.
- No credentials, tokens, or secrets of any kind.
- Verification evidence is produced in scratch or developer orgs,
  never in a TDS org.

## Other

- Licence: Apache-2.0 — see `LICENSE`.
- No `.agents/memory/` or skills directory is shown in this repo's
  root listing; check before assuming one exists.
