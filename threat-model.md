# Threat model — Pointsman roads demo

## 1.1 Header

- **Project**: the Pointsman roads demo (`geolonia/pointsman-demo-roads`),
  live at https://roads.demo.pointsman.net: a public page where visitors
  send road restriction reports that Pointsman checks, a Cloudflare Worker
  that runs the FIWARE bridge, and a GitHub review queue.
- **Version binding**: commit `17fda06ed595fa796890e81666e62e9bc27c999d` on
  `main` (2026-12-16 JST). The repository has no releases: Cloudflare
  Workers Builds deploys `main` *(documented, README section Deployment)*.
  A report is triaged against this model as it stood at the commit the
  reporter ran or saw deployed.
- **Engine pin, not the binding**: `engine.json` pins `geolonia/pointsman`
  commit `9885d60a78317f5ffdcc736f26899ea00ee8c1e6`, release `v0.24.2`. A
  move of that pin alone does not re-bind this model (§1.16).
- **Date / author**: 2026-12-16, drafted with AI assistance for the
  maintainer of the Pointsman repositories. Not yet reviewed.
- **Generation metadata**:
  - Model/agent: Claude Opus 5.5 in Claude Code (desktop app).
  - Effort level: low.
  - Plugins/skills: `geolonia-skills:threat-model-geolonia`; the
    Alpha-Omega `threat-model` plugin, version 1.2.1, commit
    `192fd60cd0afe8851128ce4c68ed68c174c11948`, used for its references, its
    validator and its JSON exporter (its specialists were not installed; the
    procedure was followed by hand). Geolonia question bank sections used:
    A (hosted service), B (LLM in the loop), E (CLI and GitHub Actions, for
    the workflows and the build) and G (meta).
- **Reporting cross-reference**: findings against a §1.11 property are
  reported privately through GitHub's private vulnerability reporting for
  this repository, which is switched on, or the organisation's default
  security policy *(assumption, Q5)*. Findings that §1.3, §1.10 or §1.12
  cover are answered by citing this document.
- **Status**: unratified draft, 2026-12-16. An **inferred** claim may
  escalate a report but never close it, and an **assumption** closes nothing
  under the `strict` policy below.
- **Triage policy**: `strict` *(assumption, Q22)*.
- **Provenance legend**: *documented* = stated in a maintainer-authored
  source of this repository or of the engine, cited by section or comment;
  *maintainer* = a dated answer to a §1.18 question; *assumption* = a
  conservative default the author applies now, tied to a §1.18 question;
  *inferred* = an open question, tied to a §1.18 question.
- **Glossary**: see "Appendix A: glossary" at the end.
- **Draft confidence**: 172 documented / 0 maintainer / 0 inferred / 32 assumption.
- **Backtest note**: an 18-item corpus in 7 clusters: 9 items carry a real
  historical outcome (the issues of the review of November 2026 that touch
  the deployed contract, and one dependency advisory fixed by a version
  bump), 9 are synthesized. Histogram: 9 `VALID`, 4
  `BY-DESIGN: property-disclaimed` (closed), 3
  `BY-DESIGN: property-disclaimed` (escalated), 1
  `OUT-OF-MODEL: dependency-contract` (closed), 1
  `OUT-OF-MODEL: adversary-not-in-scope` (escalated). Of the 8
  historically-fixed items, 1 routes to a closing disposition (the fail-safe
  figure): the MapLibre advisory, which routes to
  `OUT-OF-MODEL: dependency-contract` because the fix was the version bump
  §1.9 asks for. 5 of 18 items close; 4 escalate on an assumption. No
  contradiction with a §1.18 question was found. The routing table is
  producer-side and not in the repository.
- **Sibling models**: the engine model, `threat-model.md` in
  `geolonia/pointsman` at commit
  `64e8c7796b99e975d1658f52634dccaeb19c32c7` (pointsman#382), bound to
  engine release `v0.27.1`. It covers the FIWARE bridge
  (`packages/fiware`, its family `bridge`), the engine API, the decision
  profiles' engine-side behaviour and the model calls, and it lists this
  repository as out of its scope *(documented, the engine model §1.3 item
  The demos)*. This model covers only what this repository owns and cites
  the engine model for the rest. This repository runs the bridge of the
  release its `engine.json` pins, which is older than the engine model's
  binding; a bridge finding is triaged in `geolonia/pointsman` against the
  engine model by that model's own binding rule *(assumption, Q6)*.

The roads demo shows Pointsman on a FIWARE data platform. A visitor picks a
prepared road restriction report (or, when it is switched on, writes one);
the Worker stores it as a `RoadRestriction` entity in the GeonicDB context
broker; the broker notifies the Worker, whose bridge asks Pointsman to check
it; reports that need a person become GitHub issues here, and team members
answer them with `/publish` or `/reject`. Everything is deleted after a
day.

> **Triager quick-start.** Given an inbound finding:
> 0. Read the triage policy above (`strict`). It decides what an
>    **assumption** may do in step 8.
> 1. Locate the sink → look up its row in the §1.7 input-trust table (or the
>    §1.8 output statement, for "downstream may assume X" findings).
> 2. Locate the contract dimension → for numeric domain and representational
>    limits, failure/exception atomicity, recursive or cyclic topology,
>    callback/collaborator execution, serialization/reconstruction,
>    reference/object lifecycle, concurrency/reentrancy, resource complexity,
>    or the project-specific `x-prompt-injection`, `x-published-text` and
>    `x-cost-exposure` dimensions, follow the component's row in the §1.7
>    matrix to its owning claim.
> 3. Check the required attacker capability and control kind against
>    §1.7/§1.10; distinguish data from size, type/class, callback code,
>    collaborator implementation, resource name and serialized state.
> 4. Check the affected component against §1.2/§1.3, and any required
>    configuration against §1.6. A finding in the bridge or the engine goes
>    to the engine model (§1.1 Sibling models).
> 5. If the root cause is in a dependency, apply §1.9.
> 6. Apply §1.17's precedence order, beginning with an exact §1.15 match.
> 7. Assign exactly one §1.17 disposition, citing the licensing section and
>    its provenance. If none fits, assign `MODEL-GAP` and trigger §1.16; do
>    not improvise.
> 8. **Before closing, check the provenance of the claim that licenses the
>    close.** This gate applies to every `OUT-OF-MODEL: *`, `BY-DESIGN: *`
>    and `KNOWN-NON-FINDING` route; `VALID` and `MODEL-GAP` are unaffected.
>    - **documented** or **maintainer** → close.
>    - **inferred** → **escalate, never close**, under either policy.
>    - **assumption** → escalate under `strict` (this model). Under `relaxed`
>      it licenses only a **provisional** close for `trusted-input`,
>      `adversary-not-in-scope`, `unsupported-component`,
>      `non-default-build` or a non-security-critical `property-disclaimed`.
>    - An **assumption** never closes `KNOWN-NON-FINDING`, a
>      security-critical `property-disclaimed` or `dependency-contract`.
>    - A disclaimer that rests on the **absence** of a statement never closes
>      a security-critical report, whatever its tag. §1.12 marks the basis of
>      each disclaimer.
>    Record the outcome as `closed`, `provisional` or `escalated` (§1.17).

## 1.2 Scope and intended use

The demo's intended use is to show visitors, who know nothing about FIWARE
or AI, how Pointsman checks reports before they are published *(documented,
README section The page)*. It is a demo: one deployment, public data,
deleted after a day, no promise of availability *(assumption, Q1)*. The
same Worker answers on the custom domain and on
`pointsman-demo-roads.geolonia.workers.dev` *(documented, wrangler.jsonc
comment on routes)*.

Operational state that matters for threats, as of 2026-12-16: free text is
off in production (the live `GET /api/config` answers `freeText: false`,
because no Turnstile keys are set), so only the prepared reports of
`src/reports.ts` reach the model *(documented, issue 125: free text is off
today)*.

Roles, as this model uses them:

- **Visitor**: anyone on the page or calling `/api/*`. Holds no credential.
  Picks a prepared report, or writes a free-text report when free text is
  on; this makes the visitor the *state author* of the engine model.
  Untrusted *(documented, README section Limits)*.
- **Visitor with a report key**: the visitor who sent a prepared report
  gets a random key and may decide that report once, while it waits for a
  person *(documented, README section API for the page)*.
- **GitHub commenter**: any GitHub account; the repository is public.
  Untrusted *(documented, src/review.ts header comment)*.
- **Reviewer**: a commenter whose `author_association` on the issue is
  `OWNER`, `MEMBER` or `COLLABORATOR`; GitHub reports `MEMBER` for every
  member of the organisation, whether or not they can write to this
  repository *(assumption, Q2)*. Trusted to publish or reject demo reports.
- **Broker tenant writer**: whoever holds the API key of the broker tenant
  `pointsman_demo`: this Worker, the operator's scripts, and any app the
  operator gives the key to. Can create reports, resolve reviews and
  complete Tasks without passing this Worker's checks *(documented, README
  How it works item 7: any app that writes the result resolves the
  review)*.
