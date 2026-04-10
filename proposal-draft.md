# Development Fund Proposal

* Author: Marin Konjari
* Status: Architecture Reviewed Draft
* Created: 2026-04-08
* Status: Pending Final Review and Pricing

## Abstract

This proposal funds the development of an open-source, production-grade MetaMask Snap and reference integration stack for Canton. The project gives the ecosystem a familiar wallet entry point for browser users while preserving Canton’s security model: the Snap acts as a narrow key-management and consent boundary that enables **non-custodial, protocol-level transaction signing** for Canton external parties via the `InteractiveSubmissionService`.

The Snap derives secp256k1 keys via BIP-44, signs topology transactions during external party onboarding, and signs prepared Canton transaction hashes after explicit user approval. A companion dApp handles hash verification, install/connect flows, and UX, while a Canton adapter/backend handles transaction preparation (`PrepareSubmission`), execution (`ExecuteSubmission`), and async status handling. The participant node cannot submit transactions on behalf of the party without the Snap’s cryptographic signature — this is genuine non-custodial signing at the Canton protocol level.

The outcome is a reusable wallet bridge for Canton applications, reference code other teams can adopt, and a production-ready path for connecting browser UX to Canton external party identities and transaction signing flows without requiring every team to build its own wallet stack from scratch. This proposal explicitly includes external security review from a MetaMask-approved auditor, remediation, release engineering, support infrastructure, and MetaMask allowlisting readiness so the delivered result is not merely a prototype, but a usable and auditable ecosystem component.

## Specification

### 1. Objective

The specific problem is wallet accessibility and reusable signing infrastructure for Canton browser applications.

Today, teams building on Canton typically need to assemble a custom identity and signing UX, plus custom glue for party registration, payload preparation, and transaction submission. That raises the cost of experimentation, slows onboarding, and fragments wallet UX across applications.

The objective of this project is to deliver a common-good wallet integration layer for Canton with:

- a MetaMask Snap that derives secp256k1 keys via BIP-44, signs Canton topology transactions during external party onboarding, signs prepared Canton transaction hashes after explicit user approval, and stores minimal identity metadata
- a reference dApp that demonstrates install, connect, external party registration, account selection, dApp-side transaction hash verification, and sign-and-submit flows
- a Canton adapter/backend that integrates with the `InteractiveSubmissionService` (`PrepareSubmission` / `ExecuteSubmission`), constructs topology transactions for external party onboarding, and handles submission, polling, and JWT-based Ledger API authentication
- a CIP-0103-compliant provider interface in the Canton External Party SDK, enabling vendor-neutral dApp-wallet interoperability across the Canton ecosystem
- reference CIP-0056 token transaction support (Canton Coin and tokenized assets) as example transaction types in the integration guide and test fixtures
- production-grade testing, documentation, release engineering, support infrastructure, and implementation guidance that other Canton teams can reuse directly
- a full external security audit from a MetaMask-approved auditor covering the Snap, key-management modules, signing protocol assumptions, and security controls
- a release path aligned with current MetaMask Snaps publishing and allowlisting requirements, including support channels, legal materials, and submission assets

### 2. Implementation Mechanics

The implementation follows a deliberately narrow trust model, targeting Canton's **external party model** for non-custodial protocol-level signing.

