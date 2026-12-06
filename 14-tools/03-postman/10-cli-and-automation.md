# Postman CLI and Automation

Postman CLI and automation tools allow developers to execute API collections outside the Postman graphical interface.

They make it possible to run API tests from terminals, automate regression testing, integrate API validation into CI/CD pipelines, generate test reports, and execute repeatable workflows.

This guide covers Postman CLI, Newman, command-line execution, collection automation, environment configuration, reporting, CI/CD integration, and automation best practices.

# 🗁 Why CLI Automation Matters

Manual API testing is useful during development, but it becomes inefficient when the same tests must be executed repeatedly.

CLI automation solves this problem by allowing collections to run automatically.

Common use cases include:

* Running API tests from a terminal.
* Executing collections during deployments.
* Performing automated regression testing.
* Validating APIs after code changes.
* Generating test reports.
* Running tests on CI/CD platforms.
* Executing scheduled API checks.
* Testing multiple environments.
* Automating integration workflows.

# 🗁 Postman CLI Overview

Postman CLI is a command-line tool designed to work with Postman resources and workflows.

It supports operations such as:

* Running collections.
* Working with Postman APIs.
* Integrating collections into automation workflows.
* Executing collection-based tests from a terminal.

A simplified automation workflow:

```mermaid
flowchart TD
    A["Developer Updates API"] --> B["Commit Code"]
    B --> C["CI/CD Pipeline Starts"]
    C --> D["Prepare Test Environment"]
    D --> E["Execute Postman Collection"]
    E --> F["Evaluate Test Results"]
    F --> G{"Tests Passed?"}
    G -->|Yes| H["Continue Pipeline"]
    G -->|No| I["Fail Pipeline"]
```

# 🗁 Installing Postman CLI

Postman CLI installation depends on the operating system.

Postman provides installation instructions for supported platforms.

Official installation documentation:

<https://learning.postman.com/docs/postman-cli/postman-cli-installation/>

After installation, verify the command:

```bash
postman --version
```

Display available commands:

```bash
postman --help
```

The available commands and options may vary between Postman CLI releases.

# 🗁 Authenticating Postman CLI

Some Postman CLI operations require authentication with a Postman account or API key.

Use the authentication workflow documented for your installed CLI version.

For CI/CD environments, configure credentials through the platform's secret-management mechanism rather than hardcoding them in pipeline files.

Example environment variable:

```bash
export POSTMAN_API_KEY="<your-postman-api-key>"
```

The variable name and authentication mechanism must match the requirements of the specific Postman CLI command being used.

Never commit actual API keys to a repository.

# 🗁 Running a Collection with Postman CLI

Postman CLI can execute a collection from the command line.

A typical command structure is:

```bash
postman collection run <collection-id>
```

The collection identifier refers to a collection available to the authenticated Postman account.

Check the installed CLI help and current documentation for supported options, authentication requirements, and collection selection methods.

# 🗁 Understanding Newman

Newman is Postman's open-source command-line collection runner.

It allows developers to execute Postman collections without opening the Postman application.

Newman is particularly useful for:

* Local API regression testing.
* Automated collection execution.
* CI/CD integration.
* Generating test reports.
* Running collections with environment files.
* Executing data-driven tests.

Newman is distributed as an npm package.

Official documentation:

<https://github.com/postmanlabs/newman>

# 🗁 Installing Newman

Newman requires Node.js and npm.

Install Newman globally:

```bash
npm install -g newman
```

Verify the installation:

```bash
newman --version
```

Display available commands:

```bash
newman --help
```

Check the installed npm package:

```bash
npm list -g newman
```

# 🗁 Exporting Collections

Newman can execute exported Postman collection files.

To export a collection:

1. Open Postman.
2. Locate the required collection.
3. Open its context menu.
4. Select Export.
5. Choose an appropriate collection format.
6. Save the exported JSON file.

Example project structure:

```text
api-testing/
├── collections/
│   └── user-api.collection.json
├── environments/
│   ├── development.environment.json
│   └── staging.environment.json
└── reports/
```

Collection exports should be reviewed before committing them to source control.

Remove sensitive credentials and unnecessary personal data.

# 🗁 Running a Collection with Newman

Basic execution:

```bash
newman run collections/user-api.collection.json
```

Run with an environment:

