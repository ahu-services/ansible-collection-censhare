# Changelog

## 1.2.1 - Unreleased

Backport from 1.11.0 for managed hosts with Python 3.6 (Enterprise Linux 8).

### Fixed

- censhare_proxy: check mode never orders a certificate. An existing certificate is also found in the `<domain>_ecc/` directory of acme.sh.
- censhare_server: `CheckJDBC.sh` does not run in check mode. A check run therefore no longer tests the database connection.
- All roles: `--diff` no longer prints passwords. The tasks that write configuration files with passwords or client secrets set `diff: false`, those for the repositories `no_log`; they still report whether something changed.

## 1.0.0 - 2025-10-31

- Initial public release of the `ahu_services.censhare` collection with roles for censhare_proxy, censhare_server, censhare_keycloak, and censhare_sclient.
