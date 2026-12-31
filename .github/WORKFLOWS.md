# GitHub Actions Workflows

This repository uses GitHub Actions for continuous integration and releases.

## Workflows

### 1. CI (`ci.yml`)

**Trigger:** Push to `main` or `develop`, Pull Requests

**Purpose:** Validate code quality and ensure plugin builds correctly

**Jobs:**

- **Lint & Format Check**: Runs ESLint and Prettier
- **Type Check**: Validates TypeScript types
- **Test**: Runs unit tests and generates coverage reports
- **Build**: Builds the plugin and uploads artifacts

**Configuration:** No secrets required

---

### 2. Release (`release.yml`)

**Trigger:** Push to `main` branch

**Purpose:** Automated semantic versioning and releases

**Process:**

1. Runs tests and builds plugin
2. Analyzes commits to determine version bump
3. Creates release notes
4. Publishes GitHub Release (if semantic-release is configured)

**Note:** This workflow uses semantic-release. For manual releases with .fig files, use `./scripts/release.sh` instead.

**Required Secrets:**

- Uses default `GITHUB_TOKEN` (already available)

---

## Setup Instructions

### 1. Repository Settings

No additional configuration needed for basic workflows. All workflows use the default `GITHUB_TOKEN` which is automatically provided by GitHub Actions.

---

## Workflow Outputs

### CI Workflow

**On Success:**

- All checks pass
- Build artifacts uploaded (retained for 7 days)
- Coverage report uploaded to Codecov (if configured)

**On Failure:**

- Workflow fails
- PR checks marked as failed
- Details available in workflow logs

---

## Troubleshooting

### Rate Limiting

GitHub Actions has rate limits for API calls. If you hit limits:

- **Scheduled workflows**: Limited to 1000 API requests per hour per repository
- **Manual workflows**: Shares same limit

If rate limited:

- Wait for the limit to reset (usually 1 hour)

---

## Monitoring

### Workflow Status

Check workflow health regularly:

```bash
# List recent runs
gh run list --limit 10

# View specific workflow
gh run list --workflow=ci.yml

# Watch workflow in progress
gh run watch <run-id>
```

### Email Notifications

GitHub sends email notifications for workflow failures by default. Configure at:

- Settings → Notifications → GitHub Actions

---

## Cost Considerations

GitHub Actions minutes:

- **Free tier**: 2,000 minutes/month for private repos
- **Public repos**: Unlimited (this repo)

Current workflows usage estimate:

- CI workflow: ~5 minutes per run

**This repo is public, so all workflows are free! ✅**

---

## Further Reading

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Security Best Practices](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