```bash
newman run collections/user-api.collection.json \
  -e environments/development.environment.json
```

The `-e` option specifies the environment file.

Newman executes the requests and their associated scripts, then reports the results.

# 🗁 Passing Environment Variables

You can override environment values from the command line.

Example:

```bash
newman run collections/user-api.collection.json \
  --env-var "base_url=https://api.example.com"
```

Multiple variables can be supplied:

```bash
newman run collections/user-api.collection.json \
  --env-var "base_url=https://api.example.com" \
  --env-var "api_version=v1"
```

This is useful when CI/CD systems provide environment-specific values.

Avoid passing secrets directly in command arguments when they could be exposed through process listings or command logs. Prefer secure environment files or supported secret-injection mechanisms.

# 🗁 Running Specific Requests

Newman supports filtering collection execution by request names and folders.

Example:

```bash
newman run collections/user-api.collection.json \
  --folder "Users"
```

Run multiple folders:

```bash
newman run collections/user-api.collection.json \
  --folder "Authentication" \
  --folder "Users"
```

Skip a folder:

```bash
newman run collections/user-api.collection.json \
  --ignore-redirects
```

The last example changes HTTP redirect behavior rather than skipping a folder. To exclude folders or requests, use the supported folder and exclusion options for the installed Newman version.

# 🗁 Configuring Iterations

Newman supports repeated execution of a collection.

Example:

```bash
newman run collections/user-api.collection.json \
  --iteration-count 5
```

This executes the collection five times.

Iterations are useful for:

* Repeating regression tests.
* Testing repeated operations.
* Validating cleanup behavior.
* Running data-driven scenarios.

Repeated execution does not automatically guarantee independent test data. Ensure each iteration creates or resets the resources it needs.

# 🗁 Data-Driven Testing with Newman

Newman supports iteration data files.

A CSV file can provide test inputs:

```csv
email,password
alice@example.com,password-one
bob@example.com,password-two
carol@example.com,password-three
```

Save it as:

```text
users.csv
```

Run the collection:

```bash
newman run collections/user-api.collection.json \
  --iteration-data users.csv
```

Within a Postman script, access the current iteration data:

```javascript
const email = pm.iterationData.get("email");
const password = pm.iterationData.get("password");

pm.test("Test data is available", function () {
    pm.expect(email).to.be.a("string").and.not.empty;
    pm.expect(password).to.be.a("string").and.not.empty;
});
```

Data files should contain test credentials only, never production user passwords.

# 🗁 Configuring Request Timeouts

Newman supports request timeout configuration.

Example:

```bash
newman run collections/user-api.collection.json \
  --timeout-request 10000
```

This sets a request timeout of 10 seconds.

A collection run can also have an overall timeout:

```bash
newman run collections/user-api.collection.json \
  --timeout 60000
```

Choose timeout values according to the expected API behavior and test environment.

# 🗁 Handling HTTP Errors and Redirects

Newman provides options for controlling how certain HTTP conditions affect execution.

Ignore HTTP errors:

```bash
newman run collections/user-api.collection.json \
  --suppress-exit-code
```

The exact behavior and supported options should be checked against the installed Newman version. In particular, suppressing an exit code can make a failing test run appear successful to an external pipeline.

Control redirect behavior:

```bash
newman run collections/user-api.collection.json \
  --ignore-redirects
```

This prevents automatic redirect following.

Use these options deliberately. Do not suppress failures when CI/CD quality gates depend on the test result.

# 🗁 Generating CLI Reports

Newman supports multiple reporting formats.

The built-in CLI reporter displays execution results in the terminal.

Example:

```bash
newman run collections/user-api.collection.json \
  --reporters cli
```

Newman also supports additional reporters, including JSON and JUnit-compatible reporting through the appropriate reporter packages.

Example JSON reporter:

```bash
newman run collections/user-api.collection.json \
  --reporters cli,json \
  --reporter-json-export reports/results.json
```

Example JUnit reporter, when the reporter package is installed:

```bash
npm install -g newman-reporter-junitfull
```

```bash
newman run collections/user-api.collection.json \
  --reporters cli,junitfull \
  --reporter-junitfull-export reports/results.xml
```

Reporters and their configuration options may vary by version. Verify the reporter documentation before using it in a pipeline.

# 🗁 Understanding Newman Exit Codes

