# wit.search-marketing

An Ansible role that automates search marketing (SEO) account setup:
Google Search Console properties and DNS ownership verification, GA4
properties and web data streams, and Meta Conversions API test events.

All API work runs on the Ansible controller through the
`wit_pytools.marketingautomation` Python package (bundled as the
`wit_pytools` git submodule in this role). Target hosts are not modified.

## Requirements

- Ansible with `stat`, `command`, `set_fact`, `pip`, `copy`, `file`,
  `debug` and `include_tasks`.
- Python 3 on the controller to create the role's virtualenv
  (default `~/.venvs/wit-search-marketing`).
- Google OAuth 2.0 credentials with scopes `webmasters`,
  `siteverification` and `analytics.edit` (see
  `wit_pytools/marketingautomation/auth.py`), stored in a vault file.
  A service-account JSON (`search_marketing_google_application_credentials`) can be used
  instead, but service accounts cannot create Search Console properties.
- `search_marketing_meta_access_token` for Meta Conversions API test events.
- DNS provider credentials (e.g. Netcup) if the verification TXT record
  should be published automatically via `wit.dnstools`; without them the
  role only prints the record to create.

## Basic usage

```yaml
- name: Configure search marketing
  hosts: web_servers
  roles:
    - wit.search-marketing
```

Example `host_vars`:

```yaml
search_marketing_google_oauth_client_id: "..."          # vault
search_marketing_google_oauth_client_secret: "..."      # vault
search_marketing_google_oauth_refresh_token: "..."      # vault
search_marketing_ga4_account: "Acme"
search_marketing_output_dir: "/root/wit.ansible/search-marketing"

search_marketing_sites:
  - name: "Example"
    domain: "example.com"
    url: "https://www.example.com/"
    environment: "production"
    ga4_account: "Acme"
    meta_pixel_id: "123456789012345"
    meta_test_event: true
```

## What the role does per site

1. Ensures a `sc-domain:<domain>` Search Console property exists.
2. Fetches the DNS TXT verification token and publishes it at the domain
   apex via `wit.dnstools` when DNS provider credentials are configured
   (`search_marketing_dns_txt: false` disables this; otherwise the record
   is printed for manual creation).
3. Runs `search-console verify` when `search_console_verify: true`,
   after an optional propagation wait (`search_marketing_dns_wait_seconds`).
4. Ensures a GA4 property (`<name> - <environment>`) and a web data
   stream for the canonical URL exist; the measurement ID is recorded.
5. Sends a Meta Conversions API test event when `meta_test_event` and
   `meta_pixel_id` are set.

With `search_marketing_output_dir` set, a JSON record per site is written
there (property names, stream details, verification token).

## Manual steps / limitations

- The GA4 <-> Search Console product link has no public API; create it
  in the GA4/Search Console UI.
- Meta pixel creation is not automated (Business Manager required);
  only Conversions API test events are sent.
- Installing the Google tag / pixel snippet on the website itself is not
  part of this role yet.
- Verification needs DNS propagation time; set
  `search_marketing_dns_wait_seconds` before enabling
  `search_console_verify` in the same run.
- Check mode is not supported: the role is built on
  `ansible.builtin.command`/`pip` calls to
  `wit_pytools.marketingautomation`, which cannot predict API state
  without executing. Running with `--check` skips or misreports most
  tasks; treat the role as apply-only.

## Google OAuth setup (one-time)

The role needs a Google OAuth 2.0 client and a refresh token. Do this
once per Google Cloud project; the credentials are shared by all sites.

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and
   create or select a project.
2. Enable the required APIs:
   - [Google Search Console API](https://console.cloud.google.com/apis/library/searchconsole.googleapis.com)
   - [Google Site Verification API](https://console.cloud.google.com/apis/library/siteverification.googleapis.com)
   - [Google Analytics Admin API](https://console.cloud.google.com/apis/library/analyticsadmin.googleapis.com)
     (only needed when `analytics` is enabled)
3. Configure the OAuth consent screen under
   [APIs & Services -> OAuth consent screen](https://console.cloud.google.com/apis/credentials/consent):
   user type **External**, fill in app name and support email.
   Under **Test users / Audience** you MUST add every Google account
   that will authorize the app (e.g. `you@example.com`) - while
   the app is in Testing mode, all other accounts are rejected with
   `Error 403: access_denied`. No app verification is needed while it
   stays in Testing.
4. Create credentials under
   [APIs & Services -> Credentials](https://console.cloud.google.com/apis/credentials):
   **Create Credentials -> OAuth client ID -> Web application**
   (a Desktop app client does not work with the Playground flow).
   Under **Authorized redirect URIs** you MUST add exactly
   `https://developers.google.com/oauthplayground` - without it Google
   rejects the login with `Error 400: redirect_uri_mismatch`. Then copy
   the **Client ID** and **Client secret**.
5. Open the [OAuth 2.0 Playground](https://developers.google.com/oauthplayground),
   click the gear icon (top right), enable **Use your own OAuth
   credentials** and paste the Client ID and Client secret.
6. In the left panel, under **Input your own scopes**, paste:

   ```text
   https://www.googleapis.com/auth/webmasters https://www.googleapis.com/auth/siteverification https://www.googleapis.com/auth/analytics.edit
   ```

   (drop `analytics.edit` if you do not need GA4)

7. Click **Authorize APIs**, sign in with the Google account that should
   own the properties, and on the "Google hasn't verified this app"
   warning choose **Advanced -> Go to ... (unsafe)** -> **Allow**.
8. Back in the playground, click **Exchange authorization code for
   tokens** and copy the **Refresh token**.
9. Store the three values in `group_vars/all/vault.yml` (vault-encrypted):

   ```yaml
   vault_google_oauth_client_id: "..."
   vault_google_oauth_client_secret: "..."
   vault_google_oauth_refresh_token: "..."
   ```

10. Run the playbook (`./payload.sh` or the playbook of your choice).

The refresh token does not expire while the OAuth consent screen stays
in **Testing** mode, but Google may expire it after 7 days for apps in
production with sensitive scopes - keep the consent screen in Testing.

## Variables

See `defaults/main.yml` for all options. Secrets must live in vault
files, never in defaults.