- The MetaMask Snap will request only the minimum permissions required for a production launch: custom RPC (`endowment:rpc`), dialog UI (`snap_dialog`), managed state (`snap_manageState`), and BIP-44 entropy access (`snap_getBip44Entropy`).
- The Snap will derive **secp256k1 keys** via BIP-44 with a Canton-specific coin type (to be registered via SLIP-0044).
- The Snap will expose a small versioned API: `canton_getPublicKey`, `canton_registerIdentity`, `canton_listAccounts`, and `canton_signTransaction`.
- `canton_registerIdentity` will sign Canton topology transactions (`NamespaceDelegation`, `PartyToKeyMapping`, `PartyToParticipant`) during external party onboarding and persist local account metadata.
- `canton_signTransaction` will sign prepared Canton transaction hashes (output of `PrepareSubmission`) after user confirmation. The Snap will enforce that the dApp has verified the transaction hash before requesting a signature.
- The Snap will validate schemas, enforce request expiry, require explicit transaction types and hash scheme versions, and reject opaque or unsupported payloads.
- The Snap RPC surface will be restricted to intended callers and documented methods, with manifest and origin restrictions aligned to MetaMask best practices.
- The companion dApp will handle Snap installation, account selection, external party onboarding flows, dApp-side transaction hash verification, and user-facing status updates.
- The Canton adapter/backend will integrate with the `InteractiveSubmissionService` (`PrepareSubmission` on Preparing Participant Nodes, `ExecuteSubmission` on Executing Participant Nodes), handle JWT-based Ledger API authentication, and manage submission, polling, and async completion.
- The Canton External Party SDK will implement the **CIP-0103 provider interface** (`connect`, `disconnect`, `listAccounts`, `getPrimaryAccount`, `signMessage`, `prepareExecute`, `ledgerApi`, and standard events/errors), wrapping the `InteractiveSubmissionService` integration in a vendor-neutral API. Any dApp built on this SDK will be automatically interoperable with other CIP-0103-compliant wallets.
- The reference implementation will demonstrate signing **CIP-0056 token transfers** (Canton Coin and tokenized assets) as well as arbitrary Daml transactions, providing reusable transaction type fixtures for integrators.
- The project will ship as open-source code with automated tests, documentation, release artifacts, support infrastructure, and a reference application flow suitable for reuse by wallet, app, and infra teams.
- The project will include external audit preparation, third-party audit execution by a MetaMask-approved auditor, remediation, and final allowlisting/package submission materials.

The Snap will not query Canton state directly. Ledger queries, ACS views, event history, network configuration, retries, JWT construction, and async transaction finality will remain outside the Snap.

### 3. Architectural Alignment

This proposal aligns with the fund’s stated priorities in four direct ways:

- **Developer tooling and SDKs:** it creates a reusable browser wallet integration layer, a CIP-0103-compliant SDK, and reference code that lowers the cost of building Canton applications.
- **Standards compliance:** it implements the CIP-0103 dApp API standard for vendor-neutral wallet interoperability and provides reference CIP-0056 token transaction support, positioning the ecosystem for consistent dApp-wallet integration.
- **Reference implementations:** it provides an auditable example of how to connect mainstream wallet UX to Canton’s external party model and `InteractiveSubmissionService` for non-custodial signing flows.
- **Security and hardening:** it narrows the wallet boundary, reduces permission scope, and emphasizes typed signing, explicit confirmation, and testable security controls.

It also aligns with the Development Fund’s common-good standard. The output is not a proprietary app feature or private integration. It is shared wallet infrastructure that multiple Canton teams can adopt or extend.

It is also aligned with current MetaMask Snaps operational requirements for production distribution. Because the Snap will use key-management APIs such as `snap_getBip44Entropy`, the release path requires third-party audit evidence for allowlisting. This proposal therefore includes the audit and remediation work needed to reach a credible production-grade release.

The proposal is also consistent with the process described in the Canton Development Fund repository:

- milestone-based delivery
- objective acceptance criteria
- open-source, reusable outputs
- clear ecosystem value
- long-term maintenance and adoption framing

### 4. Backward Compatibility

No backward compatibility impact.

This project introduces new reusable components rather than changing Canton protocol behavior or existing network interfaces.

## Architecture Overview

```mermaid
flowchart LR
    U[User] --> MM[MetaMask]
    MM --> S[MetaMask Snap<br />BIP-44 secp256k1 keys<br />Consent UI<br />Transaction hash signing]
    U --> D[Reference dApp<br />Install/connect<br />Hash verification<br />Status UI]
    D --> S
    D --> B[Canton Adapter / Backend<br />PrepareSubmission<br />ExecuteSubmission<br />JWT auth / poll / retry]
    B --> C[Canton Infrastructure<br />PPN / EPN nodes<br />Sequencers<br />Mediators]
```

### External Party Onboarding

