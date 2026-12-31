# censhare Server Ansible Role

> [!WARNING]
> This role may use default credentials for demonstration and testing purposes. **For production environments, you must override these defaults.** Relying on the default credentials poses a significant security risk. Please refer to the "Role Variables" section to identify and change all default passwords and secrets.

This role installs and configures the censhare Server stack (Server, Core Cloud Gateway, Static Resource Server) on EL8/EL9 hosts. It wires repositories, installs RPMs, opens firewall/Selinux ports, renders censhare XML configs, and starts the supporting services.

## What the role does

- Configures censhare and tools repositories with provided credentials, imports the signing key (EL8), and installs server, CGW, and SRS RPMs.
- Creates censhare sysconfig with `CSS_ID`, renders launcher/server/services XML from versioned templates, and ensures directories under `/opt/corpus/cscs/app/**`.
- Optionally mounts and links filesystems for assets/archive/interfaces; configures Keycloak and mail service XML when enabled.
- Sets SELinux port labels for CGW/SRS when SELinux is enforcing; opens firewall ports (9000, 8081, 8082, 30546) if firewalld is running.
- Deploys webpack artifacts for SRS (download + unarchive) and starts/enables `censhare.core-cloud-gateway` and `censhare.static-resource-server`.
- On Oracle systems, installs the Oracle Instant Client (`sqlplus`) from yum.oracle.com and a `censhare-sqlplus` helper, so the `corpus` user can inspect the database ad hoc.
- Installs Amazon Corretto for the pinned packages (the Java majors come from the RPMs' own `java-<N>-devel` requirements) and keeps `censhare-Common` current.
- Topology from switches: single server (default), remote servers (`censhare_server_remote_server`; the master then enables the remoteserver service and the keystore), explicit routes (`censhare_server_remote_routes`), remote servers without their own database connection (`censhare_server_indirect_database`).
- Kafka off by default, web session timeout, cdb settings and feature index hints as named switches.
- Keeps credentials on disk readable by the service user only (config files with passwords, keystores, cscs and runtime directories), optionally limits the service user's SSH keys and adds a host audit trail (auditd rules, persistent journal).
- Never restarts or refreshes censhare: config changes take effect at the next start.

## Requirements

- ansible-core 2.19 or newer (matches role metadata).
- EL8/EL9 hosts with systemd, Python 3, `dnf`, and outbound access to censhare repositories (or mirrors).
- A privileged user to install RPMs, manage firewall/SELinux, and write to `/opt/corpus`.
- Mandatory: `censhare_server_repo_user` and `censhare_server_repo_pass` must be set; the role fails fast if they are empty.

## Key variables

Versions and repo access:
- `censhare_server_version` (default `2026.1.1`), `censhare_server_cgw_version` (`4.1.6-1`), `censhare_server_srs_version` (`5.0.3-1`) – pin these to your running stack to avoid implicit upgrades when the collection bumps its tested defaults. Versioned XML templates exist for 2023.1 … 2026.1; 2026.1 (Java 25) ships a launcher without the removed Java Security Manager properties and with `jdk.xml.elementAttributeLimit=10000`.
- `censhare_server_java_manage` (default `true`): installs `java-<N>-amazon-corretto-devel` for every Java major the pinned censhare-Server/CGW/SRS RPMs require (2026.1: 25 for the server, 21 for CGW 4.1.6/SRS 5.0.3) from the Corretto repository, `censhare_server_java_state` (`latest`) and points `java` to the server's major. A Java update is reported, censhare picks it up at its next start. `censhare_server_common_state` (`latest`) does the same for `censhare-Common`.
- `censhare_server_repo_user` / `censhare_server_repo_pass` (no defaults; required)
- `censhare_server_repo_host`, `censhare_server_repo_path`, `censhare_server_tools_repo_path` control repository URLs

Server/runtime:
- `censhare_server_css_id` (default `master`), `censhare_server_master_server_delegate` (host used for templating/sync)
- `censhare_server_heap_percent` (default `null`): heap as a share of the host RAM (`-XX:InitialRAMPercentage`/`MaxRAMPercentage`), replaces `-Xms/-Xmx` when set
- `censhare_server_jvm`/`_min`/`_max` (default `10g`) and `censhare_server_allowed_origins`
- `censhare_server_featureos_apikey`, `_ssokey`, `_bucketid` (default empty = off, 2026.1): access to Feature.OS in the launcher. The keys are secrets, keep them in the vault of the inventory.
- Password rules of `server.xml`: `censhare_server_password_expire_days` (365), `censhare_server_password_temporary_expire_days` (7), `censhare_server_password_empty_expire_days` (1; empty leaves the attribute out), `censhare_server_password_rules` (list of `{regex, text}`, default the five product rules, `[]` for none)
- Filesystem mounts via `censhare_server_filesystems` (see commented examples in `defaults/main.yml`); each entry may set `mode` for its mount point (default `0775`), e.g. `02775` to keep a setgid directory
- `censhare_server_systemd_after` (default `[]`): extra `After=`/`Wants=` units for `censhare.server` (drop-in `10-order.conf`), e.g. `[cloud-init.service, censhare-volumes.service]` on servers built from an image.

Service user sudo rules (`/etc/sudoers.d/censhare-services`, tag `css_sudoers`):
- censhare-Common ships `systemctl <verb> censhare.*`; the `*` also matches extra systemctl options (e.g. `-H` with an ssh ProxyCommand = root). The role replaces the file with exact command lines (`censhare_server_sudo_manage`, default `true`).
- `censhare_server_sudo_services_default`: every unit the censhare RPMs ship plus `loolwsd`; `censhare_server_sudo_services_extra` (default `[]`) for own units on the hosts; `censhare_server_sudo_verbs` (`start`, `stop`, `restart`, `status`), `censhare_server_sudo_user` (`corpus`).

Credentials on disk (tags `css_security`, `css_file_modes`; nothing is restarted, censhare does not notice a mode change because it detects config changes by modification time):
- `censhare_server_secure_files` (default `true`): the role writes `server`/`launcher` XML, the database, Keycloak, mail and remoteserver service configs with `censhare_server_config_file_mode` (`0640`, was `0644`) and on every run tightens the same files where they already exist in `cscs/app` and in each `work/runtime.<id>` (patterns in `censhare_server_secret_files`), the keystores (`censhare_server_keystore_files`, `censhare_server_keystore_file_mode` `0600`), owner and group `corpus`. `/opt/corpus/cscs` and the runtime directories get `censhare_server_config_dir_mode` (`0750`; for the usual symlink `cscs` -> `censhare/censhare-Custom/censhare-Server` the directory behind it). Only `corpus` reads these files: CGW and SRS (user `censer`) read `/opt/censer` and `/opt/webpack` and reach the server over HTTP. `false` writes `0644` as before and skips the sweep.
- `censhare_server_webpack_config_mode` (default `0640` with `censhare_server_secure_files`, else `0644`): mode of the CGW and SRS `application.yml` (`censhare_server_webpack_config_files`, owner and group `censer`; the gateway's holds its Keycloak client secret). The secure-files step tightens existing files before the templates run, so a mode change alone restarts nothing.
- `censhare_server_secure_runtime_copies` (default `true`): include the runtime copies. censhare rewrites a runtime copy in place and restores unchanged copies at a start, so neither a restart nor a UMask changes the mode of a runtime copy that exists.
- `censhare_server_systemd_umask` (default empty = off): `UMask=` drop-in `20-umask.conf` for `censhare_server_systemd_umask_units` (`[censhare.server]`), e.g. `"0027"`, for files the server creates from then on. Takes effect at the next start of the unit, which stays a manual step. Leave it empty while another account reads files the server writes (shares, hot folders).

SSH access of the service user (tags `css_security`, `css_corpus_ssh`):
- `censhare_server_corpus_authorized_keys_manage` (default `false`): `true` makes `~corpus/.ssh/authorized_keys` exactly `censhare_server_corpus_authorized_keys` (list of public key lines, must not be empty) plus, in a cluster, the master's inter-host key used for the cscs and cdb copies. Any other key is removed.
- `censhare_server_remote_remove_master_key` (default `true`): on a remote server, deletes `~corpus/.ssh/id_rsa` and `id_rsa.pub` when that key is the master's key (a copy from the master's image). No remote server uses it: the copies run on the master and push. A different key on a remote server stays.

Audit trail on the host (tags `css_security`, `css_audit`; off by default because they are host-wide):
- `censhare_server_audit_rules` (default `false`): `/etc/audit/rules.d/50-censhare.rules`, loaded at once with `augenrules --load`: `execve` by `censhare_server_audit_exec_users` (`[root, corpus]`, keys `exec_<user>`), writes below `cscs` (`censhare_config`), `/etc/ssh` (`ssh_config`), the existing directories of `censhare_server_audit_ssh_dirs` (`ssh_keys`), the sudo rules (`sudoers`), reads of the cscs keystore (`censhare_keystore`). Search with `ausearch -i -k <key>`. `false` removes the file again. auditd keeps 8 x 5 MB by default; a busy local Service-Client runs many processes as `corpus`.
- `censhare_server_journald_persistent` (default `false`): journald drop-in `Storage=persistent` with `SystemMaxUse=censhare_server_journald_system_max_use` (`1G`), creates `/var/log/journal` and flushes the journal there (no journald restart; the size limit applies from journald's next start).

Topology (three cases):
- Single server: nothing to set; the remoteserver service stays off.
- Several servers at one location: `censhare_server_remote_server: true` on each remote server. It gets one route to the master (distance 10). The master (css_id `master`) notices remote servers in `censhare_server_cluster_group` (default `censhare_servers`) and enables the remoteserver service without entries, plus one keystore for all servers (`cscs/app/config/keystore`, started from the product keystore so it keeps the RMI SSL key, plus `system@remote-server`).
- Explicit routing: `censhare_server_remote_routes` per remote server (2026.1), a list of `{name, distance, host?}` with `name` = target css_id, one `<remote-server>` entry each; host names from `host`, then `censhare_server_remote_route_hosts[name]`, then `censhare_server_master_server` for `master`.
- `censhare_server_indirect_database` (default `false`): a remote server without its own database connection; `censhare_server_indirect_database_services` (`database`, `dataobject`, `xmlquery`) are written with `enabled="false"` in its `config.<css_id>.xml`. A second database hub keeps `false`.
- `censhare_server_rmi_hostname` (default empty = product default, off): `java.rmi.server.hostname`. Set it with remote servers when the host name resolves to 127.0.0.1 locally (cloud-init `manage_etc_hosts`); clients must resolve it too.
- `censhare_server_system_user_digest`: digest of the built-in `system` user in `server.xml`. The product default was published in a censhare security incident (2026-12); set your own (`AdminClient.sh` `digest <password>`), the same on all servers. `censhare_server_remote_password`: fallback password of the remote connection (it authenticates with the keystore).

Services (switches; the product default `config.xml` is copied once into cscs, then only the attribute is managed; active at the next start):
- `censhare_server_kafka_enabled` (default `false`): `kafkamanager` and `masterdatasync` (2025.2+) off for installations without a Kafka broker. Switch services off with a restart, not a refresh (a refresh that removes kafkamanager leaves stale references in ServerStateService, 2026.1).
- `censhare_server_web_session_inactivity_minutes` (default empty = product 1440): web client session timeout (`api` service).
- cdb (`assetstore`): `censhare_server_cdb_node_cache_mb`, `_data_cache_mb` (every server, `config.xml`), `censhare_server_cdb_master_node_cache_mb`, `_master_data_cache_mb` (master, `config.master.xml`), `censhare_server_cdb_deflater_level`, `_checkpoint_interval_ms`, `_cleaner_max_files`; empty keeps the product value. `censhare_server_cdb_rebuild_profile: true` puts `censhare_server_cdb_rebuild_settings` into the master's file while a full cdb rebuild runs (set back and restart afterwards; no refresh during a rebuild). It needs `_checkpoint_interval_ms` (product: 600000) and `_cleaner_max_files` (product: 40) set, otherwise the rebuild values would stay.
- `censhare_server_feature_index_sort_limits` (Oracle, master): `{feature key: index-sort-limit}` in `feature.xml_config`; the role reloads the cached tables after a change (not during a rebuild), so the hints are live at once.

Database:
- `censhare_server_db_type` (`postgres` default, or `oracle`); `censhare_server_db_host`/`_port`/`_name`/`_user`/`_pass`; the JDBC URL (`censhare_server_db_url`) derives from these (Oracle: `jdbc:oracle:thin:@//host:1521/service`, `_name` is the service name)
- `censhare_server_db_remote_max_resultset_size` (default `10000`, 2026.1): rows per query when a remote server syncs; raise it for millions of assets (the start-up sync otherwise exceeds the 60-minute session timeout)
- PostgreSQL: master node installs `python3-psycopg2`, runs `CheckJDBC.sh` and creates the schema when the `party` table is missing
- Oracle: master node runs `CheckJDBC.sh` and fails when the connection does not work; the schema user must exist beforehand (`css/database/create-user.sql`, on RDS without DATAFILE paths). Tables are created by the server's database update on first start.

Keycloak / Web frontends:
- `censhare_server_keycloak_domain`, `censhare_server_keycloak_uri`, realm/user/client secrets, `censhare_server_host_port`
- `censhare_server_srs_host_port` (default `localhost:8081`) and `censhare_server_cgw_host_port` (default `localhost:8082`): internal host:port of the Static Resource Server and of the Cloud Gateway itself (style guide route). The CGW template carries the full route list (it replaces the CGW defaults), aligned with CGW 4.1.6: CI Hub (`/cihub/**`), uploads with sub paths, cookie filters on the SRS routes, plus one route set per entry of `censhare_server_cgw_brandings`.
- Webpack deploy toggled via `censhare_server_srs_deploy_webpack_artifact` (default `true`); artifact URL uses repo credentials

Oracle client (`censhare_server_db_type: oracle` only):
- `censhare_server_oracle_client_enabled` (default: true when the db type is `oracle`) installs `oracle-instantclient-basic` + `-sqlplus` from `yum.oracle.com` and writes `/etc/profile.d/oracle-instantclient.sh`
- `censhare_server_oracle_client_major` (`23`), `censhare_server_oracle_client_repo_baseurl` / `_repo_gpgkey` (derived from the EL major version; the Oracle release RPM cannot be used on AlmaLinux/Rocky because its baseurl needs the Oracle-Linux-only `$ociregion` variable)
- `censhare_server_oracle_client_tools` (default `false`) adds `oracle-instantclient-tools` with `expdp`/`impdp`/`sqlldr` for migration hosts
- `censhare_server_oracle_client_nls_lang` (`AMERICAN_AMERICA.AL32UTF8`), `_date_format`, `_linesize`, `_pagesize` shape the environment and the `login.sql` in `censhare_server_oracle_client_sqlpath`
- `censhare_server_oracle_client_helper` (`/usr/local/bin/censhare-sqlplus`, linked into `~corpus/localbin`), `censhare_server_oracle_client_verify_connection`

`ORACLE_HOME` and `LD_LIBRARY_PATH` are deliberately not set: the RPM registers its library directory in `/etc/ld.so.conf.d`, and Instant Client runs without an `ORACLE_HOME`.

### censhare-sqlplus

```bash
censhare-sqlplus                              # interactive session
censhare-sqlplus "SELECT count(*) FROM asset;"  # one statement, then exit
censhare-sqlplus -S report.sql                # run a script silently
echo 'SELECT user FROM dual;' | censhare-sqlplus -S
censhare-sqlplus -n                           # show config, user and connect string
```

It reads `connection-url`, `user-name` and `user-password` of the `<connection>` element from
`services/database/config.<CSS_ID>.xml` and feeds the `CONNECT` to SQL*Plus through a named pipe:
the password never appears in the process list, in the shell history or in a file. Both JDBC URL
forms are supported (`@//host:port/service` and the older `@host:port:SID`).

Mail and TLS automation:
- `censhare_server_mail_*` flags/credentials control optional mail service XML
- `censhare_server_certbot_enabled` plus ACME directory/FQDN settings for certbot integration

See `roles/censhare_server/defaults/main.yml` for the full list.

## Example playbook

```yaml
- name: Install censhare Server
  hosts: censhare_servers
  become: true
  vars:
    censhare_server_repo_user: "{{ lookup('env', 'CENSHARE_REPO_USER') }}"
    censhare_server_repo_pass: "{{ lookup('env', 'CENSHARE_REPO_PASS') }}"
    censhare_server_db_host: "db.internal"
    censhare_server_db_user: "corpus"
    censhare_server_db_pass: "supersecret"
    censhare_server_keycloak_domain: "auth.example.com"
    censhare_server_allowed_origins: "censhare.example.com:9000"
    censhare_server_filesystems:
      - name: assets
        usage: assets
        mount: nfs
        src: "10.0.0.10:/srv/assets"
        dest: "/asset"
    censhare_server_remote_server: false
  roles:
    - ahu_services.censhare.censhare_server
```

## Tags

- `css_install` – repo wiring and package installation steps. Use for a fresh install or when updating RPMs.
- `css_server_config` – renders launcher/server XML and related server-level config.
- `css_database_config` – database XML templating and DB checks.
- `css_services_config` – service XML generation (filesystem, Keycloak, mail, service switches) and supporting filesystem layout.
- `css_feature_hints` – feature index hints only (database, master).
- `css_sudoers` – sudo rules of the service user only.
- `css_security` – credentials on disk, SSH access of the service user and the audit trail (`css_file_modes`, `css_corpus_ssh`, `css_audit` for one of them).
- `css_webpack_config` – CGW/SRS templating and webpack artifact deployment.
- `css_update` – idempotent steps that should run on update cycles (RPM updates and config template refresh). Assumes an initial install already created required directories and prerequisites.
- `keycloak_setup` (other role) – applies Keycloak realm/user/client configuration.

## License

MIT

## Author Information

This role was created in 2024 by Andreas Hubert. For more information, contact andreas.hubert@ahu.services
