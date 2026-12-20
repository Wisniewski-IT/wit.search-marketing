# Changelog: wit.search-marketing

## Unreleased

- First public release: extracted from the aedar repository into its own
  public repository (`github.com/Wisniewski-IT/wit.search-marketing`).
- Role-owned variables renamed to the `search_marketing_*` prefix
  (`google_oauth_*` → `search_marketing_google_oauth_*`,
  `meta_*` → `search_marketing_meta_*`); `netcup_*` names remain the
  `wit.dnstools` interface contract.
- Added `requirements.yml` pinning `wit.dnstools`, `meta/main.yml`
  `role_name`/`namespace`, Molecule no-credentials scenario, `make
  lint`/`make test` wiring, GitHub Molecule CI, this changelog.
- Verify task now reports change truthfully (no unconditional
  `changed` on already-published TXT records).
