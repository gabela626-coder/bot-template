# BOT_NAME

Telegram polling bot, deployed via GitOps (ArgoCD).

## Quick start

1. Create a new repo from this template
2. Replace all `BOT_NAME` with your bot name:
   ```bash
   # Linux/macOS
   find . -type f -not -path './.git/*' -exec sed -i 's/BOT_NAME/my-bot/g' {} +
   ```
3. Push to `main` — CI will build and push the image to GHCR
4. Add GitOps manifests (see `boti-gitops/apps/_template/`)
5. ArgoCD will deploy automatically

## Structure

| File | Purpose |
|---|---|
| `app.py` | Bot logic (/start + echo) |
| `Dockerfile` | Container image |
| `requirements.txt` | Python dependencies |
| `.github/workflows/build.yml` | CI: build & push to GHCR |

## Environment

| Variable | Required | Source |
|---|---|---|
| `BOT_TOKEN` | Yes | SealedSecret → envFrom |
