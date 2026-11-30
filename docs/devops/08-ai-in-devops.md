# AI in DevOps and DevSecOps

AI can speed up repetitive engineering work. It does not replace the judgment those notes are about: whether infrastructure is safe, which permission to grant, whether a deploy should proceed, and what a production change will do.

Anything an assistant generates — a pipeline, a Terraform file, a shell command — is reviewed before it runs.

## Where it helps

**Delivery work.** Draft a pipeline, summarize a long failed log, suggest why a deploy broke, or review an infrastructure change. Reading hundreds of lines of CI output is a good use. Applying the suggestion without reading it is not.

**Security work.** A scanner can return 500 findings. An assistant can group repeats, explain a remediation, and help prioritize. It does not replace the scanner, the gate, or the policy. An engineer still decides what is a true positive and what may ship.

**Operations.** AIOps uses AI on operational data, for example to correlate a burst of alerts that are really one database failure. That is different from asking a chatbot to write a workflow.

## Roles that sound similar

| Name | Purpose | Example |
| --- | --- | --- |
| AI for DevOps | Help with engineering tasks | Draft a CI workflow |
| AI for DevSecOps | Help with security engineering | Summarize a vulnerability report |
| AIOps | Apply AI to IT operations | Correlate production alerts |
| MLOps | Deliver and run machine learning systems | Deploy a fraud-detection model |
| LLMOps | Run applications that use a large language model | Monitor an internal assistant |
| Agentic AI | Pursue a goal across several tool calls | Investigate a failed deployment |
| MCP | A standard way for an assistant to reach tools and context | Connect an assistant to GitHub or Kubernetes |

MLOps and LLMOps are about operating models and model-backed products. They are not a new name for DevOps. A fraud model still needs the same pipeline ideas: versioned artifacts, a promotion path, monitoring, and a way back.

Agentic tools can call Git, the cluster, and the cloud. That is useful and it is a new identity. Least privilege applies to the agent the same way it applies to Jenkins. An assistant that can `terraform apply` to production with a standing admin role is a larger risk than the toil it removed.

## What does not go away

AI can draft the Terraform for the banking database. The engineer still has to decide:

- Is the database private?
- Is storage encrypted?
- Is the pipeline identity limited to this account and this environment?
- Does the change match what was reviewed?
- What happens to in-flight transfers if this rolls out badly?

AI also adds its own problems: sensitive data pasted into a prompt, prompt injection, and agents with too much access. Those are security requirements, not a reason to skip the fundamentals.

The same feedback loop still holds. Production tells you what the threat model missed. An assistant can summarize that incident. The team still updates the requirement, the test, and the policy.

!!! note "How to use this section"
    Use an assistant to draft and to explain. Keep the gate, the signature check, and the rollback decision with the engineer who can be accountable for production.
