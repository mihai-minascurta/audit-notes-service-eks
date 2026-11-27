<img src="assets/hero.svg" alt="Audit Notes Service on EKS: a request goes from the internet to a load balancer, a pod in a private subnet, and an EBS volume" width="100%">

This is the second half of [audit-notes-service](https://github.com/mihai-minascurta/audit-notes-service). That repo tested, packaged and deployed a small note-taking app to a `kind` cluster on my laptop. This one takes the **same app, untouched**, and builds everything around it that a real cloud needs: the network, the cluster, the permissions, and the automation that creates them.

Built with Terraform, EKS, Helm and GitHub Actions.

## What gets built

<img src="assets/stack.svg" alt="Six layers built bottom to top: network, permissions, cluster, workers, add-ons, app" width="100%">

Everything is code, split into Terraform modules. I can delete it all and rebuild it the same way from scratch.

## How it runs

<img src="assets/workflows.svg" alt="Four workflows run in order when clicked: backend, bootstrap, infra, deploy. Destroy stays separate." width="100%">

Every workflow starts with a click (`workflow_dispatch`) on purpose. Infrastructure on AWS costs real money, the steps only work in this order, and I wanted to watch each one on its own.

In a real setup, `infra` would run on merge with an approval step, `deploy` would run on every new image, and `destroy` would stay manual.

## What I left out

This repo does not build the image. `deploy` pulls the one that `audit-notes-service` already published to GHCR and installs it with Helm. One pipeline for the app, one for the infrastructure, the same split most teams use.

## Why I built it

I'm learning to become a DevOps engineer, so I took an app that worked locally and made it run on infrastructure I had to build and fix myself.

Three parts fought back:

- **ALB Controller:** wrong roles, policies missing pieces, a role not linked to the right service account.
- **EBS CSI driver:** volumes stuck in `Pending`, pods that could not attach a volume.
- **IAM:** it works, but I do not have full intuition for IRSA (how a pod gets an AWS role) or for GitHub OIDC.

I used AI help to debug these, to find where a permission was wrong, not to write the infrastructure for me.

## Layout

```text
├── helm/              chart for the app (deployment, service, ingress, pvc)
├── terraform/
│   ├── environments/  backend, bootstrap, dev
│   └── modules/       networking, iam, cluster, workers, ebs-csi, alb-controller, github-actions
├── tests/             tests for the app
└── workflows/         backend, bootstrap, infra, deploy, destroy
```
