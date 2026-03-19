# Backstage Templates

This repository contains reusable Backstage Scaffolder templates that the platform team can publish to the Backstage catalog. Each template has its own skeleton that is pulled in during `fetch:template` so you can customize the generated service before publishing it to GitHub.

## Quick Start

1. Point Backstage at this repository (or copy the desired template folder into your main Backstage instance under `packages/backend/src/plugins/scaffolder/`).
2. Restart Backstage so it discovers any new `template.yaml` definitions.
3. In Backstage, visit **Create > Templates**, select one of the templates below, provide the required parameters, and run the scaffolder task.
4. Watch GitHub for the repository that gets published and the follow-up automation (GitOps registration, Argo CD app, Terraform workflow, etc.).

## Template Catalog

| Template | Type | Description | Location |
| --- | --- | --- | --- |
| GitOps App with ArgoCD | Service | Creates a Dockerized microservice and registers it with Argo CD using GitOps | `templates/gitops-argocd-app` |
| Microservice with Docker & CI/CD | Service | Spins up a Node.js-style microservice with Docker and GitHub Actions | `templates/microservice-template` |
| AWS Infrastructure (Terraform) | Infrastructure | Bootstraps a Terraform repo for AWS resources and kicks off CI | `templates/aws-terraform.temp` |

### `gitops-argocd-app`

- **Parameters**: `name`, `owner`, `repoOwner`, optional `image` (default `nginx`) and `namespace`.
- **Flow**: fetches the `skeleton/` directory, publishes to GitHub, registers a `catalog-info.yaml`, then calls `argocd:create-app` to produce a live GitOps application pointing at the `k8s/` manifests in the repo.
- **Skeleton Highlights**: includes a basic `Dockerfile`, Deployment, and Service manifest (80 → 3000) that reference the Backstage template values.

### `microservice-template`

- **Parameters**: `name`, `owner`, optional `description`.
- **Flow**: fetches the microservice skeleton, publishes to GitHub (fixed `my-org` owner), and registers the repo in the Backstage catalog.
- **Next Steps**: update the generated `catalog-info.yaml`, tweak the Dockerfile, and adjust the GitHub Actions workflow before rolling out to production.

### `aws-terraform.temp`

- **Parameters**: `projectName`, `region` (default `us-east-1`).
- **Flow**: fetches the Terraform skeleton, publishes to GitHub with the `-infra` suffix, and triggers the `terraform.yml` workflow through `github:actions:dispatch`.
- **Usage Tips**: make sure GitHub Actions has the AWS credentials it needs (OIDC or encrypted secrets) before running this template so the initial apply can succeed.

## Adding or Updating Templates

1. Duplicate one of the existing template folders and edit the new `template.yaml`.
2. Point the `fetch:template` step at the new skeleton directory you want to stamp out.
3. Validate that the YAML is well-formed (for example, run `yarn backstage-cli scaffold --list`) and add tests or docs as needed.
4. Submit a PR so others can use the new scaffolder task in Backstage.
