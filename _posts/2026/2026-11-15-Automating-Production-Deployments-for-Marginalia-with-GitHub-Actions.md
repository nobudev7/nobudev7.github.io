---
layout: post
title: "Automating Production Deployments for Marginalia with GitHub Actions"
description: "Adding a cloud-agnostic GitHub Actions deployment pipeline to Marginalia—gating merges to main on backend and frontend CI checks, then rolling out Docker Compose updates over SSH."
categories: devops
tags: [devops, github, docker]
---

## Closing the Last Manual Step

Until now, shipping a change to [Marginalia](https://github.com/nobudev7/marginalia)—my self-hosted RSS reader running on Docker Compose—still ended with SSHing into the server to run `git pull` and `docker compose up -d --build`.

To remove that manual step without tying the workflow to a specific cloud provider, I added an automated production deployment workflow and documented the full pipeline in the repository.

---

## How the Pipeline Works

Every change now flows through a guarded path from pull request to production rollout:

1. **Pull request CI checks ([`.github/workflows/ci.yml`](https://github.com/nobudev7/marginalia/blob/main/.github/workflows/ci.yml)):** Opens or updates on PRs targeting `main` and runs both `Backend (Java 25 & Maven)` (`./mvnw -B test`) and `Frontend (Node 22 & Vite)` (`npm ci`, `npm run lint`, `npm run build`).
2. **Branch ruleset merge gate:** Direct pushes to `main` are blocked; both CI status checks must pass before a PR can merge.
3. **Automated rollout ([`.github/workflows/deploy.yml`](https://github.com/nobudev7/marginalia/blob/main/.github/workflows/deploy.yml)):** On merges to `main`, GitHub Actions connects to the server over SSH, fast-forwards `/opt/marginalia` (`git pull --ff-only origin main`), runs `docker compose -f compose.yaml up -d --build`, checks `docker compose ps`, and prunes dangling images (`docker image prune -f`).

---

## Key Design Choices

- **Path-filtered triggers (plus manual dispatch):** `deploy.yml` only triggers when `backend/**`, `frontend/**`, `deploy/compose.yaml`, `deploy/Caddyfile`, `deploy/mysql.cnf`, or `.github/workflows/deploy.yml` change—so documentation-only merges skip unnecessary rebuilds, while `workflow_dispatch` still allows manual runs.
- **Sequential rollout queue:** Setting `concurrency` (`group: production-deploy`, `cancel-in-progress: false`) queues overlapping merges in order instead of aborting an active deployment mid-rollout.
- **Selective rebuilds via Docker layer cache:** Because the multi-stage Dockerfiles separate dependency installation from application source, `docker compose up -d --build` rebuilds only what changed and leaves `marginalia-mysql` running uninterrupted.
- **Cloud-agnostic SSH secrets:** The workflow reads `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, and `DEPLOY_KNOWN_HOSTS` from GitHub repository secrets and cleans up temporary key files in an `if: always()` step. Moving between OCI and AWS Lightsail only requires authorizing the deploy key on the new host and updating secrets—no workflow YAML edits.

---

## Reference Documentation

Instead of repeating the ruleset settings, `ssh-keygen` / `ssh-keyscan` commands, and troubleshooting steps here, the full setup lives directly in the Marginalia repository (merged to `main`):

- [CI/CD & Automated Deployment Guide](https://github.com/nobudev7/marginalia/blob/main/docs/ci-cd-guide.md) — Branch ruleset configuration, CI job details, deploy key & GitHub Secrets setup, cloud switching, and troubleshooting.
- [Production Deployment Guide](https://github.com/nobudev7/marginalia/blob/main/docs/deployment-guide.md) — Updated Day-2 Operations section linking automated deploys alongside manual fallback commands.
- [Production Deployment Workflow](https://github.com/nobudev7/marginalia/blob/main/.github/workflows/deploy.yml) — The GitHub Actions workflow definition.
- [Repository README](https://github.com/nobudev7/marginalia/blob/main/README.md) — Index of all deployment and operations guides.