- **Pull-request author**: whoever opens a pull request here. Their code
  runs in the `CI` workflow without secrets; a merge needs a review
  *(documented, .github/workflows/ci.yml permissions and checkout
  persist-credentials)*.
- **Operator**: owns the Cloudflare account, the Worker's secrets, the
  Workers Builds settings, the GitHub App and the repository settings.
  Trusted *(documented, README section Setup)*.
- **Collaborators**: the Pointsman deployment (with Workers AI behind it),
  the GeonicDB broker, GitHub, Cloudflare Turnstile. Trusted to receive
  what the Worker sends; their answers are data (§1.9).

### Component families

| Family | Representative entry point | Touches outside the process? | In model? | Provenance |
| --- | --- | --- | --- | --- |
| `demo-api` — the page's API in `src/index.ts` function `api`, with `src/reports.ts` and `src/limits.ts` | `POST /api/reports`, `POST /api/reports/{id}/resolve`, the `GET /api/*` routes | network to the broker, Pointsman and Turnstile; KV, Durable Objects, rate limit, Cache API | in | *(documented, README section API for the page)* |
| `demo-bridge-host` — what the Worker does around the engine's bridge: `/notify`, `/reviews`, the queue consumer, issues and Alerts after a decision, in `src/index.ts` functions `notify`, `queue`, `afterDecisions`, `openIssue`, `createAlert` | `POST /notify`, `POST /reviews`, queue `pointsman-demo-bridge` | network to the broker, Pointsman and GitHub; KV; the queue | in | *(documented, README section How it works)* |
| `demo-github` — the review queue: `src/index.ts` function `webhook`, `src/review.ts`, `src/github.ts` | `POST /github/webhook` | network to Pointsman, the broker and GitHub; KV; Durable Objects | in | *(documented, README How it works item 6)* |
| `demo-cleanup` — the hourly deletion, `src/index.ts` function `cleanup`, and the counters' alarm in `src/limits.ts` | cron `17 * * * *` | network to the broker, Pointsman and GitHub; KV | in | *(documented, README How it works item 8)* |
| `demo-page` — the page in `site/`: `app.js`, `safe.js`, `index.html`, `_headers` | the browser that loads the page | network from the browser to the Worker, unpkg, Google Fonts and GSI | in | *(documented, README section The page)* |
| `demo-build` — `wrangler.jsonc`, `engine.json`, `scripts/fetch-engine.mjs`, `scripts/deploy-config.mjs`, the workflows `ci.yml` and `examples-check.yml` with `scripts/check-examples.mjs`, and the Workers Builds settings | the deploy of `main`; a pull request; the weekly examples check | network to GitHub, npm, Cloudflare and Pointsman | in | *(documented, README sections Deployment and Examples check)* |
| `engine/` — the engine checkout, git-ignored, with the bridge `packages/fiware` | n/a | n/a | out (§1.3, sibling model) | *(documented, scripts/fetch-engine.mjs header comment)* |
| `scripts/setup.mjs`, `scripts/resolve.mjs`, `scripts/work-order.mjs` — operator tools run by hand with the broker key | n/a | network to the broker and GitHub | out (§1.3) | *(documented, README section Setup)* |
| `test/`, `e2e/`, `playwright.config.ts`, `vitest.config.ts` | n/a | none in a deployment | out (§1.3) | *(documented, README section Development)* |

## 1.3 Out of scope (explicit non-goals)

- **The engine and the bridge.** The bridge's request check, its decisions,
  its writes to the broker and its retries are the engine's, in its family
  `bridge`; the engine API, token scopes and model calls too. Findings there
  go to the engine model (§1.1) *(documented, the engine model §1.3 item The
  demos)*. In this model the demo's own code around the bridge is in scope:
  which routes reach the bridge, the route configuration in `src/index.ts`,
  and what the demo does after a decision.
- **The operator tools** `scripts/setup.mjs`, `scripts/resolve.mjs` and
  `scripts/work-order.mjs` run by hand with the broker key and do not run
  in the Worker *(documented, README section Setup)*. Findings there are
  `OUT-OF-MODEL: unsupported-component`.
- **Tests** (`test/`, `e2e/`) run only in development and CI, against
  throwaway secrets and a closed local port *(documented, README section
  Development)*.
- **The Pointsman deployment**: the profiles, their thresholds and the
  token's scope live in a private configuration repository, not here
  *(documented, README section Setup, the POINTSMAN_TOKEN row)*.
- **The broker**: GeonicDB, its tenant access control and its firewall are
  trusted collaborators (§1.9).
- **Threats not defended against**, each with a reason:
  - A person with the Cloudflare account, the Worker's secrets, the broker
    key or merge rights on `main` has already won: they can deploy any code
    or write any entity *(assumption, Q17)*.
  - The Cloudflare platform (Workers isolation, KV, Durable Objects, Rate
    Limiting, Queues, Cache API, Workers Builds) and GitHub are trusted;
    their faults are their own *(assumption, Q17)*.
  - Network observers: every outbound call is https, and `checkEnv`
    refuses a non-https Pointsman or broker URL except on localhost
    *(documented, src/env.ts function checkEnv)*.
  - Availability: the demo makes no uptime promise; a limit reached or a
    collaborator down shows an error on the page *(assumption, Q1)*.
  - Correctness of the model's answers: prepared reports can stop giving
    their expected action after a model update *(documented, README section
    Examples check)*.
  - Personal data: the page asks people not to write any *(documented,
    README section Limits: do not write personal data)*.

## 1.4 Trust boundaries and data flow

```mermaid
flowchart LR
  V["Visitor (untrusted)"] -->|"/api/* : prepared id, or free text + Turnstile"| W["Demo Worker"]
  W -->|"create RoadRestriction"| B["GeonicDB tenant"]
  B -->|"/notify, /reviews + x-bridge-secret"| W
  W -->|"decide, resolve, feedback, close (token)"| P["Pointsman + Workers AI"]
  W -->|"issues for prepared reports (GitHub App)"| G["GitHub issues"]
  C["GitHub commenter (untrusted)"] -->|"comment"| G
  G -->|"signed webhook"| W
  T["Tenant writers (broker's access control)"] -->|"entities"| B
  W -->|"JSON, page files"| V
```

The boundaries are: the visitor's request into `/api/*`; the broker's
notification into `/notify` and `/reviews`, guarded by the shared secret;
GitHub's webhook into `/github/webhook`, guarded by the signature; and the
page, which renders text other visitors wrote.

Reachability preconditions:

- A finding in `demo-api` is in model if a visitor can reach it with an
  HTTP request to `/api/*` *(documented, README section API for the page)*.
- A finding in `demo-bridge-host` is in model if it is reachable from a
  notification that carries the secret, or from report text a visitor can
  write *(documented, README section How it works)*.
- A finding in `demo-github` is in model if it is reachable from a comment
  on a public issue of this repository *(documented, README How it works
  item 6)*.
- A finding in `demo-cleanup` is in model if it is reachable from data the
  hourly run reads from the broker and Pointsman *(documented, README How
  it works item 8)*.
- A finding in `demo-page` is in model if it is reachable from data the
  Worker serves: report text, answers, the graph SVG *(documented,
  site/safe.js header comment)*.
- A finding in `demo-build` is in model if it is reachable from a pull
  request or from the `engine.json` pin *(documented, README section
  Deployment)*.

## 1.5 Assumptions about the environment

The Worker runs on Cloudflare Workers with compatibility date `2026-10-01`
and the flag `global_fetch_strictly_public`, so its fetches leave through
the public network *(documented, wrangler.jsonc comment on
compatibility_flags)*. Requests are handled concurrently; the daily counters
are Durable Objects, which handle one call at a time *(documented,
src/limits.ts header comment)*. KV shows a write in other locations up to a
minute late *(documented, src/limits.ts header comment)*. The page needs a
current browser.

### No-surprise side-effects inventory

