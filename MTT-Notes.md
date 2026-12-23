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


## change to check build pipeline
## Azure DevOps configuration required outside YAML

These settings are repository/project protections and cannot be enforced by committed pipeline YAML:

1. In **Repos → Branches → main → Branch policies**, require at least one reviewer and add `eshoponweb-ci-pr` as a required Build validation policy. Configure the policy to expire on source-branch updates and block completion when validation fails. Remove direct-push permissions for contributors where your project permissions allow it.
2. In **Pipelines → Environments**, create `eshoponweb-dev`, `eshoponweb-test`, and `eshoponweb-prod`. Configure an approval/check on `eshoponweb-prod` (and restrict who may approve); grant the pipeline only the required environment permissions. Stage dependencies require Test after Dev and Prod after Test. Prod also checks that the triggering CI run came from `main`.
3. Create and authorize separate Azure Resource Manager service connections named `sc-eshoponweb-dev`, `sc-eshoponweb-test`, and `sc-eshoponweb-prod`. Scope each identity to its environment's resource group and the minimum roles needed to deploy the Bicep template and Web App package. Keep credentials inside service connections, not YAML or logs.
4. Update the non-secret resource names, subscription IDs, locations, and Web App URLs in the CD pipeline to match the provisioned environment. Put any additional sensitive application configuration in an Azure DevOps secret variable group or Key Vault-backed variable group and reference it at runtime; do not store secrets in this repository.
5. Ensure the CI pipeline definition referenced by `source: devops-poc` is the definition using `.ado/eshoponweb-ci.yml`, and that its pipeline run artifacts are retained for the CD pipeline trigger.

The verification task logs the Web App URL, HTTP status, and the `Microsoft.eShopOnWeb` page marker as deployment evidence. Confirm the checked-in resource names, service-connection names, subscription IDs, and Web App URLs match the provisioned environments before running deployment.

# Deployment options

## Azure App Service single container for only WEB (TODO)
Deployment of the Web solution works with the following settings:
![webapp container web](.images/webapp-container-web.png)