```mermaid
sequenceDiagram
    participant User
    participant dApp as Reference dApp
    participant Snap as MetaMask Snap
    participant Backend as Canton Adapter
    participant Canton as Canton Infrastructure

    User->>dApp: Initiate account setup
    dApp->>Snap: canton_getPublicKey(accountIndex)
    Snap-->>dApp: secp256k1 public key
    dApp->>Backend: Register external party with public key
    Backend->>Backend: Construct topology transactions
    Backend-->>dApp: Topology tx bytes + display metadata
    dApp->>Snap: canton_registerIdentity(topologyTx)
    Snap->>User: Show topology confirmation
    User-->>Snap: Approve
    Snap-->>dApp: Signed topology transaction
    dApp->>Backend: Submit signed topology tx
    Backend->>Canton: Register external party
    Canton-->>Backend: PartyID confirmed
    Backend-->>dApp: Registration complete
```

### Transaction Signing

```mermaid
sequenceDiagram
    participant User
    participant dApp as Reference dApp
    participant Snap as MetaMask Snap
    participant Backend as Canton Adapter
    participant PPN as Preparing Participant Node
    participant EPN as Executing Participant Node

    User->>dApp: Select action and account
    dApp->>Backend: Request transaction preparation
    Backend->>PPN: PrepareSubmission(commands)
    PPN-->>Backend: Prepared tx hash + metadata
    Backend-->>dApp: Hash, display summary, nonce, expiry
    dApp->>dApp: Verify transaction hash
    dApp->>Snap: canton_signTransaction(hash, display, hashVerified=true)
    Snap->>User: Show confirmation with tx details
    User-->>Snap: Approve or reject
    Snap-->>dApp: secp256k1 signature or typed error
    dApp->>Backend: Submit signed transaction
    Backend->>EPN: ExecuteSubmission(signedTx)
    EPN-->>Backend: Pending / final status
    Backend-->>dApp: Status update
```

## Milestones and Deliverables

### Milestone 1: Architecture, Security Design, and Snap Core

- Estimated Delivery: 4 weeks from project start
- Focus:
  - finalize production architecture targeting Canton's external party model and `InteractiveSubmissionService`
  - define RPC surface, state model, trust boundaries, request schemas, and permissions
  - implement Snap scaffold, BIP-44 secp256k1 key derivation, public-key export, and release-quality project setup
  - initiate SLIP-0044 coin type registration for Canton
  - validate SES compatibility of secp256k1 crypto dependencies
  - establish MetaMask builder enablement contact for early alignment
- Deliverables / Value Metrics:
  - open-source repository structure and build setup
  - Snap MVP with `canton_getPublicKey` (secp256k1)
  - documented transaction signing request schema and validation model
  - architecture and threat-model documentation including Canton external party trust model
  - local developer setup instructions with MetaMask Flask
  - initial MetaMask manifest and permission review
  - initial CI coverage for linting, build, and Snap-level tests
  - SLIP-0044 coin type registration PR submitted

### Milestone 2: Identity Registration and Transaction Signing

- Estimated Delivery: 4 weeks after Milestone 1 acceptance
- Focus:
  - implement external party onboarding (topology transaction signing for `NamespaceDelegation`, `PartyToKeyMapping`, `PartyToParticipant`) and local metadata persistence
  - implement prepared transaction hash signing with schema validation, `hashVerified` enforcement, and confirmation UX
  - add confirmation UX for both topology and transaction signing, and rejection/error handling
- Deliverables / Value Metrics:
  - `canton_registerIdentity` with topology transaction signing and metadata persistence
  - `canton_listAccounts`
  - `canton_signTransaction` with prepared transaction hash signing
  - request validation for version, account, nonce, expiry, hashSchemeVersion, synchronizerId, hashVerified, and supported transaction types
  - confirmation dialogs covering account, transaction type, action summary, assets, counterparty, expiry, and hash verification status
  - automated unit tests for signing-path validation, topology transaction handling, and error cases
  - example transaction payloads and fixtures
  - documented error model and rejection/recovery behavior
  - Snapper vulnerability scan executed and clean

### Milestone 3: Reference dApp and Canton Adapter