| Effect | Stance | Components | Conditions | Provenance |
| --- | --- | --- | --- | --- |
| outbound-network | present | demo-api, demo-bridge-host, demo-github, demo-cleanup | only to `POINTSMAN_URL`, `BROKER_URL`, `api.github.com` and `challenges.cloudflare.com` | *(assumption, Q4)* |
| child-processes | absent | demo-api, demo-bridge-host, demo-github, demo-cleanup | the Worker runtime has none | *(assumption, Q4)* |
| storage-writes | present | demo-api, demo-bridge-host, demo-github, demo-cleanup | KV `DEMO` keys `report:`, `issue:`, `decision-issue:`, `decision-pending:`, `issue-limited:`, `review-close:`, each with a time to live; Durable Object counters; the Cache API for read routes | *(assumption, Q4)* |
| visitor-address-kept | present | demo-api | the IPv4 address or IPv6 /64 is a key in the visitors counter, deleted by its alarm after two days | *(documented, README section Limits: the visitor's address is kept only there)* |
| logging | present | demo-api, demo-bridge-host, demo-github, demo-cleanup | `console.error` and `console.warn` with entity ids, decision ids, issue numbers and status codes; broker errors carry the status only; platform observability is on | *(assumption, Q21)* |
| github-writes | present | demo-bridge-host, demo-github, demo-cleanup | issues, comments, labels and closing, through the GitHub App, on this repository only | *(documented, src/github.ts header comment)* |
| browser-requests | present | demo-page | the page loads MapLibre and PMTiles from unpkg with integrity hashes, fonts from Google, tiles and shelter data from GSI | *(documented, site/_headers comment)* |

## 1.6 Build-time and configuration variants

| Setting | Default in the repository | Security effect | Support posture | Provenance |
| --- | --- | --- | --- | --- |
| `TURNSTILE_SECRET` and `TURNSTILE_SITE_KEY` (free text) | unset: prepared reports only | set, visitors may send free text that reaches the model, the public list and possibly the residents' map | supported; off in production today; the limits of issue 125 apply when on | *(assumption, Q3)* |
| `BRIDGE_QUEUE` binding | set in `wrangler.jsonc` | unset, `/notify` handles entities in the request and a failure is retried by the broker | supported for development only | *(assumption, Q3)* |
| `ALLOWED_ORIGINS` | the two addresses of the page and `http://localhost:8787` | origins whose browsers get CORS answers; requests without an `Origin` header are answered too | supported as shipped | *(assumption, Q3)* |
| `DAILY_LIMIT`, `DAILY_ISSUE_LIMIT` | 300 and 20 | caps on reports and issues a UTC day | supported; any positive number | *(documented, src/env.ts function checkEnv)* |
| `workers_dev` | on | a second address for the same Worker | supported | *(documented, wrangler.jsonc comment on routes)* |
| Workers Builds preview builds | off, outside the repository | on, pull request code would run against the real broker and GitHub | unsupported | *(documented, README section Deployment: previews would run pull request code)* |
| `engine/` as a link to a local checkout | none | the build would run uncommitted engine code without the pin check | development only | *(documented, scripts/fetch-engine.mjs comment: a link is for development)* |

## 1.7 Assumptions about inputs

### Per-input-operand trust table

The Worker answers 11 HTTP routes, the preflight `OPTIONS` for `/api/*`,
the cron trigger and the queue; every one has a row below. The page's
static files are served by the platform and have no operand.

| Entry point | Input operand | Attacker-controllable? | Control kind | Caller must enforce | Provenance |
| --- | --- | --- | --- | --- | --- |
| `POST /api/reports` | `prepared` and `lang` | yes | data | none — `P-FREE-TEXT-GATED` | *(documented, src/reports.ts function parseReport)* |
| `POST /api/reports` | free-text `roadName`, `status`, `description`, `location` | yes | data, size | readers of the report text treat it as untrusted; the operator keeps free text off until issue 125 is resolved | *(documented, issue 125 and README section Limits)* |
| `POST /api/reports` | `turnstile` token | yes | data | none — `P-FREE-TEXT-GATED` | *(documented, README section Limits)* |
| `POST /api/reports`, `POST /api/reports/{id}/resolve` | `cf-connecting-ip`, set by the platform | partly: a visitor with many addresses | rate | none — `P-PER-VISITOR-RATE` | *(documented, README section Limits)* |
| `POST /api/reports`, `POST /api/reports/{id}/resolve` | body size | yes | size | the platform's request size limit bounds the body | *(assumption, Q9)* |
| `POST /api/reports/{id}/resolve` | `{id}` in the path | yes | resource-name | none — `P-READ-ROUTES-FIXED` | *(documented, README section API for the page)* |
| `POST /api/reports/{id}/resolve` | `action`, `key` | yes | data | none — `P-VISITOR-DECIDES-OWN-PREPARED` | *(documented, README section API for the page)* |
| `GET /api/reports`, `GET /api/reports/{id}`, `GET /api/decisions`, `GET /api/stats`, `GET /api/config` | the path and the report id | yes | resource-name | visitors write no personal data: every report is public | *(documented, README section Limits: do not write personal data)* |
| `GET /api/graph` | `format`, `lang` | yes | data | none — `P-READ-ROUTES-FIXED` | *(documented, README section API for the page)* |
| every `/api/*` route and `OPTIONS` | `Origin` header | yes | data | nothing relies on CORS: the API holds no per-user data | *(assumption, Q10)* |
| `POST /notify`, `POST /reviews` | `x-bridge-secret` header | yes | data | none — `P-NOTIFY-SECRET-ROUTES` | *(documented, README section Setup, the NOTIFY_SECRET row)* |
| `POST /notify`, queue messages | the notified entity's attributes, read from the broker | yes, by a visitor through the report text | data | readers of the report text treat it as untrusted; the operator keeps free text off until issue 125 is resolved | *(documented, issue 125)* |
| queue `pointsman-demo-bridge` | message body, written by the bridge | no | serialized-state | none — `P-NOTIFY-SECRET-ROUTES` | *(documented, README: the Worker puts the id and type on a queue)* |
| `POST /github/webhook` | `x-hub-signature-256` | yes | data | none — `P-WEBHOOK-SIGNED` | *(documented, src/github.ts function verifyWebhook comment)* |
| `POST /github/webhook` | the comment body | yes, any GitHub account | data | none — `P-REVIEWERS-ONLY` | *(documented, src/review.ts header comment)* |
| `POST /github/webhook` | `author_association`, labels, issue state, set by GitHub inside the signed payload | no | data | none — `P-WEBHOOK-SIGNED` | *(documented, src/index.ts webhook comment: only members can set the demo label)* |
| cron `17 * * * *` | entities, `createdAt`, Decision links and reviews read from the broker and Pointsman | partly, through the broker's writers | data | none — `P-DELETE-AFTER-A-DAY` | *(documented, README section Limits)* |
| the Workers Builds build | `engine.json` `repository` and `ref` | no: changed only by a merge to `main` | resource-name | none — `P-ENGINE-PIN-FIXED` | *(documented, scripts/fetch-engine.mjs header comment)* |
| the Workers Builds build | `DEMO_KV_ID` and the Worker's secrets | no | data | the operator keeps the build settings and the Worker's secrets as the README lists them | *(documented, README sections Setup and Deployment)* |
| workflow `CI` on `pull_request` | the pull request's files | yes, the pull-request author | callback-code | none — `P-CI-NO-SECRETS-ON-PR` | *(documented, .github/workflows/ci.yml permissions)* |

### Size, shape and rate

Free-text reports: a description of 5 to 300 characters, a road name of at
most 60, a Point or a LineString of 2 to 20 positions inside the demo area
*(documented, src/reports.ts LIMITS and parseGeometry)*. The body is read
whole before these checks; the Worker sets no body limit of its own
*(assumption, Q9)*. Rates: 10 report or resolve requests per address and
minute, `DAILY_LIMIT` reports and `DAILY_ISSUE_LIMIT` issues per UTC day, 2
issue reports per visitor per day *(documented, README section Limits)*.

### Contract-dimension matrix

| Component | Dimension | Status | Conditions / boundary | Routes to | Provenance |
| --- | --- | --- | --- | --- | --- |
| demo-api | numeric-domain | claimed | field lengths, positions and the demo area are checked before anything is stored | §1.11 `P-FREE-TEXT-GATED` | *(documented, src/reports.ts function parseReport)* |
| demo-api | failure-atomicity | claimed | a report the broker refused gives its daily slot back; the KV record is written before the entity | §1.11 `P-DAILY-REPORT-CEILING` | *(documented, src/index.ts comment: not accepted, so not counted)* |
| demo-api | recursive-cyclic-topology | N/A | only flat fields of the body are read; the JSON parser is the platform's | §1.9 | *(documented, src/reports.ts function parseReport)* |
| demo-api | callback-execution | N/A | the API takes no code from callers | §1.7 | *(documented, README section API for the page)* |
| demo-api | serialization-reconstruction | N/A | KV records and entities are read back as plain JSON values; no classes are rebuilt | §1.7 | *(documented, src/index.ts interface ReportRecord comment)* |
| demo-api | reference-lifecycle | N/A | no references outlive a request; ids name broker entities | §1.7 | *(documented, src/index.ts interface ReportRecord comment)* |
| demo-api | concurrency-reentrancy | claimed | the daily counters hold under parallel requests | §1.11 `P-DAILY-REPORT-CEILING` | *(documented, src/limits.ts header comment)* |
| demo-api | resource-complexity | disclaimed | no body size limit of the Worker's own | §1.12 `D-BODY-SIZE` | *(assumption, Q9)* |
| demo-api | x-prompt-injection | disclaimed | free text reaches the model when free text is on | §1.12 `D-PROMPT-INJECTION` | *(documented, issue 125)* |
| demo-api | x-published-text | disclaimed | every report's text is public on the API and the page | §1.12 `D-REPORTS-PUBLIC` | *(documented, issue 125)* |
| demo-api | x-cost-exposure | claimed | at most `DAILY_LIMIT` reports a day reach Pointsman | §1.11 `P-DAILY-REPORT-CEILING` | *(documented, README section Limits)* |
| demo-bridge-host | numeric-domain | N/A | no arithmetic on input; retry delays come from the engine | §1.3 | *(documented, src/index.ts queue comment)* |
| demo-bridge-host | failure-atomicity | disclaimed | the issue and the Alert after a decision are not tried again | §1.12 `D-ISSUE-ALERT-BEST-EFFORT` | *(documented, README section How it works: not tried again)* |
| demo-bridge-host | recursive-cyclic-topology | N/A | the demo's code reads fixed attribute paths of an entity | §1.7 | *(documented, src/index.ts function demoReportOf comment)* |
| demo-bridge-host | callback-execution | N/A | collaborators are HTTP services, covered in §1.9 | §1.9 | *(documented, README section How it works)* |
| demo-bridge-host | serialization-reconstruction | N/A | a queue message holds only the entity's id and type | §1.7 | *(documented, README: the Worker puts the id and type on a queue)* |
| demo-bridge-host | reference-lifecycle | N/A | no references outlive a message | §1.7 | *(documented, README: the queue handler reads the entity from the broker)* |
| demo-bridge-host | concurrency-reentrancy | claimed | a retried notification does not open a second issue | §1.11 `P-ISSUE-FOR-PREPARED` | *(documented, src/index.ts comment: must not open a second issue)* |
| demo-bridge-host | resource-complexity | N/A | the work per message is fixed: at most three reads of the broker for an issue or an Alert | §1.7 | *(documented, src/index.ts function openIssue comment)* |
| demo-bridge-host | x-prompt-injection | disclaimed | the report text reaches the model through the bridge, and the Alert description | §1.12 `D-PROMPT-INJECTION` | *(documented, issue 125)* |
| demo-github | numeric-domain | N/A | issue numbers come from the signed payload | §1.7 | *(documented, src/github.ts function verifyWebhook comment)* |
| demo-github | failure-atomicity | disclaimed | no atomicity across the writes to Pointsman, the broker, KV and GitHub | §1.12 `D-WEBHOOK-DELIVERY` | *(assumption, Q12)* |
| demo-github | recursive-cyclic-topology | N/A | commands are read line by line from the comment | §1.7 | *(documented, src/review.ts function parseCommand)* |
| demo-github | callback-execution | N/A | no code from comments runs | §1.7 | *(documented, src/review.ts function parseCommand)* |
| demo-github | serialization-reconstruction | N/A | the issue record in KV is plain JSON written by this Worker | §1.7 | *(documented, src/index.ts interface IssueRecord)* |
| demo-github | reference-lifecycle | N/A | the KV issue record expires after two days | §1.7 | *(documented, src/index.ts constant KV_TTL)* |
| demo-github | concurrency-reentrancy | disclaimed | a redelivered webhook runs the command again | §1.12 `D-WEBHOOK-DELIVERY` | *(assumption, Q12)* |
| demo-github | resource-complexity | claimed | a person who may not review gets one answer per issue and day | §1.11 `P-ISSUE-CEILING` | *(documented, README section Limits)* |
| demo-github | x-published-text | claimed | issues carry only the repository's prepared texts and the model's answers | §1.11 `P-NO-VISITOR-TEXT-TO-GITHUB` | *(documented, README How it works item 3)* |
| demo-github | x-cost-exposure | claimed | at most `DAILY_ISSUE_LIMIT` issues a day | §1.11 `P-ISSUE-CEILING` | *(documented, README section Limits)* |
| demo-cleanup | numeric-domain | N/A | time comparisons only | §1.7 | *(documented, src/index.ts constant KEEP_MS)* |
| demo-cleanup | failure-atomicity | claimed | a failure is logged and tried again the next hour; the run goes on | §1.11 `P-DELETE-AFTER-A-DAY` | *(documented, README section Limits)* |
| demo-cleanup | recursive-cyclic-topology | claimed | the walk along replaced Decision entities stops after 50 | §1.11 `P-DELETE-AFTER-A-DAY` | *(documented, src/index.ts function cleanup comment)* |
| demo-cleanup | callback-execution | N/A | no caller code | §1.7 | *(documented, README section Limits)* |
| demo-cleanup | serialization-reconstruction | N/A | plain JSON from the broker and Pointsman | §1.7 | *(documented, src/broker.ts class Broker)* |
| demo-cleanup | reference-lifecycle | claimed | the next link is read before an entity is deleted, so a failed delete leaves the rest reachable | §1.11 `P-DELETE-AFTER-A-DAY` | *(documented, src/index.ts comment: read the next link before deleting)* |
| demo-cleanup | concurrency-reentrancy | claimed | deletes treat 404 as done and closes treat 409 as done, so a repeated run does no harm | §1.11 `P-DELETE-AFTER-A-DAY` | *(documented, src/broker.ts function delete comment)* |
| demo-cleanup | resource-complexity | claimed | at most 5000 reports and 10 pages of reviews per profile in a run | §1.11 `P-DELETE-AFTER-A-DAY` | *(documented, src/broker.ts function listRoadRestrictions comment)* |
| demo-page | numeric-domain | N/A | numbers are shown as text | §1.8 | *(documented, site/safe.js header comment)* |
| demo-page | failure-atomicity | N/A | rendering only | §1.8 | *(documented, site/safe.js header comment)* |
| demo-page | recursive-cyclic-topology | N/A | the page walks the API's fixed shapes | §1.8 | *(documented, site/safe.js header comment)* |
| demo-page | callback-execution | N/A | no data becomes code: text is put as text | §1.11 | *(documented, site/safe.js header comment)* |
| demo-page | serialization-reconstruction | claimed | the graph SVG is parsed and reduced to an allow-list of elements and attributes | §1.11 `P-PAGE-TEXT-ONLY` | *(documented, site/safe.js comment on cleanSvg)* |
| demo-page | reference-lifecycle | N/A | no references kept between page loads | §1.8 | *(documented, site/safe.js header comment)* |
| demo-page | concurrency-reentrancy | N/A | one page, one event loop | §1.8 | *(documented, site/safe.js header comment)* |
| demo-page | resource-complexity | N/A | the page shows at most a day of reports, bounded by the daily limit | §1.11 | *(documented, README section Limits)* |
| demo-page | x-published-text | claimed | report text is shown as text only | §1.11 `P-PAGE-TEXT-ONLY` | *(documented, site/safe.js header comment)* |
| demo-build | numeric-domain | N/A | no numeric input | §1.7 | *(documented, scripts/fetch-engine.mjs header comment)* |
| demo-build | failure-atomicity | claimed | a failed fetch never leaves an `engine/` a later run would trust | §1.11 `P-ENGINE-PIN-FIXED` | *(documented, scripts/fetch-engine.mjs comment: moved into place only when complete)* |
| demo-build | recursive-cyclic-topology | N/A | no recursive input | §1.7 | *(documented, scripts/fetch-engine.mjs header comment)* |
| demo-build | callback-execution | disclaimed | the build runs the engine commit and the npm packages of the lockfile as published | §1.12 `D-BUILD-DEPENDENCIES` | *(documented, .github/dependabot.yml comments)* |
| demo-build | serialization-reconstruction | N/A | `engine.json` and `wrangler.jsonc` are read as data | §1.7 | *(documented, scripts/deploy-config.mjs header comment)* |
| demo-build | reference-lifecycle | N/A | none | §1.7 | *(documented, scripts/deploy-config.mjs header comment)* |
| demo-build | concurrency-reentrancy | N/A | a newer push cancels a pull request's CI run; deploys are the platform's | §1.7 | *(documented, .github/workflows/ci.yml concurrency comment)* |
| demo-build | resource-complexity | N/A | job timeouts of 10 and 15 minutes | §1.7 | *(documented, .github/workflows/ci.yml timeout-minutes)* |

## 1.8 Assumptions and guarantees about outputs

| Output channel | Component | Taint | Downstream must not assume | Provenance |
| --- | --- | --- | --- | --- |
| `GET /api/*` JSON: report text, location, answers, NGSI-LD data | demo-api | same as input: the report text is exactly as untrusted as the visitor who wrote it; nothing is escaped or moderated | that the text is moderated, true, or safe to put into HTML (`D-REPORTS-PUBLIC`) | *(documented, issue 125: shown without moderation)* |
| `GET /api/graph`: SVG or DMN from Pointsman, passed through | demo-api | constrained: served with `content-security-policy: default-src 'none'`; the page cleans the SVG (`P-PAGE-TEXT-ONLY`) | that a copy outside the page is cleaned | *(documented, src/index.ts function secured comment)* |
| GitHub issues and comments | demo-bridge-host, demo-github | constrained: prepared texts, the model's answer values, rule numbers, GitHub user names (`P-NO-VISITOR-TEXT-TO-GITHUB`) | that a closed issue is deleted (`D-GITHUB-ISSUES-KEPT`) | *(documented, README How it works item 3)* |
| broker entities: `RoadRestriction`, `Alert`, `Decision` corrections and `reviewedBy` | demo-api, demo-bridge-host, demo-github | same as input: the Alert's description ends with the report text; `reviewedBy` is `github:` plus the GitHub user name, or `demo:visitor` | that an Alert or a report text is safe for a reader app's HTML | *(documented, src/index.ts function createAlert comment)* |
| requests to Pointsman | demo-bridge-host, demo-github, demo-cleanup | same as input: the report text goes to the model through the bridge | that a steered answer is impossible (`D-PROMPT-INJECTION`) | *(documented, issue 125: the text goes to the model)* |
| logs and error answers | demo-api, demo-bridge-host, demo-github, demo-cleanup | constrained: ids, numbers and status codes; error answers are fixed strings (`P-ERRORS-NO-REPORT-TEXT`) | that the platform's request logs hold no addresses (`D-DELETION-EXCEPTIONS`) | *(documented, src/broker.ts class BrokerError comment)* |

## 1.9 Assumptions about dependencies

| Dependency | Relied on for | Violation triaged | Provenance |
| --- | --- | --- | --- |
| the engine at the `engine.json` commit, its bridge `packages/fiware` | checking `x-bridge-secret`, deciding, writing results, retries | in `geolonia/pointsman`, by the engine model | *(documented, scripts/fetch-engine.mjs header comment)* |
| the Pointsman deployment | token scope of three profiles, reviews, stats, graph | in `geolonia/pointsman` (engine `P-TOKEN-SCOPE`) | *(assumption, Q16)* |
| Workers AI, reached only through Pointsman | the model's answers, their time and cost bounds, confidentiality of the text | in `geolonia/pointsman` (engine `P-MODEL-CALL-BOUNDED`) | *(assumption, Q11)* |
| GeonicDB, tenant `pointsman_demo` | storing entities, notifications with the secret, tenant access control | upstream | *(documented, README section Setup, the BROKER_API_KEY row)* |
| GitHub | signed webhooks, `author_association`, the App's scoped token | upstream | *(documented, src/github.ts header comment)* |
| Cloudflare Workers, KV, Durable Objects, Rate Limiting, Queues, Cache API, static assets, Workers Builds | the runtime and the bindings | upstream | *(documented, README section Deployment)* |
| Cloudflare Turnstile `siteverify` | telling a person from a script | upstream | *(documented, README section Limits)* |
| MapLibre GL JS and PMTiles from unpkg, with integrity hashes | rendering the map without running tile data as code | upstream | *(documented, README section The page: with integrity hashes)* |
| `jsonc-parser` (build) and the lockfile's development packages | the deploy config and the checks | upstream | *(documented, scripts/deploy-config.mjs header comment)* |

Routing rule: a dependency failing its own documented contract, with this
repository's use conformant, is `OUT-OF-MODEL: dependency-contract`; this
repository misusing a dependency is in model *(assumption, Q19)*. The
Worker has runtime dependencies (the bridge from the engine); it is not a
zero-dependency project *(documented, README section Development)*.

## 1.10 Adversary model

Deployment context: the one public deployment of §1.2.

| Actor | In scope? | Capabilities held | Capabilities excluded | Goals | Provenance |
| --- | --- | --- | --- | --- | --- |
| anonymous visitor | yes | send prepared reports; send free text when it is on, after a Turnstile pass; many requests from the addresses they control; read every report on the API | holding any secret; writing to the broker directly; reviewing on GitHub; deciding another visitor's report | put text on the public map; use up quotas and model calls; make the App open issues; inject script into other visitors' pages | *(documented, README section Limits)* |
| visitor with a report key | yes | decide their own prepared report once, while it waits for a person | deciding a free-text report or another visitor's report | publish their own report without a person | *(documented, README section API for the page)* |
| GitHub commenter | yes | comment on any public issue; open issues | organisation membership; setting labels; write access | resolve a report; make the App comment in a loop | *(documented, src/review.ts header comment)* |
| pull-request author | yes | open a pull request whose code runs in the `CI` workflow | the repository's secrets; a write token; merging without an approving review | get code deployed; take a secret | *(assumption, Q18)* |
| reviewer, an organisation member or collaborator | no: trusted for reviews | publish or reject demo reports; correct answers | the Worker's secrets; deploying | n/a | *(assumption, Q2)* |
| broker tenant writer | no: the broker's access control | write any entity of the tenant | n/a | n/a | *(documented, README How it works item 7)* |
| operator, Cloudflare account, repository admin | no: has already won | everything | n/a | n/a | *(assumption, Q17)* |
| network observer | no: TLS is the platform's | n/a | n/a | n/a | *(documented, src/env.ts function checkEnv)* |

## 1.11 Security properties the project provides

- **`P-NOTIFY-SECRET-ROUTES`** — `/notify` and `/reviews` reach the bridge only through the engine's `handleRequest`, which refuses a request whose `x-bridge-secret` is not `NOTIFY_SECRET` (engine `P-BRIDGE-NOTIFY-SECRET`); the queue consumer handles only messages the bridge queued, and the demo adds no other way into the bridge. Conditions: `NOTIFY_SECRET` is set, which `checkEnv` requires. Symptom: `x-authentication-bypass`. Tier: security-critical. *(documented, README section Setup, the NOTIFY_SECRET row)*. Routes at `src/index.ts:103` and `src/index.ts:106`. Voided by: nothing. Search: `grep -n "handleRequest\|handleMessage" src/*.ts` — the two routes, the queue handler and the imports only.
- **`P-WEBHOOK-SIGNED`** — the webhook acts only on a delivery whose `X-Hub-Signature-256` is the HMAC-SHA256 of the raw body with `GITHUB_WEBHOOK_SECRET`, compared in constant time; otherwise it answers 401 and does nothing. Symptom: `integrity-bypass`. Tier: security-critical. *(documented, src/github.ts function verifyWebhook comment)*. Check at `src/index.ts:408`, comparison at `src/github.ts:36`. Voided by: nothing. Search: `grep -n "verifyWebhook" src/*.ts` — one call, before the payload is parsed.
- **`P-REVIEWERS-ONLY`** — a slash command is acted on only when the delivery is a new comment, not from a bot, on an open issue (not a pull request) with the `demo` label, whose author's `author_association` is `OWNER`, `MEMBER` or `COLLABORATOR`, and only for an issue the demo opened in the last two days. Anyone else gets at most one reply per issue and day. Symptom: `integrity-bypass`. Tier: security-critical. *(documented, README section Limits: slash commands are read only on open issues with the demo label; src/review.ts header comment)*. Checks at `src/index.ts:417`, `src/index.ts:419` and `src/index.ts:423`. Voided by: nothing. Search: `grep -n "mayReview\|REVIEWERS" src/*.ts` — one list and one call; who GitHub counts as `MEMBER` is `D-REVIEW-WRITE-ACCESS`.
- **`P-NO-VISITOR-TEXT-TO-GITHUB`** — only prepared reports open issues, so an issue's title and body hold only the repository's own texts from `src/reports.ts`, the model's answer values and probabilities, and the rule; free text never goes to GitHub, and a visitor cannot publish free text with the page's button. Symptom: `x-unreviewed-publication`. Tier: security-critical. *(documented, README How it works item 3: free text from visitors never goes to GitHub)*. Checks at `src/index.ts:302` and `src/index.ts:531`. Voided by: nothing. Search: `grep -n "createIssue\|prepared" src/index.ts` — the one issue path goes through the check.
- **`P-VISITOR-DECIDES-OWN-PREPARED`** — `POST /api/reports/{id}/resolve` resolves a report only with the key whose SHA-256 the Worker stored when the report was sent, only for a prepared report, only once, and only while its first check waits for a person. Symptom: `integrity-bypass`. Tier: security-critical. *(documented, README section API for the page)*. Key hash stored at `src/index.ts:777`; checks at `src/index.ts:531`, `src/index.ts:532` and `src/index.ts:537`. Voided by: nothing. Search: `grep -n "keyHash" src/index.ts`.
- **`P-FREE-TEXT-GATED`** — a report that is not a known prepared id is accepted only when `TURNSTILE_SECRET` is set and Turnstile's `siteverify` confirms the token; its description is 5 to 300 characters, its road name at most 60, its location a Point or a LineString of 2 to 20 positions inside the demo area. Symptom: `bad-data-accepted`. Tier: security-critical. *(documented, README section Limits)*. Checks at `src/index.ts:758`, `src/index.ts:759` and `src/reports.ts:188`. Voided by: nothing. Search: `grep -n "TURNSTILE_SECRET\|turnstileOk" src/index.ts` — setting the two Turnstile settings switches free text on (§1.6) and keeps the check.
- **`P-READ-ROUTES-FIXED`** — the read routes and the resolve route forward only fixed paths to Pointsman and the broker: a report id must match `urn:ngsi-ld:RoadRestriction:demo-` and a UUID, `format` and `lang` must be one of two values each, and a decision id read back must be letters, digits and dashes. Symptom: `x-path-injection`. Tier: security-critical. *(documented, src/index.ts comment: no path parts reach Pointsman)*. Patterns at `src/index.ts:715` and `src/index.ts:717`. Voided by: nothing. Search: `grep -n "fetchWithAgent(\`" src/index.ts`.
- **`P-PAGE-TEXT-ONLY`** — the page puts data from the API into the document only as text (`el()` with text nodes) and puts the graph SVG in only after reducing it to an allow-list of elements and attributes without outside resources; the page is served with a Content-Security-Policy, and the Worker's own answers with `default-src 'none'`. Symptom: `x-script-injection`. Tier: security-critical. *(documented, site/safe.js header comment; README section Limits)*. Text nodes at `site/safe.js:21`; the style filter at `site/safe.js:51`; the only `innerHTML` at `site/app.js:434` sets the page's own translations. Voided by: nothing. Search: `grep -n "innerHTML\|insertAdjacentHTML\|outerHTML" site/*.js` — one hit.
- **`P-ENGINE-PIN-FIXED`** — the build runs bridge code only from `geolonia/pointsman` at the 40-character commit in `engine.json`; another repository or a short ref stops the build, and a partial fetch never stays as `engine/`. Symptom: `integrity-bypass`. Tier: security-critical. *(documented, scripts/fetch-engine.mjs header comment: the repository is fixed here)*. Voided by: a link at `engine/` skips the check — `scripts/fetch-engine.mjs:19`; development only (§1.6).
- **`P-CI-NO-SECRETS-ON-PR`** — the `CI` workflow, the only one a pull request triggers, runs with `contents: read`, keeps no credentials in the checkout and uses no secrets; the examples check, which holds `POINTSMAN_CHECK_TOKEN`, runs only on its schedule or by hand. Symptom: `info-leak`. Tier: security-critical. *(documented, .github/workflows/examples-check.yml header comment: no pull request trigger)*. Triggers at `.github/workflows/ci.yml:7` and `.github/workflows/examples-check.yml:10`. Voided by: nothing in the code; a merged workflow change is the operator's.
- **`P-DAILY-REPORT-CEILING`** — at most `DAILY_LIMIT` reports a UTC day are accepted, counted in a Durable Object that holds under parallel requests; a report the broker refused gives its slot back, and when the counter cannot be reached, reports are refused. Each report is at most three Pointsman calls, two with the model. Symptom: `x-cost-overrun`. Tier: correctness-only *(assumption, Q8)*. *(documented, README section Limits)*. Check at `src/limits.ts:20`, refusal at `src/index.ts:766`. Voided by: nothing in the code; tenant writers bypass it (`D-BROKER-TENANT-WRITERS`).
- **`P-PER-VISITOR-RATE`** — at most 10 report or resolve requests per address and minute. Symptom: `x-cost-overrun`. Tier: correctness-only. *(documented, README section Limits)*. Checks at `src/index.ts:528` and `src/index.ts:747`. Voided by: many addresses (`D-RATE-LIMIT-PRECISION`).
- **`P-ISSUE-CEILING`** — at most `DAILY_ISSUE_LIMIT` issues a UTC day, issues for at most 2 reports per visitor a day, and one reply per issue and day to a person who may not review. Symptom: `x-cost-overrun`. Tier: correctness-only. *(documented, README section Limits)*. Checks at `src/index.ts:321`, `src/index.ts:425` and `src/index.ts:773`. Voided by: many addresses (`D-RATE-LIMIT-PRECISION`).
- **`P-ISSUE-FOR-PREPARED`** — a prepared report whose first check is `review` or `urgent` gets one issue, unless a limit stops it, a person already decided it, or GitHub or the broker refuses; a retried notification does not open a second issue. Symptom: `wrong-output`. Tier: correctness-only. *(documented, src/index.ts comment at line 278)*. Voided by: nothing.
- **`P-DELETE-AFTER-A-DAY`** — every hour, reports older than a day are deleted with their Decision, Task and Alert entities, their issues are closed, and their pending reviews in Pointsman are closed; what fails is logged and tried again the next hour while the rest goes on. Walks along replaced Decision entities stop after 50; a run reads at most 5000 reports and 10 pages of reviews per profile. Symptom: `x-data-retained`. Tier: correctness-only. *(documented, README section Limits: everything is deleted after a day)*. Loops at `src/index.ts:1103` and `src/index.ts:1115`; retry marker at `src/index.ts:1136`. Voided by: nothing; the exceptions are `D-DELETION-EXCEPTIONS` and `D-GITHUB-ISSUES-KEPT`.
- **`P-ERRORS-NO-REPORT-TEXT`** — broker errors carry only the status, because bodies may echo report text; the Worker's error answers are fixed strings. Symptom: `info-leak`. Tier: correctness-only. *(documented, src/broker.ts class BrokerError comment)*. Error text at `src/broker.ts:144`. Voided by: nothing.

### Worked routing examples

| Reported | Sink | Attacker needs | Symptom | Routes to | Licensed by |
| --- | --- | --- | --- | --- | --- |
| A comment from an account outside the organisation resolves a demo report | `POST /github/webhook` | a GitHub account | integrity-bypass | `VALID` | `P-REVIEWERS-ONLY` |
| Free text tells the model the report is clear; it reaches the residents' map | `POST /api/reports`, then the model | free text switched on and a Turnstile pass | x-unreviewed-publication | `BY-DESIGN: property-disclaimed` **(closed)** | `D-PROMPT-INJECTION`, documented |
| An organisation member without write access publishes a report | `POST /github/webhook` | organisation membership | integrity-bypass | `BY-DESIGN: property-disclaimed` **(escalated)** | `D-REVIEW-WRITE-ACCESS`, still an assumption, Q2 |
| Requests from many addresses use up the day's issues | `openIssue` | many addresses | x-cost-overrun | `BY-DESIGN: property-disclaimed` **(closed)** | `D-RATE-LIMIT-PRECISION`, documented |

## 1.12 Security properties the project does *not* provide

| ID | The project does not provide | Conditions / boundary | Tier | False friend? | Provenance |
| --- | --- | --- | --- | --- | --- |
| `D-PROMPT-INJECTION` | resistance to report text that steers the model's answers; with free text on, a steered answer can put the text on the residents' map | demo-api, demo-bridge-host; today only prepared texts reach the model; the decision side is the engine's `D-PROMPT-INJECTION`; visitors can never publish free text by the button and it never goes to GitHub. Basis: stated | security-critical | no | *(documented, issue 125: a visitor can try to steer the answers)* |
| `D-REPORTS-PUBLIC` | privacy or moderation of report text: every report, its location, answers and NGSI-LD data are public on `/api/*` and on the page | demo-api, demo-page; prepared texts are the repository's own. Basis: stated | security-critical | no | *(documented, issue 125: shown to every visitor without moderation; README section Limits: do not write personal data)* |
| `D-CORS-NOT-ACCESS-CONTROL` | access control by origin: CORS answers only browsers of the listed origins, and a request without an `Origin` header is answered | demo-api; every `/api/*` route. Basis: code | correctness-only | yes: `ALLOWED_ORIGINS` looks like an access list | *(assumption, Q10)* |
| `D-BODY-SIZE` | a request body limit of the Worker's own; the body is read whole before the field checks | demo-api; the platform's limit applies. Basis: absence | correctness-only | no | *(assumption, Q9)* |
| `D-RATE-LIMIT-PRECISION` | per-person limits: limits are per address or IPv6 /64, so someone with many addresses can use up the day's reports and issues and keep others out until the UTC day ends | demo-api, demo-bridge-host, demo-github; the daily totals still hold. Basis: stated | correctness-only | no | *(documented, README section Limits: someone with many addresses can still use up the day's issues)* |
| `D-REVIEW-WRITE-ACCESS` | that only people with write access may review: GitHub reports `MEMBER` for every organisation member and `COLLABORATOR` for any invited collaborator | demo-github. Basis: code | security-critical | yes: the code comment says members of the repository | *(assumption, Q2)* |
| `D-WEBHOOK-DELIVERY` | replay detection for webhook deliveries, and atomicity across the writes to Pointsman, the broker, KV and GitHub | demo-github; a second delivery of the same signed payload runs the command again, and Pointsman answers 409 for a resolved review. Basis: code | correctness-only | no | *(assumption, Q12)* |
| `D-ISSUE-ALERT-BEST-EFFORT` | that every issue and Alert is made: they are not tried again after GitHub or the broker refuses | demo-bridge-host; the decision itself is retried by the bridge. Basis: stated | correctness-only | no | *(documented, README section How it works: the issue and the Alert are not tried again)* |
| `D-BROKER-TENANT-WRITERS` | protection against holders of the broker tenant key: they can create reports past Turnstile and the limits, resolve reviews and name `reviewedBy` | demo-api, demo-bridge-host, demo-github; the engine's `D-BRIDGE-BROKER-ACCESS-CONTROL`. Basis: stated | security-critical | no | *(documented, README How it works item 7: any app that writes the result resolves the review)* |
| `D-GITHUB-ISSUES-KEPT` | deletion of issues: the cleanup closes them, and their text and comments stay public on GitHub | demo-cleanup, demo-github; prepared texts only. Basis: stated | correctness-only | no | *(documented, README section Limits: the issues, closed)* |
| `D-DELETION-EXCEPTIONS` | deletion of copies outside the broker and KV: messages in the dead-letter queue up to its retention, platform request logs, work orders from `scripts/work-order.mjs`, and the visitor counters for two days | demo-cleanup, demo-api. Basis: stated | correctness-only | no | *(documented, README sections How it works and Limits)* |
| `D-MODEL-ACCURACY` | that a prepared report keeps giving its expected action after a model update | demo-api; the weekly examples check finds a miss. Basis: stated | correctness-only | no | *(documented, README section Examples check)* |
| `D-BUILD-DEPENDENCIES` | review of npm packages beyond the lockfile and Dependabot's cooldown | demo-build. Basis: absence | security-critical | no | *(documented, .github/dependabot.yml comments)* |
| `D-PUBLIC-IDENTIFIERS` | secrecy of the settings in `wrangler.jsonc`: the GitHub App and installation ids, the Pointsman and broker URLs, the tenant name, the Turnstile site key | demo-build, demo-api; secrets are the README's list. Basis: stated | correctness-only | no | *(documented, README section Setup: secrets are set with wrangler secret put)* |

