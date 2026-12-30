# OSSustain Project Technical Guide

This guide explains OSSustain as implemented in the repository: what users can
do, how data moves through the system, what the model predicts, where the
important code lives, and what an operator must provide to run it. It is also a
presentation and technical Q&A reference. For short setup commands, see the
[README](../README.md); for the authoritative research protocol and product
requirements, see [methodology](methodology.md), [PRD](../PRD.md),
[Architecture](../Architecture.md), and [Rules](../Rules.md).

## 1. OSSustain in one minute

OSSustain is a research application that estimates whether a public GitHub
repository's **contribution activity will decline significantly in the next 90
days**. It studies historical repository activity; it does not judge software
quality, security, maintainer intent, or whether a project will fail.

There are two separate workflows:

1. **Research cohort dashboard.** An offline Python pipeline collects and
   evaluates a fixed cohort of repositories. It stores versioned data,
   predictions, and research results in PostgreSQL. The web app reads those
   results.
2. **On-demand repository analysis.** A signed-in researcher searches GitHub,
   selects a public repository, and submits a bounded job. A separate Python
   worker collects recent activity and uses an already-trained model to score
   it. This job does not add the repository to the research cohort or retrain a
   model.

The browser, Spring API, Python pipeline/worker, and PostgreSQL database are
separate components in one monorepo. The current stack uses PostgreSQL 16.15,
Spring Boot 4.1.2 (Java target 21), Python 3.12, and React with TypeScript and
Vite.

The phase sequence is complete through Phase 19: Foundation; research protocol
and cohort; repository/commit collection; collaboration collection and
validation; snapshots/labels; features; temporal modeling; predictions and
explanations; read API; cohort screen; repository detail; research/methodology
screens; production readiness; comparison; SHAP/robustness; on-demand analysis;
authentication/admin; repository discovery; operator readiness. Phase 19
merged in PR #24. There is no Phase 20 defined.

## 2. What the user can do

| Screen / function | What it does | Data or setup it needs |
|---|---|---|
| Cohort Overview (`/`) | Browse, search, filter, sort, and page through the study cohort and its latest risk estimates and quality flags. | A versioned research dataset, cohort memberships, and stored predictions. |
| Repository Detail (`/repositories/:id`) | Inspect repository metadata, monthly trends, latest prediction, indicators, limitations, and prediction history. | Cohort data and stored metrics/predictions. |
| Research Results (`/research`) | Compare evaluated models and feature families; review calibration, size-group results, and feature importance. | Stored evaluation and model records. |
| Methodology & Limitations (`/methodology`) | Review the label definition, feature dictionary, splits, sensitivity results, and study limitations. | Dataset/model metadata for data-backed sections; protocol files are in the repo. |
| Compare (`/compare`) | Compare two to four repositories from the current cohort. | Cohort membership, latest estimates, and metrics. |
| Analyze repository (`/analyze`) | Search public GitHub repositories by name or paste a repository URL, confirm the selection, submit, follow status, and view an estimate. | Signed-in account for submission, plus operator token, model artifact, database, and running worker. Public repository lookup itself is unauthenticated. |
| Sign in / password (`/login`, `/password`) | Use an invited researcher or administrator account; first-use/temporary passwords must be changed. | An administrator must provision the first account; there is no public registration. |
| Admin (`/admin`) | Create or disable accounts, inspect analysis jobs, and cancel queued/running jobs. | Signed-in administrator. Admin actions are audited. |

An empty-state message is expected when a service works but its required data is
absent. For example, “No dataset version is available” means the API answered
but `dataset_versions` is empty. The included `dev_seed.sql` fills older
development tables; it does not create the versioned dataset consumed by the
current cohort/research screens.

## 3. Architecture and request flows