- Estimated Delivery: 5 weeks after Milestone 2 acceptance
- Focus:
  - implement browser install/connect flow and end-to-end sign-and-submit path using `InteractiveSubmissionService`
  - implement external party onboarding flow (topology transaction construction and signing)
  - implement dApp-side transaction hash verification
  - implement CIP-0103 provider interface in the Canton External Party SDK
  - provide reusable backend adapter code for `PrepareSubmission`, `ExecuteSubmission`, and JWT-based Ledger API authentication
  - implement reference CIP-0056 token transaction flows (Canton Coin and tokenized asset transfers)
  - procure third-party auditor from MetaMask-approved list
- Deliverables / Value Metrics:
  - reference dApp with connect, external party onboarding, hash verification, sign, and status flows
  - Canton External Party SDK implementing the CIP-0103 provider interface (`connect`, `disconnect`, `listAccounts`, `getPrimaryAccount`, `signMessage`, `prepareExecute`, `ledgerApi`, events, error codes)
  - Canton adapter/backend integrating with `InteractiveSubmissionService` (PPN/EPN)
  - reference CIP-0056 token transaction types (Canton Coin, tokenized asset transfers) with example payloads and fixtures
  - end-to-end demo against a local Canton sandbox including CIP-0056 token transfers
  - integration tests covering successful submission, rejected signing, expired request handling, and hash verification
  - example application guide for other teams to reuse the stack, including CIP-0103 provider usage
  - environment configuration and operational guidance for sandbox and staging deployments
  - signed auditor engagement with scheduled start date
  - cross-browser and cross-OS validation (Chrome + Firefox, Windows + macOS)

### Milestone 4: External Audit and Remediation

- Estimated Delivery: 6 weeks after Milestone 3 acceptance
- Focus:
  - execute a third-party security audit by a MetaMask-approved auditor and remediate findings
  - bring the release candidate to production-grade security posture
- Deliverables / Value Metrics:
  - completed third-party audit from a MetaMask-approved firm covering the Snap, BIP-44 key derivation, secp256k1 signing, topology transaction handling, transaction hash signing, and security controls
  - remediation of all medium, high, and critical findings
  - dependency review, bundle hardening, Snapper re-scan, and security scan cleanup
  - updated threat model and security checklist
  - documented audited commit and remediation commit lineage
  - audit report delivered as PDF or URL with commit hashes for audited and remediated code

### Milestone 5: Allowlisting, Documentation, and Production Release

- Estimated Delivery: 3 weeks after Milestone 4 acceptance (plus 8–12 weeks MetaMask review)
- Focus:
  - complete release engineering, support infrastructure, allowlisting submission, and ecosystem handoff
  - publish operator, integrator, and user-facing materials
  - submit to MetaMask Snaps Directory and manage review process
- Deliverables / Value Metrics:
  - npm-published Snap package aligned with manifest/version requirements
  - MetaMask allowlisting submission package including audit evidence, screenshots, demo video, support details, and submission copy
  - support infrastructure: customer support channel, escalation contact, FAQ/knowledge base, privacy policy, terms of service
  - operator, integrator, and user documentation
  - reusable examples for wallet connection, external party onboarding, and transaction signing
  - public demo recording or walkthrough
  - production release candidate ready for ecosystem adoption
  - MetaMask Snaps Directory submission completed

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- Deliverables completed as specified for each milestone
- Demonstrated functionality or operational readiness
- Documentation and knowledge transfer provided
- Alignment with stated value metrics

Project-specific acceptance conditions:

