# GitHub Actions Matrix Strategies

Matrix strategies allow GitHub Actions workflows to execute the same job multiple times using different combinations of configuration values.

They are useful for testing applications across multiple:

* Programming language versions.
* Operating systems.
* Runtime environments.
* Database versions.
* Framework versions.
* Browser configurations.

Instead of writing separate jobs for every configuration, a matrix dynamically generates multiple job instances from a single job definition.

# 🗁 Matrix Fundamentals

### 🖆 What Is a Matrix Strategy?

A matrix strategy defines multiple values for one or more job parameters.

GitHub Actions creates separate job executions for the combinations of those values.

For example, a Node.js application can be tested against multiple Node.js versions.

```yaml
strategy:
  matrix:
    node-version: [20, 22, 24]
```

This generates three job executions:

```text
Test Job
│
├── Node.js 20
├── Node.js 22
└── Node.js 24
```

Each execution runs independently.

### 🖆 Why Use Matrix Strategies?

Matrix strategies help with:

* Cross-version testing.
* Cross-platform compatibility.
* Automated compatibility testing.
* Parallel execution.
* Reducing duplicated workflow definitions.
* Testing multiple framework configurations.
* Validating different runtime combinations.

### 🖆 Matrix Execution Architecture

```mermaid
flowchart TD
    A["Workflow Trigger"] --> B["Matrix Job"]
    B --> C["Generate Configurations"]
    C --> D["Job: Node 20"]
    C --> E["Job: Node 22"]
    C --> F["Job: Node 24"]
    D --> G["Test Results"]
    E --> G
    F --> G
```

Each generated job receives its own matrix values.

# 🗁 Basic Matrix Configuration

### 🖆 Defining a Matrix

Use the `strategy.matrix` property inside a job.

```yaml
name: Matrix Testing

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20, 22, 24]

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test
```

The `matrix.node-version` expression accesses the current matrix value.

### 🖆 Matrix Context

The `matrix` context contains the values assigned to the current job execution.

Example:

```yaml
strategy:
  matrix:
    node-version: [20, 22, 24]
    os: [ubuntu-latest, windows-latest]
```

Access values:

```yaml
${{ matrix.node-version }}
${{ matrix.os }}
```

Each generated job receives its own combination.

# 🗁 Multiple Matrix Dimensions

### 🖆 Defining Multiple Dimensions

A matrix can contain multiple configuration dimensions.

```yaml
strategy:
  matrix:
    os:
      - ubuntu-latest
      - windows-latest

    node-version:
      - 20
      - 22
```

GitHub generates every possible combination.

| Operating System | Node.js Version |
|---|---|
| Ubuntu | 20 |
| Ubuntu | 22 |
| Windows | 20 |
| Windows | 22 |

The total number of combinations is:

\[
2 \times 2 = 4
\]

### 🖆 Three-Dimensional Matrix

```yaml
strategy:
  matrix:
    os:
      - ubuntu-latest
      - windows-latest

    node-version:
      - 20
      - 22

    database:
      - mysql
      - postgres
```

Total combinations:

\[
2 \times 2 \times 2 = 8
\]

Each combination creates a separate job execution.

### 🖆 Complete Cross-Platform Testing

```yaml
name: Cross Platform Tests

on:
  push:
    branches:
      - main

jobs:
  test:
    name: Test on ${{ matrix.os }} with Node ${{ matrix.node-version }}
    runs-on: ${{ matrix.os }}

    strategy:
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest

        node-version:
          - 20
          - 22

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test
```

This workflow generates six test executions.

# 🗁 Matrix Include

### 🖆 What Is Include?

The `include` property adds configuration values or creates additional matrix combinations.

It is useful when some configurations require extra settings.

Example:

```yaml
strategy:
  matrix:
    os:
      - ubuntu-latest
      - windows-latest

    node-version:
      - 20
      - 22

    include:
      - os: ubuntu-latest
        node-version: 24
        experimental: true
```

This adds an additional combination.

The resulting matrix contains:

| Operating System | Node.js | Experimental |
|---|---:|---|
| Ubuntu | 20 | — |
| Ubuntu | 22 | — |
| Windows | 20 | — |
| Windows | 22 | — |
| Ubuntu | 24 | true |

### 🖆 Adding Additional Properties

Include can also add properties to existing combinations.

```yaml
strategy:
  matrix:
    node-version: [20, 22]

    include:
      - node-version: 20
        environment: legacy

      - node-version: 22
        environment: modern
```

Access the additional property:

```yaml
${{ matrix.environment }}
```

An include entry can be merged into an existing combination when doing so does not overwrite conflicting original matrix values. Otherwise, GitHub adds a separate combination.

