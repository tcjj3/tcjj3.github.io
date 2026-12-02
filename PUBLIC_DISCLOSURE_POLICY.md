# Public Disclosure Policy

This repository is the public-facing source for the personal portfolio at tanchaojun.works.

The portfolio is intentionally a **public-safe projection** of a much higher-resolution private technical record.

## Allowed public detail

Public descriptions may include:

- the problem domain;
- high-level project purpose and scope;
- technologies used at a broad level;
- verified outcomes, maturity, tests, publications, or public repositories;
- non-sensitive evidence that demonstrates engineering capability.

Preferred structure:

**Problem → Scope → Outcome / Evidence**

## Do not publish

Do not publish or reconstruct from private source material:

- patent-related mechanisms, claims, architecture, diagrams, terminology, or unpublished implementation details;
- proprietary algorithms, derivation rules, authentication factors, validation construction, state-transition logic, or decision criteria;
- packet-field selection, traffic-classification logic, routing / deception conditions, or other reproducible security mechanisms;
- private execution contracts, authority / trust-boundary internals, placement logic, recovery protocols, or orchestration state models;
- exploit-enabling assumptions, parameter-search procedures, recovery methods, or step-by-step reverse-engineering paths;
- credentials, tokens, private endpoints, infrastructure secrets, personal account identifiers, or operational secrets;
- implementation detail sufficient for a reader to reconstruct the core proprietary mechanism from the portfolio alone.

## Disclosure levels

Project information should be maintained conceptually at three levels:

1. **Private Full** — complete engineering and research record.
2. **Recruiter Safe** — additional detail shared privately when appropriate.
3. **Public Safe** — problem, scope, outcome, and evidence only.

Content from a Private Full or Recruiter Safe record must not be copied into this repository without a fresh Public Safe rewrite.

## Special rule for protected / unpublished work

If work is patent-related, under intellectual-property protection, unpublished, or intentionally proprietary, the public site should normally describe only the surrounding research area or verified capability.

When in doubt, omit the mechanism.

## Maintenance rule

Collapsed HTML, hidden sections, comments, scripts, source maps, repository history, and deleted-but-still-reachable Git objects are all considered **public disclosure**. UI hiding is not a confidentiality control.
