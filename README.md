# ⚙️ GitHub Actions Templates

> Reusable CI/CD workflows for .NET, Node.js and Docker projects

## Available Workflows

| Workflow | Description |
|----------|-------------|
| `dotnet-ci.yml` | Build, test, publish .NET apps |
| `node-ci.yml` | Lint, test, build Node.js/TypeScript |
| `docker-build-push.yml` | Build & push to Docker registry |
| `swarm-deploy.yml` | Deploy to Docker Swarm via SSH |
| `self-hosted-runner.yml` | Setup & configure self-hosted runners |

## Usage

```yaml
jobs:
  deploy:
    uses: redoh/github-actions-templates/.github/workflows/swarm-deploy.yml@main
    with:
      stack-name: myapp
```

## Author

[@redoh](https://github.com/redoh) — Engineering Manager | CI/CD & DevOps