Attack classes left to others: unmoderated text on a public page
(`D-REPORTS-PUBLIC`); prompt injection (`D-PROMPT-INJECTION`); request
floods from many addresses (`D-RATE-LIMIT-PRECISION`).

## 1.13 Downstream responsibilities

For the operator:

- Keep free text off until issue 125 is resolved, or accept its stated
  limits (`D-PROMPT-INJECTION`, `D-REPORTS-PUBLIC`) *(documented, issue
  125)*.
- Keep the Worker's secrets as the README lists them, and the Workers
  Builds settings as listed, with preview builds off *(documented, README
  section Deployment)*.
- Give the broker tenant key only to apps that may publish reports
  (`D-BROKER-TENANT-WRITERS`) *(documented, README How it works item 7)*.
- Keep the GitHub App limited to Issues on this repository *(documented,
  src/github.ts header comment)*.
- Decide who may review: organisation members and collaborators are
  reviewers today (`D-REVIEW-WRITE-ACCESS`) *(assumption, Q2)*.
- Rules on `main` and settings outside the repository are operator
  configuration *(assumption, Q17)*.

For visitors: write no personal data *(documented, README section Limits)*.

For reviewers: read a report before answering `/publish` *(documented,
README How it works item 6)*.

For apps that read the broker or the API (an Alert reader, a task list):
treat report text and the Alert description as untrusted *(documented,
issue 125)*.