Newman returns an exit status that automation systems can use to determine whether a collection run succeeded.

Generally:

| Result | Typical Exit Code |
|---|---:|
| Successful execution | 0 |
| Test or execution failure | Non-zero |

A CI/CD pipeline can use this result to decide whether to continue.

Example shell command:

```bash
newman run collections/user-api.collection.json

if [ $? -eq 0 ]; then
    echo "API tests passed"
else
    echo "API tests failed"
    exit 1
fi
```

A simpler and more reliable shell approach is:

```bash
set -e

newman run collections/user-api.collection.json

echo "API tests passed"
```

With `set -e`, the script exits when a command fails.

# 🗁 Automating Newman with npm Scripts

Newman can be integrated into an application's npm scripts.

Example `package.json`:

```json
{
  "name": "api-testing",
  "private": true,
  "scripts": {
    "test:api": "newman run collections/user-api.collection.json",
    "test:api:dev": "newman run collections/user-api.collection.json -e environments/development.environment.json",
    "test:api:staging": "newman run collections/user-api.collection.json -e environments/staging.environment.json"
  },
  "devDependencies": {
    "newman": "^6.0.0"
  }
}
```

The version shown is illustrative. Select and lock a version compatible with your Node.js runtime and project requirements.

Install dependencies:

```bash
npm install
```

Run API tests:

```bash
npm run test:api
```

Run development tests:

```bash
npm run test:api:dev
```

Run staging tests:

```bash
npm run test:api:staging
```

Using project-local Newman dependencies improves reproducibility compared with relying on an arbitrary global installation.

# 🗁 Integrating with GitHub Actions

GitHub Actions can automatically run API tests when code is pushed or a pull request is opened.

Example workflow:

```yaml
name: API Tests

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  api-tests:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run API tests
        run: npm run test:api
```

The workflow installs dependencies and runs the collection through Newman.

For private APIs, configure required credentials through GitHub repository or environment secrets.

# 🗁 Using GitHub Actions Secrets

Never commit real API credentials into workflow files.

Store sensitive values as GitHub Actions secrets.

Example:

```yaml
- name: Run API tests
  env:
    API_TOKEN: ${{ secrets.API_TOKEN }}
  run: |
    newman run collections/user-api.collection.json \
      --env-var "access_token=$API_TOKEN"
```

The collection should reference the `access_token` variable.

Do not print the token during execution.

Limit secret access to trusted workflows and repositories. Pull requests from untrusted forks require particular care because they should not receive privileged secrets.

# 🗁 Integrating with GitLab CI/CD

GitLab CI/CD can execute Newman as part of a pipeline.

Example `.gitlab-ci.yml`:

```yaml
stages:
  - test

api-tests:
  stage: test
  image: node:22
  script:
    - npm ci
    - npm run test:api
```

Configure sensitive values through GitLab CI/CD variables rather than hardcoding them in the YAML file.

# 🗁 Integrating with Jenkins

Jenkins can run Newman through a shell step in a pipeline.

Example Jenkinsfile:

```groovy
pipeline {
    agent any

    stages {
        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('API Tests') {
            steps {
                sh 'npm run test:api'
            }
        }
    }
}
```

The Jenkins agent must have a compatible Node.js runtime.

Use Jenkins credentials bindings or an approved secrets manager for sensitive values.

# 🗁 Running Scheduled API Tests

Scheduled API testing can help detect problems that occur outside normal deployment workflows.

Possible schedules include:

* Every five minutes for critical health checks.
* Hourly for important service integrations.
* Daily for broad regression suites.
* Weekly for extended compatibility tests.

Example GitHub Actions schedule:

```yaml
on:
  schedule:
    - cron: "0 */6 * * *"
```

This schedule runs every six hours.

Scheduled workflows should report failures through the organization's monitoring and notification systems.

# 🗁 Postman CLI vs Newman

Postman CLI and Newman both support collection automation, but they are separate tools.

| Feature | Postman CLI | Newman |
|---|---|---|
| Tool type | Postman command-line tool | Open-source collection runner |
| Installation | Postman-provided installation | npm package |
| Collection execution | Supported | Supported |
| CI/CD integration | Supported | Supported |
| Reporting | Depends on CLI capabilities | Reporter ecosystem |
| Local automation | Supported | Supported |
| Postman ecosystem integration | CLI-specific capabilities | Primarily collection execution |

