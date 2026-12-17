# Capacity runbook

How much traffic one deployment serves before latency goes, and how to
measure it again. The tool is `tests/load/stress.js` (k6), run against a real
deployment through its edge; the knobs it informs are `WEB_CONCURRENCY`
(`deploy/common.env`) and the backend's `mem_limit` (`docker-compose.prod.yml`).

## Measured

Staging: Hetzner, 2 vCPU / 3.8 GB, the whole prod stack on one box, through
Cloudflare. The mix is `stress.js`'s: 80% paginated reads, 20% uploads; one
iteration is about 3 requests. Served req/s is the step's request count over
its 60 s.

**1 worker, 2026-12-17:**

| Offered (iterations/s) | Served (req/s) | p95 | Errors |
|---|---|---|---|
| 5 | 15 | 168 ms | 0 |
| 10 | 30 | 358 ms | 0 |
| 15 | 45 | 809 ms | 0 |
| 20 | 50 | 3.6 s | 0 |
| 25 to 40 | 48 to 50 | 5.2 to 7.6 s | 0 |

The ceiling is about 50 req/s: one process saturates one core. Past it
nothing fails, requests queue, so the signal is latency, not errors. The
300 ms p95 budget holds to about 25 req/s. Memory: 270 MiB warm.

**2 workers, 2026-12-17** (`WEB_CONCURRENCY=2`, a801a9f):

| Offered (iterations/s) | Served (req/s) | p95 | Errors |
|---|---|---|---|
| 5 | 15 | 209 ms | 0 |
| 10 | 30 | 432 ms | 0 |
| 15 | 44 | 529 ms | 0 |
| 20 | 59 | 1.0 s | 0 |
| 25 | 72 | 2.1 s | 0 |
| 30 | 70 | 4.2 s | 0 |
| 40 | 78 | 4.2 s | 3.6%, refused by Cloudflare |
| 50 | 76 | 7.2 s | 0.3%, refused by Cloudflare |

The ceiling is about 75 req/s, 1.5 times one worker's: Postgres, ClamAV
(every upload is scanned), MinIO and Caddy share the same 2 vCPU. Below
30 req/s the two settings are the same within the run-to-run noise of a path
through Cloudflare; the second worker buys headroom, not speed. The errors
are TCP refusals at Cloudflare's edge, which reads hundreds of new
connections from one IP as a flood; the app answered every request it got.
Memory after the run: 508 MiB of the 1 GiB `mem_limit`.

## Trigger

- p95 on the API overview dashboard stays above 300 ms at normal traffic, or
  `http_requests_inprogress` keeps climbing.
- Before changing `WEB_CONCURRENCY`, `mem_limit`, the DB pool, or the box size.
- Before a launch expected to bring more traffic than the table above.

Not this runbook: one slow endpoint (`slow-queries.md`), a dependency that is
down (`degraded-mode.md`).

## Pre-checks

- A staging deployment of the version to measure. Never production: the run
  uploads files and signs in as seeded users.
- `.scratch/pentest/load-password.txt` holds the load users' password (also in
  Bitwarden). To make a new one in PowerShell:

  ```powershell
  $b = New-Object byte[] 24; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); Set-Content -NoNewline -Encoding ascii .scratch\pentest\load-password.txt ([Convert]::ToBase64String($b).TrimEnd('=').Replace('+','-').Replace('/','_'))
  ```

- A Cloudflare WAF skip rule for the tester's IP, for the run only.
- Docker running on the machine that runs k6.

## Steps

### 1. Seed the load users

```powershell
Get-Content .scratch\pentest\load-password.txt | ssh forge@<staging ip> 'docker exec -i "$(docker ps -qf label=com.docker.compose.service=backend)" python -m app.core.seed_load --password-stdin'
```

**Expected:** `Load-test org ready: load-test-org (50 login accounts ...)`.
A re-run rotates the password to the one piped in.

### 2. Probe for 10 seconds

From the repo root, in Git Bash:

```bash
export LOAD_USER_PASSWORD="$(cat .scratch/pentest/load-password.txt)"
MSYS_NO_PATHCONV=1 docker run --rm -e LOAD_USER_PASSWORD -e BASE_URL=https://<app host> \
  -e RATES=5 -e STEP_SECONDS=10 -e SESSIONS=1 \
  -v "$(pwd -W)/tests/load:/scripts:ro" grafana/k6:latest run --quiet /scripts/stress.js
```

**Expected:** every check ✓ and `http_req_failed 0.00%`. A 403 means the
WAF rule is missing; a failed sign-in means step 1's password differs.

### 3. Run the steps

```bash
MSYS_NO_PATHCONV=1 docker run --rm -e LOAD_USER_PASSWORD -e BASE_URL=https://<app host> \
  -e RATES=5,10,15,20,25,30,40 -e STEP_SECONDS=60 -e SESSIONS=4 \
  -v "$(pwd -W)/tests/load:/scripts:ro" -v "$(pwd -W)/tests/load/results:/results" \
  grafana/k6:latest run --quiet --summary-export /results/stress.json /scripts/stress.js \
  > tests/load/results/stress.txt 2>&1
```

About 9 minutes. RATES x STEP_SECONDS must stay inside the access token's
15 minutes. Raise RATES if the last step still holds its latency.

**Expected:** one `{ step:N }` line per rate under `http_req_duration`,
`http_req_failed` and `http_reqs`. Served req/s = the step's count / 60.

### 4. Read memory while it is warm

```powershell
ssh forge@<staging ip> 'docker stats --no-stream --format {{.Name}}={{.MemUsage}} $(docker ps -qf label=com.docker.compose.service=backend)'
```

**Expected:** `forge-backend-1=<used> / <limit>`. No spaces in `--format`:
PowerShell 5.1 strips the quotes around them and docker reads half the
format as a container name.

### 5. Size

- `WEB_CONCURRENCY`: one per vCPU. The box runs Postgres, Redis, ClamAV and
  the workers too, so more processes than cores queue for CPU instead.
- `mem_limit`: warm memory per worker x `WEB_CONCURRENCY`, plus about 30%.
- DB connections: each process opens up to `DB_POOL_SIZE + DB_MAX_OVERFLOW`
  (20) to pgbouncer, whose `MAX_CLIENT_CONN` is 1000. Postgres sees at most
  pgbouncer's 80 whatever the process count.

Record the run in **Measured** above.

## Verification

- `/metrics` from inside the network shows `forge_db_pool_size` equal to
  `WEB_CONCURRENCY x DB_POOL_SIZE`: the pool gauges add every worker up
  (`app/core/metrics.py`).
- The rerun of step 3 serves more req/s at the same p95 than the table's
  previous row for the old setting.

## Rollback

Set `WEB_CONCURRENCY=1` in `deploy/common.env` and deploy. Nothing else
depends on the process count; `mem_limit` can stay.

## Escalation

- Served req/s does not rise with workers: the bottleneck is elsewhere.
  `docker stats` for Postgres or ClamAV at 100% CPU, `slow-queries.md`.
- `connection refused` in k6's log: Cloudflare's edge, not the box (check
  the address against cloudflare.com/ips). One machine cannot push much past
  75 req/s through it; spread the load over several, or measure the origin
  from inside the network.
- Errors instead of latency: a limit, not capacity. 429 is the rate limiter
  (staging raises `API_RATE_LIMIT`, see `deploy/staging.env`), 403 is
  Cloudflare, 502/504 is Caddy giving up on a queued request.
- One box is the ceiling of this design; past it the next step is a bigger
  box, then more replicas behind a load balancer (`docs/adr/0002-pgbouncer.md`
  for the connection side).
