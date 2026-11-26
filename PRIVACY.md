# PostgREST for TOS privacy policy

PostgREST processes authentication tokens and the API requests and records you send. The packaged PostgreSQL service stores the tables, records, roles, and permissions used by the API. First-run database and token-signing credentials live in a restricted configuration directory. Docker service logs may contain connection metadata and errors, and their retention is controlled by the NAS administrator.

The package has no configured telemetry, remote database, or external token issuer. Docker Engine retrieves the PostgREST and PostgreSQL images from GitHub Container Registry, which sees standard registry and network metadata. The package maintainer does not receive records, tokens, or logs. External clients and services you connect may receive the data their tokens authorize them to access.

The database has no published host port. Both long-running services use unprivileged accounts. Bearer tokens are required for REST access. Use short-lived keys, restrict schema grants, and protect the signing secret, app data and backups. Use encrypted transport when clients connect outside a trusted network.

The NAS administrator sets retention of database records, backups and service logs. Access, update, export or delete stored information with authorized PostgREST or PostgreSQL clients. Remove retained copies when deleting the full local instance. Contact the NAS administrator for data requests. Report any packaging issue without sharing credentials or records.
