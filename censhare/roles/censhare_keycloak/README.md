# censhare Keycloak Ansible Role

> [!WARNING]
> This role uses default credentials for demonstration and testing purposes. **For production environments, you must override these defaults.** Relying on the default credentials poses a significant security risk. Please refer to the "Role Variables" section to identify and change all default passwords and secrets.

This Ansible role installs and configures Keycloak as the authentication service for censhare Systems. It includes configuration for managing realms, clients, users, and SMTP settings.

## Requirements

- ansible-core 2.19 or higher (matches the collection `requires_ansible` setting).
- Target hosts should be running a compatible Linux distribution with Podman available. The role relies on Podman Quadlets (`state: quadlet`) when Keycloak or its bundled Postgres DB runs in containers.

## Supported Keycloak versions

The role targets the **Keycloak 26.x line and newer** and does not branch on the requested
version. Every option name it writes into the container environment has been stable across
all of 26.x, so a single code path covers the whole range. The role asserts the minimum on
run and fails with a clear message if an older tag is pinned.

This is deliberate. The renames that would require version switches all happened at the
25 → 26 boundary:

| Removed / renamed in 26.0 | Replacement | Role status |
| --- | --- | --- |
| `KC_PROXY=edge` | `KC_PROXY_HEADERS=xforwarded` | uses the new name |
| `KC_HOSTNAME_STRICT_HTTPS` | dropped, no replacement | never set |
| `KC_HOSTNAME` as bare hostname | full URL incl. relative path | uses the full URL |
| `KEYCLOAK_ADMIN` / `KEYCLOAK_ADMIN_PASSWORD` | `KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD` | uses the new names |

If support for a pre-26 release is ever needed again, pin the collection to `1.2.x` for that
host instead of adding conditionals here. Keeping one supported line is what keeps the role
readable across customers.

Note that the role variables (`censhare_keycloak_admin_user`, `censhare_keycloak_admin_pass`)
are unchanged. Only the container environment variables they are mapped to were renamed, so
existing inventories keep working without edits.

## Role Variables

### Keycloak General Configuration

- `censhare_keycloak_version`: The version of Keycloak to install. Default: `26.7.3` (pin this in your inventory if you do not want newer collection defaults on upgrades). **Keycloak 26.0 is the minimum**, the role asserts this on run. See "Supported Keycloak versions" below.
- `censhare_keycloak_self_hosted`: Indicates if Keycloak is self-hosted. Default: `true`.
- `censhare_keycloak_api_timeout`: Timeout in seconds for Keycloak admin API calls (`connection_timeout` of the `keycloak_*` modules). Default: `60`.
- `censhare_keycloak_no_log`: Controls `no_log` on every task that handles or echoes secrets (Keycloak API calls, quadlet and unit status, container inspect). Default: `true`. Set to `false` temporarily to see the real error message of a failing Keycloak module, e.g. `-e censhare_keycloak_no_log=false`. Never leave it off in CI, the unit status prints the admin and DB passwords.

### Database Configuration

- `censhare_keycloak_db_mode`: Specifies whether the database is in a container, hosted on the same machine, or delegated elsewhere. Options: `container`, `hosted`, `delegated`. Default: `container`.
- `censhare_keycloak_db_data_dir`: Directory for database data storage. Default: `/var/lib/pgsql/data`.
- `censhare_keycloak_db_host`: Hostname of the database server. Default: `censhare_keycloak_db_container_name` (the database container, resolved by name on the `keycloak` network).
- `censhare_keycloak_db_version`: Postgres major version for the bundled DB container. Default: `17`.
- `censhare_keycloak_db_user`: Database username for Keycloak. Default: `keycloak`.
- `censhare_keycloak_db_pass`: Password for the database user. Default: `keycloak`.
- `censhare_keycloak_db_name`: Name of the Keycloak database. Default: `keycloak`.
- `censhare_keycloak_db_uid`: Numeric UID applied to the host PGDATA directory when running Postgres in a container. Default: `999`.
- `censhare_keycloak_db_gid`: Numeric GID applied to the host PGDATA directory when running Postgres in a container. Default: `999`.
- `censhare_keycloak_pgdata_path`: Path inside the container that Postgres uses as `PGDATA`. Default: `/var/lib/postgresql/data`.

### Keycloak Realm Configuration

