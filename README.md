# ctv-full

Orchestrator for CTV Repositories.

## Authors
- Elizabeth Gasañol
- Federico Martinez
- Pablo Pissi

## ERM (Data model)
[Link](https://github.com/unq-pdes-2c-2026-tp/backend/blob/main/ERM.md)

## How do I run it?

### Requirements
- Docker
- Docker compose

### 1. Generate your .env file or use our example
```powershell
cp .env.example .env
```
### 2. Run the compose file
```powershell
docker compose up -d --pull always
```

### 3. Configure Grafana

- Go to http://localhost:3000
- Login using admin/admin
- Skip password change
- Go to connections / datasources on the left menu
- Add prometheus as data source with URL http://prometheus:9090
- Add tempo as data source with URL http://tempo:3200
- Add opensearch as data source with URL http://opensearch:9200, scroll down and click "Get Version and Save"
- On the top right side, import dashboard
- Paste the content of `dashboard.json`
- Refresh each chart to revalidate the datasource

### 4. K6 - Run load tests

#### Configure ports and start the services

Open PowerShell at the `ctv-full` directory and configure these host ports in
the same terminal you will use to start the services and run the tests:

```powershell
$env:MYSQL_CTV_PORT = "3316"
$env:MYSQL_VUELOS_PORT = "3317"
$env:FRONTEND_PORT = "8081"
```

These ports avoid conflicts with services using the default ports. If you
choose different ports, keep those values in the same terminal for every
command. The examples below use `.env.example`; replace it with `.env` if you
have created a custom environment file.

Start the stack and check its status:

```powershell
docker compose --env-file .env.example -p ctv-loadtest up -d --pull always
docker compose --env-file .env.example -p ctv-loadtest ps
```

Wait until `db_ctv` and `db_vuelos` are healthy and the `ctv`, `vuelos`,
`frontend`, and observability services are running. The backend initializes
test data on startup. The frontend is available at `http://localhost:8081`;
k6 reaches the API inside Docker at `http://ctv:4000`.

#### Run tests

Run each command from the `ctv-full` directory, in the same PowerShell terminal
where you configured the ports. Each command runs one test and exports a JSON
summary to `ctv-full/k6-results/`. An HTTP error or failed threshold makes k6
return a failed test result. Compose runs k6 in a container, so no local k6
installation is needed. The `backend` repository must be checked out alongside
`ctv-full` so Compose can mount the test scripts.

The gradual and sustained GET profiles and all POST tests use p95 below 1 s,
p99 below 2 s, failed requests below 1%, and successful checks above 99%. The
spike GET profile uses p95 below 1.5 s and p99 below 3 s, with the same request
failure and check thresholds.

API coverage runs one VU and one iteration by default; it checks failed
requests below 1% and successful checks above 99%.

#### GET: API coverage

```powershell
docker compose --env-file .env.example -p ctv-loadtest --profile load-tests run --rm k6 run --summary-export /results/api-coverage.json /scripts/api-coverage.js
```

#### GET: gradual profile

Eight minutes, ramping up to 40 VUs.

```powershell
docker compose --env-file .env.example -p ctv-loadtest --profile load-tests run --rm k6 run --summary-export /results/gradual-load.json /scripts/gradual-load.js
```

#### GET: spike profile

Two minutes and 20 seconds total, reaching a peak of 50 VUs.

```powershell
docker compose --env-file .env.example -p ctv-loadtest --profile load-tests run --rm k6 run --summary-export /results/spike-load.json /scripts/spike-load.js
```

#### GET: sustained profile

Seven minutes total, maintaining 20 VUs for five minutes.

```powershell
docker compose --env-file .env.example -p ctv-loadtest --profile load-tests run --rm k6 run --summary-export /results/sustained-load.json /scripts/sustained-load.js
```

#### POST: create agencies

Requires the test administrator account.

```powershell
docker compose --env-file .env.example -p ctv-loadtest --profile load-tests run --rm k6 run --summary-export /results/create-agencies.json /scripts/create-agencies.js
```

#### POST: create users

```powershell
docker compose --env-file .env.example -p ctv-loadtest --profile load-tests run --rm k6 run --summary-export /results/create-users.json /scripts/create-users.js
```

#### POST: create packages

Requires existing agencies, hotels, and a valid outbound/return flight pair.

```powershell
docker compose --env-file .env.example -p ctv-loadtest --profile load-tests run --rm k6 run --summary-export /results/create-packages.json /scripts/create-packages.js
```

#### POST: create purchases

Requires existing packages and the test user account. Purchases sell the
associated flights and consume availability.

```powershell
docker compose --env-file .env.example -p ctv-loadtest --profile load-tests run --rm k6 run --summary-export /results/create-purchases.json /scripts/create-purchases.js
```

#### POST: create favorites

Requires existing packages. The script creates a new user and adds a package to
their favorites.

```powershell
docker compose --env-file .env.example -p ctv-loadtest --profile load-tests run --rm k6 run --summary-export /results/create-favorites.json /scripts/create-favorites.js
```

#### POST: create reviews

Requires existing packages. The script creates a user, buys a package, and
reviews that purchase; this also consumes flight availability.

```powershell
docker compose --env-file .env.example -p ctv-loadtest --profile load-tests run --rm k6 run --summary-export /results/create-reviews.json /scripts/create-reviews.js
```

All POST tests use the gradual profile: eight minutes, ramping through 5, 10,
20, and 40 VUs before ramping down to zero. They create persistent data; use a
disposable or dedicated test environment, not production.

## How do I use it?

Our docker compose creates a test dataset.
Testing credentials:
| email | password |
| ----- | -------- |
| admin@gmail.com | admin |
| agency@gmail.com | agency |
| user@gmail.com | user |

## Project URLS:
| Service  | URL     |
| -------- | ------- |
| Frontend / Main application | http://localhost:8081 |
| Backend API | http://localhost:4000/api/ [Swagger](http://localhost:4000/api/schema/swagger-ui/#/) |
| Flights API | http://localhost:8000/api/ [Swagger](http://localhost:8000/api/schema/swagger-ui/#/) |
| Backend Database | localhost:3316 |
| Flights Database | localhost:3317 |
| Grafana | http://localhost:3000 |
