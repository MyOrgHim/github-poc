# App modified
For architecture simplicity (and problems related to deploy SQL on free subscriptions), inmemory database option is selected.


By default, the project uses a real database. If you want an in memory database, /src/Infrastructure/Dependencies.cs line 13:

```
var useOnlyInMemoryDatabase = true;
```

# ADO Pipelines
The active code-based Web App pipeline definitions are:

- `.ado/eshoponweb-ci.yml` restores, builds, and tests the solution on pushes to `main` and `feature/*`. It publishes the Web App ZIP and Bicep template as pipeline artifacts.
- `.ado/eshoponweb-ci-pr.yml` is a dedicated restore/build/test validation pipeline with no deployment or artifact publishing. For this Azure Repos project, attach it as a **required Build validation** policy to `main`; Azure Repos does not support YAML `pr:` triggers.
- `.ado/eshoponweb-cd-webapp-code.yml` consumes the CI pipeline's `Website` and `Bicep` artifacts, deploys to Dev → Test → Prod, and verifies each deployed home page. It does not rebuild the application for any environment.
- The Web App pipeline creates or updates each Linux App Service Plan at the Free (F1) tier. Existing apps in the configured resource group are reconciled by Bicep rather than skipping infrastructure deployment. Free tier has platform limits and is intended for demos, not production workloads.
- The code deployment sets `UseOnlyInMemoryDatabase=true` in every Web App. The application honors this setting even when `ASPNETCORE_ENVIRONMENT` is `Test`, `Staging`, or `Production`, avoiding a Key Vault/SQL dependency for this in-memory POC while retaining non-development middleware.
- Before provisioning, each stage checks the service connection's subscription and whether the Web App exists in that environment's configured resource group. Bicep then creates or reconciles the app and its Free (F1) plan before the CI package is deployed. A name already claimed outside the configured target is logged with guidance to align the variable group/service-connection scope or choose a unique name. The check is scoped to the target resource group and does not require subscription-wide read access.


## change to check build pipeline
## Azure DevOps configuration required outside YAML

These settings are repository/project protections and cannot be enforced by committed pipeline YAML:

1. In **Repos → Branches → main → Branch policies**, require at least one reviewer and add `eshoponweb-ci-pr` as a required Build validation policy. Configure the policy to expire on source-branch updates and block completion when validation fails. Remove direct-push permissions for contributors where your project permissions allow it.
2. In **Pipelines → Environments**, create `eshoponweb-dev`, `eshoponweb-test`, and `eshoponweb-prod`. Configure an approval/check on `eshoponweb-prod` (and restrict who may approve); grant the pipeline only the required environment permissions. Stage dependencies require Test after Dev and Prod after Test. Prod also checks that the triggering CI run came from `main`.
3. Create and authorize separate Azure Resource Manager service connections named `sc-eshoponweb-dev`, `sc-eshoponweb-test`, and `sc-eshoponweb-prod`. Scope each identity to its environment's resource group and the minimum roles needed to deploy the Bicep template and Web App package. Keep credentials inside service connections, not YAML or logs.
4. In **Pipelines → Library → Variable groups**, create `eshoponweb-dev-config`, `eshoponweb-test-config`, and `eshoponweb-prod-config`. Add these non-secret variables to each group: `subscriptionId`, `resourceGroup`, `webAppName`, `location`, `webAppUrl`, and `aspnetEnvironment`. Give each group its own environment's values. Authorize only the CD pipeline definition that uses `.ado/eshoponweb-cd-webapp-code.yml` to use each group; don't grant access to all pipelines unless needed.
5. Store any actual credentials only in the environment's Azure service connection or a protected/Key Vault-linked secret variable group. If an app secret must be passed to the Web App, define it as a secret variable in the appropriate environment group and consume it via a task input or environment variable—never echo it or commit its value. This application currently has no additional secret setting required by the deployment YAML.
6. Ensure the CI pipeline definition referenced by `source: devops-poc` is the definition using `.ado/eshoponweb-ci.yml`, and that its pipeline run artifacts are retained for the CD pipeline trigger.

The verification task logs the Web App URL, HTTP status, and the `Microsoft.eShopOnWeb` page marker as deployment evidence. Confirm the checked-in resource names, service-connection names, subscription IDs, and Web App URLs match the provisioned environments before running deployment.

# Deployment options

## Azure App Service single container for only WEB (TODO)
Deployment of the Web solution works with the following settings:
![webapp container web](.images/webapp-container-web.png)
