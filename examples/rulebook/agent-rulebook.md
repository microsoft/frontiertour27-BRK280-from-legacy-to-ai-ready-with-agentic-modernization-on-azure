# Caldova Java modernization Rulebook source

## Scope and review

Apply these policies to the Java 8 / Struts Payment Gateway upgrade to Java 21
and Spring Boot 3. Do not apply the Java targets to CaldovaDrugPricingService.
Keep the existing business workflows and UI; do not add deployment infrastructure,
change the database schema, or redesign the application as part of this upgrade.

These are policy inputs for the modernization agent, not executable checks.
For each rule, the plan must identify the implementation task and validation
evidence. Reviewers must check the evidence before approving the upgrade.
Record any exception with its reason and required owner approval; never report
an unverified rule as passing.

## Target versions and dependencies

- **JAVA-01:** Compile, test, and run with JDK 21. Configure the build's Java
  toolchain or equivalent explicitly for 21. Evidence: build configuration and
  build/test output identifying JDK 21.
- **BOOT-01:** Replace Struts 1.x request handling with Spring Boot 3 and Spring
  MVC. Select and record an exact Spring Boot 3.x patch version and compatible
  Gradle version before execution; do not use dynamic versions. Evidence: the
  selected versions, a successful build, and a resolved dependency report with
  no Struts 1.x artifacts.
- **DEPS-01:** Use Spring Boot dependency management for libraries it manages.
  Record the version and compatibility reason for each dependency outside that
  management, including the SQL Server JDBC driver and any retained JSON library.
  Migrate affected Java EE APIs to Jakarta equivalents; do not rename Java SE
  packages such as `javax.sql`. Evidence: dependency report and compilation.
- **DEPS-02:** Review the resolved runtime dependencies with a vulnerability
  scanner and record its name, date, and findings. Resolve critical/high findings
  or obtain explicit owner approval for each exception. An unavailable scan is
  a validation gap, not a clean result.

## Security

- **SEC-01:** Remove embedded database passwords and connection secrets from the
  upgraded application's tracked configuration. Read secrets from the runtime
  environment or an approved secret store, with no credential fallback.
  Evidence: changed-file secret review and a test that missing required secrets
  cause an explicit configuration failure without printing their values.
- **SEC-02:** Bind untrusted values as SQL parameters; never concatenate request
  values into SQL. Preserve existing authentication and account authorization
  checks. Evidence: query review and tests that unauthenticated requests and
  attempts to access another account are rejected without posting a payment.
- **SEC-03:** Do not log patient data, passwords, session cookies, tokens, or full
  connection strings. Evidence: review of logging changes and captured logs from
  successful and rejected payment requests using synthetic test data.

## Configuration and compatibility

- **CONFIG-01:** Externalize database, authentication-gateway, and claims-ledger
  settings using Spring configuration. Preserve existing environment variable
  names, or document each replacement and its mapping. Evidence: configuration
  mapping and tests for runtime overrides and invalid required settings; no
  silent fallback to a different database or service.
- **API-01:** Preserve `/login.do`, `/makePayment.do`, `/paymentHistory.do`,
  `/health.do`, and `POST /api/pharmacy/copay`, including their existing context
  path behavior, methods, redirects, form fields, and response contracts.
  Do not assume the external Nginx proxy is included in this checkout.
  Evidence: before/after contract tests for these routes, using stubs for
  unavailable upstream services.

## Validation and handoff

- **VALIDATE-01:** Run the upgraded application's documented clean build and
  focused tests on JDK 21. Include successful payment posting, rejected
  unauthenticated/unauthorized requests, payment history, health, and upstream
  failure cases. Record the exact commands and results; do not disable failing
  tests to report success.
- **VALIDATE-02:** Distinguish stubbed tests from live integration checks. The
  shared Caldova database, sign-in service, claims ledger, and proxy are not
  supplied here. List blocked checks and required services explicitly. Review
  the plan, Rulebook compliance report, diff, and validation evidence before
  execution approval or merge; a compliance report is not proof of enforcement.
