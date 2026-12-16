# Security policy

## Reporting a vulnerability

Report security problems privately, in one of two ways:

- GitHub's private vulnerability reporting for this repository:
  https://github.com/geolonia/pointsman-demo-roads/security/advisories/new
- Email to security@pointsman.net.

Do not open a public issue for a security problem, and do not paste tokens
or secrets into a report.

A problem in the FIWARE bridge or the Pointsman engine belongs to
[geolonia/pointsman](https://github.com/geolonia/pointsman/security/policy),
which has its own threat model. This repository runs the engine at the
commit pinned in `engine.json`.

## How reports are handled

This repository has a threat model, [`threat-model.md`](threat-model.md),
that states what the roads demo promises, what it deliberately does not
promise, and what the operator owns. A report is triaged against it:

- A report that violates a property the model claims (§1.11) is a valid
  finding and is fixed.
- A report about something the model states it does not provide (§1.12),
  about code it marks out of scope (§1.3), about a configuration it marks
  development only (§1.6, for example free text), or about an adversary it
  excludes (§1.10) is answered by citing the section that says so.
- A report that fits none of the model's dispositions (§1.17) means the
  model is incomplete, and the model is revised.

The model is bound to a commit (see its §1.1 header) and is revised when one
of the conditions in its §1.16 happens. `threat-model.yaml` and
`threat-model.json` are machine-readable companions derived from it; the
prose is authoritative.

## Supported versions

The demo has no releases: Cloudflare Workers Builds deploys `main` to
https://roads.demo.pointsman.net, and only that deployment gets fixes.
