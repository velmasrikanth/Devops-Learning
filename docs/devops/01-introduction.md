# Introduction to DevOps

DevOps is how a team delivers and runs software together. It is a culture and a set of practices. Jenkins, Docker, Kubernetes, and Terraform are tools people use inside that culture. None of them is DevOps by itself.

These notes use one example throughout: an online banking application with registration, login, balance, money transfer, and transaction history. Writing the code is only one step. The company also has to test it, provision servers, install dependencies, configure the network and database, deploy it, secure it, watch it, fix production issues, and ship the next change.

## The problem: teams that do not share the outcome

Traditional companies split this work across teams with different goals.

| Team | What they optimize for |
| --- | --- |
| Development | New features, quickly |
| Testing | Finding functional defects |
| Security | Finding weaknesses |
| Operations | Keeping production stable |

A silo is a team that works mostly alone, with little shared information. Each group can finish its own job and the business can still fail.

Developers are asked to change the system. Operations is asked to keep it stable. Change can cause instability, and a product that never changes stops competing. That tension is normal. The failure mode is when nobody owns the result.

Friday evening release, then customers see errors:

- The developer says it worked on their machine.
- QA says the test cases passed.
- Operations says the production configuration was never handed over.

Everyone met a local goal. The customer still cannot transfer money. DevOps replaces that with shared ownership of the running service.

## Waterfall, Agile, then DevOps

![How software delivery evolved](../images/devops_evolution.svg)

**Waterfall** finishes large phases in order. A bank might spend six months building the full application before customers use it. If requirements change in month two, the cost of rework is high because feedback arrives late.

**Agile** ships smaller slices and learns from them:

1. Login and registration
2. Account balance
3. Money transfer
4. Transaction history
5. Notifications

Agile can still leave deployment as a bottleneck. A team can finish a feature every two weeks and then wait a month to put it in production. Development got faster. Delivery did not.

**DevOps** is the set of habits that make delivery as repeatable as development: collaboration, automation, fast feedback, and shared responsibility for production.

**DevSecOps** adds security to that same loop. It does not replace DevOps. Agile, DevOps, and DevSecOps are used together.

## What DevOps is, and what it is not

DevOps comes from Development and Operations. It is not a person who writes the application and also racks the servers.

| Name people confuse with DevOps | What it actually is |
| --- | --- |
| Jenkins | CI/CD automation server |
| GitHub | Source collaboration platform |
| Docker | Container packaging |
| Kubernetes | Container orchestration |
| Terraform | Infrastructure as Code |
| Ansible | Configuration automation |
| Prometheus | Metrics |
| AWS | A cloud platform |

A company can run Jenkins, Docker, and Kubernetes and still have poor DevOps if releases are unreliable, teams do not talk, and incidents are handled by whoever happens to be awake.

## Five principles

**Collaboration.** Development, testing, and operations work toward the product. A memory leak in production is investigated by the people who wrote the code and the people who run it.

**Automation.** Builds, infrastructure, tests, deployments, and checks that repeat should not depend on someone remembering the steps.

**Continuous feedback.** Test results, deploy results, and production behavior come back to the people who can change the code. If a release slows transfers, the team hears about it from the system, not from a ticket a week later.

**Shared responsibility.** Developers understand how the code behaves in production. Operations understands what the application needs.

**Continuous improvement.** If deploys keep failing because an environment variable is missing, the fix is an automated check, not another manual reminder.

!!! note "Interview point"
    DevOps is not "deploy as fast as possible." It is delivering software quickly and reliably. Speed without a repeatable, observable path to production just ships failures faster.

Automation does more than save time. A repeated pipeline is auditable, and it does not live in one engineer's head. Smaller, more frequent changes are also easier to understand and easier to undo than a release that contains three months of work.