## 1.14 Known misuse patterns

- **`M-FREE-TEXT-ON`** — components: demo-api. *Looks like*: switching free text on without resolving issue 125. *Why unsafe*: visitors' text then goes unmoderated to every visitor and, through a steered answer, to the residents' map. *Instead*: resolve issue 125 first, or keep free text off. *(documented, issue 125)*
- **`M-PREVIEW-BUILDS`** — components: demo-build. *Looks like*: turning on preview builds in Workers Builds. *Why unsafe*: pull request code would run against the real broker and GitHub with the Worker's secrets. *Instead*: keep preview builds off. *(documented, README section Deployment)*
- **`M-NEW-WORKER-ROUTE`** — components: demo-api. *Looks like*: adding a route to the Worker without listing it in `run_worker_first` and `isWorkerPath`. *Why unsafe*: the route is then served as a static file or not at all, and the Worker's headers and checks are skipped. *Instead*: keep the two lists in step. *(documented, src/index.ts comment on isWorkerPath)*
- **`M-HTML-FROM-DATA`** — components: demo-page. *Looks like*: putting API data into the page with `innerHTML`. *Why unsafe*: report text is written by visitors and would run as markup in other visitors' pages. *Instead*: use `el()` from `safe.js`. *(documented, site/safe.js header comment)*
- **`M-LINKED-ENGINE`** — components: demo-build. *Looks like*: deploying with `engine/` linked to a local checkout. *Why unsafe*: the build then runs uncommitted engine code and skips the pin check. *Instead*: run `pnpm engine` for the pinned commit. *(documented, scripts/fetch-engine.mjs comment: a link is for development)*

