# msBlitzAudit — sample output

These are real reports generated from a throwaway SQL Server 2022 instance (a two-replica Always On lab plus three small databases), collected with the public collector and replayed offline by the report engine. Nothing here comes from a client system.

## What you are looking at

### Reports

- `reports/ms_report.html` — **health, stability and security report**. Answers: what does this instance look like, which controls are confirmed, and what should be fixed first? Covers the audited instance, the summary and per-axis scores, findings per axis, motivated non-applicable controls, every database, wait statistics, memory clerks, backups, suspect pages, SQL Agent jobs, the Always On availability group, and the plans/distribution section — top plans with a **normalized query text** (literals replaced by `?`), plus the Query Store / plan-cache top queries in collapsible, copyable blocks.
- `reports/ms_report.json` — the same run as stable JSON (schema `1.1`) for tooling and diffing.

Both cover the same bundle. The fixture is SQL Server 2022 `16.0.4335.5` Developer Edition (64-bit), CU28, on Linux, with an availability group `ag1` between `msag1` (primary) and `msag2` (secondary) in `CLUSTER_TYPE = NONE`, plus the databases `agdb`, `blitz_bad_db` and `blitz_pct_growth`. The seed deliberately plants known anti-patterns; on this bundle the engine reports **29 conclusive controls, 0 not conclusive, 2 static non-applicable**, and **2 conditional non-applicable** controls for the availability group (`AG-03` and `AG-05` are inapplicable by construction when every AG uses `CLUSTER_TYPE = NONE`). The report interface is in French; control identifiers and measured values are language-neutral.

### Bundle

The bundle is the raw material the reports are built from.

- `bundle/manifest.json` — run inventory: tool version, SQL Server version, collection time, databases covered, and the size of every collected file.
- `bundle/SHA256SUMS` — checksums of the collected files; the engine refuses a stale bundle.
- `bundle/_meta.json` — instance summary: version, edition, product level, server name, HADR flag.
- `bundle/_databases.txt` and `bundle/_access_check.txt` — collection scratch: the database list and the access-check result.
- `bundle/instance/` — engine configuration, wait statistics, memory clerks, logins and roles (type and state only), linked servers, tempdb files, current blocking, trace flags, audits, CLR assemblies.
- `bundle/hadr/` — availability group topology, replica states and mirroring status.
- `bundle/backup/` and `bundle/agent/` — backup sets, suspect pages, and SQL Agent jobs.
- `bundle/catalog_db_<name>.json` — structure of each database: options, tables, indexes, statistics and permissions.
- `bundle/stat_db_<name>.json` — runtime statistics for each database: index usage, missing indexes, fragmentation, VLF counts, Query Store or plan-cache top queries.
- `bundle/instance/_raw_instance.txt` — the raw instance extract consumed while building the JSON families.

## How to open

Clone the repository and open the HTML file in a browser:

```bash
git clone https://github.com/emerichunter/msblitzaudit-examples.git
cd msblitzaudit-examples
xdg-open reports/ms_report.html   # or just double-click it
```

The report is a single file: no server, no build step, no account, and no network. Every stylesheet and script is inline, fonts fall back to the ones your system already has, so a report opens identically on an air-gapped machine.

## What the bundle is

The bundle is the JSON the client sends back: about 284 KB for this three-database instance. It contains catalog metadata and statistics only — no row data, no query literals (query text is replaced on the server by a SHA-256 fingerprint), no password hashes, no connection strings. Logins are described by type and state, never by their secret. It is safe to review before sending.

## Reproduce it

The demo instance is disposable and the seed is idempotent. The collector is public; the report engine is not.

```bash
# 1. Start a throwaway SQL Server 2022
docker run --name msba-demo -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD='YourStrong!Passw0rd' \
  -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest

# 2. Plant the demo issues
docker cp demo/seed-ALL.sql msba-demo:/tmp/seed-ALL.sql
docker exec -i msba-demo /opt/mssql-tools18/bin/sqlcmd \
  -S localhost -C -U sa -P 'YourStrong!Passw0rd' -i /tmp/seed-ALL.sql

# 3. Run the collector from the public collect repository, then replay the bundle with the engine
#    (the engine is not public; see the collect repository's README for its invocation)
./ms_collect.sh --host localhost --port 1433 --user sa
python3 ms_report.py --bundle ./bundle
```

The reports in this repository were generated with this flow against SQL Server 2022 `16.0.4335.5`. A single container reproduces every non-Always On finding. The sample bundle additionally uses a two-node availability group built with `CLUSTER_TYPE = NONE`; `demo/README.md` describes that topology and its limits.

## Supported versions

The fixture is SQL Server 2022 `16.0.4335.5`. What is validated live, and what remains:

| Scope | 2017 (14.x) | 2019 (15.x) | 2022 (16.x) |
|---|---|---|---|
| General collection (instance, per-database, backups, Agent, Always On) | Validated live | Validated live | Validated live |
| Plans & distribution (`plan_summary_top30`, `stat_histograms`, `query_text_normalized`, `--with-plan-xml`) | To replay | To replay | Validated live |

- Minimum supported version is **SQL Server 2017**; 2016 is not supported (`STRING_AGG` absent).
- The plans/histograms/query-text family is validated live on **2022 only**; the SQL runs on
  2017+ (session temp table + recursive CTE, no 2019/2022-only syntax) but the 2017 and 2019
  containers have not been replayed yet — that is the complement to replay (heavy images, tight
  disk on the dev host).
- Azure SQL Database / Managed Instance is in scope, not yet live-validated.

## What the report does not do

- It is not a compliance certification.
- It is not a penetration test.
- It is not data profiling: it does not read or judge the content of your rows.
- It does not connect to the audited instance, run a failover, or restore a backup.

## License

MIT — see [LICENSE](LICENSE).
