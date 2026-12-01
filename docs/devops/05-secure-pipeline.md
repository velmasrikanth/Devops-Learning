# The secure pipeline

This is the Module 1 picture turned into a delivery path. The sample project is a Node.js and React app with MySQL. QA runs on Amazon EKS. Production receives the same image after a gate. It does not get a fresh build.

The same diagram is shown in four parts so the labels stay readable. Read them from top to bottom.

![1. Plan and code, then the pull request that starts the QA pipeline](../images/devops_qa_pipeline_1.png)

![2. QA pipeline, from the secret scan through DAST](../images/devops_qa_pipeline_2.png)

![3. QA environment and the promotion gate](../images/devops_qa_pipeline_3.png)

![4. Production pipeline, production environment, and operations](../images/devops_qa_pipeline_4.png)

The notes below follow those four parts: plan and code, the QA pipeline, the QA environment, the promotion gate, production, and operations.

Parts 0 through C are Shift Left. Parts E and F are Shift Right. Inside the QA pipeline, jobs in one group can run in parallel. An arrow means the next job waits.

```mermaid
flowchart TD
  plan[Plan and code] --> qaPipe[QA pipeline on push to qa]
  qaPipe --> qaEnv[QA on EKS]
  qaEnv --> gate[Promotion gate]
  gate --> prodPipe[Production pipeline verifies the same digest]
  prodPipe --> prodEnv[Production]
  prodEnv --> operate[Operate and feed back]
```

## Part 0 — Plan and code

**Threat modeling.** Before the feature is built, ask what can go wrong and which control prevents it. For a transfer, one threat is a caller changing the source account id in the request. The control is to take the account from the logged-in session, not from the body. Scanners do not find this class of design mistake.

**Security requirements.** Write them on the ticket with the other requirements: HTTPS everywhere, MFA for transfers, no credentials in code, containers do not run as root. If it is not written down, it will not be built or tested.

**Pre-commit secret scan.** Gitleaks runs on the laptop at `git commit` and blocks a password, key, or token. Once a secret reaches GitHub it is in history and must be rotated. Stopping it locally is the cheap fix.

**Branch protection.** On `qa` and `main`: no direct pushes, at least one approval, required checks, and code owners for workflows and manifests. One person cannot change production alone. That is least privilege applied to Git.

## Part 1 — Three branches

| Branch | Role |
| --- | --- |
| `feature/*` | Daily work |
| `qa` | The version under test |
| `main` | Production |

A pull request into `qa` is reviewed. The merge pushes `qa` and starts the QA pipeline.

```yaml
on:
  push:
    branches: [qa]
```

## Part A — QA pipeline

| Step | What it does | Why it is here |
| --- | --- | --- |
| A1 Gitleaks | Scans the repo and its history for secrets | Nothing else matters if a secret already leaked. Catches a skipped pre-commit hook |
| A2 Checkov and Trivy, in parallel | Checkov reads Terraform, Kubernetes manifests, and the Dockerfile. Trivy scans npm dependencies | Independent scans should not wait on each other |
| A3 Lint | Style and common mistakes | Fast feedback before heavier jobs |
| A4 Tests | The app still works, including "one user cannot read another user's data" | Functional proof, including an authorization check |
| A5 SonarQube and client build | SAST for issues such as SQL injection, plus the React build | Quality gate and the frontend artifact |
| A6 Security gate | Policy in Git decides pass or fail | Scanners that only print a report do not enforce anything |
| A7 Docker | Build, Trivy image scan, SBOM, Cosign signature, provenance, push | From here the image is referenced by digest |
| A8 QA manifest | Commit the new digest with `[skip ci]` | Git shows what QA should run |
| A9 Deploy | GitHub proves itself to AWS with OIDC and a short-lived token | A QA-only role can deploy only to the `qa` namespace |
| A10 DAST | OWASP ZAP against the running QA app | Finds issues visible only at runtime, such as missing headers |

The gate in this project blocks a leaked secret, any CRITICAL vulnerability, any HIGH vulnerability that has a fix, and a failed SonarQube quality gate. HIGH findings with no fix yet are warned and tracked. An exception lives in a reviewed file with a reason and an expiry date.