## 1.15 Known non-findings (recurring false positives)

| ID | Components | Symptom / attack class | What gets reported | Conditions for an exact match | Discharged by | Provenance |
| --- | --- | --- | --- | --- | --- | --- |
| `KNF-PUBLIC-READ-API` | demo-api | info-leak | the API returns other visitors' reports, locations and NGSI-LD data without authentication | the data is a report of the last day and its decisions; no secret or token is in the answer | `D-REPORTS-PUBLIC` | *(documented, issue 125)* |
| `KNF-PUBLIC-IDENTIFIERS` | demo-build, demo-api | info-leak | the GitHub App id, installation id, broker URL, tenant name or Turnstile site key is public | the value is one of those in `wrangler.jsonc` or `/api/config`, not a secret of the README's list | `D-PUBLIC-IDENTIFIERS` | *(documented, README section Setup)* |

## 1.16 Conditions that would change this model

This model is revised when the demo's entry points or what it trusts
change, not when `engine.json` moves *(assumption, Q6)*:

- a new or changed route, handler or binding of the Worker (`src/index.ts`,
  `run_worker_first`, `wrangler.jsonc`), or a new outbound host;
- free text switched on, or issue 125 resolved;
- a change to who may review, to the GitHub App's permissions, or to the
  webhook events;