```mermaid
flowchart LR
  Browser[React + TypeScript + Vite]
  Spring[Spring Boot REST API]
  DB[(PostgreSQL 16)]
  CLI[Python research CLI]
  Worker[Python on-demand worker]
  GitHub[GitHub REST API]
  Artifacts[(Read-only trained artifacts)]

  Browser -->|cohort, research, auth, jobs| Spring
  Spring -->|read results, auth/session, enqueue jobs| DB
  CLI -->|collect, validate, build, train, predict| DB
  CLI -->|cohort collection| GitHub
  Browser -->|public repo search/lookup, no token| GitHub
  Worker -->|claim job, persist result| DB
  Worker -->|bounded authenticated collection| GitHub
  Worker -->|load selected model| Artifacts
```

### Research flow

1. `config/cohort-candidates.yaml` records a screened candidate pool; the
   deterministic selector writes `config/cohort.yaml`.
2. Python collection stages use GitHub REST pagination, rate-limit handling,
   resumable checkpoints, and PostgreSQL. Commit identities are keyed with
   HMAC-SHA256; local cache bodies are privacy-filtered.
3. Collaboration collection adds pull requests, reviews, non-PR issues, and
   first-response timestamps. A quality report must show the collection is
   complete before snapshots are built.
4. Snapshot/label code creates immutable dataset versions and monthly rows.
5. Feature engineering calculates 23 registered values from each snapshot's
   historical prefix only.
6. Modeling selects parameters/cutoffs with train and validation data, refits,
   evaluates on the later test period once, and stores models/evaluations.
7. Prediction and explanation commands store version-linked outputs.
8. Spring exposes bounded read-only research APIs; React presents them.

### On-demand flow

1. The browser's typed GitHub client searches public repositories or resolves a
   pasted URL without sending a GitHub token. Search is debounced, returns up to
   eight results, and observes the unauthenticated search limit of 10 requests
   per minute plus rate-limit headers/`Retry-After`.
2. A signed-in researcher submits the selected canonical `owner/repository` to
   `POST /api/v1/analyses`.
3. Spring validates the request and quotas and saves a durable job. The page
   polls `GET /api/v1/analyses/{id}` while it is queued or running.
4. The Python worker claims jobs from PostgreSQL using a lease/row lock. It
   verifies that the repository is public, collects up to 180 days of activity,
   builds the existing feature representation, and scores with an existing
   validation-selected artifact.
5. The worker writes a compact result separately from the fixed research
   dataset. It does not train or change cohort/evaluation data.
6. The UI displays the estimate, limitations, indicators, and request use.

Spring does not call GitHub or launch Python. PostgreSQL is the durable queue;
there is no Redis, Kafka, Celery, or separate job service.

### Pinned runtime versions

| Component | Version / source of truth |
|---|---|
| PostgreSQL | 16.15 image in `docker-compose.yml`. |
| Backend | Spring Boot 4.1.2; Java compilation target 21; Testcontainers 1.21.4. Maven dependency versions are Boot-managed unless explicitly pinned. |
| Pipeline | Python 3.12; psycopg 3.3.6; Pydantic 2.14.1; PyYAML 6.0.3; scikit-learn 1.9.1; joblib 1.6.0; SHAP 0.54.1. Pinned in `pipeline/pyproject.toml` and `pipeline/requirements.lock`. |
| Frontend | Node >=22.19; pnpm 11.25.0; React 19.3.0; React Router 7.18.7; Vite 8.3.5; TypeScript 5.9.3; TanStack Query 5.107.1. See `frontend/package.json` and `frontend/pnpm-lock.yaml`. |

No separate message broker, cache service, or model registry is required.

## 4. Repository map

