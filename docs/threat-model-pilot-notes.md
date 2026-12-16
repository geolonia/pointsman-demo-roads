# Threat model: lessons from the first run

Date: 2026-12-16. The first draft of [`threat-model.md`](../threat-model.md)
(with `threat-model.yaml` and `threat-model.json`) was written with the
Alpha-Omega `threat-model` plugin, version 1.2.1 at commit `192fd60`
(https://github.com/alpha-omega-security/threat-model, MIT), and the
Geolonia extension `threat-model-geolonia` with its question bank. It is
the first model of a Pointsman demo. The engine has its own model
(`threat-model.md` in `geolonia/pointsman`); this one covers only what the
demo repository owns and cites the engine's model for the bridge.

The maintainer answered all 22 questions of the draft in one batch on
2026-12-16: "Q3 no, free text is development-only until #125; Q7 moot; all
others yes as proposed; file the issues for Q2 and Q17." The tags were
promoted to *maintainer*, §1.18 was retired, `SECURITY.md` was added, and
the model's status is now *accepted* with the triage policy `strict`
(166 documented and 41 maintainer tags, none inferred or assumption).

This note is also meant as the template for the models of the buildings and
collection demos (see "Using this as a template" below).

## Time spent

| Phase | Agent wall time | Notes |
|---|---|---|
| Read the skill, the plugin's references and the engine model | about 15 min | The engine model is about 60,000 words; only its header, §1.2, §1.3 and the bridge's claims were needed. |
| Recon and surface pass (`src/`, `site/safe.js`, `site/_headers`, the workflows, `scripts/`, the README, the engine's `docs/fiware-demo.md`; the repository's settings and the live `/api/config` from their APIs) | about 25 min | About 2,000 lines of Worker code plus a 2,000-line page script. |
| Draft | about 25 min | Interrupted once by a usage limit. |
| Sidecar generator, JSON export, validator loop | about 15 min | Four validator rounds; see "Validator and exporter" below. |
| Apply the answers: free text to development only, two disclaimers narrowed, tags promoted, two issues filed, backtest re-run, `SECURITY.md`, companions regenerated | about 20 min | One validator round. |
| **Total** | **about 100 min of agent time**, plus the maintainer's reading | |

The model was started before the engine model was re-bound to `v0.27.1`
(pointsman#382) and finished after; §1.1 cites the engine model at the
merge commit of pointsman#382.

## Question-bank sections used

Plugin bank: wave-1 scope (1 to 3), side effects (26), configuration
support (29), coexistence (39). Geolonia bank: A (hosted service), B (LLM
in the loop), E (CLI and GitHub Actions, for the workflows and the build),
G (meta). Not used: C (multi-tenant), D (catalogue), F (CDK).

| Model question | From the bank |
|---|---|
| Q1 scope, no availability promise | plugin 1 to 3; Geolonia Q42 |
| Q2 who may review | Geolonia Q40 and Q41, reworded for GitHub's `author_association` |
| Q3 supported configurations | plugin 29 |
| Q4 side effects | plugin 26 |
| Q5 `SECURITY.md` | plugin 39; Geolonia Q112 |
| Q6 binding and sibling | Geolonia Q110 |
| Q7 prompt injection | Geolonia Q54 |
| Q8 cost ceiling | Geolonia Q59 |
| Q9 body size | Geolonia Q43 |
| Q10 CORS is not access control | new |
| Q11 model reached through the engine | Geolonia Q55 and Q56 |
| Q12 webhook replay and atomicity | new |
| Q13 the `demo` label as marker | new |
| Q14 broker tenant writers | Geolonia Q51 |
| Q15 document and code disagree | Geolonia Q84 |
| Q16 token scope | Geolonia Q45 |
| Q17 settings outside the repository | Geolonia Q52 |
| Q18 pull-request author in CI | Geolonia Q94 |
| Q19 dependency routing | plugin §1.9 rule |
| Q20 deletion after a day | new |
| Q21 logs | Geolonia Q49 and Q53 |
| Q22 triage policy | Geolonia Q111 |

## The questions and the answers

All answered on 2026-12-16. "Yes" means the proposed answer was accepted.

| Q | Question, short | Answer |
|---|---|---|
| Q1 | public demo, no availability promise | yes |
| Q2 | organisation members without write access stay reviewers | yes for now (`D-REVIEW-WRITE-ACCESS`); issue #169 narrows it |
| Q3 | supported configurations: free text, no queue, localhost origin | **no** for free text: development only until #125 is decided, so reports with it on are `OUT-OF-MODEL: non-default-build`; no queue is development only; the localhost origin is harmless |
| Q4 | outbound hosts, no processes, listed storage writes | yes |
| Q5 | add `SECURITY.md` linking the model | yes |
| Q6 | bind to this repository, engine model as sibling, revise on §1.16 only | yes |
| Q7 | a steered free-text answer on the residents' map | moot after Q3; `D-PROMPT-INJECTION` and `D-REPORTS-PUBLIC` narrowed to correctness-only, and switching free text on in production is a §1.16 trigger |
| Q8 | daily ceiling is correctness-only | yes |
| Q9 | no body limit of the Worker's own | yes |
| Q10 | CORS is not access control | yes |
| Q11 | the model reached only through Pointsman | yes |
| Q12 | no webhook replay detection, no atomicity | yes |
| Q13 | the `demo` label is a sufficient marker | yes |
| Q14 | only the Worker and the operator hold the broker key | yes |
| Q15 | prepared reports only for GitHub issues; the engine doc line is out of date | yes |
| Q16 | the Pointsman token is scoped to three profiles | yes |
| Q17 | settings outside the repository are operator configuration | yes; issue #170 makes the `CI` jobs required checks |
| Q18 | the pull-request author adds nothing in `CI` | yes |
| Q19 | dependency routing | yes |
| Q20 | hourly deletion is correctness-only, with its exceptions | yes |
| Q21 | logs hold ids, numbers and status codes only | yes |
| Q22 | triage policy `strict` | yes |

## Questions the bank lacked

In the bank's style, as candidates for the Geolonia extension:

- **Reviewer identity from the platform's own label.** "We believe the
  people who may act on the service's review queue are those the platform
  marks as `<members or collaborators>`, and that this label is wider than
  write access (an organisation member who cannot write still counts).
  Confirm the set, or narrow it with a permission check." (→ §1.2, §1.10,
  §1.12)
- **Text that is public the moment it is accepted.** "We believe the service
  shows every accepted submission to every visitor without moderation, so
  privacy and moderation are disclaimed and the model's answer decides only
  which view shows it, not whether it is public. Confirm." (→ §1.8, §1.12)
- **Replay of signed webhooks.** "We believe the service checks the
  signature but not the delivery id, so a redelivered event runs again, and
  the receiving actions are safe to repeat. Confirm, or name the dedup."
  (→ §1.12)
- **CORS as a false friend.** "We believe the origin list only tells
  browsers what they may read, a request without `Origin` is answered, and
  nothing behind the API relies on it. Confirm." (→ §1.7, §1.12)
- **Deletion with copies elsewhere.** "We believe the service deletes its
  data after `<period>`, while copies stay in `<dead-letter queues, platform
  logs, closed issues>` for their own retention. Confirm the list." (→
  §1.11, §1.12)
