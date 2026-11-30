# Lifecycle and CI/CD

![DevOps lifecycle from plan to monitor](../images/devops_lifecycle.svg)

The lifecycle is the path from an idea to a running service and back again through feedback. CI/CD is the automated backbone of the middle of that path.

## The eight stages

### Plan

Business needs become engineering work. "Add instant money transfer" implies application changes, infrastructure, tests, and security risks.

Tools: Jira, Azure Boards, GitHub Issues.

### Code

Developers branch, commit, and open pull requests. The history of who changed what lives in Git.

Tools: Git, GitHub, GitLab, Bitbucket.

### Build

Source becomes an artifact. A Java service might go source, then Maven, then `banking-app-v2.jar`. The same stage can produce a container image instead.

Tools: Maven, Gradle, npm, Docker.

### Test

The artifact is checked before anyone trusts it. For the bank, a customer must not transfer more than their balance. Tests include unit, integration, functional, performance, and security checks. The next section separates the first three.

### Release

A validated artifact gets a version and is stored.

```text
banking-app:v1.0
banking-app:v1.1
banking-app:v2.0
```

Tools: Nexus, Artifactory, Amazon ECR, Azure Container Registry.

### Deploy

The approved version is placed in an environment: virtual machines, containers, Kubernetes, or a managed platform.

Tools: Jenkins, GitHub Actions, Azure Pipelines, Ansible, Argo CD.

### Operate

Keep it available: scaling, backups, configuration, and incident response.

### Monitor

Watch behavior. If transfers start failing after a deploy, the signal comes back as the next plan item.

Tools: Prometheus, Grafana, Loki, CloudWatch.

## Continuous Integration

Ten developers changing one banking codebase will collide if they merge every few weeks. **Continuous Integration** means merging into a shared branch often and validating that merge automatically.

Developer A changes authentication. Developer B changes transactions. When the branches meet, automated tests check that both still work together. The point of CI is to find integration problems early, not merely to press a build button.

## Delivery and deployment are different

Both are called CD.

| | Continuous Delivery | Continuous Deployment |
| --- | --- | --- |
| Releasable state | Always, after the automated checks | Always |
| Production | A person or a business decision still approves | A change that passes the checks can go out on its own |
| Untested code | Never the goal | Never the goal |

Delivery means you *could* release at any time. Deployment means you *do* release when the pipeline is green. Many companies stay on delivery because a banking change needs a human decision even when the tests pass.

## Environments and "build once, deploy many"

Separate environments exist so an unproven change cannot reach customers directly.

```mermaid
flowchart LR
  dev[Developer] --> build[Build once]
  build --> qa[QA]
  qa --> uat[UAT]
  uat --> staging[Staging or pre-prod]
  staging --> prod[Production]
```

The artifact that passed QA is the artifact that reaches production. Environment-specific configuration, such as database URLs and secrets, is supplied outside the artifact. Rebuilding just before production can produce a different binary from the one that was tested.

| Test | What it proves | Banking example |
| --- | --- | --- |
| Unit | One function or component, alone | A function calculates a 10% fee correctly |
| Integration | Components talk to each other | Order service, payment service, and the database agree |
| Functional | The feature matches the business rule | A customer can pay and place an order |

| Environment | Purpose | Who uses it |
| --- | --- | --- |
| UAT | Does it meet the business requirement? | Clients, business users |
| Staging | Does it behave in a production-like setup? | QA, DevOps |
| Pre-prod | Last check before production | DevOps, QA, release |

A pipeline that only proves the feature works can still ship a hardcoded password, a vulnerable library, a public database, or an API that never checks authorization. That gap is why the next pages add security to the same lifecycle.

!!! tip "Build once, deploy many"
    Promote an immutable artifact. Change the configuration per environment. Do not recompile on the way to production.
