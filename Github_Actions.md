Here’s a crisp, practical summary of the “GitHub Actions – Basic Building Blocks & Components” section, followed by a compact cheatsheet you can use as a quick reference.

# Summary — The core ideas (in plain English)

* **Workflows** live in your repo under `.github/workflows/*.yml`. Each workflow defines **when** it runs (its **triggers/events**) and **what** it runs (its **jobs**).
* **Jobs** run on **runners** (execution machines). Each job picks a runner (e.g., `ubuntu-latest`) and contains ordered **steps**. Multiple jobs in one workflow run **in parallel by default**; make them sequential with `needs:`.
* **Steps** are the actual work inside a job—either a shell command (`run:`) or a reusable **action** (`uses:`). Steps run **one after another** inside the job.
* **Triggers/Events** decide when a workflow starts: push, pull requests, manual start (`workflow_dispatch`), schedules, webhooks (`repository_dispatch`), issues, etc. A workflow can listen to **multiple events**.
* **Actions vs. run**: Use `run:` for your own shell commands. Use `uses:` to call a published **action** (e.g., `actions/checkout@v3`) for common tasks. **Pin versions** (e.g., `@v3`).
* **Runners**: GitHub-hosted (Linux/Windows/macOS) or **self-hosted**. Each job chooses its environment with `runs-on:`.
* **Expressions & Context**: Use `${{ ... }}` to pull metadata (e.g., `${{ github.event }}`) into steps; handy for logs, conditions, and parameters.
* **Availability & Pricing**: Public repos are free; private repos have free monthly quotas, then paid usage. Actions can be enabled/disabled in repo settings.

---

# Cheatsheet — Building blocks, commands & what they do

## 1) Minimal “Hello World” workflow

```yaml
# .github/workflows/hello.yml
name: Hello
on: [workflow_dispatch]   # manual button

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Say hello
        run: echo "Hello World"
```

**What it does:** Adds a workflow you can start manually from the **Actions** tab; prints a line in the job log.

---

## 2) Typical CI workflow (checkout → setup → install → test → build)

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:                     # run on every push
  workflow_dispatch:        # also allow manual runs

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Get source
        uses: actions/checkout@v3           # downloads your repo onto the runner

      - name: Setup Node
        uses: actions/setup-node@v3         # ensures Node is available
        with:
          node-version: '18'

      - name: Install deps (clean)
        run: npm ci                          # reproducible install using package-lock

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build

      - name: Multi-line example
        run: |
          echo "Line 1"
          echo "Line 2"
```

---

## 3) Multi-job workflow: parallel vs sequential

**Parallel (default):**

```yaml
jobs:
  test:   { runs-on: ubuntu-latest, steps: [...] }
  deploy: { runs-on: ubuntu-latest, steps: [...] }  # runs at same time as test
```

**Sequential (deploy waits for test):**

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps: [...]
  deploy:
    needs: test                  # wait for 'test' to succeed first
    runs-on: ubuntu-latest
    steps: [...]
```

---

## 4) Common triggers (events)

```yaml
on:
  push:                         # any branch
  pull_request:                 # PR opened/synchronized/reopened
  workflow_dispatch:            # manual button in Actions tab
  schedule:
    - cron: "0 8 * * *"         # every day 08:00 UTC
  repository_dispatch:          # custom external webhook
  issues:                       # issue opened/edited/closed, etc.
```

**What they do:**

* `push`: Runs when commits are pushed.
* `pull_request`: Runs for PR activities.
* `workflow_dispatch`: Adds “Run workflow” button.
* `schedule`: Runs on a cron schedule.
* `repository_dispatch`: Triggered via the GitHub API.
* `issues`: Fires on issue-related events.

---

## 5) Steps: `uses:` (actions) vs `run:` (shell)

**Actions (prebuilt tasks):**

```yaml
- uses: actions/checkout@v3         # clone repo
- uses: actions/setup-node@v3
  with:
    node-version: '18'
```

**What they do:** Pull in vetted, reusable logic (pin versions!).

**Shell commands:**

```yaml
- run: echo "Hello"                 # single command
- run: |
    echo "first"
    echo "second"                   # multi-line script
```

**What they do:** Execute your own commands on the runner.

---

## 6) Expressions & Context (inject metadata)

```yaml
- name: Dump event
  run: echo '${{ toJSON(github.event) }}'

- name: Run only on push
  if: ${{ github.event_name == 'push' }}
  run: echo "Pushed!"
```

**What they do:**

* `${{ ... }}` reads dynamic data.
* `github` context: repo, ref, event payload, actor, etc.
* `toJSON(...)` prints objects nicely for logs.
* `if:` gates a step/job on a condition.

---

## 7) File location & naming

* **Location:** `.github/workflows/*.yml` or `.yaml`
* **Key fields:**

  * `name:` human-readable workflow name
  * `on:` events that trigger it
  * `jobs:` set of jobs
  * `runs-on:` runner OS for a job
  * `steps:` ordered steps in a job
  * `uses:` call an action
  * `run:` run shell commands
  * `with:` pass inputs to an action
  * `needs:` make a job wait for others

---

## 8) Quick reference table

| Keyword / Command | Where           | What it does                  | Example                         |
| ----------------- | --------------- | ----------------------------- | ------------------------------- |
| `name:`           | workflow root   | Labels the workflow           | `name: CI`                      |
| `on:`             | workflow root   | Triggers/events               | `on: [push, workflow_dispatch]` |
| `jobs:`           | workflow root   | Container for jobs            | `jobs: { test: ... }`           |
| `runs-on:`        | job             | Chooses runner OS             | `runs-on: ubuntu-latest`        |
| `needs:`          | job             | Depends on prior job(s)       | `needs: test`                   |
| `steps:`          | job             | Ordered actions/commands      | `steps: - name: ...`            |
| `uses:`           | step            | Invoke an action              | `uses: actions/checkout@v3`     |
| `with:`           | step (w/ uses)  | Inputs to an action           | `with: { node-version: '18' }`  |
| `run:`            | step            | Run shell command(s)          | `run: npm ci`                   |
| `${{ ... }}`      | step/job fields | Expression syntax             | `${{ github.event_name }}`      |
| `toJSON()`        | expression      | Pretty-print objects          | `${{ toJSON(github) }}`         |
| `echo`            | shell           | Print to logs                 | `run: echo "Hi"`                |
| `npm ci`          | shell           | Clean, lockfile-based install | `run: npm ci`                   |
| `npm test`        | shell           | Run test script               | `run: npm test`                 |
| `npm run build`   | shell           | Run build script              | `run: npm run build`            |

---

## 9) Common “gotchas” (fast)

* **Pin action versions** (`@v3`) to avoid unexpected breaks.
* **Remember checkout**: jobs run on clean runners; use `actions/checkout` to get your code.
* **Parallel jobs** by default; add `needs:` to enforce order.
* **Private repos**: pushing workflow files may require PAT scopes that allow Actions changes.
* **Logs**: Inspect runs in the **Actions** tab → workflow run → job → step.

---

If you want, I can tailor a ready-to-paste starter workflow for your exact stack (Node/Java/pyproject/etc.) or add branch filters (e.g., only run on `main` or `release/*`).
