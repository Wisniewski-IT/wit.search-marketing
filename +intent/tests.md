# Tests and acceptance criteria: wit.search-marketing

Criteria are numbered per `+wit/development/bestpractices/tests.md`. Spec: `+wit/specs/aedar/wit-search-marketing/` (application spec of `+wit/specs/common/ansible/roles/`).

## Commands

| Check | Command |
| --- | --- |
| Lint (yamllint + ansible-lint) | `make lint` |
| Molecule no-credentials scenario | `make test` (molecule test) |

## Acceptance criteria

### A01 Search Console convergence (spec SC-001)

- Given a site entry with domain and valid Google OAuth credentials, a role run produces a `sc-domain:<domain>` property; with Netcup credentials configured the DNS TXT token is published automatically (otherwise printed), and with `search_console_verify` the property is verified after propagation.
- Verified by demonstration on a configured site (aedar inventory); requires credentials — not part of unattended CI.

### A02 GA4 property and web stream (spec SC-002)

- A role run produces a GA4 property (`<name> - <environment>`) and a web data stream for the canonical URL; the measurement ID lands in the output record.
- Demonstration; requires credentials.

### A03 Meta CAPI test event (spec SC-003)

- With `meta_test_event: true` and `meta_pixel_id` set, a `PageView` test event is accepted by the Conversions API.
- Demonstration; requires credentials.

### A04 Safe partial and repeat runs (spec SC-004)

- A run without any credentials completes successfully with all credential-gated blocks skipped — verified in `molecule/default` (converge + verify).
- A second run on a converged site reports no change — verify task reports change truthfully (`changed_when` reflects the verify result), covered by the Molecule idempotence step.

### A05 Output records (spec SC-005)

- With `search_marketing_output_dir` set, one JSON record per site is written (property names, stream details, verification token).
- Demonstration / inspection of records.

### A06 Conformance review — `common/ansible/roles` (spec SC-006)

- The recorded review against `+wit/specs/common/ansible/roles/` marks every adopted item pass/fail/n/a with role, commit and reviewer; every MUST-level item passes.
- Record: `+wit/specs/aedar/wit-search-marketing/review-2026-12-20.md`.

## Not tested

- Live Google/Meta/Netcup API calls in CI (no credentials in CI or in this public repository — by design).
- GA4 ↔ Search Console product link and Meta pixel creation (manual steps, no API).
