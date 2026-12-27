# Detailed Step-by-Step Procedure: CI/CD with GitHub Actions

> The current workflow validates repository files; it does not build or deploy a production application. The Maven example is illustrative and requires a real Java source tree and pom.xml.

## 1. Understand the pipeline
Typical stages: checkout → lint → tests → build → security scan → artifact → approval → deployment → smoke test. Start with CI validation before adding deployment credentials.

## 2. Prepare tools and clone
    
    git --version
    gh --version
    gh auth status
    git clone https://github.com/Parminder-kaur468/CI-CD-Pipeline-Automation.git
    cd CI-CD-Pipeline-Automation
    find .github -type f -print
    sed -n '1,240p' .github/workflows/ci.yml

Install GitHub CLI from official instructions if needed.

## 3. Understand current workflow
Review triggers, branch filters, permissions and file checks. Validate locally:
    
    test -f README.md
    test -f docs/implementation-guide.md
    test -f docs/architecture-diagram.mmd
    git diff --check

Use least privilege, for example contents: read.

## 4. Trigger a test run
    
    git switch -c test/ci-validation
    printf '\nCI validation test.\n' >> README.md
    git diff --check
    git add README.md
    git commit -m "test: trigger CI validation"
    git push -u origin test/ci-validation

Open a pull request. Inspect Actions tab or:
    
    gh run list --limit 10
    gh run view RUN_ID
    gh run view RUN_ID --log

Replace RUN_ID with the actual run identifier. Revert the temporary README change if not wanted.

## 5. Add a build only after application source exists
For a Maven Java app, the repository must contain pom.xml and src/. Example job fragment:
    
    build-and-test:
      runs-on: ubuntu-latest
      permissions:
        contents: read
      steps:
        - name: Checkout
          uses: actions/checkout@v4
        - name: Set up Java
          uses: actions/setup-java@v4
          with:
            distribution: temurin
            java-version: '17'
            cache: maven
        - name: Run tests
          run: mvn -B test
        - name: Package application
          run: mvn -B package

Adapt Java version and build commands. Pin third-party actions to reviewed immutable commit SHAs before production use.

## 6. Configure secrets safely
For future credentials, use repository Settings → Secrets and variables → Actions, preferably environment-scoped secrets and short-lived OIDC federation. Never write tokens in YAML, echo secret values or expose privileged secrets to untrusted pull requests.

## 7. Add artifact and deployment stages
Publish only intended artifacts with retention limits/checksums. Do not publish .env, keys, Terraform state or production configuration. Create DEV/QA/PROD environments, require production reviewers, deploy to DEV first, run smoke checks and stop promotion if health checks fail.

## 8. Troubleshoot
- No run: check event, branch and path filters and repository Actions settings.
- Permission error: inspect workflow permissions and repository policy.
- Missing file: check working directory and case-sensitive paths.
- Build error: reproduce with the same runtime and dependency versions.
- Missing secret: verify environment and secret scope without printing its value.

## 9. Close and record
    
    git status --short
    git diff --check
    gh run list --limit 10

Retain workflow run links, test outcomes and artifact identifiers. Current workflow is documentation CI, not production CD.