| Path | Responsibility |
|---|---|
| `PRD.md` | Product goals, use cases, screens, and acceptance criteria. |
| `Architecture.md` | Approved stack, boundaries, data model, API, and operating limits. |
| `Rules.md`, `AGENTS.md` | Team coding, privacy, testing, Git, and handoff rules. |
| `Phases.md`, `Memory.md` | Planned phase sequence and shared progress/handoff. PR #24 merged Phase 19; some older status text may lag that history. |
| `config/experiment.yaml` | Versioned outcome, dates, snapshot frequency, splits, and identity policy. |
| `config/modeling.yaml` | Frozen model grid, random seed, bootstrap, and metric settings. |
| `config/cohort-candidates.yaml`, `config/cohort.yaml` | Candidate screen and deterministic selected cohort. |
| `backend/` | Spring Boot API, security, Flyway migrations, integration tests, and backend container. |
| `pipeline/` | Python package/CLI, collectors, feature/model/prediction stages, preflight, worker, and tests. |
| `frontend/` | React/TypeScript routes, screens, typed API client, tests, and Vite build. |
| `docker-compose.yml` | Local PostgreSQL and optional analysis-worker services. |
| `compose.production.yaml`, `deploy/`, `docker/` | Production configuration, web server, and deployment examples. |
| `docs/` | Research protocol/results, schema notes, approved architecture decisions, and this guide. |
| `UIUX/` | Stitch design references and notes. These are design inputs, not production code. |
| `.env.example` | Names and example shape of local settings; copy to ignored `.env` and replace placeholders. |

### Where to look in each component

**Python (`pipeline/src/ossustain_pipeline/`):**

- `cli.py`: command-line parser and dispatch.
- `cohort.py`: deterministic cohort selection.
- `github/client.py`, `github/cache.py`: GitHub REST calls and privacy-filtered cache.
- `collect/runner.py`, `collect/collaboration.py`, `collect/store.py`:
  repository/commit and collaboration collection plus PostgreSQL persistence.
- `collect/validation.py`: completeness/quality reporting.
- `snapshots/core.py`, `snapshots/runner.py`: monthly snapshots, labels, temporal
  assignment, and versioned writes.
- `features/core.py`, `features/runner.py`: pure 23-feature calculations and
  database runner.
- `modeling/core.py`, `modeling/data.py`, `modeling/runner.py`:
  preprocessing, candidates, tuning, test scoring, and stored reports.
- `predictions/core.py`, `predictions/runner.py`: risk categories, prediction
  storage, and explanation generation.
- `on_demand.py`: durable job worker and bounded one-repository workflow.
- `preflight.py`: safe operator-readiness checks that do not print secrets.
- `db.py`, `config.py`, `experiment.py`: PostgreSQL connection, validated
  settings, and research protocol loading.
- `pipeline/tests/`: fixture-based unit/integration coverage.

**Spring (`backend/src/main/java/org/ossustain/`):**

- `api/repository/`: cohort repository, details, metrics, prediction reads, and
  comparison.
- `api/research/`: dataset, model, evaluation, feature-importance, and label
  reads.
- `api/analysis/`: authenticated job submission/status and ownership rules.
- `security/`: session authentication, password change, roles, admin operations,
  and audit events.
- `api/`: API index, shared errors, and JSON support.
- `backend/src/main/resources/db/migration/`: the only schema authority; V1–V12
  are sequential Flyway migrations.
- `backend/src/test/`: Testcontainers integration tests.

**React (`frontend/src/`):**

- `App.tsx`: navigation, route definitions, account gate, and page shell.
- `api/client.ts`: Spring API calls; `api/generated.ts`: generated OpenAPI types.
- `api/githubRepositories.ts`: public GitHub repository search/lookup.
- `api/queries.ts`: TanStack Query data and mutations.
- `features/cohort`, `repository`, `research`, `comparison`, `analysis`,
  `auth`, and `admin`: screen/feature components and their tests.
- `styles.css`: app styling and responsive behavior.

## 5. API map

Spring listens on port 8080 by default. OpenAPI is at `/openapi.yaml`; health is
at `/actuator/health`.

| Endpoint group | Main routes | Access |
|---|---|---|
| API index | `GET /api/v1` | Public |
| Cohort repositories | `GET /api/v1/repositories`; `GET /api/v1/repositories/{id}` | Public |
| Repository analytics | `GET /api/v1/repositories/{id}/metrics`, `/predictions`, `/predictions/latest` | Public |
| Research | `GET /api/v1/research/models`, `/evaluations`, `/feature-importance`, `/dataset-summary`, `/label-definition` | Public |
| Compare | `GET /api/v1/compare` (2–4 distinct current-cohort repository IDs) | Public |
| Authentication | `GET /api/v1/auth/csrf`, `POST /login`, `GET /me`, `POST /password`, `POST /logout` | Session-based |
| On-demand analysis | `POST /api/v1/analyses`, `GET /api/v1/analyses/{id}` | Signed-in; a researcher sees owned jobs, admins can inspect all |
| Administration | `/api/v1/admin/users`, `/api/v1/admin/analyses` and associated create/enable/cancel operations | Admin role |