- `censhare_keycloak_realm`: Name of the default Keycloak realm. Default: `censhare`.
- `censhare_keycloak_realms`: List of realm configuration dictionaries. The first (default) entry mirrors the legacy single variables, so existing inventories continue to work. Each entry supports `name`, `display_name`, `login_theme`, `svc_user`, `svc_pass`, `client_secret`, `desktop_secret`, `smtp_host`, `smtp_user`, `smtp_pass`, `smtp_from`, `smtp_from_display_name`, `smtp_reply_to`, `smtp_port`, `smtp_starttls`, `smtp_ssl`, and `smtp_auth`.
- `censhare_keycloak_login_theme`: Login theme applied to every realm unless the realm entry sets `login_theme` (e.g. `censhare`). The theme itself must be present on the Keycloak server (`/opt/keycloak/themes` or a theme JAR in `/opt/keycloak/providers`); with containers, bake it into the image. Default: empty (Keycloak default theme).
- `censhare_keycloak_realms_defaults`: Helper variable that contains the role's default list. Reference it if you only want to append or extend the shipped configuration, e.g. `censhare_keycloak_realms: "{{ censhare_keycloak_realms_defaults + my_extra_realms }}"`.
- Events of every realm in `censhare_keycloak_realms` (the master realm is not touched): `censhare_keycloak_events_enabled` (default `true`, login events), `censhare_keycloak_events_expiration` (seconds, default `7776000` = 90 days), `censhare_keycloak_admin_events_enabled` (default `true`), `censhare_keycloak_admin_events_expiration` (default the same; realm attribute `adminEventsExpiration`, merged into the realm attributes, other attributes stay), `censhare_keycloak_admin_events_details_enabled` (default `false`: with details, every role run would store the client and identity provider representations, secrets included). Event types and listeners are left as they are. Empty expiration = events are kept until cleared.
- Brute-force detection: `censhare_keycloak_brute_force_protected` (default `false`, as before). `true` sets temporary lockouts only: `censhare_keycloak_brute_force_failures` (`10`), `censhare_keycloak_brute_force_wait_increment_seconds` (`60`), `censhare_keycloak_brute_force_max_wait_seconds` (`900`), `censhare_keycloak_brute_force_failure_reset_seconds` (`43200`), never permanent. It applies to every user with a Keycloak password, the local realm admins and censhare's Keycloak service user (`keycloak-service`) included: censhare looks up every web login through that user, so while it is locked, web logins fail, and anyone who can reach the login page or token endpoint and knows the name can lock it. The Service-Client and remote servers log in to censhare directly and are not affected. Unlock in the admin console (Users, user, Temporarily locked). `false` leaves the tuning values as they are.

### Keycloak User Configuration

- `censhare_keycloak_admin_user`: Admin username for Keycloak. Default: `admin`.
- `censhare_keycloak_admin_pass`: Admin password for Keycloak. Default: `secret`.
- `censhare_keycloak_svc_user`: Service user for Keycloak. Default: `keycloak-service`.
- `censhare_keycloak_svc_pass`: Password for the service user. Default: `service_password`.
- `censhare_keycloak_realm_roles`: List of roles to be to be assigned for the censhare Service user.

### Keycloak Client Configuration

- `censhare_keycloak_client_redirect_uris`: Final list of redirect URIs configured for the censhare client. Defaults to the `*_default` list (https/http wildcard entries) plus `censhare_keycloak_client_redirect_uris_extra` so you can append custom callbacks.
- `censhare_keycloak_client_secret`: Secret for the Keycloak client. Default: `client_secret`.
- `censhare_keycloak_desktop_secret`: Secret for the desktop client. Default: `desktop_secret`.
- `censhare_keycloak_censhare5_default_client_scopes`: Default client scopes of the `censhare5` client. Includes `kc-admin-api` when `censhare_keycloak_admin_api_scope` is true, which it is for Keycloak 26.8.2 and newer (and non-numeric tags). From 26.8.2 on, the Admin REST API rejects tokens without that scope (HTTP 401), and censhare's service user reaches the Admin API through `censhare5`. A realm migrated from an older Keycloak does not get the scope on `censhare5` by itself: re-run the role after the upgrade.

### HTTPS / TLS

- `censhare_keycloak_tls_enabled`: When `true`, the role wires Keycloak to serve HTTPS directly from the container. A PKCS#12 keystore is mounted into the container and the proper `KC_HTTPS_*` options are set. Default: `false`.
- `censhare_keycloak_http_enabled`: Controls whether the HTTP listener stays enabled alongside HTTPS (defaults to `true` for backwards compatibility). If you disable it, the role waits for the HTTPS port instead.
- `censhare_keycloak_tls_certificate_src` / `censhare_keycloak_tls_private_key_src`: Optional controller-side files that should be copied to the host. If you omit both certificate and key, the role generates a self-signed pair on the fly (see `censhare_keycloak_tls_self_signed_subject`, `censhare_keycloak_tls_self_signed_sans`, `censhare_keycloak_tls_self_signed_valid_days`).
- `censhare_keycloak_tls_certificate_content` / `censhare_keycloak_tls_private_key_content`: Inline PEM alternatives to the `_src` options.
- `censhare_keycloak_https_host_port` / `censhare_keycloak_https_container_port`: Host and container port for HTTPS (default `8443:8443`). HTTP ports are managed via `censhare_keycloak_http_host_port` and `censhare_keycloak_http_container_port`.

