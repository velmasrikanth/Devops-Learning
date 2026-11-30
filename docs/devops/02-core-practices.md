# Core DevOps practices

The principles on the previous page describe how a team should work. These practices are how that shows up in real infrastructure. The banking application is still the example. Later modules go deep on each tool. This page is the mental model.

| Practice | What it automates | Stage | Common tools |
| --- | --- | --- | --- |
| Infrastructure as Code | Creating cloud infrastructure | Deploy, operate | Terraform, OpenTofu, CloudFormation, Bicep, Pulumi |
| Configuration management | Making servers match a known setup | Deploy, operate | Ansible, Chef, Puppet, Salt |
| Containerization | Packaging the application | Build, release | Docker, Podman, containerd, Buildah |
| Container orchestration | Running and scaling many containers | Deploy, operate | Kubernetes, EKS, AKS, GKE, OpenShift |
| GitOps | Applying and reconciling what Git says should run | Release, deploy | Argo CD, Flux |
| Monitoring and observability | Noticing a problem and explaining it | Monitor | Prometheus, Grafana, Loki, ELK, Jaeger, OpenTelemetry |

For the bank: Terraform creates the cluster and database, CI packages a container image, Argo CD deploys it from Git, Kubernetes keeps it running, and Prometheus plus Grafana show whether transfers are healthy.

## How infrastructure changed

Every application needs compute, storage, a network, and an operating system. Each generation fixed the pain of the one before it.

| Stage | What it solved | What was still hard |
| --- | --- | --- |
| Physical servers | A dedicated machine per application | Weeks to buy and rack, poor utilization, all manual |
| Virtual machines | Several servers on one host, created in hours | A full OS per VM, still created by hand |
| Cloud | Servers, databases, and load balancers on demand, paid for use | Environments drift when anyone can click |
| Containers | The app plus its libraries, same on a laptop and in production | Running hundreds of them safely |

Physical servers were often 10–15% busy outside peak. Virtualization (VMware, KVM) raised utilization, but each VM still boots a full operating system. Cloud APIs removed the purchase order. Containers share the host kernel, start in seconds, and stay small because they do not carry a guest OS.

The last column is the reason the next practices exist. Cloud sprawl led to Infrastructure as Code. Lots of containers led to orchestration.

## Infrastructure as Code

The banking app needs, in each environment, a network, two application servers, a load balancer, PostgreSQL, and security rules.

Clicking through a console works once. It fails as a habit:

- Dev, QA, staging, and production take hundreds of manual steps.
- One missed setting makes environments differ. That difference is **configuration drift**.
- Console clicks have a weak review trail.
- Rebuilding after a failure depends on memory.

Infrastructure as Code describes the desired resources in files, stores them in Git, reviews them in a pull request, and lets a tool create them.

```hcl
resource "aws_instance" "banking_app" {
  ami           = "ami-0abc1234"
  instance_type = "t3.medium"
  count         = 2
  tags = {
    Name        = "banking-app"
    Environment = "production"
  }
}
```

1. **Write** the desired resources.
2. **Plan.** The tool shows what it will create, change, or destroy (`terraform plan`).
3. **Review** the change like application code.
4. **Apply** and record the current state (`terraform apply`).

This style is **declarative**: you say "two application servers," not the click path. If one server disappears, the next run restores the declared state.

A new staging environment that matches production is the same code with smaller instance sizes, created in under an hour instead of two days of clicking.

## Configuration management

A server that exists is not ready. The banking hosts need Java, a specific Nginx config, users, folders, environment settings, log rotation, and hardening. Two servers can be done by hand. Fifty servers will drift.

| Activity | Question it answers | Typical tool |
| --- | --- | --- |
| Provisioning | Does the server, network, or database exist? | Terraform |
| Configuration | What is installed and how is it set up inside? | Ansible |

```yaml
- name: Prepare banking application servers
  hosts: app_servers
  become: true
  tasks:
    - name: Install Java
      apt:
        name: openjdk-17-jdk
        state: present
    - name: Ensure Nginx is running
      service:
        name: nginx
        state: started
```

**Idempotency** means running the playbook ten times matches running it once. If Java is already installed, the task reports no change. **Consistency** means QA, staging, and production get the same definition.

When a security team must disable an outdated SSH setting on 200 servers, one reviewed playbook does it and reports which hosts changed.

On container platforms, most of this configuration moves into the image. Configuration management remains important for virtual machines, base hosts, and network devices.

## Containerization