- a new subscription in `scripts/setup.mjs`, or a change to which routes of
  the bridge the demo configures;
- a change to the deployment: preview builds, a new domain, a required
  check or bypass on `main`;
- a move of `engine.json` that changes the bridge's interface the demo
  calls (`handleRequest`, `handleMessage`, the route options);
- an upgrade of the threat-model plugin;
- a report that routes to `MODEL-GAP`.

## 1.17 Triage dispositions

| Disposition | Meaning | Licensed by |
| --- | --- | --- |
| `VALID` | Violates a claimed property, via in-scope adversary and input. | §1.11, §1.7, §1.10 |
| `VALID-HARDENING` | No §1.11 property violated, but a §1.14 misuse is easy enough to harden. | §1.14 |
| `OUT-OF-MODEL: trusted-input` | Requires attacker control of a parameter marked trusted. | §1.7 |
| `OUT-OF-MODEL: adversary-not-in-scope` | Requires an excluded attacker capability. | §1.10 |
| `OUT-OF-MODEL: unsupported-component` | Lands in out-of-scope code, or in the engine (sibling model). | §1.3 |
| `OUT-OF-MODEL: non-default-build` | Requires a §1.6 configuration marked development only or unsupported. | §1.6 |
| `OUT-OF-MODEL: dependency-contract` | Root cause is a dependency failing its own contract; usage conformant. | §1.9 |
| `BY-DESIGN: property-disclaimed` | Concerns a property explicitly not provided. | §1.12 |
| `KNOWN-NON-FINDING` | Matches a documented recurring false positive. | §1.15 |
| `MODEL-GAP` | Fits none of the above. | triggers §1.16 |

**Precedence (first matching rule wins):**

1. An exact §1.15 pattern → `KNOWN-NON-FINDING`.
2. Unsupported component → `OUT-OF-MODEL: unsupported-component`.
3. Unsupported configuration → `OUT-OF-MODEL: non-default-build`.
4. Conformant use of a dependency that violated its own contract →
   `OUT-OF-MODEL: dependency-contract`.
5. Required control of a trusted input → `OUT-OF-MODEL: trusted-input`.
6. Required excluded attacker capability →
   `OUT-OF-MODEL: adversary-not-in-scope`.
7. Explicitly disclaimed property → `BY-DESIGN: property-disclaimed`.
8. Violated claimed property → `VALID`; otherwise an easy-to-prevent §1.14
   misuse may be `VALID-HARDENING`.
9. No unique supported conclusion → `MODEL-GAP`.

**Closure constraint.** A closing disposition needs a **documented** or
**maintainer** claim; under `strict` an **assumption** only escalates, and
an **inferred** claim always escalates. A disclaimer whose basis is the
absence of a statement never closes a security-critical report. Every
closing disposition carries a status: `closed`, `provisional` or
`escalated`, written as `DISPOSITION (status)`. An escalated finding keeps
its disposition and is not a `MODEL-GAP`.

### Reports triaged against this model

None yet.

## 1.18 Open questions for the maintainers