# 🗁 Matrix Exclude

### 🖆 What Is Exclude?

The `exclude` property removes unwanted combinations from the generated matrix.

Example:

```yaml
strategy:
  matrix:
    os:
      - ubuntu-latest
      - windows-latest
      - macos-latest

    node-version:
      - 20
      - 22

    exclude:
      - os: windows-latest
        node-version: 20
```

The excluded combination is not executed.

### 🖆 Excluding Multiple Combinations

```yaml
strategy:
  matrix:
    os:
      - ubuntu-latest
      - windows-latest

    node-version:
      - 18
      - 20
      - 22

    exclude:
      - os: windows-latest
        node-version: 18

      - os: windows-latest
        node-version: 20
```

This leaves four matrix combinations.

### 🖆 Include and Exclude Together

```yaml
strategy:
  matrix:
    os:
      - ubuntu-latest
      - windows-latest

    node-version:
      - 20
      - 22

    exclude:
      - os: windows-latest
        node-version: 20

    include:
      - os: ubuntu-latest
        node-version: 24
        experimental: true
```

The workflow excludes one combination and adds another.

# 🗁 Matrix Fail-Fast

### 🖆 What Is Fail-Fast?

The `fail-fast` option determines whether a matrix workflow cancels unfinished matrix jobs when one job fails.

By default, matrix strategies use:

```yaml
strategy:
  fail-fast: true
```

If one matrix execution fails, GitHub attempts to cancel the other unfinished or in-progress matrix jobs.

Already completed jobs remain completed.

### 🖆 Disable Fail-Fast

```yaml
strategy:
  fail-fast: false

  matrix:
    node-version:
      - 20
      - 22
      - 24
```

With `fail-fast: false`, other matrix executions continue even if one fails.

This is useful when collecting results from every supported runtime.

### 🖆 Choosing Fail-Fast Behavior

| Configuration | Behavior |
|---|---|
| `true` | Cancel unfinished matrix jobs after a failure |
| `false` | Allow other matrix jobs to continue |

Use fail-fast when early failure detection and resource efficiency are priorities.

Disable it when complete test coverage and diagnostic information are more important.

# 🗁 Matrix Max Parallel

### 🖆 What Is Max Parallel?

The `max-parallel` property limits how many matrix jobs can execute simultaneously.

Example:

```yaml
strategy:
  max-parallel: 2

  matrix:
    node-version:
      - 20
      - 22
      - 24
      - 25
```

Although four jobs are generated, no more than two execute simultaneously.

### 🖆 Controlling Execution Load

```mermaid
flowchart TD
    A["Four Matrix Jobs"] --> B["Parallel Limit: 2"]
    B --> C["Node 20"]
    B --> D["Node 22"]
    C --> E["Available Slot"]
    D --> E
    E --> F["Node 24"]
    E --> G["Node 25"]
```

This can help manage:

* Runner availability.
* API rate limits.
* Database connection limits.
* Infrastructure capacity.
* External service restrictions.

# 🗁 Matrix Job Outputs

### 🖆 Understanding Matrix Outputs

Matrix jobs can expose outputs, but multiple executions of the same matrix job share the same job output names.

If several matrix executions write the same output name, the final value depends on which execution completes last and sets that output. This is not a reliable way to collect all matrix results.

Use unique output names or artifacts when results from every matrix execution must be preserved.

### 🖆 Matrix Output Example

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20, 22]

    outputs:
      result: ${{ steps.result.outputs.status }}

    steps:
      - name: Run Tests
        id: result
        run: |
          echo "status=passed" >> "$GITHUB_OUTPUT"
```

The job output is exposed to dependent jobs through the `needs` context, but it represents a shared output name rather than an automatically aggregated collection.

### 🖆 Collecting Matrix Results with Artifacts

A better approach for preserving each execution's result is uploading uniquely named artifacts.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20, 22, 24]

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Run Tests
        run: npm test

      - name: Generate Result
        run: |
          mkdir -p reports
          echo "Node.js ${{ matrix.node-version }} passed" \
            > reports/result.txt

      - name: Upload Result
        uses: actions/upload-artifact@v4
        with:
          name: test-result-node-${{ matrix.node-version }}
          path: reports/
```

Each matrix execution uploads a distinct artifact.

# 🗁 Dynamic Matrix Strategies

### 🖆 What Is a Dynamic Matrix?

A dynamic matrix is generated at runtime rather than being fully defined as a static list in the workflow file.

A common approach is to generate a JSON matrix in one job and expose it as a job output.

Another job consumes that output using `fromJSON()`.

