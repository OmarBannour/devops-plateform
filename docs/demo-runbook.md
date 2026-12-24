# Demo runbook (about 15 minutes)

All commands are PowerShell, run from the repository root. Every command here was run
on this machine before it was written down.

**One rule:** the local app stack and the Jenkins pipeline use the same fixed subnets and
ports (3080, 8001, 4444). They cannot run at the same time. Part A runs first, then you
stop it (step A8) before starting a pipeline in Part B.

## Before the day

1. Docker Desktop running, with at least 8 GB of RAM given to it.
2. Pre-pull the images so nothing downloads on stage:
   `docker compose --profile observability --profile test --profile ci pull` and
   `docker compose --profile ci build`.
3. Start Jenkins: `docker compose --profile ci up -d jenkins`, then check
   http://localhost:8081 (admin / admin).
4. Run one full pipeline on a feature branch so a finished green build is waiting to show
   (Jenkins, `jobs-platform`, `feature/ci-demo`, Build with Parameters).
5. Confirm the local registry is up: `docker ps --filter name=registry`
   (if not: `docker run -d --restart=always -p 5000:5000 --name registry registry:2`).

## 30 minutes before

```powershell
docker compose --profile observability up -d --build --wait
docker compose ps
```
Expected: api, frontend, postgres, redis, 2 workers, prometheus, grafana, loki, promtail
all healthy. Open these tabs in advance:

| Tab | URL |
|---|---|
| App | http://localhost:3080 |
| API docs | http://localhost:8001/docs |
| Grafana (admin / admin) | http://localhost:3000 |
| Prometheus | http://localhost:9090/targets |
| Jenkins (admin / admin) | http://localhost:8081 |
| Selenium viewer (Firefox) | http://localhost:7901 (only while the test stack is up) |

## Part A: the application and the tests

| # | Step | Say | Fallback |
|---|---|---|---|
| A1 | Submit one job of each type in the UI | The API answers instantly with *queued*, a worker finishes it | `docs/screenshots/1-app-jobs.png` |
| A2 | `Invoke-RestMethod http://localhost:8001/health/ready` | Readiness checks the database and Redis | none needed |
| A3 | `docker compose stop worker`, submit a job, show it *queued*, then `docker compose start worker` | The queue decouples accepting from processing | skip |
| A4 | `docker compose logs --tail 20 api worker` | JSON logs, the same job_id in both services | skip |
| A5 | Unit tests: `cd services\api; pytest -m unit --cov=app; cd ..\..` | 29 tests, 97% coverage, gate is 80% | show the Jenkins result |
| A6 | Integration: `$C = "docker compose -f docker-compose.yml -f docker-compose.test.yml --profile test"` then `Invoke-Expression "$C run --rm integration"` | A real worker processes real jobs, 6 pass | Jenkins result |
| A7 | Selenium, visible: `Invoke-Expression "$C up -d --wait --force-recreate firefox selenium-hub"`, open the viewer, then `$env:BROWSER="firefox"; $env:HEADLESS="false"; $env:SLOW_MO="2"; Invoke-Expression "$C run --rm e2e pytest -k submit_reverse"` | A real browser fills the form and waits for *completed* | `reports\e2e\report.html` |
| A8 | Show Grafana and the Loki logs for the same jobs, then stop the stack: `Remove-Item Env:BROWSER,Env:HEADLESS,Env:SLOW_MO; docker compose --profile observability --profile test down` | Metrics say something is wrong, logs say why | `docs/screenshots/4-grafana-dashboard.png` |

Chrome cannot run with a visible window on this machine (it crashes inside the container),
so the visible run uses Firefox. Headless Chrome is the default and is what Jenkins uses.

## Part B: the pipeline (Jenkins)

1. Open `jobs-platform`, then `feature/ci-demo`, then the last green build, and walk
   through the stage view: static analysis, unit tests, build, Trivy, temporary environment.
2. Show the reports in the sidebar: test results, E2E report, ZAP report.
3. Start a fresh run while you talk: *Build with Parameters*. It takes about 5 minutes.
   Do not start the local stack while it runs.
4. Tell the "what running it taught us" story (slide 9): the false green Terraform check,
   the Trivy config key, and the real CVEs the gate found.

Do not run the `main` branch pipeline in the demo: it ends in the GitOps deploy stages, which
need the Kubernetes platform below.

## Part C: continuous delivery (architecture)

The staging and production deployment (ArgoCD, canary, blue-green) needs the Kubernetes
platform installed with `make bootstrap`. Until that is done, present this part from the
slides and show the manifests: `k8s/overlays/`, `k8s/components/rollouts/`, and the
`argocd/` application. The rendered manifests pass all 18 policy checks per environment.

## Reset between rehearsals

```powershell
docker compose --profile observability --profile test down -v
```
This removes the app stack and its volumes. It leaves Jenkins running.
To also reset Jenkins: `docker compose --profile ci down -v` (it forgets its build history).

## If something goes wrong

| Symptom | Fix |
|---|---|
| Pipeline fails at "Start stack" with *Pool overlaps* | A local stack is still up: run the `down` command above |
| Port already in use | The app stack and a pipeline are both running: stop one |
| Jenkins shows no branches | Jenkins, `jobs-platform`, *Scan Multibranch Pipeline Now* |
| Trivy fails on a new CVE | Expected behaviour. Update the dependency, or add a dated entry to `tests/security/.trivyignore` |
