# Week 2: The Broken Container

Track: Laptop Track (Docker in a Kali Linux VM, VMware Fusion on Mac, arm64)

## Secrets note
No passwords or tokens are committed. The compose files read secrets from a local `.env` file that is not in the repo. Copy `.env.example` to `.env` and fill in the values before running.

## Part A: Healthy stack

The Medusa stack has three services:
- **postgres**: the database. It stores the store data and loads starter data from `medusa-seed.sql` the first time its volume is created. It has a healthcheck, so "healthy" means it is ready to accept connections, not just started.
- **redis**: the cache.
- **medusa**: the backend application and admin dashboard. It connects to postgres and redis over the shared `medusa_network`, and it starts only after both are up.

| Step | What I did | Evidence |
|---|---|---|
| A1 | Checked the Docker and Compose versions | `screenshots/A1-versions.png` |
| A2 | Listed the project files, including the compose file | `screenshots/A2-files.png` |
| A3 | Started the stack with `docker compose up -d` | `screenshots/A3-up.png` |
| A4 | Checked the containers with `docker compose ps` | `screenshots/A4-ps.png` |
| A5 | Read the service logs | `screenshots/A5-logs.png` |
| A6 | Health check, admin page and admin status code | `screenshots/A6-health.png`, `screenshots/A6b-admin-page.png`, `screenshots/A6c-admin-status-code.png` |

A7 write-up: In the healthy stack all three containers run, postgres reports healthy, and the backend answers on port 9000. The dependencies run one way: the backend needs the database to accept its login and the cache to be reachable, so a failure in postgres or its configuration shows up first in the backend logs. The container status alone is not enough to judge health, so I also checked the logs and the `/health` endpoint.

A8: I stopped the stack and removed its containers, network and volume with `docker compose down -v` so Part B started clean.

## Part B: Fixing `docker-compose.broken.yml`

I used `-f docker-compose.broken.yml` for every command, changed one thing at a time, and read the error or logs after each change. The corrected file is `docker-compose.yml`.

| # | Symptom | Evidence | Cause | Fix | Result |
|---|---|---|---|---|---|
| 1 | `service "postgres" refers to undefined volume postgres_data: invalid compose project` | `b1-volume-error.png` | The postgres service mounted `postgres_data`, but there was no top-level `volumes:` block. | Added a top-level `volumes:` block with `postgres_data:`. My first attempt was indented under `networks:`, which gave `additional properties 'postgres_data' not allowed`, so I moved it to the left edge. | Compose created the network and volume and started all services (`b1-volume-fixed.png`). |
| 2 | Backend logs: `password authentication failed for user "postgres"` (code 28P01) | `b2-password-error.png`, `b2-cause.png` | The password in the backend's `DATABASE_URL` did not match `POSTGRES_PASSWORD`. | Changed the password in `DATABASE_URL` to match `POSTGRES_PASSWORD`. I changed the backend side because the existing database volume had already been created with the postgres value. | Migrations completed and the authentication errors were gone (`b2-fix.png`, `b2-fixed-logs-1.png`, `b2-fixed-logs-2.png`). |
| 3 | `curl http://localhost:9000/health` gave `Connection reset by peer` | `b3-port-1.png`, `b3-port-2.png` | The port mapping was `9000:9001` (host:container), but the app listens on 9000 inside the container (`Server is ready on port: 9000`). | Changed the mapping to `9000:9000`. | `/health` returns HTTP 200 OK (`b3-fix.png`, `b3-port-fixed.png`). |

Things I investigated and ruled out:
- The warning that the image is `linux/amd64` while the host is `arm64`. It is only a warning, and the container ran correctly.
- The `Command "seed" not found` message in the backend logs. The startup script reports that it is continuing, and it did not stop the app.

Final state: all three services up, postgres healthy, backend ready, and `/health` returns 200 (`b4-final-ps.png`, `b4-final-logs.png`, `b4-final-browser.png`).

The submitted `docker-compose.yml` reads `POSTGRES_PASSWORD`, `JWT_SECRET` and `COOKIE_SECRET` from environment variables (`${...}`) instead of containing the values.

## Part C: My own break

File: `docker-compose.mybreak.yml`

**Break:** in the backend's `DATABASE_URL`, I changed the database name from `medusa-store` to `medusa-wrong`.

**Prediction (written before running it):**
- Only the backend fails. Postgres and redis are fine.
- `ps -a` shows postgres `(healthy)`, because its healthcheck uses `medusa-store`, which still exists. The backend probably still shows `Up`, because in Part B it stayed `Up` while failing.
- The backend logs show a database error, but a different one from Part B: `database "medusa-wrong" does not exist` instead of `password authentication failed`, because the login is now correct.
- `curl` on port 9000 fails, because the server never becomes ready.
- Cause: postgres only creates the database named in `POSTGRES_DB`. The backend logs in successfully but asks for a database that was never created.

(`screenshots/c1-prediction.png`)

**What happened:** the prediction was correct on every point. Postgres stayed healthy and redis stayed up. The backend showed `Up` for 19 minutes while broken. The logs showed `database "medusa-wrong" does not exist`, and `curl` returned `Connection reset by peer`. I did not predict the Postgres error code, and I did not check it. (`c2-result-ps.png`, `c2-result-logs.png`, `c2-result-curl.png`)

**Fix:** changed the database name back to `medusa-store` (`c3-fix-line.png`). After the backend restarted and became ready, `/health` returned 200 OK (`c3-fixed.png`).

**What I learned:** `Up` and `(healthy)` do not prove the application works, because the backend stayed `Up` while it could not use its database. Postgres errors also show which part of the connection failed: `password authentication failed` means the login was rejected, while `database ... does not exist` means the login worked but the database name was wrong.

## AI prompt journal

**Entry 1: diagnosing the backend failure in Part B**
- **What I asked:** I pasted the backend logs after the stack started and asked what to fix next.
- **What the AI said:** The logs showed `password authentication failed` (code 28P01), so the password in `DATABASE_URL` did not match `POSTGRES_PASSWORD`. It suggested changing the backend side instead of the postgres side, because the existing volume already held a database created with the postgres value.
- **What I checked myself:** I compared the two values with `grep -n` on the file, saw that they differed, made the change, validated the file with `docker compose config -q`, and read the logs again to confirm the errors were gone. I did not rely on the AI's explanation alone.
- **What I would do differently:** I would read the first error in the logs myself before asking, and I would screenshot each error before changing anything.

**Entry 2: where the AI was wrong**
- **What happened:** The AI gave me `echo ".env" > .gitignore`, which overwrote the project's existing `.gitignore`. I noticed from `git status` and the `cat` output, and restored the original with `git restore .gitignore`. The original already ignored `.env`. I also found that `medusa-seed.sql` had been emptied earlier, through `git diff --stat`, and restored it with `git restore`.
- **What I learned:** I now check what a command will overwrite before running it, and I use `git status` and `git diff` to catch unintended changes.
