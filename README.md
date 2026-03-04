# GitHub Actions Repository (action-repo)

This repository is configured to send webhook events to the webhook-repo endpoint when you push code or create/merge pull requests.

## Quick Setup

**Important**: GitHub webhooks are configured through the GitHub UI, not through code files.

See [WEBHOOK_SETUP.md](WEBHOOK_SETUP.md) for detailed step-by-step instructions.

## Webhook Configuration Summary

1. Go to Repository Settings → Webhooks → Add webhook
2. Set Payload URL: `http://<your-server>:5000/webhook`
3. Set Content type: `application/json`
4. Select events: Pushes and Pull requests
5. Save webhook

## Testing Events

### Push Event
```bash
git add .
git commit -m "Test push"
git push origin main
```

### Pull Request Event
```bash
git checkout -b test-branch
git push origin test-branch
# Then create PR on GitHub
```

### Merge Event
- Merge any Pull Request from GitHub UI

## View Events

Visit `http://localhost:5000` to see all events in the dashboard.
