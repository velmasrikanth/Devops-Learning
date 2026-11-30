# DevSecOps fundamentals

A pipeline can build, test, and deploy in ten minutes and still ship a serious weakness. DevSecOps is DevOps with security built into design, coding, delivery, and operations. It is not a scanner bolted onto Jenkins at the end.

## A release that is green and unsafe

A developer changes the banking app:

- A database password is hardcoded.
- A library has a known critical vulnerability.
- Terraform exposes the database to the internet.
- The container runs with more privilege than it needs.
- An API does not check that this customer may see that account.

The build succeeds. Functional tests pass. The deploy succeeds. From a delivery view, nothing failed. From a security view, the company just automated the release of several risks.

DevOps without security controls can deliver vulnerabilities faster.

## Why late security fails

The old pattern put security near the end:

```text
Requirements → Development → Build → Functional testing → Security assessment → Production
```

Three months of work, then one week before release the security team finds that authentication and authorization were designed wrong. The fix touches architecture, code, APIs, and tests. The choice becomes "slip the date" or "ship a known problem." The later a design flaw is found, the more expensive it is.

## DevOps and DevSecOps

DevSecOps means Development, Security, and Operations. Security is part of how software is designed, built, shipped, and run, through collaboration, automation, and shared responsibility. NIST and OWASP both describe security as something that belongs throughout delivery, not only in a final assessment.

| | DevOps | DevSecOps |
| --- | --- | --- |
| Emphasis | Reliable delivery | Reliable and secure delivery |
| Who collaborates | Development and operations | Development, security, and operations |
| Testing | Functional and operational | Those, plus security |
| Automation | Build, test, deploy | Those, plus security checks |
| Gates | Build and quality | Quality, security, and compliance |
| Monitoring | Performance and availability | Those, plus security signals |
| Ownership | Shared engineering | Shared engineering and security |

A mature DevOps team may already do some of this. DevSecOps makes the responsibility explicit.

Cybersecurity is the wider field: networks, identities, and information. A cybersecurity engineer might investigate odd network traffic. A DevSecOps engineer might put container scanning in the pipeline and enforce workload policy. The roles overlap.

## Words that are not interchangeable

A house with a bad lock is a useful picture. The lock is the weakness. A burglar is the threat. Picking that lock is the exploit. The loss is the impact. Risk is how likely that is and how bad it would be. Changing the lock is remediation.

| Term | Software example |
| --- | --- |
| Vulnerability | An insecure third-party dependency |
| Threat | Someone tries to compromise the application |
| Exploit | A technique that uses that weakness |
| Impact | Unauthorized access or exposed data |
| Risk | Business damage, given exposure and likelihood |
| Remediation | Upgrade the dependency and prove the fix |

The same vulnerability is not the same risk in an internet-facing production API and in an isolated lab.

### CVE and CVSS

A **CVE** (Common Vulnerabilities and Exposures) is a public id for a known vulnerability, shaped like `CVE-YYYY-NNNNN`. Scanners match components against this catalog.

**CVSS** (Common Vulnerability Scoring System) is a standard severity score. A critical score does not mean you have been breached. Ask whether the component is actually used, whether it is exposed, whether a fix exists, and what the business impact is.

### Authentication and authorization

- **Authentication** answers "who are you?"
- **Authorization** answers "what may you do?"

A bank employee can log in and still be forbidden from approving transactions. The login succeeded. The permission check is a separate decision.

The same pair applies to humans, to applications, to pipelines, and to workloads.

### Least privilege

Give a user, app, or pipeline only the access its job needs. A Jenkins job that pushes images does not need administrator rights on the whole AWS account. If that identity is stolen, a narrow permission limits the damage.

## Shift Left and Shift Right

![Shift Left before release and Shift Right in running systems](../images/devops_shift.svg)

Read the lifecycle from left to right. **Shift Left** moves security earlier: design, coding, build, and test. **Shift Right** keeps checking after the software is running. You need both. A library that was clean on Monday can have a CVE on Tuesday.

### Shift Left example

A developer commits a database password. In a late assessment, that secret may already be in Git history, CI logs, and other copies. A pre-commit or pull-request scanner blocks it on the laptop. If it was already pushed, detecting it is not enough. The credential must be revoked or rotated.

| Stage | Security activity |
| --- | --- |
| Planning | Security requirements |
| Design | Threat modeling |
| Coding | Secure coding and secret detection |
| Pull request | Static analysis |
| Build | Dependency and image scanning |
| Testing | Application security tests |
| Provisioning | IaC scanning and policy checks |

### Shift Right

Pre-deploy checks cannot see everything:

- A new vulnerability is published after you deployed.
- Production configuration changes outside the pipeline.
- A workload starts doing something suspicious.

Runtime monitoring, fresh vulnerability scans of what is actually running, and drift detection cover that side. What production teaches the team goes back into the threat model. That closes the loop.
