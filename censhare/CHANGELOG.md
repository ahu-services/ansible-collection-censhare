# Changelog

## 1.6.0 - 2026-12-09

### censhare_keycloak

- New per identity provider `default_redirect`: makes the provider the realm's default through the *Identity Provider Redirector* of the browser flow (config `<realm>-default-idp-<alias>`), so logins skip the Keycloak login form and go straight to the provider. An empty `kc_idp_hint` in the authorization request still shows the form for local/LDAP users. `false` removes the config again.
- Fix: check mode. The admin token and the service user lookup now also run in check mode (`check_mode: false`, both read-only); before, `--check` failed with `object of type 'dict' has no attribute 'json'`.
- The `keycloak_*` modules now come from `middleware_automation.keycloak` (new dependency, >= 3.1.3): community.general 14.0 moved them there and only redirects with a deprecation warning. Renamed on the way: `keycloak_clientscope_type` → `keycloak_client_scope_type` (option `default_clientscopes` → `default_client_scopes`); the identity provider's hide-on-login flag is the top-level `hide_on_login` (Keycloak 26 no longer keeps it in `config`).

### censhare_server

- New `censhare_server_db_remote_max_resultset_size` (2026.1 template, default 10000 = the product value): rows the database service hands a remote server per query. A remote server fetches the version list of all assets in chunks of this size at every start; with millions of assets the default does not finish within the 60-minute session timeout (Christie's, ~13 million assets: 1,000,000).
- New `censhare_server_service_overrides`: set attributes in any product service config in cscs (`{service, attribute, value, xpath?, file?}`; the product default `config.xml` is copied once, then only the listed attributes are managed). A generic building block for services without a role template, e.g. switching off `kafkamanager` and `masterdatasync` where there is no Kafka broker.
- New `censhare_server_remote_routes` (2026.1 template): a list of remote-server routes per server (`name` = target css_id, `distance`, optional `host`), one `<remote-server>` entry each, so a server can have two hubs and a regional server, as in a two-hub layout without ties. Host names come from `host`, then `censhare_server_remote_route_hosts[name]`, then `censhare_server_master_server` for `master`. Empty (default): one route to the master with distance 10, as before.
- Fix for community.postgresql >= 4: `postgresql_script` takes `login_db` (the `database` alias is gone).

### Dependencies

- **Breaking: ansible-core 2.19 or newer** (`requires_ansible`, role `min_ansible_version`, CI and pre-commit): community.general 14 requires it.
- Minimum versions raised to the tested ones: ansible.posix 2.2, community.crypto 3.6, community.docker 5.4, community.general 14.1, community.postgresql 5.1, containers.podman 1.21, middleware_automation.keycloak 3.1.3. All module arguments of the roles checked against these versions.

## 1.5.0 - 2026-11-30

### censhare_keycloak

- New `censhare_keycloak_identity_providers`: OIDC identity providers per realm, with type `entra` deriving the Microsoft Entra ID v2.0 endpoints from the tenant id (userinfo off, PKCE, trust email, sync mode IMPORT) and mappers for username (`username_claim` or `username_template`), email, first and last name. First logins link to the existing user with the same username (local or LDAP): flow `censhare first broker login` (link only, unknown users get an error page) or, with `create_users: true`, `censhare first broker login create` (Create User If Unique + Automatically Set Existing User). Matching is by username because censhare realms allow duplicate emails, which disables Keycloak's email lookup. Tested against Keycloak 26.8.2.
- Keycloak 26.8.2+: the `censhare5` client gets the `kc-admin-api` default client scope (`censhare_keycloak_censhare5_default_client_scopes`). Without it the Admin REST API answers 401 to the tokens censhare's service user obtains through `censhare5`. Re-run the role after upgrading an existing Keycloak, the migration does not add the scope to `censhare5`.
- Fix: the service user now gets realm-management roles mapped (`censhare_keycloak_svc_realm_management_roles`, default `[view-users]`, per realm `svc_roles`). Before, `censhare_keycloak_realm_roles` only became client consents, which grant nothing; censhare searches the user through the Admin REST API on every JWT login (`APIService.login` → `partyMapping` → `users().search`), so web logins failed with 403. censhare's own Keycloak setup grants the full `censhare_keycloak_realm_roles` list (realm-admin included); set that list to match it.
- Fix: the service user's password is now set on every run (admin API reset-password). `keycloak_user` only sets credentials when it creates a user, so new secrets (e.g. after moving to another Keycloak) never reached an existing service user.
- Fix: the `censhare5` default client scopes are applied with `keycloak_clientscope_type`, because `keycloak_client` only applies them when it creates the client (an existing `censhare5` never got `kc-admin-api`). The list is applied exactly and now includes `service_account`.
- The service user gets first name, last name and email (`censhare_keycloak_svc_first_name`, `_svc_last_name`, per realm `svc_email`, default `<svc_user>@<censhare_keycloak_domain>`); with Keycloak 26's user profile the password grant otherwise fails with "Account is not fully set up".
- README: STARTTLS is mandatory when enabled from Keycloak 26.8.1 on; relays without TLS need `smtp_starttls: "false"`.

### censhare_server

- CGW template aligned with censhare-core-cloud-gateway 4.1.6. Because the template defines `spring.cloud.gateway.routes` it replaces the routes shipped in the CGW jar, so the new defaults were missing: added the CI Hub route `/cihub/**`, uploads now match `/upload/**` and keep the sub path (`/webserver/upload/<segment>`, the bare `/upload` still works), the SRS routes get the `RemoveRequestHeader=Cookie` / `CENSHARE_USER_LOGIN` filters, and the style guide route uses `${CGW_HOST_PORT}` from the new `censhare_server_cgw_host_port` (default `localhost:8082`).
- New: on `censhare_server_db_type: oracle` the role installs the Oracle Instant Client (`basic` + `sqlplus`, optionally `tools` for `expdp`/`impdp`/`sqlldr`) from yum.oracle.com, so the `corpus` user can inspect the database with `sqlplus`. Repository and GPG key are derived from the EL major version; Oracle's own release RPM is not used because its baseurl depends on the Oracle-Linux-only `$ociregion`/`$ocidomain` dnf variables.
- New `censhare-sqlplus` helper (installed to `/usr/local/bin` and linked into `~corpus/localbin`, which is in the corpus PATH). It reads the credentials from the censhare database service config and feeds the `CONNECT` to SQL*Plus through a named pipe, so the password never reaches the process list, the shell history or a file. Handles both JDBC URL forms and keeps stdin on the terminal, so interactive sessions behave natively.
- `/etc/profile.d/oracle-instantclient.sh` sets `NLS_LANG=AMERICAN_AMERICA.AL32UTF8` (the client default US7ASCII mangles UTF-8 content of a censhare schema), a sortable `NLS_DATE_FORMAT`, and `ORACLE_PATH`/`SQLPATH` for the shipped `login.sql`. `ORACLE_HOME` and `LD_LIBRARY_PATH` are deliberately not set.

## 1.4.1 - 2026-09-13

### censhare_server

- Fix: `#jinja2:` template headers set `lstrip_blocks`/`trim_blocks` as strings (`"True"`); ansible-core 2.19 rejects that with `TemplateOverrides.lstrip_blocks must be <class 'bool'>`, which broke the mail and filesystem service templates. Now booleans, works on 2.16 as well.

## 1.4.0 - 2026-09-13

### censhare_server

- New versioned templates `2026.1/`, aligned with the shipped defaults of censhare-Server 2026.1.0-60 (launcher: Feature.OS/Marmind/Syndic8 properties; server: video-ai and ai-sovereign flags; services unchanged in structure), for censhare 2026.1 on Java 25: the launcher no longer sets `java.security.manager` / `java.security.policy` / `java.security.properties` (the Security Manager was removed from the server) and sets `jdk.xml.elementAttributeLimit=10000`.
- New `censhare_server_db_type` (`postgres` default, `oracle`). `censhare_server_db_port` and `censhare_server_db_url` derive from it (Oracle: `jdbc:oracle:thin:@//host:1521/service`). With `oracle` the role skips psycopg2 and the PostgreSQL schema script, runs `CheckJDBC.sh` and fails early when the connection does not work.

### censhare_keycloak

- New `censhare_keycloak_api_timeout` (default 60 s) passed as `connection_timeout` to all Keycloak admin API tasks; the module default of 10 s is too short for realm creation on small instances.
- Fix: the Keycloak version guard used `regex_search` in a `when:` (string result); ansible-core 2.19 requires boolean conditionals and failed the role. Now uses the `match` test.
- New `censhare_keycloak_login_theme` (and per-realm `login_theme`) to select the realm login theme, e.g. the censhare theme.
- Optional LDAP / Active Directory user federation (`censhare_keycloak_ldap_*`), applied to every configured realm, including with `censhare_keycloak_self_hosted: false` against an externally hosted Keycloak. Default mappers for username, email, first and last name.

## 1.3.0 - 2026-09-07

### censhare_keycloak

- Default Keycloak version raised to 26.7.3 (fixes CVE-2026-18963 and the 26.6.2 batch of CVEs).
- Container environment now uses `KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD`; the pre-26 `KEYCLOAK_ADMIN*` names were deprecated in 26.0. Role variables are unchanged.
- The role now asserts `censhare_keycloak_version >= 26.0` when a numeric tag is pinned and fails with a clear message otherwise. Pin the collection to 1.2.x for older Keycloak releases.
- New `censhare_keycloak_no_log` (default `true`) drives every `no_log` in the role, so module errors can be surfaced with `-e censhare_keycloak_no_log=false`.
- The systemd unit status and container inspect tasks are now `no_log` as well; they previously echoed the admin and database passwords into the play output.
- Realm SMTP settings now send `replyTo` (the key Keycloak expects) instead of `reply_to`, which made every run report a change and dropped the configured reply-to address.
- README default version corrected to match `defaults/main.yml`.

## 1.0.0 - 2025-10-31

- Initial public release of the `ahu_services.censhare` collection with roles for censhare_proxy, censhare_server, censhare_keycloak, and censhare_sclient.
