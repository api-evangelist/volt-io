# Volt

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Volt is a London-headquartered real-time payments company that operates a global account-to-account (A2A) "pay by bank" network built on open banking rails. Founded in 2019, Volt connects merchants to bank-initiated payments across the UK (Faster Payments / Open Banking under PSD2), Europe (SEPA), Brazil (Pix), Australia (PayTo), and other real-time schemes through a single API, so shoppers pay directly from their bank account without cards. Its platform spans payment initiation, refunds, payouts, recurring payments (mandates / variable recurring payments), Volt Accounts and virtual IBANs for settlement and collections, account verification (confirmation of payee), and reconciliation reporting. Volt sells to merchants and PSPs across ecommerce, travel, gaming, iGaming and financial services, and is FCA-authorised in its home market of the United Kingdom. Volt ships a genuine, API-native developer surface: a public developer portal and OpenAPI-backed API reference at docs.volt.io, a single production gateway host (gateway.volt.io) with a sandbox, OAuth2 authentication, and webhooks for asynchronous payment events. The docs.volt.io API reference renders schemas server-side, but Volt publishes a real OpenAPI 3.0.1 definition for its Accounts API (virtual IBANs, named accounts, settlement) in the github.com/volt-io/volt-io-accounts repository, and ships first-party mobile checkout SDKs (iOS/Android) plus e-commerce plugins in the same GitHub organization.

**Areas:** Payments · United Kingdom · Open Banking · Account-to-Account · Real-Time Payments · Payment Initiation · Payouts · Recurring Payments · Cross-Border · Pay by Bank

## Volt on APIs.io

