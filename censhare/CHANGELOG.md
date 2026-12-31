# Changelog

## 1.11.0 - 2026-12-26

### All roles

- **Fix:** `--diff` no longer prints passwords. The tasks that write configuration files with passwords or client secrets (censhare Server, Cloud Gateway, HAProxy, the repositories) set `diff: false`, those for the repositories `no_log`; they still report whether something changed.

### censhare_proxy

- **Fix:** a run in check mode no longer orders a certificate. The acme.sh task had `check_mode: false`, so `--check` really called `acme.sh --issue`.
- **Fix:** the role also finds certificates that acme.sh keeps under `<domain>_ecc` (its default since 3.0.6, EC keys). Before, it looked only in `<domain>` and ordered a new certificate on hosts with an EC key.
- **Fix:** with a commercial or self-signed certificate `/etc/ssl/certs` keeps mode 0755. The role set it to 0700, so services without root could no longer read the CA certificates. A host that already has 0700 gets 0755 at the next run.
- **Fix:** acme.sh is installed when it is missing. The task ran a pipe with `command`, which has no shell, and failed.
- New: entries of `censhare_proxy_backends_css`, `_rmi` and `_cgw` take `options`, more HAProxy server options such as `backup` or `weight 0`. Without it the configuration stays the same.

### censhare_server

- **Fix:** `CheckJDBC.sh` no longer runs in check mode. Its first run after a version change writes `work/runtime.<id>`, so `--check` could change the server. A check run therefore no longer tests the database connection.
- **Fix:** `censhare_server_cdb_rebuild_profile: true` now fails when `censhare_server_cdb_checkpoint_interval_ms` or `censhare_server_cdb_cleaner_max_files` is empty. Before, switching the profile off left the rebuild values in `config.master.xml`, because empty variables are not written.
- **Changed default:** Feature.OS is off in the launcher of 2026.1. The template held fixed access keys; they are now the variables `censhare_server_featureos_apikey`, `censhare_server_featureos_ssokey` and `censhare_server_featureos_bucketid`, empty by default. Set them to keep using it. Takes effect at the next server start. `--diff` no longer shows the launcher file.

### censhare_keycloak

- Default Keycloak version raised to 26.8.4 (from 26.7.3). An inventory without `censhare_keycloak_version` gets the update, with a restart, at the next run.
- **Fix:** the ports are opened in firewalld only when firewalld is running, as in the other roles. With firewalld installed but stopped the role failed.
- **Fix:** in delegated database mode port 5432 keeps its SELinux type `postgresql_port_t`; the role changed it to `http_port_t`, which a confined PostgreSQL may not bind to.

### censhare_sclient

- Default cs-image-tools version raised to 1.12.2 (from 1.8.1). An inventory without `censhare_sclient_tools_version` gets the new container at the next run.

## 1.10.0 - 2026-12-17

### censhare_server

- New, off by default: `censhare_server_heap_percent` sets the heap as a share of the host's RAM (`-XX:InitialRAMPercentage` and `-XX:MaxRAMPercentage`, both the same value, like `-Xms` = `-Xmx`) instead of a fixed size. The heap then follows the instance size at the next start after a resize, in both directions, without a new launcher file. When it is not set, the launcher keeps `-Xms`/`-Xmx` from `censhare_server_jvm_min`/`_max`. Like every launcher change it takes effect at the next start of the server; the role does not restart it.

## 1.9.1 - 2026-12-14

### censhare_server

- Fix: `CheckJDBC.sh` runs as `corpus`. As root, its first run after a version change created `work/runtime.<id>/services/database` owned by root, and the server then failed to start (`Can't create directory .../services/serverstate`).
- New: `censhare_server_filesystems` entries take an optional `mode` for the mount point (default `0775` as before). The role sets it on the mounted directory, so a share that relies on its own mode (e.g. setgid `02775`) keeps it.
- **Fix:** `python3-lxml` is installed before the service attributes are set with `community.general.xml` (Kafka switches on 2025.2+, indirect database). Hosts without it failed at that task.
- **Fix:** `censhare_server_journald_persistent` restarts journald and then rsyslog (rsyslog only when it is running) after flushing the journal to `/var/log/journal`; restarting rsyslog alone does not help. Without the restart rsyslog's imjournal lost its place and wrote nothing more to `/var/log/messages` and `/var/log/secure`, so the CloudWatch agent shipped no OS logs from those files. Services keep their log streams across the journald restart (file descriptor store); censhare is not restarted.

### censhare_sclient

- **Fix:** units from `podman generate systemd` (`container-<service-client>.service`, `container-<collabora>.service`) are stopped, disabled and removed before the quadlets start. Before, only the files were deleted (and for Collabora the wrong name), so a running old unit kept restarting the same container next to the quadlet.

### censhare_keycloak

- **Fix:** the same migration for `container-<keycloak>.service` and, in container mode, `container-<database>.service` before their quadlets are created.

