# Deployment strategies

A deployment strategy is the plan for replacing the version users have with the version you just built. Building the image is the smaller problem. The job is to put the new version in front of people without an outage, and to get back quickly if it is wrong.

No strategy is best in the abstract. Compare four things:

| Tradeoff | Question |
| --- | --- |
| Downtime | Does anyone see an error during the switch? |
| Blast radius | If the new version is broken, how many users hit it before you notice? |
| Rollback speed | How fast can you return to the last good version? |
| Cost and complexity | Extra servers, a smarter load balancer, monitoring, and skill |

**Deploy** means the new code is running on servers. **Release** means users can reach it. In a basic setup those happen together. Canary, blue-green, shadow, and feature flags separate them. You can deploy on Tuesday, test quietly, and release on Thursday, or release to 5% first.

![From recreate to canary and feature controls](../images/devops_strategies.svg)

Four words used below:

- **Server** — a machine running a copy of the application. Real systems use several.
- **Version** — v1 is what runs today. v2 is the new one.
- **Load balancer** — sits in front and chooses a server. Most strategies work by changing that choice.
- **Health check** — an automatic test, such as "does the home page respond?", before the load balancer sends users.

The pictures use plain servers. The same seven ideas apply later on Kubernetes. The tools change. The tradeoffs do not.

## Recreate

Stop every server on v1, then start them all on v2. There is a gap where nothing serves traffic. Only one version runs, which is simple, and the gap is a real outage.

1. Stop v1 on every server.
2. Users see an error or a maintenance page.
3. Install and start v2.
4. After health checks pass, users return.

An internal reporting tool on 4 servers is used only in office hours. Saturday night the team stops all 4, installs the new version, and starts them. A second reason to choose recreate: the new version needs a database change that v1 cannot use. Running both at once was never an option.

| Pros | Cons |
| --- | --- |
| Easiest to understand | Downtime on every release |
| No extra servers | Returning to v1 is another outage |
| One version, so no compatibility puzzle | A bad v2 hits every user |

Use it when a short outage is acceptable: dev and test, internal tools, a maintenance window, or a change where two versions cannot coexist.

## Rolling update

Upgrade a few servers at a time. Some servers are always serving. No extra fleet, no planned downtime. This is the usual everyday strategy.

Four servers, all on v1:

1. The load balancer stops sending users to server 1.
2. Server 1 moves to v2 and passes its health check.
3. Users may reach it again.
4. Repeat for servers 2, 3, and 4.

During the rollout both versions serve real users. v1 and v2 must work side by side, including against the same database.

Batch size is a choice. One server at a time is safest and slowest. With 10 servers, upgrading 2 at a time leaves 8 serving. Some teams add 2 extra servers first so capacity never drops.

An orders service on 10 servers rolls a bugfix 2 at a time. After 4 servers are on v2, failed orders rise. The team stops and puts v1 back on those 4 before most customers are affected.

Rollback is another rolling update in reverse. It works, and it takes about as long as the rollout.

| Pros | Cons |
| --- | --- |
| No downtime | Both versions must be compatible |
| Little or no extra capacity | Rollback is slow |
| Easy to automate | You do not choose which users get v2 |
| | A bad version reaches more users as it proceeds |

## Blue-green

Two full production environments. Blue serves everyone on v1. Green gets v2, is tested on a private address, then the load balancer sends everyone to green in one change. Blue stays up. Pointing back at blue takes seconds.

A checkout service on 5 blue servers gets 5 green servers for the release. Testers finish a checklist on the private address. At 22:00 the load balancer switches. Twenty minutes later a rounding bug shows up. The balancer points back at blue and customers are on the old version within seconds. The bug is fixed on Monday.

Blue and green usually share one database. If v2 changes the schema in a way v1 cannot read, switching back breaks the application. Database changes have to be backward compatible. The expand/contract pattern is below.

| Pros | Cons |
| --- | --- |
| No downtime | About double the servers during the release |
| Rollback is instant | Database changes need a plan |
| v2 is tested on real production machines first | Everyone moves at once, so a missed bug hits everyone |
| Only one version serves users | A user mid-request can be interrupted at the switch |