Choose the tool based on required features, integration needs, supported options, and maintenance requirements.

# 🗁 Troubleshooting CLI Execution

| Problem | Possible Cause | Resolution |
|---|---|---|
| Command not found | Tool is not installed or not in PATH | Verify installation and PATH |
| Collection cannot be loaded | Incorrect file path or invalid JSON | Check the collection file |
| Environment values missing | Incorrect environment file | Verify the selected environment |
| Authentication fails | Missing or invalid credentials | Configure valid test credentials |
| Requests time out | Network or server latency | Review timeout and connectivity |
| Tests fail in CI only | Different environment configuration | Compare local and CI variables |
| Reports are missing | Incorrect reporter configuration | Verify installed reporter and output path |
| Pipeline passes despite failures | Exit status suppressed | Restore normal failure handling |
| Node.js compatibility issue | Unsupported runtime version | Use a supported Node.js release |

# 🗁 Automation Best Practices

* Store collections and test scripts in version control.
* Use project-local Newman dependencies where appropriate.
* Keep environment-specific configuration separate.
* Inject secrets through secure CI/CD mechanisms.
* Avoid storing production credentials in collection exports.
* Make collection runs deterministic.
* Isolate test data between concurrent runs.
* Use meaningful test names and failure messages.
* Generate machine-readable reports when required.
* Preserve non-zero exit codes for failed tests.
* Set reasonable request and execution timeouts.
* Separate smoke tests from extensive regression suites.
* Run critical API tests before deployment.
* Monitor scheduled test execution.
* Keep Postman CLI and Newman versions controlled.

# 🗁 Practical Exercises

**Exercise: Run a Collection with Newman**

1. Install Node.js.
2. Install Newman.
3. Export a Postman collection.
4. Execute the collection from a terminal.
5. Review passed and failed tests.
6. Fix any failing assertions.

**Exercise: Run Tests with an Environment**

1. Export a development environment.
2. Configure the collection to use `{{base_url}}`.
3. Execute Newman with the environment file.
4. Override a variable from the command line.
5. Verify the request destination.

**Exercise: Data-Driven Testing**

1. Create a CSV file with multiple test users.
2. Reference iteration data in the collection.
3. Execute the collection using `--iteration-data`.
4. Verify that each test input is processed.
5. Review the results.

**Exercise: Generate a Test Report**

1. Install an appropriate Newman reporter.
2. Execute the collection.
3. Generate a JSON or JUnit report.
4. Inspect the generated report.
5. Integrate the report into a CI/CD artifact workflow.

**Exercise: Build a GitHub Actions Workflow**

1. Create a GitHub repository.
2. Add a Postman collection.
3. Add Newman as a project dependency.
4. Create a GitHub Actions workflow.
5. Trigger the workflow with a commit.
6. Inspect the execution results.
7. Configure a secret for a protected test API.

# 🗁 Key Takeaways

* Postman CLI and Newman enable command-line API collection execution.
* Newman is an open-source npm-based collection runner.
* Collections can be executed with environment and iteration data.
* CLI options support timeouts, folder selection, and reporting.
* Newman exit codes allow CI/CD systems to detect test failures.
* GitHub Actions, GitLab CI/CD, and Jenkins can automate API testing.
* Secrets should be injected through secure CI/CD mechanisms.
* Repeatable, deterministic collection execution improves regression testing.
* CLI automation complements manual testing and API development workflows.

# 🗁 Further Reading

* [Postman CLI Documentation](https://learning.postman.com/docs/postman-cli/postman-cli-overview/)
* [Postman CLI Installation](https://learning.postman.com/docs/postman-cli/postman-cli-installation/)
* [Postman CLI Commands](https://learning.postman.com/docs/postman-cli/postman-cli-commands/)
* [Newman GitHub Repository](https://github.com/postmanlabs/newman)
* [Newman Documentation](https://learning.postman.com/docs/collections/using-newman-cli/command-line-integration-with-newman/)
* [GitHub Actions Documentation](https://docs.github.com/en/actions)
* [GitLab CI/CD Documentation](https://docs.gitlab.com/ci/)
* [Jenkins Pipeline Documentation](https://www.jenkins.io/doc/book/pipeline/)
