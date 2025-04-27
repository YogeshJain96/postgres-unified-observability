## Baremetal otel setup

`otelcol-contrib --config=config/otel/baremetal-otel-config.yaml`

`tail -f /Users/yogesh.jain/Library/Application\ Support/Postgres/var-16/postgresql.log`

```sh
pgbench "postgres://demo:xyzZ_123456789@localhost:5432/postgres" -i -s 10
pgbench "postgres://demo:xyzZ_123456789@localhost:5432/postgres" -j 2 -c 10 -T 100
pgbench "postgres://demo:xyzZ_123456789@localhost:5432/postgres" -i -I d
```