# RoadAtlas chart

This chart deploys RoadAtlas, an isolated PostgreSQL 18 database, ingress, and
read-only locally generated place data on a single-node MicroK8s host.

The place index is not stored in the chart or application image. Upload an
immutable release to `/srv/roadatlas-data/releases/<release>` with the
RoadAtlas repository's `npm run deploy:place-index` command, then select it
through `placeIndex.release`.

Create `roadatlas-runtime` before installing the chart. It must contain
`DATABASE_URL`, `POSTGRES_PASSWORD`, `BETTER_AUTH_SECRET`, `CHIBIGEO_SECRET`,
and the `SMTP_*` variables. Create `roadatlas-registry` as a Docker registry
Secret when the application image is private. Do not commit credentials.

PostgreSQL 18 stores its versioned `PGDATA` below `/var/lib/postgresql`; the
PVC deliberately mounts at that parent path. The PVC has Helm's `keep`
resource policy. No scheduled database backup is included, so take a current
`pg_dump` before deploying schema-changing application releases.

Deploys roll without downtime: the new pod migrates and starts while the old
one keeps serving, and takes over once its readiness check passes
(`RollingUpdate`, `maxSurge: 1`, `maxUnavailable: 0`). The old pod briefly runs
against the migrated schema, so migrations must stay additive: add tables and
columns first and remove or tighten them in a later release. For a release that
cannot run next to the previous one, set `strategy: {type: Recreate}`. The node
needs room for a second application pod during the switch (768Mi requested).
After the stop signal the old pod keeps serving for `app.preStopSleepSeconds`
(10) until the ingress has stopped routing to it, so the switch has no 502.
The application reports ready only once its caches are warm, so the new pod
takes traffic without a cold start.

Validate with:

```sh
helm lint --strict charts/roadatlas -f charts/roadatlas/ci/microk8s-values.yaml
python3 scripts/check-roadatlas-chart.py
```