### LDAP / Active Directory user federation

Optional, off by default. When enabled, the role adds an LDAP user storage
provider to every realm in `censhare_keycloak_realms` (users are imported on
first login, passwords stay in the directory). Works with `self_hosted: false`
as well, so it can target a Keycloak that runs elsewhere (e.g. ECS/Kubernetes).

- `censhare_keycloak_ldap_enabled`: Default `false`.
- `censhare_keycloak_ldap_name`: Provider display name. Default `ldap`.
- `censhare_keycloak_ldap_vendor`: `ad` (default), `rhds`, `tivoli`, `edirectory`, `other`.
- `censhare_keycloak_ldap_url`: e.g. `ldap://dc01.example.com:389` (required).
- `censhare_keycloak_ldap_bind_dn` / `censhare_keycloak_ldap_bind_password`: Bind account; empty = anonymous bind.
- `censhare_keycloak_ldap_users_dn`: Search base for users (required).
- `censhare_keycloak_ldap_username_attribute` (`sAMAccountName`), `_rdn_attribute` (`cn`), `_uuid_attribute` (`objectGUID`), `_user_object_classes`, `_user_search_filter`: AD defaults; adjust for other directories.
- `censhare_keycloak_ldap_edit_mode`: `READ_ONLY` (default), `WRITABLE`, `UNSYNCED`.
- `censhare_keycloak_ldap_starttls`, `censhare_keycloak_ldap_use_truststore_spi`, `censhare_keycloak_ldap_trust_email`, `censhare_keycloak_ldap_full_sync_period`, `censhare_keycloak_ldap_changed_sync_period`.
- `censhare_keycloak_ldap_mappers`: List of LDAP mappers; the default maps username, email, first and last name.

### Identity providers (Microsoft Entra ID / OIDC)

Optional, off by default (`censhare_keycloak_identity_providers: []`). Each
entry adds an OIDC identity provider to one realm, next to an LDAP federation if
there is one:

```yaml
censhare_keycloak_identity_providers:
  - alias: entra                          # redirect URI: <keycloak>/realms/<realm>/broker/entra/endpoint
    realm: censhare-preprod
    display_name: Company sign-in
    tenant_id: "<directory (tenant) id>"  # type entra (default): Entra ID v2.0 endpoints
    client_id: "<application (client) id>"
    client_secret: "{{ vault_entra_secret }}"
    username_claim: samaccountname        # claim added in the app registration (user.onpremisessamaccountname)
    create_users: true
```

- `type`: `entra` (default) derives issuer, authorization, token, JWKS and logout URL from `tenant_id` and disables the userinfo call (Microsoft Graph userinfo has no `preferred_username` and would overwrite the ID token claims). Any other value takes the provider endpoints from `config`.
- `username_claim` (shortcut for `${CLAIM.<claim>}`) or `username_template`: Keycloak username of the brokered user, default `${CLAIM.preferred_username}`. **It must produce the Keycloak username, i.e. the censhare login**, see below. Template transformers: `| localpart`, `| lowercase`, `| uppercase`. Keycloak lowercases usernames. A user whose token lacks the claim cannot sign in through the provider (error page, nothing created).
- `auto_link` (default `true`): first logins link to the existing user with that username (local, or found through the LDAP federation, which imports it). `create_users: false` (default) uses flow `censhare_keycloak_idp_auto_link_flow` (`censhare first broker login`: *Detect existing broker user* + *Automatically set existing user*, both required): unknown users get an error page. `create_users: true` uses `censhare_keycloak_idp_create_or_link_flow` (`censhare first broker login create`: *Create User If Unique* + *Automatically set existing user*, both alternative): unknown users are created, e.g. for censhare's own user sync to pick up. `auto_link: false` uses `first_broker_login_flow` (default `first broker login`).
- `trust_email` (default `true`; Keycloak 26.8.2 refuses auto-linking with unverified email otherwise), `sync_mode` (`IMPORT`), `default_scope` (`openid profile email`), `hide_on_login`, `gui_order`, `enabled`, `state`.
- `default_redirect`: `true` makes the provider the realm's default: the *Identity Provider Redirector* step of the realm's browser flow gets a config (alias `<realm>-default-idp-<alias>`, `defaultProvider` = the alias), so every login without a Keycloak session goes straight to the provider and the login form is never shown. `false` removes that config again (only if it points at this provider); not set leaves the flow alone. One provider per realm. The browser flow must contain exactly one *Identity Provider Redirector* (the built-in `browser` flow does). Users who must log in locally (admins, testers, accounts without the claim) skip the redirect with an **empty** `kc_idp_hint` in the authorization request, e.g. a bookmark `<keycloak>/realms/<realm>/protocol/openid-connect/auth?client_id=censhare5&response_type=code&scope=openid&redirect_uri=<censhare web URL>&kc_idp_hint=`; the Keycloak session from that login then carries them into censhare. This is not a secret: anyone can add the empty hint, the local password still protects the account. In check mode the changes are reported as skipped.
- Mappers: username (template above), `email`, `given_name` → firstName, `family_name` → lastName. Entra puts `email`, `given_name` and `family_name` into the ID token only as optional claims of the app registration. Add more with `extra_mappers`, override provider config keys with `config_extra`.