## 1.9.0 - 2026-12-13

Security review December 2026 (SR-24, SR-25, SR-29 host part, SR-22). Every change is safe on running servers: nothing restarts censhare, CGW or SRS.

### censhare_server

- **Security, on by default:** credentials on disk are readable by the service user only. `server`/`launcher` XML (system digest, keystore password), database (`user-password`), Keycloak (client secrets), mail and remoteserver configs are written `0640` instead of `0644`, and every run tightens the same files where they already exist, in `cscs/app` and in the runtime copies `work/runtime.<id>`; keystores (`keystore`, `saml-sp-sign.jks`) `0600`; owner and group `corpus`. `/opt/corpus/cscs` (the directory behind the usual symlink) and the runtime directories `0750`, so other accounts can neither list nor read anything in them. Only `corpus` reads these files (CGW and SRS run as `censer` and reach the server over HTTP). Runtime copies are changed in place: censhare detects config changes by modification time, which a mode change keeps, and a restart would not fix them (censhare restores unchanged runtime copies, it does not rewrite them). Switches `censhare_server_secure_files`, `censhare_server_secure_runtime_copies` (both `true`), `censhare_server_config_file_mode`, `censhare_server_keystore_file_mode`, `censhare_server_config_dir_mode`, `censhare_server_secret_files`, `censhare_server_keystore_files`. Tags `css_security`, `css_file_modes`.
- New, off by default: `censhare_server_systemd_umask` (e.g. `"0027"`) writes a `UMask=` drop-in for `censhare_server_systemd_umask_units` (`[censhare.server]`); files the server creates from then on are not readable by other accounts. The role only reloads systemd: it takes effect at the next start, which stays a manual step (no restart while users are logged in). Off by default because some installations share files the server writes with other accounts.
- **Security, on by default:** a remote server built from an image of the master carries a copy of the master's corpus private key. The role deletes `~corpus/.ssh/id_rsa` and `id_rsa.pub` on a remote server when the key is the master's (public keys compared; a different key stays). No remote server uses it: the cscs and cdb copies run on the master and push. Switch `censhare_server_remote_remove_master_key`.
- New, off by default: `censhare_server_corpus_authorized_keys_manage` with `censhare_server_corpus_authorized_keys` makes `~corpus/.ssh/authorized_keys` exactly that list plus, in a cluster, the master's inter-host key. Before, keys were added by hand on the master and copied to every server with the image. Tag `css_corpus_ssh`.
- New, off by default: `censhare_server_audit_rules` writes `/etc/audit/rules.d/50-censhare.rules` and loads it at once (`augenrules --load`): commands run by root and corpus (`censhare_server_audit_exec_users`), writes below `cscs`, `/etc/ssh`, `.ssh` directories (`censhare_server_audit_ssh_dirs`) and the sudo rules, reads of the cscs keystore. `censhare_server_journald_persistent` keeps the journal across reboots (`Storage=persistent`, `SystemMaxUse` `censhare_server_journald_system_max_use` = `1G`) and flushes it to `/var/log/journal` without restarting journald. Off by default because both are host-wide. Tag `css_audit`.
- **Security:** the `censhare-Server` and `censhare-tools` repository files are written `0600` (their base URL carries the repository user and password; before `0644`, readable by every account). `gpgcheck` stays `0` on EL9: the censhare RPMs are not signed.
- **Changed default:** `sun.security.krb5.debug` is off in every `server.xml` template (`enabled="false"`). It was on and wrote Kerberos debug output to the server log whenever Kerberos was used. Takes effect at the next server start.
- **Security:** the `application.yml` of the Cloud Gateway (Keycloak client secret) and of the Static Resource Server are written `0640` instead of `0644`, owner and group `censer` (`censhare_server_webpack_config_mode`, follows `censhare_server_secure_files`). The secure-files step tightens existing files before the templates run, so the mode change alone restarts neither service.

### censhare_keycloak

- **Fix:** Keycloak reaches its database container by name (`censhare_keycloak_db_host` defaults to `censhare_keycloak_db_container_name`). Before, the role replaced the host with the container's current IP address, so `KC_DB_URL` and the Keycloak quadlet changed (and Keycloak restarted) whenever the database container got a new address, and a reboot could leave Keycloak pointing at a stale one. Installations already running with the name see no change.
- **Changed default:** login events and admin events are on in every realm the role manages, with 90 days expiration (`censhare_keycloak_events_enabled`, `censhare_keycloak_events_expiration` = `7776000`, `censhare_keycloak_admin_events_enabled`, `censhare_keycloak_admin_events_expiration` via the realm attribute `adminEventsExpiration`). Admin event details stay off (`censhare_keycloak_admin_events_details_enabled`): the role updates clients and identity providers on every run, and their representations carry secrets. Event types, listeners and the other realm attributes stay as they are. The master realm is not touched.
- New, off by default: `censhare_keycloak_brute_force_protected` (was hard-coded `false`). `true` locks a user temporarily after `censhare_keycloak_brute_force_failures` (`10`) failed logins, `60` s growing to `900` s, failures forgotten after 12 h, never permanently. It also applies to local realm admins and to censhare's Keycloak service user (`censhare_keycloak_svc_user`, default `keycloak-service`): censhare looks up every web login through it, so while it is locked, web logins fail. The Service-Client and remote servers log in to censhare directly, not through Keycloak, and are not affected.

