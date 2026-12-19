# Scalability, Parallel Execution & Speed Optimization

Scalability, Parallel Execution & Speed Optimization


## Explain sharding, its purpose, and how it differs from parallel execution. Have you implemented sharding in your framework? How?


## **Sharding in Playwright**

Sharding means splitting the complete test suite into smaller groups and executing those groups on separate machines or CI jobs simultaneously.

For example, suppose we have 100 test cases and we want to execute them on 4 machines in CI:

- Shard 1 executes 25 tests.
- Shard 2 executes 25 tests.
- Shard 3 executes 25 tests.
- Shard 4 executes 25 tests.

All four shards execute their allocated tests independently and simultaneously on different machines.

The main purpose is to reduce the overall test execution time, especially when we have a large regression suite.


### **Sharding vs. parallel execution**

- **Sharding:** Divides the complete test suite across multiple machines or CI jobs.
- **Parallel execution:** Executes multiple tests simultaneously using multiple workers within a machine.

Sharding distributes the test suite across machines, but inside each machine, tests can execute sequentially or in parallel.

We can control parallel execution using:

- `fullyParallel: true` – allows individual tests to run in parallel, subject to worker availability and test structure.
- `workers` – defines the maximum number of parallel workers.

So, we can combine sharding with multiple workers on each machine to achieve parallel execution at both levels.

**Note:** Playwright distributes tests among shards automatically. We don't normally specify which individual test should execute on which shard.


### **Have you implemented sharding in your framework?**

"In our current organization, we are executing tests in parallel within a single CI runner. We haven't implemented sharding yet.

However, we can implement it at the CI/CD level using GitHub Actions matrix strategy."


### **How can we implement sharding?**

Instead of executing the complete regression suite in one GitHub Actions job on a single runner, we can create multiple jobs using a matrix.

Earlier:

- One GitHub Actions job.
- One runner.
- All tests execute within that job using parallel workers.

After implementing sharding:

- Four GitHub Actions jobs.
- Four separate runners.
- Each job executes a different shard of the test suite.

For example, if we configure four shards, GitHub Actions creates four independent jobs, and each job executes its allocated portion of the test suite using Playwright's `--shard` option.


### **Step 1: Configure Blob Reporter**

Since four jobs will execute independently, each job will generate its own report.

To combine these reports, we use Playwright's Blob Reporter.

The Blob Reporter generates intermediate report files for each shard. These files can later be merged into one consolidated HTML report.

In `playwright.config.ts`:

```
reporter: process.env.CI
    ? [['blob']]
    : [['html', { open: 'always' }]],
```


### **Step 2: Configure GitHub Actions matrix**

In the GitHub Actions workflow, define the number of shards using the matrix strategy.

```
strategy:
  fail-fast: false
  matrix:
    shard: [1, 2, 3, 4]
```

This creates four independent CI jobs.

Each job executes:

```
- name: Run Playwright tests
  run: npx playwright test --project=chromium --shard=${{ matrix.shard }}/4
```

Here:

- `--shard=1/4` executes the first shard.
- `--shard=2/4` executes the second shard.
- `--shard=3/4` executes the third shard.
- `--shard=4/4` executes the fourth shard.

All four jobs can execute simultaneously.


### **Step 3: Upload individual Blob Reports**

After each shard completes, upload its Blob Report as a GitHub Actions artifact.

```
- name: Upload blob report
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: blob-report-shard-${{ matrix.shard }}
    path: blob-report/
```

This ensures that each job's Blob Report is available for the merging process.


### **Step 4: Download and merge all Blob Reports**

After all test jobs finish, execute a separate `merge-reports` job.

First, download all shard artifacts:

```
- name: Download blob reports
  uses: actions/download-artifact@v4
  with:
    path: all-blob-reports
    pattern: blob-report-*
    merge-multiple: true
```

Then merge them using Playwright:

```
- name: Merge Playwright HTML report
  run: npx playwright merge-reports --reporter=html ./all-blob-reports
```

This combines the reports from all four shards and generates one consolidated HTML report.


### **Summary: Three main steps to enable sharding**

1. **Configure the sharding matrix:** Define the number of shards in GitHub Actions. This creates multiple CI jobs and runners.
2. **Enable Blob Reporter:** Make sure each shard generates its own Blob Report and uploads it as an artifact.
3. **Create a merge-reports job:** Download all shard artifacts and merge the Blob Reports using `npx playwright merge-reports --reporter=html`.

**This is how we can enable sharding at the CI/CD level using Playwright and GitHub Actions.**



## How would you reduce an 8-hour execution time to 1 hour without losing coverage?"
Interview Answer: "Cutting execution time by 80%+ without dropping coverage requires attacking the problem from both an infrastructure and an architectural level. Here is the four-step strategy I implement:

- Shift-Left & The Test Pyramid: UI tests are inherently slow and flaky. I audit the 8-hour suite and push validation down the pyramid. We replace redundant UI validations with API-level microservice tests, which run in milliseconds. We reserve UI tests strictly for critical E2E user journeys.

- API + UI State Injection (Hybrid Testing): Instead of using the UI to perform prerequisites (e.g., logging in, navigating catalogs, adding to cart), we hit the backend API to generate the state, inject the authentication tokens/cookies into Playwright's browser context, and navigate directly to the checkout page. This saves minutes per test.

- Sharding & Fully Parallel Execution: I configure Playwright to run fullyParallel: true to utilize all local cores, but for CI, I implement Suite Sharding. We split the 10,000 tests across 10 distinct CI/CD runner machines operating simultaneously, aggregating the reports at the end.

- Pre-Staged Test Data (TDM): Tests often waste time generating complex data. We implement a strategy to pre-stage data (like injecting 1,000 test user accounts or auto-policy IDs into the DB before the suite starts) so tests can pull from a pool instantly rather than generating data on the fly. Finally, utilizing worker-scoped fixtures ensures heavy setups (like generating an Auth token) happen only once per worker, not once per test."