Answer in one batch, for example "Q2 no, narrow it; Q3 yes". Each question
has the answer the draft applies now.

Wave 1: scope, configuration, side effects, coexistence.

- **Q1** — Is the demo a public demo with no availability promise, one deployment on two addresses, data public and gone after a day, so that outages and slowness are not security findings?
  - Proposed answer: yes.
  - Lands in: §1.2 and §1.3.
- **Q2** — `author_association` `MEMBER` is every member of the organisation, and `COLLABORATOR` any invited collaborator, whatever their permission. Should organisation members without write access stay reviewers?
  - Proposed answer: yes for now, stated as `D-REVIEW-WRITE-ACCESS`; narrowing it to write access (a permission check against GitHub) is a candidate issue.
  - Lands in: §1.2, §1.10, §1.12 and §1.13.
- **Q3** — Which configurations are supported: free text switched on with Turnstile, the Worker without `BRIDGE_QUEUE`, and `http://localhost:8787` in the production `ALLOWED_ORIGINS`?
  - Proposed answer: free text is supported, so reports with it on are in model and issue 125's risks are the stated `D-PROMPT-INJECTION` and `D-REPORTS-PUBLIC`; without the queue is for development only; the localhost origin is harmless because nothing relies on CORS, and dropping it is a candidate issue.
  - Lands in: §1.6 and §1.13.
- **Q4** — Does the Worker reach only Pointsman, the broker, `api.github.com` and Turnstile, spawn nothing, and write only the KV keys, counters and caches listed?
  - Proposed answer: yes, a deliberate property of the code as it is, not a promise for later.
  - Lands in: §1.5.
- **Q5** — The repository has no `SECURITY.md`; the organisation's default policy applies and private vulnerability reporting is on. Should a `SECURITY.md` that links this model be added once this wave is answered, as in the engine?
  - Proposed answer: yes, with the same text as the engine's, pointing here.
  - Lands in: §1.1 and §1.13.
- **Q6** — Bind this model to this repository's commit, cite the engine model as a sibling for the bridge (triaged there by its own binding rule, even though `engine.json` pins an older release), and revise only at the §1.16 triggers, not on every `engine.json` move?
  - Proposed answer: yes.
  - Lands in: §1.1 and §1.16.

Wave 2: inputs and the model.

- **Q7** — When free text is on, a steered answer can put a visitor's text on the residents' map. Is that the accepted, stated limit of issue 125, or should free-text reports never reach the residents' map?
  - Proposed answer: accepted while free text is off; issue 125 decides before it is switched on.
  - Lands in: §1.12 `D-PROMPT-INJECTION`.
- **Q8** — Is the daily ceiling (300 reports, each at most two model calls) a correctness-only cost limit rather than a security property?
  - Proposed answer: correctness-only: going over it costs money and the demo's quota, not data.
  - Lands in: §1.11 `P-DAILY-REPORT-CEILING`.
- **Q9** — The Worker reads the whole body before its field checks and sets no body limit of its own. State that as a disclaimer, with the platform's limit as the bound?
  - Proposed answer: yes.
  - Lands in: §1.7 and §1.12 `D-BODY-SIZE`.
- **Q10** — CORS is not access control: a request without an `Origin` header is answered, because the API holds nothing private. Confirm.
  - Proposed answer: yes.
  - Lands in: §1.7 and §1.12 `D-CORS-NOT-ACCESS-CONTROL`.
- **Q11** — Is the model backend reached only through Pointsman, so that the model's confidentiality and its time and cost bounds are the engine's (`P-MODEL-CALL-BOUNDED`)?
  - Proposed answer: yes.
  - Lands in: §1.9.

Wave 3: the GitHub path, the broker, the bridge.

- **Q12** — The webhook does not remember delivery ids, and its writes to Pointsman, the broker, KV and GitHub are not atomic. Accept both as correctness-only limits?
  - Proposed answer: yes: a resolved review answers 409, so a replay changes nothing that matters.
  - Lands in: §1.12 `D-WEBHOOK-DELIVERY`.
- **Q13** — Is the `demo` label a sufficient marker, given that anyone with triage access (the `employees` and `security` teams) can set it on any issue?
  - Proposed answer: yes: a labelled issue without the demo's KV record gets "no longer in the demo" and changes nothing.
  - Lands in: §1.11 `P-REVIEWERS-ONLY`.
- **Q14** — Do only this Worker and the operator hold the broker tenant key today?
  - Proposed answer: yes.
  - Lands in: §1.10 and §1.13.
- **Q15** — Is "prepared reports only" the permanent rule for GitHub issues, so that the engine's demo document line "or after a person approves free text" is out of date?
  - Proposed answer: yes; the document line is a candidate issue in the engine repository.
  - Lands in: §1.11 `P-NO-VISITOR-TEXT-TO-GITHUB`.
- **Q16** — Is the Pointsman token scoped to the three profiles the README lists, so that the Worker can do nothing beyond deciding, reviewing, reading stats and graphs, and closing reviews for them?
  - Proposed answer: yes.
  - Lands in: §1.9.

Wave 4: platform, supply chain, meta.

- **Q17** — Are settings outside the repository (the `main` ruleset with one approval and bypass for admins and the operations team, no required checks, Workers Builds deploying `main` with previews off) operator configuration, with whoever can merge or deploy already trusted?
  - Proposed answer: yes; a required `CI` check is a candidate issue.
  - Lands in: §1.3, §1.10 and §1.13.
- **Q18** — Does a pull-request author whose code runs in `CI` add nothing they could not do anyway, so that reports about the check job route to `OUT-OF-MODEL: adversary-not-in-scope`?
  - Proposed answer: yes: the job has no secrets and a read-only token.
  - Lands in: §1.10.
- **Q19** — A dependency that fails its own contract is `OUT-OF-MODEL: dependency-contract`, and the fix here is the version bump; confirm.
  - Proposed answer: yes.
  - Lands in: §1.9.
- **Q20** — Is the hourly deletion a correctness-only property, with the copies of `D-DELETION-EXCEPTIONS` and the closed issues stated?
  - Proposed answer: yes.
  - Lands in: §1.11 and §1.12.
- **Q21** — Does the code log only ids, numbers and status codes, never report text, while the platform keeps request metadata for its retention?
  - Proposed answer: yes.
  - Lands in: §1.5 and §1.8.
- **Q22** — Triage policy `strict`; may the model be used for triage before it is accepted, with escalation the normal outcome?
  - Proposed answer: yes.
  - Lands in: §1.1 and §1.17.

## 1.19 Machine-readable companions

`threat-model.yaml` (the sidecar) and `threat-model.json` (the flat export)
sit next to this file. Authority order: prose, then YAML, then JSON. The
YAML is generated from this file's tables by a script; the JSON comes from
the plugin's exporter. At the pinned plugin commit the exporter allows
nine dispositions (not `OUT-OF-MODEL: dependency-contract`), folds
**maintainer** into **documented** for trust boundaries, and takes the first
paragraph of §1.2 as the description; the JSON's `trust_boundaries` and
`description` were completed after the export. The prose and the YAML
carry all ten dispositions. The JSON carries no triage policy and no
precedence: triage reads the prose and the YAML.

## Appendix: prior security-policy back-map

The only earlier statement of the demo's security limits is the engine's
`docs/fiware-demo.md`, section "Limits for a public demo":

| Earlier statement | Where it is now |
| --- | --- |
| prepared reports by default; free text limited and behind Turnstile | §1.11 `P-FREE-TEXT-GATED` |
| rate limit per visitor and a daily ceiling | §1.11 `P-PER-VISITOR-RATE`, `P-DAILY-REPORT-CEILING` |
| data and issues deleted after a day | §1.11 `P-DELETE-AFTER-A-DAY`, §1.12 `D-GITHUB-ISSUES-KEPT` |
| issues only for prepared reports, or after a person approves free text | §1.11 `P-NO-VISITOR-TEXT-TO-GITHUB`; the second half is out of date (Q15) |
| a visitor decides only their own prepared report, once | §1.11 `P-VISITOR-DECIDES-OWN-PREPARED` |

## Appendix A: glossary

- **Disposition**: the one outcome a triager gives a report (§1.17).
- **Closing disposition**: `OUT-OF-MODEL: *`, `BY-DESIGN: *` or
  `KNOWN-NON-FINDING`: the report is answered by citing this document.
- **Escalated**: the route is clear but its claim is not yet confirmed by
  the maintainer; the maintainer decides.
- **Sink**: the place where untrusted data does something: a route, a
  write, a page element.
- **Disclaimed property**: something the demo says it does not do (§1.12).
- **False friend**: a feature that looks like a security property but is
  not.
- **Provenance**: where a claim comes from: documented, maintainer,
  assumption or inferred.
- **State author**: whoever writes the data that is checked, here the
  visitor who writes a report.
- **Broker**: the GeonicDB context broker that stores the reports.
- **Bridge**: the engine's code that connects the broker and Pointsman.
