# eShopOnWeb CI/CD practical

This repository contains an ASP.NET Core e-commerce sample targeting .NET 8. The GitHub Actions implementation builds and tests the solution, then promotes one published Web App artifact through Dev, Test, and Prod.

## Build and test

Install the .NET 8 SDK, then run:

```sh
dotnet restore ./eShopOnWeb.sln
dotnet build ./eShopOnWeb.sln --configuration Release --no-restore
dotnet test ./eShopOnWeb.sln --configuration Release --no-build --no-restore
dotnet publish ./src/Web/Web.csproj --configuration Release --no-build --no-restore --output ./published
```

## GitHub Actions

`.github/workflows/eshoponweb-cicd.yml` runs CI on feature pushes and pull requests targeting `main`. It restores, builds, tests, publishes, and uploads one `web-release` artifact. A push to `main` deploys that same artifact sequentially to Dev → Test → Prod; production runs only from `main`. The deployment provisions or updates each Linux Web App on the Free (F1) plan, sets the environment and in-memory database configuration, and verifies the deployed URL.

For each GitHub Environment named `Dev`, `Test`, and `Prod`, configure these environment-scoped variables:

- `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`
- `AZURE_RESOURCE_GROUP`, `AZURE_WEBAPP_NAME`, `AZURE_LOCATION`, `AZURE_WEBAPP_URL`
- `ASPNETCORE_ENVIRONMENT`

Configure a separate Azure federated identity for each environment using subject `repo:<OWNER>/<REPO>:environment:<Dev|Test|Prod>`. Grant each identity only the permissions it needs in that environment's resource group. The workflow uses OIDC; `AZURE_CLIENT_ID` is an identifier, not a client secret. Do not add long-lived Azure credentials or app secrets to workflow files. Configure the `Prod` environment to require approval and allow deployments only from `main`.

## GitHub protection and security

Protect `main` with a ruleset or branch-protection rule requiring pull requests, at least one approval, and successful required checks. After the workflows have run, select their actual status-check names, including `Build, test, and package`, `CodeQL C# analysis`, `Secret scan (Gitleaks)`, and `Dependency review`. Require branches to be up to date if appropriate, dismiss stale approvals, and prevent bypass where repository policy allows.

The repository configures CodeQL, Gitleaks, and dependency review in `.github/workflows/`. Dependency review fails on new dependencies with a Moderate-or-higher advisory and posts a PR summary. `.github/dependabot.yml` schedules NuGet and GitHub Actions updates weekly. Gitleaks Action requires a protected `GITLEAKS_LICENSE` secret for organization-owned repositories; it is optional for personal-account repositories. Enable the dependency graph, Dependabot alerts/security updates, and available GitHub Advanced Security/code-scanning/secret-scanning protections in repository settings. Availability depends on the repository plan and permissions; workflow files alone do not prove a scan or platform feature is active.

## Evidence and review

Record successful and failing PR checks, branch rules, environment approvals, Azure OIDC/resource-group separation, scan results, and Dev/Test/Prod URLs with deployment status. Do not expose secret values. Review actual security findings and document their impact and disposition. Request Copilot review on a PR when available and record a useful finding or why a suggestion was not applicable. Copilot is advisory, not a required check or replacement for tests, scanning, or human approval. No webhook is configured.