### 🖆 Generating Matrix Values

```yaml
name: Dynamic Matrix

on:
  workflow_dispatch:

jobs:
  prepare:
    runs-on: ubuntu-latest

    outputs:
      matrix: ${{ steps.generate.outputs.matrix }}

    steps:
      - name: Generate Matrix
        id: generate
        run: |
          echo 'matrix={"node-version":[20,22,24]}' \
            >> "$GITHUB_OUTPUT"

  test:
    needs: prepare
    runs-on: ubuntu-latest

    strategy:
      matrix: ${{ fromJSON(needs.prepare.outputs.matrix) }}

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Run Tests
        run: npm test
```

The `prepare` job generates the matrix JSON.

The `test` job converts that JSON into a matrix using `fromJSON()`.

### 🖆 Why Use Dynamic Matrices?

Dynamic matrices are useful when:

* Test configurations depend on repository contents.
* Projects have multiple packages.
* Deployment targets are discovered dynamically.
* Different branches require different configurations.
* A script generates a list of supported versions.

### 🖆 Dynamic Matrix Security

Treat dynamically generated matrix data as configuration input.

Avoid inserting untrusted pull request content directly into shell commands or privileged workflow expressions.

Validate generated JSON and restrict matrix values to known, permitted configurations.

# 🗁 Matrix Strategies with Conditional Execution

### 🖆 Using Matrix Values in Conditions

Matrix values can control whether individual steps execute.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20, 22, 24]

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Run Tests
        run: npm test

      - name: Run Compatibility Check
        if: matrix.node-version == 24
        run: npm run compatibility
```

The compatibility check runs only for Node.js 24.

### 🖆 Experimental Configurations

Use matrix values to distinguish stable and experimental configurations.

```yaml
strategy:
  fail-fast: false

  matrix:
    node-version: [20, 22]

    include:
      - node-version: 24
        experimental: true
```

A conditional can use the additional property:

```yaml
- name: Run Experimental Tests
  if: matrix.experimental == true
  run: npm run test:experimental
```

If a matrix property is missing from some combinations, its value is empty. Design conditions accordingly.

# 🗁 Matrix Strategies with Multiple Platforms

### 🖆 Linux, Windows, and macOS

Applications often need testing across different operating systems.

```yaml
name: Operating System Compatibility

on:
  pull_request:

jobs:
  test:
    runs-on: ${{ matrix.os }}

    strategy:
      fail-fast: false

      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test
```

The workflow tests the application on all three operating systems.

### 🖆 Platform-Specific Commands

Some commands differ between operating systems.

For example:

```yaml
- name: Display Platform
  run: echo "Running on ${{ matrix.os }}"
```

Use conditional steps when commands or dependencies differ by platform.

```yaml
- name: Install Linux Dependencies
  if: runner.os == 'Linux'
  run: sudo apt-get update

- name: Install Windows Dependencies
  if: runner.os == 'Windows'
  run: echo "Windows setup"

- name: Install macOS Dependencies
  if: runner.os == 'macOS'
  run: brew --version
```

# 🗁 Matrix Strategies with Docker

### 🖆 Testing Multiple Runtime Images

Matrix strategies can test applications against different Docker runtime versions or base images.

```yaml
name: Docker Compatibility

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version:
          - 20
          - 22
          - 24

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Build Docker Image
        run: |
          docker build \
            --build-arg NODE_VERSION=${{ matrix.node-version }} \
            -t application:${{ matrix.node-version }} .

      - name: Run Container
        run: |
          docker run --rm \
            application:${{ matrix.node-version }} \
            node --version
```

The Dockerfile must declare and use the corresponding build argument.

Example:

```dockerfile
ARG NODE_VERSION=22

FROM node:${NODE_VERSION}-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["npm", "start"]
```

# 🗁 Matrix Strategies with Databases

### 🖆 Testing Multiple Database Versions

An application may need compatibility testing against different database versions.

Example:

```yaml
name: Database Compatibility

on:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        database-version:
          - "16"
          - "17"
          - "18"

    services:
      postgres:
        image: postgres:${{ matrix.database-version }}
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: application
        ports:
          - 5432:5432

        options: >-
          --health-cmd "pg_isready -U test"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Run Database Tests
        env:
          DATABASE_URL: postgres://test:test@localhost:5432/application
        run: npm run test:integration
```

The example assumes the application has an integration test script and supports the selected PostgreSQL versions.

# 🗁 Matrix Limits and Performance

### 🖆 Maximum Matrix Jobs

GitHub Actions limits the number of jobs generated by a matrix to 256 per workflow run.

Large matrices should be designed carefully.

For example:

```yaml
strategy:
  matrix:
    os:
      - ubuntu-latest
      - windows-latest
      - macos-latest

    node-version:
      - 20
      - 22
      - 24

    database:
      - mysql
      - postgres
      - mongodb
