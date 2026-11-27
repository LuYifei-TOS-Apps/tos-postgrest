# PostgREST for TOS 7

This package runs upstream PostgREST 16.6 with a dedicated PostgreSQL 18.7 database from the CloudNativePG project. It supports x86_64 and aarch64. The REST API listens on `http://<NAS-IP>:19214`. The database has no published NAS port.

To create an API resource, open a terminal in the `database` service as PostgreSQL's `postgres` user, enter `psql -d postgres`, and create a table in the `api` schema. For example:

```sql
CREATE TABLE api.notes (id integer PRIMARY KEY, text_body text NOT NULL);
NOTIFY pgrst, 'reload schema';
```

The database grants the `api_user` role read and write access to tables the `postgres` user creates in that schema. Review permissions before publishing additional tables or changing the schema. A NAS administrator can read the generated `jwt-secret` from `/var/lib/tos-postgrest/api-config/postgrest.conf` in the `database` service. Use a local JWT library to sign an HS256 token with `role` set to `api_user` and a short expiration. Send it as a Bearer token when using `/notes`.

Keep the signing secret with the administrator or token issuer. Give clients time-limited tokens, and use HTTPS for client connections outside a trusted private network.

The TOS app-data directory contains `database/` for PostgreSQL data, `config/` for database credentials, and `api-config/` for the API connection and signing configuration. On the first start after updating an existing installation, the package imports `config/postgrest.conf` if `api-config/postgrest.conf` is absent. Back up these directories with restricted access and use PostgreSQL tools to take consistent database backups. Remove any retained copies when you intend to delete the local instance and its data.

[Privacy policy](PRIVACY.md) · [PostgREST upstream and MIT license](https://github.com/PostgREST/postgrest/tree/v16.6) · [CloudNativePG PostgreSQL container](https://github.com/cloudnative-pg/postgres-containers)