"It works on my machine" is usually an environment mismatch. The laptop has Java 17. QA has Java 11. The code did not change. The surroundings did.

A **container image** packages the application with the runtime, libraries, and start configuration. The same image runs on a laptop, a test server, and in production.

| Term | Meaning |
| --- | --- |
| Dockerfile | Instructions: base image, files to copy, start command |
| Image | The built, read-only package, such as `banking-app:v2.0` |
| Container | A running instance of an image |
| Registry | Where images are stored: Docker Hub, ECR, ACR, Nexus |

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/banking-app.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

| | Virtual machine | Container |
| --- | --- | --- |
| Includes | Full guest operating system | Application and its dependencies |
| Typical size | Gigabytes | Megabytes |
| Start | Minutes | Seconds |
| Isolation | Separate kernel | Process isolation, shared kernel |

CI builds `banking-app:v2.0` once. QA, staging, and production run that image. Only environment-specific settings, such as the database URL, change. That is **build once, deploy many**.

## Container orchestration

One container on one server is easy. Production is accounts, payments, notifications, and authentication, each with several copies.

- A container dies at 3 a.m. Who restarts it?
- Salary day triples traffic. Who adds copies, and where?
- A server dies. Who moves its work?
- How does a new version replace the old one without downtime?
- How do services find each other when containers move?

An orchestrator deploys, scales, heals, and connects containers across a **cluster**. Kubernetes is the usual choice. You declare the desired state, and the cluster keeps correcting reality toward it.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: payments
          image: payments:v1.4
```

- **Self-healing.** A dead container or node is replaced.
- **Scaling.** Replica count can follow CPU or traffic. Payments might go from 3 copies to 10 on salary day and back down in the evening.
- **Rolling updates and rollbacks.** New versions replace old ones gradually, and the previous version can be restored.
- **Service discovery and load balancing.** A stable name fronts the healthy copies.
- **Configuration and secrets.** Settings and credentials are supplied separately from the image.

## GitOps

Kubernetes manifests describe what should run. The weak way to apply them is `kubectl apply` from a laptop or from a pipeline that holds powerful cluster credentials. Manual edits then go unnoticed.

**GitOps** makes Git the source of truth. A controller inside the cluster pulls that desired state and reconciles.

1. A developer merges application code.
2. CI builds `banking-app:v2.1` and pushes it to the registry.
3. The image tag is updated in a configuration repository.
4. Argo CD sees the Git change and syncs the cluster.
5. If someone edits the cluster by hand, Argo CD sees the drift and can restore Git.

| Principle | What it means |
| --- | --- |
| Declarative | Desired state is files, not a runbook in someone's head |
| Versioned | Every change is a commit: who, when, why |
| Pulled | The cluster pulls from Git. The pipeline does not need standing admin access |
| Reconciled | Differences between Git and the cluster are corrected continuously |

If `v2.1` misbehaves, reverting the config commit is the rollback. Argo CD moves the cluster back to `v2.0`, and the history stays in Git.

## Monitoring and observability

Deploying is not the end. The team needs to know whether customers can log in and transfer money, and whether something is about to fail.

**Monitoring** answers "is something wrong?" You choose signals in advance (CPU, memory, error rate, latency), put them on dashboards, and alert when they cross a line.

**Observability** answers "why is it wrong?" You can explain unexpected behavior from the data the system emits.

| | Monitoring | Observability |
| --- | --- | --- |
| Question | Is something wrong? | Why is it wrong? |
| Method | Known metrics, dashboards, alerts | Explore metrics, logs, and traces together |
| Best for | Failures you already anticipated | Failures you did not predict |
| Example | Alert when the transfer error rate exceeds 2% | Follow one failed transfer across five services |

The three pillars:

- **Metrics** are numbers over time: requests per second, error rate, CPU, latency.
- **Logs** are timestamped events: "Payment failed for transaction 48213: database timeout."
- **Traces** follow one request through services and show where the time went.

At 7:40 p.m. the transfer error rate jumps from 0.1% to 6%. That alert is monitoring. A trace shows eight seconds waiting on the fraud-check service. Its logs show database timeouts that started after a config change. That explanation is observability.

Teams also turn this data into a service level objective, for example "99.9% of transfers succeed," and use it to decide whether a release is healthy.

Common tools: Prometheus and Grafana for metrics and dashboards, Loki or ELK for logs, Jaeger or Tempo for traces, OpenTelemetry to collect them, and hosted platforms such as Datadog, New Relic, CloudWatch, and Azure Monitor.