Use it when fast rollback matters more than the extra cost: payments, checkout, login.

## Canary

Send a small share of real traffic to v2, watch it, and increase the share only if it looks healthy. The name comes from miners who carried a canary because it reacted to bad air first. Your first 5% of users play that role.

1. Run v2 on a small set of servers beside v1.
2. Send about 5% of users to v2.
3. Compare errors, latency, and a business number such as successful orders.
4. If healthy: 5% → 25% → 50% → 100%.
5. If worse at any step: send everyone back to v1. That is an abort.

A rolling update also runs two versions, but it just walks forward. A canary adds a chosen percentage, a pause to look at numbers, and a rule for continuing. Many teams let the tool abort without a person pressing a button.

A food-delivery search feature goes to 1 of 20 servers, 5% of searches. After 10 minutes v2 is much slower. Abort. Only 5% of users saw it, for a few minutes. After the fix, the next attempt stays healthy through 25%, 50%, and 100%.

| Pros | Cons |
| --- | --- |
| Few users affected if v2 is bad | The load balancer must split by percentage |
| Real users and real traffic | Needs monitoring and a definition of healthy |
| Rollback can be automatic | Both versions must be compatible |
| Confidence grows in steps | The release takes longer |

## A/B testing

Two stable versions run at once so the business can measure which performs better. It looks like a canary on a diagram. The question is different. Canary asks "is this safe?" A/B asks "is this better?"

| | Canary | A/B testing |
| --- | --- | --- |
| Question | Is the new version safe? | Which version produces better results? |
| Who gets it | A percentage of traffic | A chosen group, and the same person stays on the same version |
| Duration | Minutes to hours | Days to weeks |
| Numbers | Errors, speed, health | Sales, sign-ups, clicks, time spent |
| Owner | Engineering | Product and engineering |

Routing can use country, device, a cookie, or a stable random choice. The same user should not flip between versions.

A store tests one-page checkout against a three-step checkout for two weeks. Half of returning customers see the new flow and complete more purchases, so it becomes the default.

A/B testing is not, by itself, a safety mechanism for a broken release. Both versions are already expected to work.

## Shadow

A copy of real production traffic is sent to v2. Users only receive the answer from v1. v2's answer is discarded or logged. Users are unaffected even if v2 crashes.

Use this before a real release, often followed by canary or blue-green. It is how a team checks a rewrite under real volume.

The warning: shadow traffic is real traffic. "Save this order," "charge this card," or "send this email" will happen twice if v2 performs the action. Point v2 at its own data and turn payments and email off, or mirror read-only requests.

A travel company rebuilds a price calculator. For a week, half of the real price requests are copied. Engineers compare each new price with the price the customer actually saw, fix a rounding difference, and only then start a canary.

| Pros | Cons |
| --- | --- |
| No user is affected | Extra servers, up to double the load |
| Real volume and real requests | Writes, payments, and email must be isolated |
| Good for speed and correctness | Does not show how users react to a new screen |

## Feature flags and dark launches

A feature flag separates deploying code from releasing a feature. The new code ships switched off. A setting, changed at runtime, decides who sees it. A **dark launch** is that flag left off for everyone.

1. The code checks whether the flag is on for this user.
2. A normal rolling deploy ships it. The flag is off, so users see nothing new.
3. Turn it on for staff, then 1%, then 10%, then everyone. No new deploy for those steps.
4. If it misbehaves, turn it off. The feature disappears in seconds.
5. After it is stable, delete the flag and the old path. Old flags pile up and make the code harder to test.

| Kind | Use | Lifetime |
| --- | --- | --- |
| Release | Hide unfinished work | Remove after launch |
| Experiment | Split users for an A/B test | For the experiment |
| Kill switch | Disable a heavy feature during an incident | Keep |
| Permission | Enable a feature for a plan or a customer | Can last for years |

A streaming app builds "continue watching" over three weeks. Unfinished code ships on every normal release, always off. Launch day is a flag change from 5% to everyone. Nothing is deployed on launch day.