- **A consumer that pins another model's code.** "We believe this repository
  runs code of a sibling project at a pinned commit, findings in that code
  are triaged by the sibling's model by its own binding rule, and moving the
  pin alone does not re-bind this model. Confirm." (→ §1.1, §1.16)

## What did not fit

- **Length.** about 9,900 words against the plugin's 800 to 7,000. The eight
  required dimensions for each of six families make 48 matrix rows, 31 of
  them "N/A". The validator warns; nothing was cut.
- **Prose that is both a disclaimer and a property boundary.** Who may
  review is a §1.11 condition (`P-REVIEWERS-ONLY`) and a §1.12 false friend
  (`D-REVIEW-WRITE-ACCESS`) at once. The model states it in both and links
  them.
- **A configuration that is off in production.** Free text is shipped,
  documented and off. The plugin's support posture has no word for
  "supported but not switched on"; the draft called it supported and asked
  (Q3). The maintainer made it development only, which the posture does
  express, and the disclaimers built for it shrank to correctness-only.
  Ask this question first next time: it changes the most text.
- **Cost as a symptom.** The closed symptom list has nothing for "costs
  money". The model uses `x-cost-overrun`.

## Validator and exporter (plugin commit `192fd60`)

- The first validator round found three errors: the confidence tally (the
  count is easiest to take from the validator's own message), two
  properties whose off-switch line did not say "Voided by: nothing" with a
  search, and a citation that pointed at a comment line instead of the
  statement under it.
- The contract-dimension matrix needs six cells also for "N/A" rows; writing
  `N/A — reason` as one cell drops a column without an error from the
  validator.
- The exporter matches §1.14 entries by word overlap with the sidecar's
  patterns and reads a `*Why unsafe*:` clause; a §1.14 table leaves every
  `why_unsafe` empty. §1.14 is written as bullets for that reason.
- The exporter leaves every trust boundary `inferred` even when the §1.4
  line carries a **documented** tag, and takes the first §1.2 paragraph as
  `description`. Both are completed after the export.
- Citations were written without quotes or parentheses inside the tags, so
  the exporter cut none.
- The YAML is generated by a short script from the prose tables (component
  families, side effects, inputs, matrix, outputs, §1.6, §1.9, §1.10, §1.12,
  §1.14, §1.15); the §1.11 properties' kinds and components and the §1.13
  responsibilities' obligation links are mapped in the script by hand. The
  script and the build step (confidence tally, YAML, JSON export, the two
  JSON completions, validation) stayed in the session's scratchpad; they
  are short and are rebuilt from this description.

## Backtest

The corpus is in §1.1's backtest note. The 9 items with a real outcome are
the review issues of November 2026 that touch the deployed contract (#111,
#112, #113, #114, #115, #120, #122, #125) and the MapLibre advisory fixed by
#163; #116 to #119, #121, #123 and #124 were left out (texts, accessibility,
tests). The 9 synthesized cases test the silence floor and the escalation
of assumptions: a forged notification, a script in report text, a steered
free-text answer, a webhook replay, a request without `Origin`, an
organisation member without write access, a pull request's code in CI,
many addresses using up the issues, and a tenant writer resolving a review.
The routing table stays out of the repository.

Re-run after the answers: the four items that escalated on an assumption
(webhook replay, request without `Origin`, organisation member without
write access, pull request code in CI) now close, and the two about free
text (#125 and the steered answer) move to
`OUT-OF-MODEL: non-default-build`. 9 of 18 close, none escalates.

## Self-review before ready

A fresh subagent on a different model (Claude Sonnet) reviewed the whole PR
with `code-review-expert --report`. It found no blocking problem and every
`file:line` citation correct, and it raised two claims that reached further
than the code and about fifteen smaller corrections. All were fixed in the
model except the CSS-escape note on the SVG style filter, which the page's
CSP bounds:

- `P-CI-NO-SECRETS-ON-PR` said `CI` is the only workflow a pull request
  triggers; the organisation's required Security Suite workflow, CodeQL and
  DCO run too. Now "the only workflow of this repository".
- `P-READ-ROUTES-FIXED` said decision ids read back are checked; only the
  cleanup checks them. Narrowed to what visitors control, with tenant
  writers as the off-switch.
- `D-BROKER-TENANT-WRITERS` gained three abilities: forging a prepared
  report's text into a public issue, storing decision ids that reach
  Pointsman paths, and a report without `createdAt` that is never deleted.
- The README still called free text a supported option; its Limits and
  Setup now say development only. The JSON marks the development-only
  variants `discouraged`.
- Cost and rate claims were made approximate: reruns, retries and the
  uncached read routes on workers.dev are outside the daily count.

Lesson for the next model: read the checks GitHub shows on the PR itself
(`gh pr checks`), not only `.github/workflows/`, before claiming which
workflows a pull request runs; and check every id the code puts into a URL,
not only those that come from the request.

## Candidate issues (not in the model)

The model describes the demo as it is. These are improvements:

1. **Reviewers**: filed as #169 (Q2).
2. **CORS**: drop `http://localhost:8787` from the production
   `ALLOWED_ORIGINS`; `wrangler dev` can set its own (Q3).
3. **Required checks**: filed as #170 (Q17).
4. **Actions default permission**: the repository's default workflow token
   is `write`; every workflow sets `contents: read`, so `read` as the default
   changes nothing and closes the gap for a future workflow.
5. **Engine docs**: `docs/fiware-demo.md` in `geolonia/pointsman` says
   issues are made "after a person approves free text"; the code never
   makes one (Q15).
6. **Webhook replay**: remember `x-github-delivery` for a day. Q12 accepted
   the limit, so this is optional hardening.
7. **Free text**: issue #125 stays the gate; free text is development only
   until it is decided (Q3).
8. **Free-text switch**: filed as #171. Production keeps free text off only
   because `TURNSTILE_SECRET` is unset; an explicit switch would make that a
   setting of its own.

## Using this as a template

For the buildings and collection demos, when they are deployed or gain
input that a model reads:

- Keep the six families and rename them; drop `demo-github` where there is
  no review queue.
- Keep §1.1's sibling paragraph and §1.16's first line: bind to the demo's
  own commit, cite the engine model for the bridge, and revise on entry
  points, not on `engine.json`.
- Start §1.18 from these 22 questions; most carry over with the demo's
  names. Q2, Q12 and Q13 apply only with a GitHub review queue.
- Read the live state and the repository settings from their APIs, as
  here: free text being off and the branch rules were not visible in the
  repository. For free text, `/api/config` is not enough: it reports
  `freeText` only when both Turnstile keys are set, while the API needs
  only the secret. Send one free-text report without a token instead: "only
  prepared reports in this demo" means the secret is unset, "please confirm
  you are human" means free text is on.
