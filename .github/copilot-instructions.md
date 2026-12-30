# Copilot instructions for eShopOnWeb

## Project context

This repository is an ASP.NET Core e-commerce sample. The solution targets .NET 8, and the deployable Web app is `src/Web/Web.csproj`. Azure DevOps pipelines live in `.ado/`; GitHub Actions workflows live in `.github/workflows/`.

## Build and test

Use the .NET 8 SDK:

```sh
dotnet restore ./eShopOnWeb.sln
dotnet build ./eShopOnWeb.sln --configuration Release --no-restore
dotnet test ./eShopOnWeb.sln --configuration Release --no-build --no-restore
dotnet publish ./src/Web/Web.csproj --configuration Release --no-build --no-restore --output ./published
```

## Coding expectations

- Follow the existing C# style, project layout, and central package management in `Directory.Packages.props`.
- Keep changes focused and add targeted tests for behavior changes.
- Do not add credentials, tokens, connection strings, or secret values to code, YAML, examples, or logs.
- Keep environment-specific values in protected platform environment configuration; use GitHub OIDC for Azure authentication.

## Pipeline and security review checklist

For workflow or pipeline changes, verify:

- Triggers cover feature pushes and PRs targeting `main`; required PR checks have stable, clear job names.
- Permissions are least-privilege. Azure deployment jobs request `id-token: write` only where OIDC login is used.
- Dev, Test, and Prod use separate GitHub Environments, environment-scoped Azure federated identities, resource groups, and Web Apps.
- A single CI artifact is promoted unchanged through Dev → Test → Prod; deployments do not rebuild application bits.
- Test depends on successful Dev, Prod depends on successful Test, and Prod is restricted to `main` with an environment approval gate.
- Secret values remain in protected secret stores, never appear in logs, and are not replaced by repository-wide credentials.
- CodeQL, secret scanning, dependency review, and human approval are treated as separate controls; Copilot review is assistance, not a required security check.
- Deployment verification checks the actual environment URL and reports status without printing sensitive configuration.
