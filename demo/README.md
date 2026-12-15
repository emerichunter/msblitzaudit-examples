# Demo fixture

`seed-ALL.sql` is a demo fixture. It plants one weakness per control family so that every
finding in the sample report has a cause you can read. It is idempotent and expects to run as
`sa`. It is destructive-ish: run it only on a throwaway instance, never on anything you care
about.

## The bench

- **Engine**: `mcr.microsoft.com/mssql/server:2022-latest`, SQL Server 2022
  `16.0.4335.5`, Developer Edition (64-bit), CU28, running in a Linux container.
- **Topology**: two containers, `msag1` and `msag2`, on a user-defined Docker network. HADR is
  enabled and each node exposes a certificate-based `Hadr_endpoint` on TCP 5022.
- **Availability group**: `ag1`, `CLUSTER_TYPE = NONE` (no Windows Server Failover Cluster),
  `SYNCHRONOUS_COMMIT`, `FAILOVER_MODE = MANUAL`, `SEEDING_MODE = AUTOMATIC`, no listener.
  The database `agdb` is `ONLINE / SYNCHRONIZED / HEALTHY` on both replicas.
- **Local databases**: `blitz_bad_db` and `blitz_pct_growth`, created by the seed.
- **Seed**: `demo/seed-ALL.sql`, applied as `sa` after the AG bootstrap.
- **Collector**: `ms_collect.sh` from the public `msblitzaudit-collect` repository, one run
  against the primary. The bundle is then replayed by the private engine.

The sample bundle reports `29` conclusive controls, `0` not conclusive, `2` static `NA`, and the
two conditional `NA` (`AG-03`, `AG-05`) that `CLUSTER_TYPE = NONE` makes inapplicable.

## What the seed plants

Twenty probes: `SEC-01` to `SEC-05`, `PERF-01` to `PERF-11`, `STAB-01` to `STAB-03` and
`AGENT-01`.

- security: enabled `sa`, `xp_cmdshell`, cross-database ownership chaining, `TRUSTWORTHY ON`,
  a mapped linked server, a SQL login without `CHECK_POLICY`, and no SQL Server audit;
- performance: `MAXDOP = 0`, cost threshold `5`, ad hoc plan cache, `AUTO_SHRINK`, `AUTO_CLOSE`,
  a heap without a primary key, a clustered GUID, a write-only index, a scalar UDF, a redundant
  index, and percentage autogrowth;
- stability: `SIMPLE` without backup, `PAGE_VERIFY NONE`, and databases without a recent full
  backup;
- Agent: a job whose last run failed.

One planted probe, `SEC-02` (`xp_cmdshell`), is refused by SQL Server on Linux (Msg 15392) and
reports `NA` with its measured reason.

## Limits of this bench

- **Linux only.** The instance runs in Linux containers; Windows-specific behaviour, Windows
  authentication and Windows failover clustering are not exercised.
- **No WSFC.** The availability group uses `CLUSTER_TYPE = NONE`. It therefore has no automatic
  failover and no listener, which is exactly why `AG-03` and `AG-05` are conditional `NA`.
- **Two static platform `NA`.** `xp_cmdshell` is refused on Linux (`SEC-02`), and the default
  container `tempdb` has two data files, so the single-file `tempdb` control (`PERF-12`) is not
  applicable.
- **Lab scale.** Wait, memory and integrity evidence comes from a short-lived lab instance with
  background noise, not from a benchmark. A zero-row family is a measurement, not an absence.
- **No backup, failover or corruption test is executed.** The report describes the collected
  state; it does not restore, fail over or corrupt a database.