```bash
trivy fs --exit-code 1 --severity CRITICAL .
```

`--exit-code 1` fails the job. A report that does not fail the job is visibility without enforcement.

A7 runs in order inside one job: build the image, scan it, list every package in an SBOM, sign it so later stages can prove this pipeline built it, attach provenance that records how it was built, and push it. The digest cannot silently point at different content later.

A9 does not store AWS keys in GitHub. OpenID Connect exchanges the workflow identity for a short-lived credential. The role cannot touch production.

DAST runs against QA only. Pointing an active scanner at production can hurt customers.

## Part B — QA environment

Traffic goes Route 53 (DNS) → ACM certificate (HTTPS) → the load balancer from the Kubernetes Ingress → `nodejs-app` pods in the `qa` namespace. MySQL is QA-only. The password comes from a Kubernetes secret that is filled from AWS Secrets Manager.

**Kyverno admission policies** run at the API server. Every create is checked, including a `kubectl` from a laptop that skipped the pipeline:

- Only images signed by this GitHub workflow may run.
- Containers must not run as root.
- Every container must set CPU and memory limits.

Testers then run functional and regression checks on the QA URL and sign off.

## Part C — Promotion gate

Promotion is a reviewed pull request to `main` that points the production manifest at the **tested** image. Before approval: QA sign-off, and a security sign-off with no open CRITICAL findings, DAST results reviewed, and accepted risks written down.

## Part D — Production pipeline

Production does not rebuild and does not rescan what QA already scanned. It pulls by digest, verifies the Cosign signature, retags the same content as `prod-<sha>`, pushes, updates the production manifest, and deploys with a **different** IAM role through OIDC.

A compromised QA workflow therefore cannot deploy to production. The identity that deploys to QA is not the identity that deploys to production.

## Part E — Production environment

Production mirrors QA with its own domain, database, and secrets, and the same admission rules.

**Falco** watches what containers do while they run. A shell opening inside the app container is suspicious. Every check before deploy would miss it, because the image was fine until something executed inside it. Pipeline checks plus admission policy plus runtime detection are defense in depth.

## Part F — Operate

| Activity | What it catches |
| --- | --- |
| Prometheus, Grafana, OpenTelemetry | Metrics, dashboards, alerts, and traces from the app to MySQL |
| Continuous vulnerability scanning | Newly published CVEs in images that are already running. The fix goes through the normal pipeline |
| Drift detection | A live environment that no longer matches Git |
| Incident response | Contain, rotate exposed secrets, fix, redeploy, review |
| AI-assisted triage | Summaries and grouping. An engineer still decides |
| Feedback | Production updates the threat model, the requirements, and the policies |

## What each control inspects

These checks complement each other. No single one covers design, code, dependencies, images, and a running app.

| Mechanism | What it checks | When | Example tool |
| --- | --- | --- | --- |
| Threat modeling | Design and architecture | Planning | STRIDE and similar frameworks |
| Secret scanning | Exposed credentials | Commit and CI | Gitleaks, TruffleHog |
| SAST | Source code patterns | Code and build | SonarQube, Semgrep, CodeQL |
| SCA | Third-party dependencies | Build | Trivy, Snyk, Dependency-Check, Dependabot |
| IaC scanning | Terraform, manifests, Dockerfiles | Before provision or deploy | Checkov, Trivy, KICS |
| Image scanning | OS packages and contents of the image | After the image build | Trivy, Grype |
| DAST | Behavior of a running app | After deploy to a test environment | OWASP ZAP |
| Admission policy | What the cluster is willing to run | At the API server | Kyverno, OPA |
| Runtime detection | What a container does after it starts | Production | Falco |

SAST reads code and misses a lot of business logic. SCA reads the dependency list and misses the operating system packages inside the image. Image scanning sees those packages and still cannot see a missing authorization check at runtime. DAST sees some of that behavior and cannot see a secret sitting in Git history. That is why the pipeline runs all of them.

Secret **scanning** finds credentials that should not be in Git. Secret **management** (Vault, AWS Secrets Manager, Azure Key Vault) stores credentials and hands them to the workload. They are different jobs.
