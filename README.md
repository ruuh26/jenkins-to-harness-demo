# Jenkins to Harness Migration Demo

Sample Jenkins pipeline used to demonstrate the **Pipeline Migration Agent** — an AI agent that reads a Jenkinsfile and automatically generates equivalent Harness pipeline YAML.

## Jenkinsfile Features

- Docker-based agent (node:18-alpine)
- Environment variables + Jenkins credentials
- Pipeline options (timeout, retry, timestamps)
- Multi-stage pipeline (Install → Build → Test → Deploy)
- Parallel test stages (Unit Tests, Lint, Security Scan)
- Branch-conditional deployments (develop → staging, main → production)
- Manual approval gate for production deploy
- Post-actions (success, failure, cleanup)

## Agent Dev Days Hackathon — AgentForge