Responses are JSON. Errors use a consistent object with timestamp, HTTP status,
code, message, and path. List endpoints are paginated and validate parameters.
OpenAPI-generated TypeScript types keep the frontend aligned with the backend
contract.

## 6. Database and migrations

PostgreSQL 16 owns both research records and on-demand job state. Flyway in
`backend/` owns schema changes; Python never runs DDL. The versioned research
tables and on-demand tables are deliberately separate.

| Migration | Main purpose / records |
|---|---|
| V1 | Foundation baseline. |
| V2 | `repositories`, `cohorts`, `cohort_memberships`. |
| V3 | Core events and older development/dashboard scaffolding: `commits`, `pull_requests`, `reviews`, `issues`, `repo_windows`, `labels`, legacy predictions. |
| V4–V5 | Resumable repository and collaboration collection runs/stages. |
| V6 | Immutable `dataset_versions` and `snapshots`. |
| V7 | `feature_sets`, `feature_definitions`, `snapshot_features`, monthly display metrics. |
| V8 | `model_versions`, `evaluation_results`, `feature_importances`. |
| V9–V10 | Versioned predictions, prediction outcomes/explanations, and explanation method labels. |
| V11 | `analysis_jobs`, `analysis_results`, hourly on-demand request ledger. |
| V12 | `app_users`, role memberships, admin audit, and Spring Session JDBC tables. |

Collection progress, quality, model, and analysis data use foreign keys and
indexes for the API's common lookups. Schema history is recorded in
`flyway_schema_history`. Existing research data and model files are operational
assets and are not committed to Git; a new database can be at V12 and still have
no research dataset.

## 7. Research question, data, and label

### Research question

Do signals about contributor diversity, newcomer retention, and collaboration
responsiveness improve prediction of a significant activity decline compared
with recent commit counts alone? This is an observational prediction study.
Feature importance/explanations are associations, not causal effects.

### Frozen outcome protocol

For prediction time *t* (00:00 UTC):

- **Activity:** non-bot commits to the default branch.
- **Reference window:** `[t − 90 days, t)`.
- **Future window:** `[t, t + 90 days)`.
- **Positive decline label:** future activity is at most 50% of reference
  activity (`theta = 0.5`).
- **Minimum activity:** at least 20 reference-window commits are needed to
  label the example. Low-activity snapshots are unlabelled, not negative.
- **Completeness:** the whole future window must be observed to create a label.
  Otherwise the snapshot is unlabelled and cannot train/evaluate a model.
- **Sensitivity analyses:** thresholds 0.3 and 0.7 and an alternate
  commits-plus-merged-PR activity definition.
- **Schedule/study dates:** snapshots every 30 days over the recorded 2022–2025
  observation period.

The selected retrospective cohort has 50 public repositories, stratified by
screening-time stars: 17 small (100–999 stars), 17 medium (1,000–4,999), and 16
large (5,000–9,999). The frozen screen requires a public, non-fork,
non-archived repository created before 2022-01-01, pushed within 365 days of
screening, and no more than 250 PRs created in 2022–2025. These rules bound the
study and collection cost; they do not claim the cohort represents all of
GitHub. The recorded collection contains 55,206 unique commits,
2,638 anonymized contributor identities, 2,659 pull requests, 2,285 reviews,
and 17,647 non-PR issues. These are recorded research-run counts, not what a
clean local checkout contains.

### Snapshots and chronological splits

The recorded build produced 2,300 snapshots: 395 labeled, 1,755 below the
minimum reference activity, and 150 with incomplete future windows. Of the 395
labeled rows, 53 fall in purge gaps, leaving 342 eligible labeled snapshots:
164 train, 90 validation, and 88 test. The split windows are chronological:

| Split | Prediction-date interval |
|---|---|
| Train | 2022-04-01 through 2023-06-30 |
| Validation | 2023-10-01 through 2024-06-30 |
| Test | 2024-10-01 through 2025-09-30 |

Adjacent periods have a 90-day purge gap. The pipeline never uses future-window
activity as a predictor. It fits preprocessing on train only, tunes and chooses
cutoffs on validation, and reserves test for the final evaluation. Never
randomly split snapshots: nearby snapshots from one repository share data and
labels.

## 8. Features and model

### The 23 registered features

Every feature is computed using timestamps strictly earlier than *t*. Windows
are half-open, so an event exactly at *t* is excluded. Bot commits are excluded
from activity/contributor measures; missing identity remains visible rather
than being invented.

- **Activity (3):** `commits_30d`, `commits_90d`, `commits_180d`.
- **Contributor diversity (8):** `active_contributors_90d`,
  `active_contributors_180d`, `contributor_identity_coverage_90d`,
  `top_1_contribution_share_90d`, `top_5_contribution_share_90d`,
  `contributor_gini_90d`, `contributor_entropy_90d`, `contributor_churn_90d`.
- **Newcomer retention (2):** `new_contributors_90d`,
  `newcomer_retention_rate_90d`.
- **Responsiveness (10):** `pull_requests_opened_90d`,
  `pull_requests_merged_90d`, `pull_request_merge_rate_90d`,
  `median_pr_merge_hours_90d`, `pull_request_response_coverage_90d`,
  `median_pr_first_response_hours_90d`, `issues_opened_90d`,
  `issue_response_coverage_90d`, `median_issue_first_response_hours_90d`,
  `reviews_submitted_90d`.

The feature list above has 23 entries (Activity 3, contributor diversity 8,
newcomer retention 2, responsiveness 10). A field's exact description and
missing-value rule live in `FEATURE_DEFINITIONS` in
`pipeline/src/ossustain_pipeline/features/core.py` and are persisted in
`feature_definitions`. Counts are zero when the collection is complete and
there are no events; undefined ratios/medians are null with a missing flag.
Downstream model preprocessing handles missing model inputs; the feature stage
does not silently fill them.

### Models and selection

The study compares a fixed threshold baseline, Logistic Regression, Random
Forest, and Gradient Boosting. Each is evaluated in two feature families:

- **Activity-only:** `commits_30d`, `commits_90d`, `commits_180d`.
- **Extended:** all 23 registered features.

The fixed baseline score is `clamp(1 − 3 × commits_30d / commits_90d, 0, 1)`
(with zero reference activity treated as maximum risk); cutoff 0.5. Candidate
grids, seed, bootstrap count, and metric rules are versioned in
`config/modeling.yaml`. Missing values are median-imputed using training rows
only; Logistic Regression also uses train-fitted scaling.

The frozen candidate grid is small and explicit: Logistic Regression uses
`C = 0.1, 1, 10` and unweighted/balanced class weights; Random Forest uses 200
trees, unlimited or depth-3 trees, leaf sizes 2 or 5, and balanced weights;
Gradient Boosting uses 50 or 100 estimators, learning rate 0.05, and depth 1 or
2. The evaluation stores PR-AUC, ROC-AUC, precision, recall, F1, and Brier
score, with calibration bins and 95% repository-cluster bootstrap intervals.

Selection is deliberately temporal:

1. Fit preprocessing and candidate models on train.
2. Rank parameters by validation PR-AUC (average precision); break ties using
   validation Brier score, then stable ordering.
3. Pick an F1-maximizing probability cutoff on validation (higher cutoff wins a
   tie).
4. Refit the selected configuration on train plus validation.
5. Evaluate once on held-out test. Test metrics never select or tune a model.
6. Report metrics overall and by repository size, calibration, feature
   importance, and repository-cluster bootstrap intervals.