Why username and not email: Keycloak's *Detect existing broker user* only
looks up by email when the realm forbids duplicate emails. censhare realms
allow them (`duplicate_emails_allowed: true`, several censhare logins can share
an address), so matching goes by username alone. With an AD federation on
`sAMAccountName`, have the Entra app registration emit the sAMAccountName as a
claim (Enterprise application → Single sign-on → Attributes & Claims, source
`user.onpremisessamaccountname`; needs `acceptMappedClaims: true` in the app
manifest or a custom signing key, in which case set
`config_extra: {jwksUrl: ".../discovery/v2.0/keys?appid=<client id>"}`).
`${CLAIM.preferred_username | localpart}` only works where the UPN prefix
equals the sAMAccountName.

### Keycloak SMTP Configuration

With Keycloak 26.8.1+ `smtp_starttls: "true"` makes STARTTLS mandatory (no
plaintext fallback). For a relay without TLS (e.g. port 25 inside a company
network) set `smtp_starttls`, `smtp_ssl` and `smtp_auth` to `"false"`.


- `censhare_keycloak_smtp_host`: mail.example.com
- `censhare_keycloak_smtp_user`: mailuser
- `censhare_keycloak_smtp_pass`: mailpassword
- `censhare_keycloak_smtp_from`: mailuser@example.com
- `censhare_keycloak_smtp_from_display_name`: "censhare Keycloak"
- `censhare_keycloak_smtp_reply_to`: "no-reply@example.com"

## Dependencies

There are no external role dependencies. However, this role requires standard system packages (Podman, runc, etc.) which the role installs/configures automatically when `censhare_keycloak_self_hosted` is `true`.

## Example Playbook

Including an example of how to use your role (for instance, with variables passed in as parameters):

```yaml
---
- name: "Setup Keycloak"
  hosts: keycloak
  become: true
  roles:
    - role: ahu_services.censhare.censhare_keycloak
      vars:
        censhare_keycloak_admin_user: "admin"
        censhare_keycloak_admin_pass: "admin_password"
        censhare_keycloak_db_user: "keycloak_user"
        censhare_keycloak_db_pass: "keycloak_password"
        censhare_keycloak_domain: "auth.example.com"
        censhare_keycloak_client_secret: aqu9Iexeng6ahqu6IeTogheiT7mah2tu
        censhare_keycloak_desktop_secret: ohyoh6Sungah7Aemeashaitai7caethe
        censhare_keycloak_additional_realms:
          - name: censhare-dev
            svc_user: keycloak-dev-service
            svc_pass: dev_service_password
            client_secret: new_client_secret
            desktop_secret: new_desktop_secret
            smtp_host: mail.dev.example.com
            smtp_user: ""
            smtp_pass: ""
            smtp_from: dev@example.com
            smtp_from_display_name: censhare Dev Keycloak
            smtp_reply_to: no-reply-dev@example.com
            smtp_port: "587"
            smtp_starttls: "true"
            smtp_ssl: "true"
            smtp_auth: "true"
        censhare_keycloak_realms: "{{ censhare_keycloak_realms_defaults + censhare_keycloak_additional_realms }}"
```

License
-------

MIT

Author Information
------------------

This role was created in 2024 by Andreas Hubert. For more information, contact andreas.hubert@ahu.services