Everything profiled for Volt is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/volt-io/](https://apis.io/providers/volt-io/)** — or go straight to one of the APIs or properties below.

### APIs (12)

- [Volt Payments API](https://apis.io/apis/volt-io/volt-payments-api/) — Volt's Global Payments API initiates account-to-account (pay by bank) payments across open-banking and real-time schemes (UK Faster Payments, SEPA, Pix,…
- [Volt Mandates API](https://apis.io/apis/volt-io/volt-mandates-api/) — The Mandates API manages recurring account-to-account payments, including variable recurring payments (VRP) and mandate lifecycle, letting merchants set up…
- [Volt Verify API](https://apis.io/apis/volt-io/volt-verify-api/) — The Verify (Account Identification) API confirms bank account ownership and details before payment, supporting confirmation-of-payee style checks to reduce…
- [Volt Reporting API](https://apis.io/apis/volt-io/volt-reporting-api/) — The Reporting (Reporter) API exposes transaction, settlement and reconciliation data so merchants can retrieve reports on payments, payouts and account…
- [Volt Authentication API](https://apis.io/apis/volt-io/volt-authentication-api/) — The Authentication API issues OAuth2 access tokens for the Volt gateway. A POST to /oauth exchanges client_id, client_secret and username/password…
- [Volt Account Holder Verification API](https://apis.io/apis/volt-io/volt-io-account-holder-verification-api/) — Verification services for ensuring beneficiary account ownership.
- [Volt Accounts API](https://apis.io/apis/volt-io/volt-io-accounts-api/) — Management of accounts.
- [Volt Aliases API](https://apis.io/apis/volt-io/volt-io-aliases-api/) — Issuance and management of account aliases for global reconciliation.
- [Volt Named Accounts API](https://apis.io/apis/volt-io/volt-io-named-accounts-api/) — Named account order operations.
- [Volt Sandbox API](https://apis.io/apis/volt-io/volt-io-sandbox-api/) — Operations related to sandbox operations.
- [Volt Transactions API](https://apis.io/apis/volt-io/volt-io-transactions-api/) — Operations related to movement of funds, including payouts, settlements, and internal transactions.
- [Volt Trusted accounts API](https://apis.io/apis/volt-io/volt-io-trusted-accounts-api/) — Operations related to trusted accounts.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Volt Io Webhooks](https://apis.io/asyncapis/volt-io/volt-io-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [volt-io-accounts](https://apis.io/servers/volt-io/volt-io-accounts/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Volt Agentic Access](https://apis.io/agentic-access/volt-io/volt-io-agentic-access/)

#### JSON Schema (21)

The data models the API reads and writes.

- [AccountBeneficiaryMinimalDetails](https://apis.io/schemas/volt-io/volt-io-account-beneficiary-minimal-details/)
- [AccountCloseRequest](https://apis.io/schemas/volt-io/volt-io-account-close-request/)
- [AccountDetails](https://apis.io/schemas/volt-io/volt-io-account-details/)
- [AccountHolderVerificationDetails](https://apis.io/schemas/volt-io/volt-io-account-holder-verification-details/)
- [AccountMinimalDetails](https://apis.io/schemas/volt-io/volt-io-account-minimal-details/)
- [AliasCloseRequest](https://apis.io/schemas/volt-io/volt-io-alias-close-request/)
- [AliasDetails](https://apis.io/schemas/volt-io/volt-io-alias-details/)
- [AliasMinimalDetails](https://apis.io/schemas/volt-io/volt-io-alias-minimal-details/)
- [AliasOrderDetails](https://apis.io/schemas/volt-io/volt-io-alias-order-details/)
- [AliasesOrderRequest](https://apis.io/schemas/volt-io/volt-io-aliases-order-request/)
- [ChangeAliasStateRequest](https://apis.io/schemas/volt-io/volt-io-change-alias-state-request/)
- [InternalTransactionRequest](https://apis.io/schemas/volt-io/volt-io-internal-transaction-request/)
- [NamedAccountOrderDetails](https://apis.io/schemas/volt-io/volt-io-named-account-order-details/)
- [NamedAccountOrderRequest](https://apis.io/schemas/volt-io/volt-io-named-account-order-request/)
- [PayoutTransactionRequest](https://apis.io/schemas/volt-io/volt-io-payout-transaction-request/)
- [RefundTransactionRequest](https://apis.io/schemas/volt-io/volt-io-refund-transaction-request/)
- [SettlementTransactionRequest](https://apis.io/schemas/volt-io/volt-io-settlement-transaction-request/)
- [SimulatedIncomingTransaction](https://apis.io/schemas/volt-io/volt-io-simulated-incoming-transaction/)
- [TransactionDetails](https://apis.io/schemas/volt-io/volt-io-transaction-details/)
- [TransactionMinimalDetails](https://apis.io/schemas/volt-io/volt-io-transaction-minimal-details/)
- [TrustedAccountMinimalDetails](https://apis.io/schemas/volt-io/volt-io-trusted-account-minimal-details/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Volt Io Context](https://apis.io/jsonld/volt-io/volt-io-context/)

#### Overlays (8)

OpenAPI overlays, including conversational phrasing for each operation.

- [Volt Account Holder Verification Api Phrasing Overlay](https://apis.io/overlays/volt-io/volt-io-account-holder-verification-api-phrasing-overlay/)
- [Volt Accounts Api Phrasing Overlay](https://apis.io/overlays/volt-io/volt-io-accounts-api-phrasing-overlay/)
- [Volt Accounts Overlay](https://apis.io/overlays/volt-io/volt-io-accounts-overlay/)
- [Volt Aliases Api Phrasing Overlay](https://apis.io/overlays/volt-io/volt-io-aliases-api-phrasing-overlay/)
- [Volt Named Accounts Api Phrasing Overlay](https://apis.io/overlays/volt-io/volt-io-named-accounts-api-phrasing-overlay/)
- [Volt Sandbox Api Phrasing Overlay](https://apis.io/overlays/volt-io/volt-io-sandbox-api-phrasing-overlay/)
- [Volt Transactions Api Phrasing Overlay](https://apis.io/overlays/volt-io/volt-io-transactions-api-phrasing-overlay/)
- [Volt Trusted Accounts Api Phrasing Overlay](https://apis.io/overlays/volt-io/volt-io-trusted-accounts-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Volt API Rules](https://apis.io/rules/volt-io/volt-io-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Volt Authentication](https://apis.io/security/volt-io/volt-io-authentication/)
- [Volt Domain Security](https://apis.io/security/volt-io/volt-io-domain-security/)
- [Volt Vulnerability Disclosure](https://apis.io/security/volt-io/volt-io-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Volt Plans Pricing](https://apis.io/plans/volt-io/volt-io-plans-pricing/)

#### FinOps (1)

What the API costs to run, by operation.

- [Volt Finops](https://apis.io/finops/volt-io/volt-io-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://volt.io/)
- [Documentation](https://docs.volt.io/)
- [Getting started](https://docs.volt.io/get-started)
- [API reference](https://docs.volt.io/api-reference)
- [Pricing](https://volt.io/pricing/)
- [Sign up](https://docs.volt.io/onboarding)
- [Support](https://volt.io/contact/)
- [Blog](https://volt.io/content-hub/)
- [Security](https://www.volt.io/.well-known/security.txt)
- [Compliance](https://volt.io/compliance/)
- [Terms of service](https://volt.io/legal/terms/)
- [Privacy policy](https://volt.io/legal/privacy/)
- [GitHub](https://github.com/volt-io)
- [Status](https://status.volt.io/)

## API Evangelist rating

**Kin Score 44.5** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 58.3 |
| Contract governance | 18.2 |
| Operational transparency | 47.6 |
| Developer ergonomics | 60.8 |
| Access clarity | 14.9 |

**Agent readiness 43.8** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | — |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 18.1** — Banking & Open Finance

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/volt-io/](https://apis.io/providers/volt-io/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Volt: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/volt-io/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