Flags work on top of every other strategy. They do not help if the servers themselves are down, and the flag service becomes a dependency.

## How to choose

```mermaid
flowchart TD
  start[New release] --> q1{Is a short outage acceptable?}
  q1 -->|Yes| recreate[Recreate]
  q1 -->|No| q2{Can v1 and v2 run together?}
  q2 -->|No| planned[Recreate, or blue-green with a database plan]
  q2 -->|Yes| q3{Is a broken release very costly?}
  q3 -->|No| rolling[Rolling update]
  q3 -->|Yes| q4{Do you need rollback in seconds?}
  q4 -->|Yes| bg[Blue-green]
  q4 -->|No, split traffic and watch metrics| canary[Canary]
  rewrite[Rewrite or migration] --> shadow[Shadow first, then canary]
  experiment[Product question, not a safety question] --> ab[A/B testing or feature flags]
```

A typical company:

- Dev and test: recreate or rolling.
- Most production apps: rolling, one or two servers at a time, with health checks.
- Payments, checkout, login: canary with automatic checks, or blue-green.
- A rewrite: shadow for a week, then canary.
- A new user-facing feature: a feature flag on top of whichever strategy you already use.

## Comparison

| Strategy | Downtime | Users hit if v2 is bad | Back to v1 | Extra servers | Typical use |
| --- | --- | --- | --- | --- | --- |
| Recreate | Yes | All | Slow, another outage | None | Test, internal tools, maintenance |
| Rolling | No | Grows as the rollout continues | Medium, server by server | None or a few | Everyday releases |
| Blue-green | No | All, at the moment of the switch | Seconds | Double during the release | Fast rollback for critical apps |
| Canary | No | A small share you chose | Fast, can be automatic | A few | Busy, high-risk applications |
| A/B testing | No | The group in the experiment | Fast | A few | Product experiments |
| Shadow | No | None | Not needed for users | Up to double | Rewrites and migrations |
| Feature flags | No | The group with the flag on | Instant, flip the switch | None | Launch separately from the deploy |

## Rollbacks and the database

Plan the way back before you go forward.

- Keep the previous version. `1.4.0` and `1.5.0` should both still be stored. Rollback means "run 1.4.0 again," not "rebuild last week's commit from memory."
- In blue-green, leave blue up until green has been stable.
- Write the abort rule before the release. Example: more than 1% of requests failing for 5 minutes. Better, let a tool enforce it.
- Practice the rollback. One you have never tried is one you cannot trust.

Every strategy except recreate has v1 and v2 on the same database. A schema change must not break the version that is still running. Split a breaking change into three releases. This is expand and contract. Renaming `customer_name` to `full_name`:

1. **Expand.** Add `full_name`. Delete nothing. v1 ignores the new column.
2. **Migrate.** A version writes both columns and reads the new one. Copy existing rows.
3. **Contract.** When nothing still reads `customer_name`, drop it in a later release.

Three releases instead of one, and each step can be undone.

### Habits

- [ ] Every server has a health check, and the load balancer uses it.
- [ ] Every release has a version, and old versions are kept.
- [ ] v1 and v2 can run together. No breaking database change in one step.
- [ ] Dashboards show errors and latency for the old and new versions.
- [ ] The rollback rule is written down.
- [ ] A server finishes in-flight requests before it stops.
- [ ] A short automated test runs after every deployment.
- [ ] Feature flags are removed after the full launch.

| Job | Tools you will hear |
| --- | --- |
| Load balancing and traffic splits | AWS Elastic Load Balancer, NGINX, HAProxy |
| Running the steps | Jenkins, GitHub Actions, AWS CodeDeploy, Azure DevOps |
| Feature flags | LaunchDarkly, Unleash, Flagsmith |
| The numbers | Grafana, Prometheus, CloudWatch |

!!! note "Interview point"
    Be ready to explain canary versus blue-green, how you return to the old version, how a database change survives two versions at once, and which numbers make you abort a canary. Use an example, not only the definition.
