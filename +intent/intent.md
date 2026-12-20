# Intent: wit.search-marketing

## Purpose

Ansible role that is added to existing website configurations and
automates search-marketing account setup "as far as possible":
Google Search Console properties and DNS ownership verification, GA4
properties and web data streams, and Meta Conversions API test events.

## Design decisions

- API logic lives in Python, not in Ansible modules: the
  `wit_pytools.marketingautomation` package (wit_pytools git submodule
  inside this role) does all Google/Meta API calls.
- All tasks run on the Ansible controller (`delegate_to: localhost`);
  target hosts are not modified.
- The role creates a dedicated Python virtualenv
  (`~/.venvs/wit-search-marketing`) and runs the package via
  `python -m wit_pytools.marketingautomation` with `PYTHONPATH` pointing
  at the role directory (the submodule directory is itself the
  `wit_pytools` package).
- Configuration comes from `search_marketing_sites` in host_vars /
  group_vars; secrets (OAuth client secret, refresh token, Meta access
  token) come only from vault files, never from role defaults.
- Everything is idempotent: properties, streams and links are checked
  before creation (`ensure-*` commands).
- DNS record creation is delegated to the existing `wit.dnstools` role:
  when DNS provider credentials (currently Netcup) are configured, the
  role publishes the verification TXT record at the domain apex
  automatically; otherwise it prints the record for manual creation.
- Optional `search_marketing_output_dir` writes a JSON record per site
  (property names, stream details, verification token).

## Milestones

1. Search Console domain property: normalize domain -> sites.list ->
   sites.add -> getToken -> (DNS TXT published externally) -> verify.
2. GA4 property + web data stream via Admin API; measurement ID
   recorded.
3. Meta Conversions API test events per pixel.
4. Later: GA4 <-> Search Console link (no public API, manual),
   Google tag / pixel snippet installation on the site itself
   (hook into wit.wordpress / web server config).

## Known limitations

- GA4 <-> Search Console product link has no public API; manual step.
- Meta pixel creation requires Business Manager; not automated.
- Search Console domain verification requires the DNS TXT token to be
  published at the domain apex (automatic via wit.dnstools when
  provider credentials exist) and propagated before `verify` succeeds.
- Service accounts cannot create Search Console properties; OAuth
  refresh token is the recommended credential flow.
