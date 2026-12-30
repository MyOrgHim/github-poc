---
name: cicd-review
description: Review GitHub Actions and Azure DevOps pipeline changes for secure CI, environment-separated deployment, and release-gate correctness.
---

# CI/CD pipeline review

When asked to review a pipeline change, inspect the complete affected workflow and its related deployment template, environment configuration references, and documentation. Report actionable findings with file and line references; do not claim a portal feature is enabled without evidence.

## Review checklist

1. **Permissions and identity**
   - Check workflow and job `permissions`; grant only what each job needs.
   - Require GitHub OIDC (`id-token: write`) only in Azure deployment jobs.
   - Confirm Dev, Test, and Prod each reference a distinct federated identity/service connection scoped to that environment's resource group.
   - Reject committed client secrets, tokens, publish profiles, connection strings, or credentials. Check that commands do not print secret values.

2. **CI, artifacts, and required checks**
   - Confirm pushes to feature branches and pull requests targeting `main` run restore, build, and relevant tests.
   - Ensure the required PR check is a stable named CI job and failures block merge through branch protection/rulesets.
   - Confirm the build publishes one immutable artifact and every deployment downloads that same artifact rather than rebuilding.

3. **Environment separation and deployment gates**
   - Confirm Dev → Test → Prod dependencies enforce successful prior deployments.
   - Check every stage uses its own environment variables, Azure identity, resource group, and Web App.
   - Verify production is limited to `main` or an explicitly approved release and has an approval/protection gate.
   - Confirm deployment verification requests each configured Web App URL and records a meaningful success/failure result.

4. **Security controls**
   - Check CodeQL, secret scanning, and dependency review triggers and least-privilege permissions.
   - Treat Copilot findings as advisory; they do not replace tests, scanning, or human approval.
   - Distinguish repository YAML configuration from GitHub settings that require portal evidence, including Advanced Security, Dependabot alerts/security updates, and branch rules.

5. **Findings**
   - Prioritize exploitable or merge-blocking issues, explain impact, and suggest the smallest safe fix.
   - State when a concern is not applicable and why.
   - Do not invent scan results, approvals, or deployment evidence.
