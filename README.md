# FiveSocket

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

FiveSocket delivers a hosted MetaTrader 5 (MT5) API that lets developers securely read live account data such as balances, positions, candles, and trade history over REST, as well as place orders through a separate trading permission. The service includes a managed MCP server for MT5, optional read‑only MCP access, and OAuth‑based sign‑in with user‑approved scopes. New users receive a free trial of seven days or up to 100 API calls without a credit card, after which paid plans start at $9.99 per month for a single account and scale up to twenty accounts. The platform also provides built‑in prop‑firm order guards and backtesting tools, eliminating the need for a Windows machine or VPS.

**Areas:** Fintech · Trading · Meta Trader · Cloud · Forex · API · MetaTrader

## FiveSocket on APIs.io

Everything profiled for FiveSocket is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/fivesocket-com/](https://apis.io/providers/fivesocket-com/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [FiveSocket Accounts API](https://apis.io/apis/fivesocket-com/fivesocket-com-accounts-api/) — The Accounts API from FiveSocket, for accounts.
- [FiveSocket Market API](https://apis.io/apis/fivesocket-com/fivesocket-com-market-api/) — The Market API from FiveSocket, for market.
- [FiveSocket Ready API](https://apis.io/apis/fivesocket-com/fivesocket-com-ready-api/) — The Ready API from FiveSocket, for ready.
- [FiveSocket Server Verifications API](https://apis.io/apis/fivesocket-com/fivesocket-com-server-verifications-api/) — The Server Verifications API from FiveSocket, for server verifications.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [fivesocket-com-mcp.yml](https://apis.io/servers/fivesocket-com/fivesocket-com-mcp-yml/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [FiveSocket Agentic Access](https://apis.io/agentic-access/fivesocket-com/fivesocket-com-agentic-access/)

#### JSON Schema (11)

The data models the API reads and writes.

- [ApiError](https://apis.io/schemas/fivesocket-com/fivesocket-com-api-error/)
- [ApiReadiness](https://apis.io/schemas/fivesocket-com/fivesocket-com-api-readiness/)
- [BacktestRun](https://apis.io/schemas/fivesocket-com/fivesocket-com-backtest-run/)
- [ExecutionAudit](https://apis.io/schemas/fivesocket-com/fivesocket-com-execution-audit/)
- [ExecutionCommand](https://apis.io/schemas/fivesocket-com/fivesocket-com-execution-command/)
- [ExecutionSymbolsObservation](https://apis.io/schemas/fivesocket-com/fivesocket-com-execution-symbols-observation/)
- [NewsWindows](https://apis.io/schemas/fivesocket-com/fivesocket-com-news-windows/)
- [PropStatus](https://apis.io/schemas/fivesocket-com/fivesocket-com-prop-status/)
- [ServerVerificationStreamEvent](https://apis.io/schemas/fivesocket-com/fivesocket-com-server-verification-stream-event/)
- [Snapshot](https://apis.io/schemas/fivesocket-com/fivesocket-com-snapshot/)
- [SymbolsObservation](https://apis.io/schemas/fivesocket-com/fivesocket-com-symbols-observation/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Fivesocket Com Context](https://apis.io/jsonld/fivesocket-com/fivesocket-com-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [FiveSocket API Rules](https://apis.io/rules/fivesocket-com/fivesocket-com-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [FiveSocket Authentication](https://apis.io/security/fivesocket-com/fivesocket-com-authentication/)
- [FiveSocket Domain Security](https://apis.io/security/fivesocket-com/fivesocket-com-domain-security/)
- [FiveSocket Vulnerability Disclosure](https://apis.io/security/fivesocket-com/fivesocket-com-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [FiveSocket Plans Pricing](https://apis.io/plans/fivesocket-com/fivesocket-com-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://fivesocket.com/)
- [Documentation](https://docs.fivesocket.com/quickstart)
- [API reference](https://docs.fivesocket.com/llms.txt)
- [Pricing](https://fivesocket.com/pricing)
- [Security](https://fivesocket.com/security)
- [Terms of service](https://fivesocket.com/terms)
- [Privacy policy](https://fivesocket.com/privacy)
- [GitHub](https://github.com/fivesocket)

## API Evangelist rating

**Kin Score 49.9** — developing · rubric 0.44.1 · scored 2026-12-29

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 66.0 |
| Contract governance | 22.0 |
| Operational transparency | 14.3 |
| Developer ergonomics | 50.6 |
| Access clarity | 51.1 |

**Agent readiness 56.4** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | hosted |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |

**Regulatory alignment 32.5** — Securities & Market Data

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/fivesocket-com/](https://apis.io/providers/fivesocket-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for FiveSocket: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/fivesocket-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