- The Snap installs in MetaMask and can derive a stable secp256k1 public key for a selected BIP-44 account index.
- The Snap exposes only the documented, versioned RPC methods (`canton_getPublicKey`, `canton_registerIdentity`, `canton_listAccounts`, `canton_signTransaction`) and enforces typed request validation.
- The Snap can sign topology transactions during external party onboarding and prepared transaction hashes during operation.
- The Snap rejects expired, malformed, or unsupported signing requests, and rejects requests where hash verification is not attested.
- The reference dApp can install/connect to the Snap, complete external party onboarding, verify transaction hashes, and complete a demonstrated sign-and-submit flow via the `InteractiveSubmissionService`.
- The Canton adapter/backend can prepare transactions (`PrepareSubmission`), submit signed transactions (`ExecuteSubmission`), and handle async completion in the demo environment.
- The Canton External Party SDK implements the CIP-0103 provider interface and is usable by other dApp teams for vendor-neutral wallet integration.
- The reference implementation demonstrates CIP-0056 token transactions (Canton Coin and tokenized asset transfers) as example transaction types.
- The repository includes tests, example payloads, and documentation sufficient for another Canton team to evaluate reuse.
- A third-party audit is completed by a MetaMask-approved auditor and all medium-or-higher findings are remediated before final release submission.
- The Snap package, manifest, repository metadata, support infrastructure (customer channel, escalation contact, FAQ, privacy policy, terms of service), and release artifacts satisfy current MetaMask publishing and allowlisting prerequisites.
- The code is published under a permissive open-source license suitable for ecosystem adoption.

## Funding

Total Funding Request: **XX CC**

### Payment Breakdown by Milestone

- Milestone 1 (Architecture, Security Design, and Snap Core): **XX CC** upon committee acceptance
- Milestone 2 (Identity Registration and Transaction Signing): **XX CC** upon committee acceptance
- Milestone 3 (Reference dApp and Canton Adapter): **XX CC** upon committee acceptance
- Milestone 4 (External Audit and Remediation): **XX CC** upon committee acceptance
- Milestone 5 (Allowlisting, Documentation, and Production Release): **XX CC** upon final release and acceptance

### Budget Rationale

The funding request is derived from a bottom-up PERT estimation model covering:

- **Engineering labor** (~60%): Snap, dApp, backend adapter, tests, technical documentation
- **External audit vendor** (~12%): third-party security review from a MetaMask-approved auditor
- **PM / architecture overhead** (~18%): design, threat modeling, MetaMask coordination, auditor procurement, milestone packaging
- **Release and compliance** (~10%): allowlisting materials, support infrastructure, legal materials, cross-browser QA, ecosystem handoff

The PERT expected value is 3,492 hours.

### Timeline Variability

The planned project duration is under 5 months (engineering phases), with an additional 8–12 weeks for MetaMask allowlisting review (external dependency, no SLA).

## Co-Marketing

Upon release, the implementing entity will collaborate with the Foundation on:

- announcement coordination
- a technical blog or case study describing the wallet architecture and trust model
- developer-facing documentation and walkthroughs
- one ecosystem demo session or workshop showing how Canton teams can integrate the Snap

## Motivation

This is valuable to the Canton ecosystem because wallet UX is part of developer infrastructure.

If every Canton application team must invent its own browser signing flow, party registration UX, and security boundary, Canton onboarding remains slow and fragmented. A reusable MetaMask Snap integration gives the ecosystem:

- a familiar wallet surface for browser users
- a repeatable path for typed Canton signing
- a reference implementation other teams can fork or integrate
- lower time-to-first-demo for Canton application teams
- a foundation for future wallet interoperability and non-custodial UX on Canton

For Canton specifically, this project also helps answer an ecosystem maturity question: can mainstream browser wallet UX be connected to Canton's external party model in a way that is safe, non-custodial, and credible enough for production-facing applications? Delivering that as audited shared infrastructure — built on Canton's own `InteractiveSubmissionService` rather than a custom workaround — is strategically more valuable than shipping another one-off demo.

The proposal is especially relevant as a public good because it sits at the boundary between user experience, developer tooling, and security. It is the kind of shared integration layer that individual application teams benefit from, but may not independently prioritize building in a reusable way.

## Long-Term Maintenance Plan

The initial grant funds delivery of an open-source production release candidate and allowlisting-ready package. Long-term maintenance will focus on:

- compatibility updates for MetaMask Snaps SDK and Canton protocol changes
- support for additional Canton transaction types requested by ecosystem builders
- Canton hashing scheme version tracking and signing protocol updates
- documentation updates as integration patterns mature
- follow-on security review and hardening
- maintenance releases and re-submissions via the MetaMask Snaps Directory Update form (each version requires re-review; re-audits are not required)
- ongoing support channel operation and response

The project will be developed in public with issues, milestones, release notes, and contribution guidance so other teams can participate or extend the work.
