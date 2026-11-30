# Supply chain, gates, and the engineer

The application source can be clean and the thing that reaches production can still be untrustworthy. A dependency can be compromised. Someone with access to the build system can swap the artifact. Supply chain security protects the path: develop, build, package, distribute, deploy.

## Three questions about an artifact

| Capability | Question | Tooling examples |
| --- | --- | --- |
| SBOM | What is inside? | Syft, Trivy. Formats: SPDX, CycloneDX |
| Signing | Did a trusted identity produce this exact artifact? | Cosign |
| Vulnerability scanning | Which known weaknesses are present? | Trivy, Grype, Snyk |

A signature does not mean the image is free of vulnerabilities. It means you can check authenticity and integrity. An SBOM does not fix a CVE. It tells you which applications contain the affected component when a new advisory appears.

### SBOM

A Software Bill of Materials is the ingredients list.

| Component | Version | Type |
| --- | --- | --- |
| Java | 21 | Runtime |
| Spring Boot | 3.x | Framework |
| Log4j | 2.x | Logging library |
| PostgreSQL JDBC | 42.x | Database driver |
| OpenSSL | 3.x | System package |

When a logging library is newly vulnerable, teams with SBOMs can list the applications that include it and decide what to patch.

### Signing and provenance

The pipeline builds an image, signs it, and records how it was built. Before production, the cluster or the production workflow checks that signature. An image that was not signed by the expected workflow is rejected, including one that someone pushed to the registry by hand.

## Security gates

Installing scanners is not the same as enforcing policy. If Trivy reports a critical finding and the pipeline continues, you have visibility and no control.

A **security gate** decides whether a change may move forward, using rules you wrote down.

Not every finding should block a deploy. A company with hundreds of old low-severity issues will stop shipping security fixes if every finding is a hard stop. Policy is risk-based.

| Finding | A reasonable decision |
| --- | --- |
| Exposed live credentials | Block, and revoke the credential |
| New exploitable critical vulnerability | Block the deployment |
| High-risk public infrastructure | Block provisioning |
| Medium severity | Investigate, follow the policy |
| Low severity | Track and remediate |
| False positive | Document why it does not apply |
| Approved exception | Allow for a limited time, with a compensating control and an expiry |

A **false positive** is a finding that is not a real problem for this system. A **false negative** is a real weakness the tool missed. Scanners need engineering judgment, review, threat modeling, and tests. They are not a complete security program.

### Policy as Code

Policy as Code writes the rules so a machine can evaluate them. For Kubernetes, a company might require:

- Containers do not run as root.
- Privileged containers are forbidden.
- Images come from approved registries.
- Production images use an immutable digest, not a moving tag.
- CPU and memory requests are set.

Kyverno and Open Policy Agent evaluate those rules on the cluster. A laptop `kubectl apply` hits the same door as the pipeline.

```mermaid
flowchart TD
  change[Terraform or manifest change] --> scan[Scan and policy check]
  scan -->|pass| apply[Provision or deploy]
  scan -->|fail| fix[Fix the configuration]
  fix --> scan
```

Treat infrastructure configuration like application code: version it, review it, test it, and scan it. A database with `publicly_accessible = true` should fail before Terraform creates it, if policy says production databases are private.

```hcl
resource "aws_db_instance" "example" {
  publicly_accessible = true
}
```

Checkov, Trivy config scanning, and KICS look for open networks, missing encryption, and excessive permissions in that kind of file.

## Two pipelines, then production

Application delivery and infrastructure delivery are separate pipelines. Both are scanned, both stop at a gate, and only a signed image that passed QA is promoted.

![Application and infrastructure security pipelines](../images/devops_app_infra_pipelines.jpg)

A financial company on Kubernetes might use GitHub for code, GitHub Actions or Jenkins for CI, Docker for packaging, Terraform for infrastructure, and Argo CD for deployment. The left side of the diagram is the application pipeline. The right side is the infrastructure pipeline. QA, the promotion gate, production controls, and runtime monitoring sit underneath both.

**Application.** Commit, then secret scan, SAST, dependency scan, compile, and tests. Build the image, scan it, generate the SBOM, sign it, push it. Update the deploy config. Argo CD deploys to QA. DAST and integration tests run. After the gates and approvals, the same image is promoted.

**Infrastructure.** A new database or node group is a Terraform change. Before apply: secret scan, IaC scan, plan, policy. A human approves. Then it is provisioned.

**After deploy.** Watch health, workload behavior, new vulnerabilities, access, and configuration drift. A fix goes back through the same controlled path. It does not get patched live and forgotten.

## What a DevSecOps engineer actually does

The job is to build the system that lets many teams deliver securely, not to hand-review every commit.

| Responsibility | Example |
| --- | --- |
| CI/CD automation | Reusable pipeline templates with the gates already in them |
| Application security | SAST and dependency scanning on every change |
| Secrets | Remove hardcoded credentials and read them at runtime |
| Infrastructure security | Validate Terraform before apply |
| Container security | Scan images and keep base images minimal |
| Kubernetes security | Admission policy for workload rules |
| Access | Narrow identities for pipelines and workloads |
| Supply chain | Signing and SBOMs |
| Vulnerability management | Investigate findings and track exceptions |
| Monitoring | Application and security alerts |
| Incident response | Investigate suspicious production activity |
| Compliance | Turn requirements into automated checks |

!!! note "Interview point"
    DevSecOps is not "we added scanners to the pipeline." Scanners without a gate, a signed artifact, and a runtime check still let a bad change through. The engineer’s output is a path that many teams can follow without reinventing the controls.