```

Total jobs:

\[
3 \times 3 \times 3 = 27
\]

### 🖆 Matrix Execution Time

Matrix jobs can execute in parallel, subject to:

* Available GitHub-hosted runner capacity.
* Repository or organization concurrency limits.
* `max-parallel`.
* Job dependencies.
* Runner availability.

A matrix does not guarantee that every job starts simultaneously.

### 🖆 Optimizing Matrix Size

Avoid unnecessary combinations.

For example, instead of testing every operating system against every runtime version, define only the combinations that matter.

Use `include` and `exclude` to create a targeted compatibility matrix.

### 🖆 Cost Considerations

Every matrix job consumes runner execution time.

A matrix with many configurations can increase CI costs and workflow duration.

Use a balanced testing strategy:

* Run a smaller matrix for every pull request.
* Run a comprehensive matrix on scheduled workflows.
* Test production-critical combinations before release.

# 🗁 Troubleshooting Matrix Strategies

### 🖆 Unexpected Number of Jobs

Possible causes:

* Multiple matrix dimensions.
* Incorrect `include` configuration.
* Missing `exclude` entries.
* Unexpected generated JSON.

Calculate the expected combinations and inspect the expanded matrix.

### 🖆 Invalid Matrix Configuration

Possible causes:

* Incorrect YAML indentation.
* Invalid matrix structure.
* Invalid dynamic JSON.
* Incorrect expression syntax.

Validate the YAML and inspect the matrix-generation job.

### 🖆 Matrix Job Fails on One Operating System

Possible causes:

* Platform-specific dependencies.
* Different shell behavior.
* File path differences.
* Case-sensitive filesystem behavior.
* Unsupported runtime configuration.

Inspect the failing matrix execution rather than assuming every platform has the same behavior.

### 🖆 Matrix Jobs Are Not Running in Parallel

Possible causes:

* `max-parallel` is too low.
* Runner availability is limited.
* Repository concurrency restrictions.
* Job dependencies are blocking execution.

Inspect workflow scheduling and runner availability.

### 🖆 Dynamic Matrix Is Empty

Possible causes:

* The preparation job generated invalid JSON.
* The output was not exposed correctly.
* The consuming job does not depend on the preparation job.
* The `fromJSON()` expression received an empty value.

Verify the generated JSON and job output.

# 🗁 Practical Exercises

### 🖆 Exercise: Node.js Version Matrix

1. Create a GitHub Actions workflow.
2. Define Node.js versions 20, 22, and 24.
3. Install dependencies.
4. Run tests for each version.
5. Compare the results.

### 🖆 Exercise: Cross-Platform Testing

1. Define Ubuntu, Windows, and macOS.
2. Run the same test suite on each platform.
3. Disable fail-fast.
4. Inspect individual job results.
5. Identify platform-specific failures.

### 🖆 Exercise: Include and Exclude

1. Create a matrix with two operating systems.
2. Add three runtime versions.
3. Exclude an unsupported combination.
4. Include an experimental runtime.
5. Verify the generated jobs.

### 🖆 Exercise: Parallel Execution

1. Create a matrix with six combinations.
2. Configure `max-parallel: 2`.
3. Observe job scheduling.
4. Change the value to four.
5. Compare execution behavior.

### 🖆 Exercise: Dynamic Matrix

1. Create a preparation job.
2. Generate matrix JSON.
3. Expose it as a job output.
4. Consume it using `fromJSON()`.
5. Verify that all generated jobs execute.

### 🖆 Exercise: Database Compatibility

1. Create a PostgreSQL service matrix.
2. Test multiple database versions.
3. Execute integration tests.
4. Upload test reports.
5. Compare compatibility results.

# 🗁 Key Takeaways

* Matrix strategies execute one job across multiple configurations.
* `strategy.matrix` defines configuration dimensions.
* Multiple dimensions generate combinations of values.
* `include` adds configurations or properties.
* `exclude` removes unwanted combinations.
* `fail-fast` controls cancellation after a matrix failure.
* `max-parallel` limits simultaneous matrix executions.
* The `matrix` context provides access to current configuration values.
* `fromJSON()` supports dynamically generated matrices.
* Artifacts help preserve results from individual matrix executions.
* Matrix jobs can test multiple operating systems, runtimes, and databases.
* Large matrices increase execution time and resource consumption.
* A carefully designed matrix improves compatibility testing without unnecessary CI overhead.