The recorded dataset-1 result selected Random Forest for activity-only and
Logistic Regression for extended features. Test PR-AUC was 0.272 for the
selected activity-only model and 0.460 for the selected extended model. The
paired test PR-AUC difference (extended minus activity-only) was +0.188, with a
95% repository-cluster interval from −0.059 to +0.391. Because the interval
includes zero and only 12 independent repository clusters contribute test
rows, this run does **not establish** that extended features improve PR-AUC.
The result is research evidence with substantial uncertainty, not a production
claim.

Full recorded test-set comparison (the validation PR-AUC column drove
selection; test results did not):

| Feature family | Candidate | Validation PR-AUC | Test PR-AUC (95% repository CI) | Test ROC-AUC | Test Brier |
|---|---|---:|---:|---:|---:|
| Activity only | Threshold baseline | 0.557 | 0.353 (0.223–0.592) | 0.523 | 0.258 |
| Activity only | Logistic Regression | 0.607 | 0.401 (0.251–0.634) | 0.664 | 0.196 |
| Activity only | Random Forest (selected) | 0.647 | 0.272 (0.133–0.528) | 0.439 | 0.309 |
| Activity only | Gradient Boosting | 0.624 | 0.246 (0.129–0.532) | 0.439 | 0.275 |
| Extended | Threshold baseline | 0.557 | 0.353 (0.223–0.592) | 0.523 | 0.258 |
| Extended | Logistic Regression (selected) | 0.628 | 0.460 (0.232–0.709) | 0.658 | 0.245 |
| Extended | Random Forest | 0.567 | 0.236 (0.129–0.495) | 0.410 | 0.274 |
| Extended | Gradient Boosting | 0.610 | 0.278 (0.134–0.517) | 0.447 | 0.255 |

The test set has 88 snapshots and 24 positive labels (prevalence 0.273). The
random-ranking PR-AUC reference is therefore about 0.273. Results vary by size
stratum and have wide uncertainty; see `docs/phase7-modeling.md` for the
stratified values and bootstrap methods.

### Predictions and explanations

Stored prediction rows identify dataset, model version, snapshot, prediction
date, score, category, and limitations. Risk categories are low/medium/high
tertiles of the selected model's validation-score distribution. They are
relative ranking bands, not calibrated probabilities or action thresholds.

Phase 15 uses probability-scale SHAP with a validation-only background for
selected fitted estimators. The fixed threshold baseline has no fitted model;
its indicator method remains clearly labeled local substitution (replace one
feature at a time with its validation median). Neither method proves causes.
Robustness results reuse fixed selected-model test probabilities and do not
retune on alternate labels.

## 9. Security, privacy, and limits

- Repositories must be public. The browser does not receive the worker's
  GitHub token.
- Cohort collection caches privacy-filtered data locally; contributor identity
  uses HMAC-SHA256 with `OSSUSTAIN_HASH_SECRET`.
- On-demand raw GitHub responses stay in worker memory and are not persisted.
  Compact results/job metadata expire after 30 days; a successful result may be
  reused for 24 hours for the same repository/model.
- Sessions are stored in PostgreSQL. Cookies are HttpOnly and SameSite=Lax;
  production sets Secure and requires HTTPS. CSRF protection remains enabled.
- Accounts are invite-only. The first admin is bootstrapped from environment
  variables; there is no self-registration. Passwords are stored as BCrypt
  hashes; temporary/bootstrap passwords require change on first login.
- Worker controls: maximum 300 GitHub requests per job, 1,000 per hour across
  on-demand work, 20 waiting jobs, 3 submissions per client IP/hour, and one
  active job per canonical repository. Request-cap failure must not save a
  partial prediction.
- A 180-day on-demand window cannot identify a contributor's true first-ever
  contribution or fully observe long-term newcomer retention. The missing
  inputs are handled by the selected model's trained preprocessing and surfaced
  as limitations; the worker does not pretend the truncated window is full
  repository history.
- Cohort research has separate hard limits: 12,500 REST requests for PR/review/
  response collection and 25,000 for non-PR issue collection. Commit history is
  outside those two approved caps and needs its own measured collection budget.
