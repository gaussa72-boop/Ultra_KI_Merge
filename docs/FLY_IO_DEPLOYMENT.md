# Fly.io deployment

The repository now contains a Docker-based Fly.io deployment configuration.

## One-time Fly.io setup

1. Create a Fly.io app in the Fly.io dashboard (or with `fly apps create YOUR_UNIQUE_APP_NAME`).
2. In GitHub, open **Settings → Secrets and variables → Actions** for this repository.
3. Add repository variable `FLY_APP_NAME` with the exact Fly app name created in step 1.
4. Add repository secret `FLY_API_TOKEN` with a Fly deploy token that has access to that app.
5. Add application secrets in Fly.io, at minimum `OPENAI_API_KEY` if AI calls are to be enabled. Configure other required production values from the app's environment requirements; never commit secrets.
6. Run **Actions → Deploy Ultra KI Merge to Fly.io → Run workflow**, or push a commit to `main`.

## Runtime

- Dockerfile: repository root
- WSGI entry point: `app:app`
- Internal HTTP port: `8080`
- Health endpoint: `/health`
- Primary region: Frankfurt (`fra`)

## Verification

A successful GitHub Actions run confirms that Fly.io accepted the deployment. Then verify the app's Fly.io health check and open the assigned Fly URL. A GitHub commit or a green build alone is not proof that all separately catalogued projects have been physically merged or that every external integration works.

## Current limitation

This repository can prepare and trigger deployment, but app creation, Fly API authorization, secrets, and live deployment require the Fly.io account owner to complete the one-time authorization steps above. Do not paste API tokens into chat or commit them to Git.
