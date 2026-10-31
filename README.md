# Sanity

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

Sanity is a composable content platform providing a headless CMS with a real-time collaborative editor (Sanity Studio) and a powerful HTTP API for managing structured content. The Sanity Content Lake stores content as flexible documents queryable via GROQ (Graph-Relational Object Queries). Key API capabilities include document querying, mutations, real-time listening, asset management, project management, webhooks, scheduling, roles and permissions, vector embeddings, and AI-powered content agents.

**Areas:** Headless CMS · Content Management · GROQ · Real-Time · Structured Content · Developer Platform

## Sanity on APIs.io

Everything profiled for Sanity is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/sanity/](https://apis.io/providers/sanity/)** — or go straight to one of the APIs or properties below.

### APIs (10)

- [Sanity Mutation API](https://apis.io/apis/sanity/sanity-mutation-api/) — The Sanity Mutation API enables creating, updating, patching, and deleting documents in Content Lake. Mutations are submitted as arrays of operations…
- [Sanity Roles API](https://apis.io/apis/sanity/sanity-roles-api/) — The Sanity Roles API provides endpoints for managing user roles and permissions within Sanity projects. Supports predefined roles (Administrator,…
- [Sanity Scheduling API](https://apis.io/apis/sanity/sanity-scheduling-api/) — The Sanity Scheduling API enables scheduling content for future publication or unpublication at specific times, supporting editorial workflows and content…
- [Sanity Embeddings Index API](https://apis.io/apis/sanity/sanity-embeddings-index-api/) — The Sanity Embeddings Index API enables creating and managing vector embedding indexes for Content Lake documents, supporting semantic search and AI-powered…
- [Sanity Assets API](https://apis.io/apis/sanity/sanity-assets-api/) — The Sanity Assets API handles uploading, retrieving, and managing file and image assets in Content Lake. Assets are stored as documents and referenced from…
- [Sanity Listen API](https://apis.io/apis/sanity/sanity-listen-api/) — The Sanity Listen API provides real-time event streaming via Server-Sent Events (SSE) for content changes in a dataset. Clients can subscribe to a GROQ…
- [Sanity Mutations API](https://apis.io/apis/sanity/sanity-mutations-api/) — Create, update, and delete document operations
- [Sanity Projects API](https://apis.io/apis/sanity/sanity-projects-api/) — The Sanity Projects API enables programmatic management of Sanity projects including creating projects, managing datasets, configuring CORS origins,…
- [Sanity Query API](https://apis.io/apis/sanity/sanity-query-api/) — GROQ query operations against Content Lake
- [Sanity Webhooks API](https://apis.io/apis/sanity/sanity-webhooks-api/) — The Sanity Webhooks API enables configuring event-driven notifications for content changes. Webhooks can be created to trigger on document create, update,…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Arazzo workflows (14)

Multi-step workflows that chain operations into a business task.

- [Sanity Bootstrap Project](https://apis.io/arazzos/sanity/sanity-bootstrap-project-workflow/)
- [Sanity Bulk Delete by Query](https://apis.io/arazzos/sanity/sanity-bulk-delete-by-query-workflow/)
- [Sanity Compare Draft and Published](https://apis.io/arazzos/sanity/sanity-compare-draft-and-published-workflow/)
- [Sanity Create and Verify Document](https://apis.io/arazzos/sanity/sanity-create-and-verify-document-workflow/)
- [Sanity Discover Project Datasets](https://apis.io/arazzos/sanity/sanity-discover-project-datasets-workflow/)
- [Sanity Issue Token for Project](https://apis.io/arazzos/sanity/sanity-issue-token-for-project-workflow/)
- [Sanity Provision Dataset](https://apis.io/arazzos/sanity/sanity-provision-dataset-workflow/)
- [Sanity Publish Draft Document](https://apis.io/arazzos/sanity/sanity-publish-draft-document-workflow/)
- [Sanity Query Then Patch Document](https://apis.io/arazzos/sanity/sanity-query-then-patch-document-workflow/)
- [Sanity Register Webhook for Query](https://apis.io/arazzos/sanity/sanity-register-webhook-for-query-workflow/)
- [Sanity Rename Project](https://apis.io/arazzos/sanity/sanity-rename-project-workflow/)
- [Sanity Replace Document Asset](https://apis.io/arazzos/sanity/sanity-replace-document-asset-workflow/)
- [Sanity Upload Asset and Reference](https://apis.io/arazzos/sanity/sanity-upload-asset-and-reference-workflow/)
- [Sanity Upsert Document](https://apis.io/arazzos/sanity/sanity-upsert-document-workflow/)

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Sanity GROQ-Powered Webhooks](https://apis.io/asyncapis/sanity/sanity-webhooks-asyncapi/)

#### Event channels (3)

Individual events and webhooks the provider emits.

- [document/create](https://apis.io/channels/sanity/document-create/)
- [document/delete](https://apis.io/channels/sanity/document-delete/)
- [document/update](https://apis.io/channels/sanity/document-update/)

#### GraphQL (1)

GraphQL schemas.

- [Sanity GraphQL API](https://apis.io/graphqls/sanity/sanity-graphql/)

#### MCP servers (2)

Model Context Protocol servers that expose the API to agents.

- [MCP Server](https://apis.io/servers/sanity/mcp-server/)
- [sanity](https://apis.io/servers/sanity/sanity/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Sanity Agentic Access](https://apis.io/agentic-access/sanity/sanity-agentic-access/)

#### JSON Schema (11)

The data models the API reads and writes.

- [AssetDocument](https://apis.io/schemas/sanity/sanity-assetdocument/)
- [Dataset](https://apis.io/schemas/sanity/sanity-dataset/)
- [Sanity Document](https://apis.io/schemas/sanity/sanity-document/)
- [MutationResponse](https://apis.io/schemas/sanity/sanity-mutationresponse/)
- [MutationsRequest](https://apis.io/schemas/sanity/sanity-mutationsrequest/)
- [Project](https://apis.io/schemas/sanity/sanity-project/)
- [QueryResponse](https://apis.io/schemas/sanity/sanity-queryresponse/)
- [Token](https://apis.io/schemas/sanity/sanity-token/)
- [TokenWithKey](https://apis.io/schemas/sanity/sanity-tokenwithkey/)
- [Sanity Webhook](https://apis.io/schemas/sanity/sanity-webhook/)
- [WebhookInput](https://apis.io/schemas/sanity/sanity-webhookinput/)

#### JSON Structure (2)

Data models expressed in JSON Structure.

- [Sanity Document Structure](https://apis.io/json-structure/sanity/sanity-document-structure/)
- [Sanity Structure](https://apis.io/json-structure/sanity/sanity-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Sanity Context](https://apis.io/jsonld/sanity/sanity-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Sanity Vocabulary](https://apis.io/vocabularies/sanity/sanity-vocabulary/)

#### Examples (2)

Example requests and responses.

- [Sanity Mutate Documents Example](https://apis.io/examples/sanity/sanity-mutate-documents-example/)
- [Sanity Query Documents Example](https://apis.io/examples/sanity/sanity-query-documents-example/)

#### Collections (13)

Postman and Open Collection request collections.

- [Sanity HTTP API](https://apis.io/collections/sanity/open-sanity/)
- [Sanity HTTP Assets API](https://apis.io/collections/sanity/open-sanity-assets-api/)
- [Sanity HTTP Assets Listen API](https://apis.io/collections/sanity/open-sanity-listen-api/)
- [Sanity HTTP Assets Mutations API](https://apis.io/collections/sanity/open-sanity-mutations-api/)
- [Sanity HTTP Assets Projects API](https://apis.io/collections/sanity/open-sanity-projects-api/)
- [Sanity HTTP Assets Query API](https://apis.io/collections/sanity/open-sanity-query-api/)
- [Sanity HTTP Assets Webhooks API](https://apis.io/collections/sanity/open-sanity-webhooks-api/)
- [Sanity HTTP Assets API](https://apis.io/collections/sanity/postman-sanity-assets-api/)
- [Sanity HTTP Assets Listen API](https://apis.io/collections/sanity/postman-sanity-listen-api/)
- [Sanity HTTP Assets Mutations API](https://apis.io/collections/sanity/postman-sanity-mutations-api/)
- [Sanity HTTP Assets Projects API](https://apis.io/collections/sanity/postman-sanity-projects-api/)
- [Sanity HTTP Assets Query API](https://apis.io/collections/sanity/postman-sanity-query-api/)
- [Sanity HTTP Assets Webhooks API](https://apis.io/collections/sanity/postman-sanity-webhooks-api/)

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [Sanity — asyncapi rules](https://apis.io/rules/sanity/sanity-asyncapi-spectral-rules/)
- [Sanity — jsonschema rules](https://apis.io/rules/sanity/sanity-jsonschema-spectral-rules/)
- [Sanity API Rules](https://apis.io/rules/sanity/sanity-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Sanity Authentication](https://apis.io/security/sanity/sanity-authentication/)
- [Sanity Domain Security](https://apis.io/security/sanity/sanity-domain-security/)
- [Sanity Trust Center](https://apis.io/security/sanity/sanity-trust-center/)
- [Sanity Vulnerability Disclosure](https://apis.io/security/sanity/sanity-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Sanity Plans Pricing](https://apis.io/plans/sanity/sanity-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Sanity Rate Limits](https://apis.io/rate-limits/sanity/sanity-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Sanity Finops](https://apis.io/finops/sanity/sanity-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.sanity.io)
- [Documentation](https://www.sanity.io/docs)
- [Getting started](https://www.sanity.io/docs/getting-started-with-sanity)
- [Pricing](https://www.sanity.io/pricing)
- [Blog](https://www.sanity.io/blog)
- [GitHub](https://github.com/sanity-io)
- [Status](https://status.sanity.io)

## API Evangelist rating

**Kin Score 50.6** — developing · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 60.0 |
| Contract quality | 70.7 |
| Contract governance | 27.3 |
| Operational transparency | 36.8 |
| Developer ergonomics | 62.4 |
| Access clarity | 26.3 |

**Agent readiness 46.5** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | derived (partial credit) |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |

**Regulatory alignment 27.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/sanity/](https://apis.io/providers/sanity/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Sanity: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/sanity/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