- Dataset/model artifacts, `.env`, raw caches/reports, and credentials are not
  Git assets. Never commit or share them through chat.
- A repository score is not a judgment about code quality, security, project
  abandonment, or maintainer intent. GitHub history can be incomplete, bot
  detection imperfect, and small cohort/cluster counts produce wide intervals.

## 10. Local setup and reproduction

### Start the app shell

From the repository root, the ordinary local stack is:

```powershell
docker compose up -d postgres
mvn -f backend/pom.xml spring-boot:run "-Dspring-boot.run.jvmArguments=-Duser.timezone=Asia/Kolkata"
```

In another terminal:

```powershell
cd frontend
pnpm install --frozen-lockfile
pnpm api:types
pnpm dev
```

Open `http://localhost:5173`; API health is `http://localhost:8080/actuator/health`.
Flyway applies migrations through V12 at backend startup. Running migrations
creates schema, **not research data**, accounts, or model files.

### Reproduce the cohort research workflow

Create the pinned Python environment and local config once:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
if (-not (Test-Path pipeline/config.yaml)) { Copy-Item pipeline/config.example.yaml pipeline/config.yaml }
python -m pip install -r pipeline/requirements.lock
python -m pip install --no-deps -e pipeline
```

Set `GITHUB_TOKEN` and a private `OSSUSTAIN_HASH_SECRET` of at least 32
characters in the ignored root `.env`. The research stage order is:

```powershell
ossustain-pipeline select-cohort --candidate-config config/cohort-candidates.yaml --output config/cohort.yaml
ossustain-pipeline --config pipeline/config.yaml collect --report pipeline/data/reports/phase3.json
ossustain-pipeline --config pipeline/config.yaml collect-collaboration --pr-request-cap 12500 --issue-request-cap 25000 --report pipeline/data/reports/phase4-quality.json
ossustain-pipeline --config pipeline/config.yaml validate --report pipeline/data/reports/phase4-validation.json
ossustain-pipeline --config pipeline/config.yaml build-snapshots
ossustain-pipeline --config pipeline/config.yaml build-features
ossustain-pipeline --config pipeline/config.yaml train
ossustain-pipeline --config pipeline/config.yaml predict
ossustain-pipeline --config pipeline/config.yaml explain
```

The research run needs GitHub REST access, PostgreSQL, time, and request budget;
it is not a quick dashboard seeder. Keep the historical collection report and
configuration with the dataset version. For a fresh clone, trained files and
database records must be supplied/generated separately because they are not
tracked.

### Enable on-demand analysis

An operator must create private `.env` values (including GitHub token,
32-character-or-longer hash secrets, and first-admin credentials), copy
`pipeline/config.example.yaml` to `pipeline/config.yaml`, and place the matching
validation-selected model artifact under `pipeline/artifacts/`. Then:

```powershell
docker compose up -d postgres
docker compose up -d --build analysis-worker
ossustain-pipeline --config pipeline/config.yaml preflight
```

Start Spring with the same database/admin environment and start Vite. Do not
invite researchers until preflight passes. A submitted job can remain queued
when the worker is down; the browser will continue polling. The queue is
durable, but a queued message is not proof that an estimate has been computed.

### Tests and builds

```powershell
mvn -f backend/pom.xml test
python -m pytest -c pipeline/pyproject.toml
python -m ruff check pipeline/src pipeline/tests
cd frontend
pnpm lint
pnpm test
pnpm build
```

Backend integration tests require Docker/Testcontainers. The pipeline's local
snapshot-database acceptance test is opt-in via `OSSUSTAIN_TEST_SNAPSHOTS=1`.
Frontend tests use recorded/mocked responses; they do not call live GitHub in
CI.

## 11. Recorded project results and current-state caveat

The report in `docs/phase7-modeling.md` and the run records summarized above are
for the recorded research dataset. A clean local database, including one whose
Flyway history is at V12, can have zero `dataset_versions`, cohort memberships,
model versions, and users. In that case:

- health can return `UP` while Cohort Overview displays “No dataset version is
  available”;
- public research pages have no stored results to show;
- the Analyze route requires an account; without a bootstrapped admin, nobody
  can sign in;
- after login, repository search can still work, but job processing needs the
  operator token, selected model artifact, and worker;
- the older `backend/src/main/resources/db/dev-seed/dev_seed.sql` only populates
  legacy demo tables and does not make the current versioned research APIs
  nonempty.

Local audit observed on 2026-12-30: backend suite 20 passed; Python suite 94
passed and one opt-in database test skipped; frontend lint, 34 tests, TypeScript
check, and production build passed. Ruff lint passed; Ruff format check reported
11 files needing formatting. PostgreSQL 16.15, Spring health, and Vite startup
were verified. End-to-end on-demand analysis was not verified on that checkout
because operator files/artifacts/worker were absent. Hosted backend, frontend,
pipeline, and container-build checks had passed for merged Phase 19 PR #24.

Phase 19 (operator readiness) is merged in PR #24 (`f0dfb83`, implementation
`16409b5`). It is the latest defined phase; no Phase 20 is defined. Some status
headers in PRD/Phases/Memory still say Phase 19 is in progress on `main`; the
draft documentation correction is PR #25. Use merged PR #24 as the completion
record until those status edits merge.

## 12. Technical questions you may be asked

**What does OSSustain predict?** Whether the count of non-bot default-branch
commits over the next 90 days will be at most half of the preceding 90-day
count, for examples with enough reference activity.

**Does it predict project failure or abandonment?** No. It predicts one
operationally defined activity outcome. It cannot infer intent or project
quality.

**Why use chronological splits?** The intended use is to predict later activity
from earlier activity. Random splits would mix adjacent repository snapshots
and leak time-related information. Ninety-day purge gaps prevent overlapping
future-label windows across splits.

**Why not put submitted repositories into the cohort?** The research cohort and
its test evaluation are frozen/versioned. Mixing arbitrary on-demand jobs into
those tables would change the study population and compromise reproducibility.

**Why is the API read-only for research?** Offline Python jobs own collection,
features, training, and predictions. Spring serves stored results and handles
web/account/job transactions; it never trains or calls GitHub.

**Why PostgreSQL as the queue?** The approved design needs one worker and durable
jobs but no separate queue service. Transactional row claims/leases provide
restart-safe coordination within the existing database.

**Are risk labels calibrated probabilities?** The UI stores a model score, but
low/medium/high are validation-score tertiles. They are relative cohort bands,
not calibrated probabilities or operational thresholds.

**Did extended features prove better?** No. The recorded test difference
favored the extended selected model, but its 95% repository-cluster interval
includes zero. The result is inconclusive.

**Can it analyze private repositories?** No. Search and analysis are restricted
to public repositories.

**Does searching GitHub fill the Cohort Overview?** No. Search is the first
step in a separate on-demand analysis. Cohort Overview reads the stored
versioned research dataset.

**What does a queued job mean?** The API accepted and stored the request. A
worker must claim and complete it; without a running/ready worker, it may remain
queued.

## 13. Glossary

| Term | Meaning |
|---|---|
| Snapshot | A repository's feature/label view at a fixed prediction date. |
| Label | The observed outcome in the future 90-day window, when fully available. |
| Leakage | Using data from at/after prediction time to create a predictor or tune against held-out outcomes. |
| Purge gap | Time removed between splits so 90-day label windows do not overlap. |
| PR-AUC | Area under the precision-recall curve; useful when positive labels are relatively uncommon. |
| Brier score | Mean squared error of predicted probabilities; lower is better for probabilistic accuracy. |
| Feature family | Activity-only predictors or the extended 23-feature set. |
| HMAC identity | A keyed one-way digest used to represent contributor identity without storing a plain login as the feature key. |
| SHAP | A method attributing a model prediction across input features; this use describes the model, not causation. |
| Flyway | The migration tool that applies ordered SQL schema changes during backend startup. |
| Operator | The person who privately configures credentials, artifacts, database, and worker for researchers. |