## 1.8.0 - 2026-12-10

### censhare_server

- **Security:** the role replaces `/etc/sudoers.d/censhare-services` from censhare-Common. The shipped file allows `systemctl start|stop|restart|status censhare.*` for `corpus`; sudo matches the arguments as one string, so the `*` also matches extra systemctl options, e.g. `-H` with an ssh `ProxyCommand`, which runs as root (verified on a censhare 2021.1 host). The new file lists one exact command line per verb and unit (bare name and `.service`), nothing else, and is checked with `visudo` before it is installed. censhare-Common marks the file `%config(noreplace)`, so updates keep it (the RPM's version goes to `censhare-services.rpmnew`, which sudo ignores).
- Default units: every unit censhare's RPMs ship (`censhare.server`, `censhare.core-cloud-gateway`, `censhare.cloud-gateway`, `censhare.static-resource-server`, `censhare.serviceclient`, `censhare.core-mail`, `censhare.google-ai`, `censhare.social-media`, `censhare.office`) plus `loolwsd` from the shipped file, so all censhare services keep working without settings. More units with `censhare_server_sudo_services_extra`; `censhare_server_sudo_services_default`, `censhare_server_sudo_verbs`, `censhare_server_sudo_user` and `censhare_server_sudo_manage` (default `true`) for the rest. Tag `css_sudoers`.

## 1.7.0 - 2026-12-10

### censhare_server

Switches instead of XML: the inventory says what a server is, the role writes the XML.

- **Changed defaults:** `censhare_server_version` 2026.1.1 (was 2025.2.0), `censhare_server_cgw_version` 4.1.6-1 (4.1.2-1), `censhare_server_srs_version` 5.0.3-1 (4.0.1-1); `censhare_sclient_censhare_version` 2026.1.1. Pin them if you run an older stack.
- **Changed default: Kafka off.** New `censhare_server_kafka_enabled` (default `false`) writes `kafkamanager` and `masterdatasync` (2025.2+) with `enabled="false"`. Installations with a Kafka broker set it to `true`.
- **Removed `censhare_server_service_overrides`** (added in 1.6.0): replaced by the named switches below.
- New: Java. `censhare_server_java_manage` (default `true`) installs Amazon Corretto `java-<N>-amazon-corretto-devel` for every Java major the pinned censhare-Server, CGW and SRS RPMs require (read with `dnf repoquery --requires`, no version table), `state: latest` (`censhare_server_java_state`), and points `java` to the server's major. `censhare-Common` is kept at `censhare_server_common_state` (`latest`). Updates take effect at the next censhare start.
- New: topology switches. The master enables the remoteserver service (without entries) and builds the keystore when any host of `censhare_server_cluster_group` (default `censhare_servers`) has `censhare_server_remote_server: true`. The keystore now starts as a copy of the product keystore, so it keeps the RMI SSL key (`localhost.censhare.com`); before, a keystore created by the role had only `system@remote-server` and no client could connect on 30546. Before, the master never got the keystore, because the remote tasks only ran on remote servers.
- New `censhare_server_indirect_database`: a remote server without its own database connection (`database`, `dataobject`, `xmlquery` off, list in `censhare_server_indirect_database_services`).
- New `censhare_server_rmi_hostname` (`java.rmi.server.hostname`, default off as in the product), `censhare_server_system_user_digest` (the `system` default user; the product default was published in a censhare security incident) and `censhare_server_remote_password` (remote connection fallback password), all in the templates of every version.
- New `censhare_server_web_session_inactivity_minutes`, cdb settings (`censhare_server_cdb_*` node/data caches for every server and the master, deflater level, checkpoint interval, cleaner batch, `censhare_server_cdb_rebuild_profile` with `censhare_server_cdb_rebuild_settings`), `censhare_server_feature_index_sort_limits` (Oracle: index-sort-limit hints in `feature.xml_config`, cached tables reloaded after a change; tag `css_feature_hints`) and `censhare_server_systemd_after` (drop-in for `censhare.server`).
- New `censhare_server_password_rules` (list of `{regex, text}`, default the five product rules), `censhare_server_password_temporary_expire_days` and `censhare_server_password_empty_expire_days` (empty leaves the attribute out), next to `censhare_server_password_expire_days`. Before, password rules edited in the Admin Client were reverted by every run.
- The role still never restarts or refreshes censhare.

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
