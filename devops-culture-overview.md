# DevOps Culture: Principles, Lifecycle and Practice

*Compiled 27 December 2026.*

**How to read this document.** Numbers such as [1] point to the [Bibliography](#bibliography). Sentences marked **Assessment** are interpretation or recommendation, not facts taken from a source.

## Contents

1. [DevOps foundation](#1-devops-foundation)
2. [Core DevOps principles](#2-core-devops-principles)
3. [The DevOps lifecycle](#3-the-devops-lifecycle)
4. [CI/CD pipeline architecture](#4-cicd-pipeline-architecture)
5. [DevOps tools ecosystem](#5-devops-tools-ecosystem)
6. [Common anti-patterns](#6-common-anti-patterns)
7. [DevOps in practice today](#7-devops-in-practice-today)
8. [Case study: Etsy](#9-case-study-devops-adoption-at-etsy)
9. [Maturity assessment framework](#10-devops-maturity-assessment-framework)
10. [Glossary](#glossary)
11. [Bibliography](#bibliography)

---

## 1. DevOps foundation

### 1.1 Definition

DevOps is a set of cultural, technical and architectural practices for moving work quickly and safely from an idea to a running service. *The DevOps Handbook* describes it as the result of applying principles from manufacturing and leadership to the IT value stream, drawing on Lean, the Theory of Constraints, the Toyota Production System, resilience engineering and safety culture, among others [1, Part I].

**Assessment:** a useful working definition is *the people who build and run software sharing one goal, supported by automation and fast feedback*.

### 1.2 History

| When | Event |
|---|---|
| 2001 | The Agile Manifesto is written [1, Part I] |
| 2006 | The deployment pipeline idea behind continuous delivery is first presented at an Agile conference; Jez Humble and David Farley develop the concept further [1, Part I] |
| 2008 | Patrick Debois and Andrew Shafer meet at the Agile conference in Toronto to discuss applying Agile to infrastructure [1, Part I] |
| 2009 | John Allspaw and Paul Hammond present "10 Deploys per Day: Dev and Ops Cooperation at Flickr" at Velocity [1, Part I] |
| 2009 | Debois organises the first DevOpsDays in Ghent, where the term "DevOps" is coined [1, Part I] |
| 2013 | *The Phoenix Project*, a novel about an IT organisation adopting these ideas, is published [1, Introduction; 2] |

### 1.3 DevOps compared with traditional development and operations

The traditional pattern is one in which Development and Operations act as adversaries, testing and security happen late, and work waits on many manual steps and handoffs [1, Introduction].

| Aspect | Traditional pattern | DevOps pattern |
|---|---|---|
| Goals | Separate, often conflicting incentives for each department [1, Introduction] | Shared goals across the value stream [1, Introduction] |
| Batch size | Large releases passed from stage to stage [1, ch. 1] | Small batches, with testing and operations work alongside development [1, ch. 1] |
| Quality and security | Checked at the end [1, Introduction] | Built into daily work [1, Introduction] |
| Environments and deployment | Manual, ticket-driven [1, Introduction] | Self-service platforms and automation [1, Introduction] |
| Approvals | External approvers, often far from the work [1, ch. 18] | Peer review and automated tests [1, ch. 18] |
| Failure | Problems hidden or deferred in a culture of fear [1, Introduction] | Blameless reviews aimed at learning [1, ch. 19] |

DevOps does not mean abolishing Operations. Operations work changes, for example towards providing self-service platforms, but remains important [1, Introduction].

### 1.4 The business case

Survey research summarised in *The DevOps Handbook* (Puppet's State of DevOps work, 2013 to 2016, over 25,000 technology professionals) reported that high performers, compared with their lower-performing peers, had [1, Introduction]:

- 30 times more frequent deployments and 200 times faster deployment lead times
- a 60 times higher change success rate and 168 times faster restoration of service
- twice the likelihood of exceeding profitability, market share and productivity goals

Two cautions apply. These figures are about a decade old, and they come from surveys, which show association rather than proving that adopting DevOps will produce the same gains in a given organisation (**Assessment**).

Company examples give a sense of scale. Etsy's deployments went from a source of stress in 2009 to a routine 25 to 50 per day by 2011 [1, ch. 12]. Amazon reported nearly 136,000 deployments per day by 2015, after moving from a monolith towards independently owned services [1, ch. 13].

### 1.5 Measuring success: DORA metrics

DORA (DevOps Research and Assessment) currently defines **five** software delivery performance metrics, in two groups: throughput and instability [3]. Many older texts, including [1], describe an earlier set built around four measures.

| Group | Metric | Meaning [3] |
|---|---|---|
| Throughput | Change lead time | Time from a change being committed to version control to it being deployed in production |
| Throughput | Deployment frequency | Number of deployments in a period, or the time between them |
| Throughput | Failed deployment recovery time | Time to recover from a failed deployment that needs immediate intervention |
| Instability | Change fail rate | Share of deployments that need immediate intervention, such as a rollback or hotfix |
| Instability | Deployment rework rate | Share of deployments that are unplanned and result from a production incident |

DORA warns against turning the metrics into targets, relying on a single metric, comparing very different applications, and having teams compete with one another [3].

### 1.6 From Agile to DevOps

Agile favours frequent delivery of working software and small, motivated teams, and many key moments in DevOps history happened within the Agile community [1, Part I]. Agile can stop at code that is "potentially shippable" at the end of an iteration. DevOps extends the goal to code that is always deployable and is actually running well in production [1, Introduction]. DevOps is therefore widely seen as a continuation of Agile, not a replacement [1, Introduction].

---

## 2. Core DevOps principles

*The DevOps Handbook* organises its principles as the **Three Ways** [1, chs. 2–4], which also structure the learning of the protagonist in *The Phoenix Project* [2, ch. 7]:

1. **Flow or Systems Thinking:** understand the flow of work from left (development) to right (operations), always seek to increase the speed of this flow, never unconsciously pass known defects downstream, and never jeopardize global achievement for local improvements.
2. **Feedback:** send fast, constant feedback from right to left so problems are caught and fixed early.
3. **Continual learning and experimentation:** build a high-trust culture that learns from continual experimentation, taking risks and failing, and understands that repetition and practice is the prerequisite to mastery.

### 2.1 Collaboration and shared responsibility

Quality, security and availability are everyone's job, not the property of a separate department [1, ch. 3]. In practice this means bringing QA, Operations and security expertise into delivery teams, and giving those teams self-service tools [1, Introduction].

### 2.2 Automation of repetitive processes

Automate building, testing, environment creation and deployment, so that the steps are repeatable and fast [1, chs. 9–12]. Automation is necessary for many DevOps patterns but is not sufficient: culture and architecture are needed too [1, Introduction].

### 2.3 Continuous improvement and learning

After an incident, hold a blameless retrospective that examines the situation and the decisions people made, soon after the problem is resolved [1, ch. 19]. Some organisations also deliberately inject faults so they can practise recovery under planned conditions [1, ch. 19].

### 2.4 Infrastructure as Code (IaC)

In IaC, operations work is automated and treated like application code [1, Part I]. Definitions can be kept in version control and reused to create consistent environments [4], and environments can be tested automatically like other code [1, ch. 10].

### 2.5 Observable systems and feedback loops

Systems should emit telemetry that lets teams see problems and check the effect of changes. Etsy, for example, let developers add metrics as part of daily work and overlaid deployment markers on its graphs, so side effects of a release were easy to spot [1, ch. 14].

---

## 3. The DevOps lifecycle

```mermaid
flowchart LR
    Plan --> Code --> Build --> Test --> Release --> Deploy --> Operate --> Monitor
    Monitor -- "incidents, usage data, new ideas" --> Plan
    Test -. "defects" .-> Code
    Deploy -. "failed rollout" .-> Release
```

The eight stages are the model set by this task. Real work does not move in one direction only: the principle of feedback asks for information to flow back from every stage, not just from the end [1, ch. 3].

### 3.1 How each stage feeds the next, and feeds back

**Assessment:** the table is a suggested model built on the flow and feedback principles [1, chs. 2–3].

| Stage | Passes forward | Feeds back |
|---|---|---|
| Plan | Prioritised, small pieces of work | Unclear requirements return for discussion |
| Code | Reviewed changes in version control | Review comments refine design and plans |
| Build | A versioned artifact | Build failures go straight to the author |
| Test | Evidence the artifact behaves as expected | Defects improve code and add new tests |
| Release | An approved, releasable version | Release risks shape scope and batch size |
| Deploy | The version running in production | Rollout failures improve the pipeline |
| Operate | A live service with known owners | Incidents and repetitive manual work become backlog items |
| Monitor | Telemetry on health and use | Results inform the next round of planning |

### 3.2 Who owns each stage

In DevOps the delivery team shares responsibility from idea to production [1, Introduction]. *Team Topologies*, as summarised in the Handbook, names stream-aligned teams that own a whole value stream, supported by platform, enabling and complicated-subsystem teams [1, ch. 7]. Netflix's Edge Engineering group describes a similar idea as "operate what you build": the team that develops a system also operates and supports it, helped by central tooling [5].

**Assessment:** one reasonable allocation is below. "Leads" means coordinates the work, not "is the only one responsible".

| Stage | Leads | Contributes |
|---|---|---|
| Plan | Product owner | Developers, operations, security |
| Code | Developers | Security (guidance, review) |
| Build | Developers | Platform team (build service) |
| Test | Developers | QA specialists, security |
| Release | Delivery team | Product owner |
| Deploy | Delivery team | Platform team |
| Operate | Delivery team | Operations or SRE |
| Monitor | Delivery team | Operations or SRE, product owner |

---

## 4. CI/CD pipeline architecture

### 4.1 Continuous Integration, Delivery and Deployment

| Practice | What it means | Release to production |
|---|---|---|
| Continuous Integration (CI) | Each team member merges changes into the shared codebase at least daily [6], with an automated, self-testing build on each push [6] | Not covered by CI itself |
| Continuous Delivery | Software is kept in a state where it can be deployed to production on demand [7] | A choice, often made by a person |
| Continuous Deployment | Every change that passes the pipeline goes to production automatically [7] | Automatic |

Continuous Deployment requires Continuous Delivery, but not the reverse [7]. Terminology varies: the Handbook quotes Humble's broader description of continuous deployment as regular self-service deployment, perhaps but not necessarily of every commit [1, ch. 12].

When the build breaks, fixing it takes priority, and reverting the faulty commit is usually the quickest route [6].

### 4.2 Pipeline stages and components

A deployment pipeline runs stages in sequence: early stages find most problems quickly, and later stages probe more slowly and thoroughly [8].

**Assessment:** a typical layout is:

```text
commit → build → unit tests + static analysis → package artifact
       → integration and security tests → staging → approval (optional)
       → production rollout → monitoring
```

| Component | Role |
|---|---|
| Version control | Single source for code, pipeline definitions and infrastructure |
| Pipeline engine and runners | Execute the jobs when triggered |
| Test suites | Decide whether a change may progress |
| Artifact or image registry | Stores what was built, so the same artifact is promoted through environments |
| Secrets store | Supplies credentials without putting them in code |
| Environments | Staging and production, created from code |
| Telemetry | Shows whether the release is healthy |

### 4.3 Deployment strategies

In the table below, entries without a number are **Assessment**.

| Strategy | How it works | Strength | Trade-off |
|---|---|---|---|
| **Blue/Green** | Two near-identical production environments; deploy to the idle one, then switch traffic [9] | Rollback is switching traffic back [9] | Needs duplicate capacity; database changes need care [9] |
| **Canary** | Expose the new version to a small subset of users first, then widen [10] | Limits how many users a bad release reaches | Several versions run at once [1, ch. 12]; needs good monitoring |
| **Rolling** | Replace instances gradually; Kubernetes controls this with `maxUnavailable` and `maxSurge`, both 25% by default [11] | Little or no spare capacity needed | Old and new versions serve traffic together |

For database changes under blue/green, one approach is to first change the schema so it supports both versions, then deploy the application, then remove the old support [9].

A related technique is the **feature flag**, which separates deploying code from releasing a feature to users [1, ch. 12].

### 4.4 Pipeline security

A pipeline often runs with highly privileged identities, so compromising it can do great damage [12]. OWASP's list of CI/CD risks includes weak flow control, poor identity and access management, dependency chain abuse, poisoned pipeline execution, poor credential hygiene and insufficient logging [12].

Practical controls:

- Require review before merging, and protect important branches [12].
- Give pipelines, secrets and accounts the least privilege they need [12, 13].
- Never hard-code secrets or print them in logs [12]; rotate any that are exposed [13].
- Pin dependencies and verify their integrity [12]. For third-party GitHub Actions, use the lockfile feature where available, or pin to a full commit SHA [13].
- Treat untrusted pull-request content as dangerous in privileged workflows [13].
- Add code, dependency and IaC scanning to the pipeline, and log pipeline activity [12].

Two frameworks help structure this work. NIST's Secure Software Development Framework (SSDF), SP 800-218 version 1.1, is a set of secure development practices [14]; a draft version 1.2 was published for comment in December 2025 [15]. SLSA (Supply-chain Levels for Software Artifacts) defines increasing levels of assurance about how an artifact was built, including signed build provenance [16].

---

## 5. DevOps tools ecosystem

Every tool here is an **example, not a requirement**.

| Category | Tool | What it is |
|---|---|---|
| Source control | Git | Distributed version control system [17] |
| | GitHub | Platform for storing, sharing and collaborating on code, built on Git [18] |
| | GitLab | Git repository management with code review, issues and CI/CD [19] |
| CI/CD | GitHub Actions | CI/CD platform for automating build, test and deployment [20] |
| | GitLab CI/CD | CI/CD built into GitLab [21] |
| | Jenkins | Automation server commonly used to build, test and deploy [22] |
| | CircleCI | CI/CD platform that runs jobs in containers or virtual machines [23] |
| Configuration management | Ansible | Agentless IT automation, typically over SSH [24] |
| | Chef Infra | Configuration management for automating infrastructure [25] |
| | Puppet | Performs administration from a central specification [26] |
| Containers | Docker | Platform for developing, shipping and running applications in containers [27] |
| | Podman | Manages containers and pods; can run them without root privileges [28] |
| Orchestration | Kubernetes | Deploys, maintains and scales containerised applications [29] |
| IaC | Terraform | Builds and versions infrastructure, with a plan step before changes [30] |
| | OpenTofu | Open-source fork of Terraform under the Linux Foundation, created after Terraform's 2023 licence change [31, 32] |
| | Pulumi | IaC written in general-purpose programming languages [33] |
| | AWS CloudFormation | Creates AWS resources from templates [4] |
| Monitoring | Prometheus | Collects metrics, evaluates rules and triggers alerts [34] |
| | Grafana | Queries, visualises and alerts on data from many sources [35] |
| | ELK Stack | Elasticsearch (search and analytics) [36], Logstash (data processing) [37] and Kibana (visualisation) [38] |

**Assessment:** choose by need. Ask what problem the tool solves, who will run it, and how you would replace it.

---

## 6. Common anti-patterns

In this table, statements without a number are **Assessment**, including the whole "How to avoid it" column.

| Anti-pattern | Why it fails | How to avoid it |
|---|---|---|
| **Treating DevOps as a toolset** | DevOps needs cultural norms and suitable architecture, not only automation [1, Introduction] | Start from a delivery problem and measure it before choosing a tool |
| **Ignoring human and organisational factors** | How teams are organised affects the architecture and results they produce (Conway's Law) [1, ch. 7] | Give each service a clear owner and reduce handoffs |
| **Treating DevOps as a role** | A separate "DevOps team" can become one more silo between Dev and Ops | Keep responsibility in delivery teams; let platform teams serve them |
| **Skipping fundamentals for trends** | An architecture copied from another company may answer problems you do not have; even continuous delivery and deployment should be adapted to each organisation's needs and risks [1, ch. 12] | Learn version control, testing and monitoring first; record why each design was chosen |
| **Believing automation removes accountability** | A script or agent can carry out a step, but it cannot answer to users for the result | Name a human owner for every automated action, with review, logs and a way to stop or reverse it |

*The Phoenix Project* illustrates a related organisational problem through fiction: one engineer, Brent, becomes the bottleneck because so much work depends on his knowledge [2, chs. 5 and 16]. The novel also names four types of work: business projects, IT operations projects, changes and unplanned work [2, ch. 19]. Unplanned recovery work pulls people away from their goals [2, ch. 15].

---

## 7. DevOps in practice today

### 7.1 Platform engineering and SRE

**Site Reliability Engineering (SRE).** Google's *Site Reliability Workbook* presents SRE as one concrete implementation of much of the DevOps philosophy, summarised as "class SRE implements interface DevOps". It also notes that SRE is closer to a defined job role than "DevOps engineer" is [39].

**Platform engineering** is the practice of planning and providing internal computing platforms to developers and users, covering people, processes, policies and technology [40]. CNCF material describes it as an explicit form of the cooperation DevOps promised [40].

**Assessment:**

- DevOps is the *practice and culture* shared across teams.
- SRE is a *discipline* that applies engineering to reliability.
- Platform engineering is a *way of supplying self-service capability* so delivery teams can practise DevOps without each rebuilding the same tooling.

Either of the last two can become a silo if it takes work *away* from delivery teams instead of *enabling* them.

### 7.2 Automation and AI agents

AI assistance is now common. Google's announcement of the 2025 DORA research reported 90% adoption among software development professionals, from a survey of nearly 5,000 [41]. DORA's central finding is that AI mainly **amplifies** an organisation's existing strengths and weaknesses [42]. Its announcement also warns that faster development can expose weaknesses further downstream [43].

**Assessment:** automation and agents change who carries out a task. These things stay human:

| Human responsibility | Example |
|---|---|
| **Judgment** | Deciding whether a change is worth its risk |
| **Accountability** | The person or team who delegates a task still owns the outcome |
| **Verification** | Checking output against tests, sources and real system behaviour |

Sensible safeguards for an agent are the same ones a pipeline needs: least-privilege access [12], review before merge [12], logging [12], and human approval for production or irreversible actions.

### 7.3 Why the practice stays when tools change

The ideas behind DevOps came from Lean, safety culture and related fields that predate today's tools [1, Part I], and DevOps outcomes have been achieved across very different technology stacks, including mainframes and embedded systems [1, Introduction].

**Assessment:** a tool can be swapped; the questions remain. Is work flowing? Do we learn quickly when it goes wrong? Who owns the result?

---

## 8. Case study: DevOps adoption at Etsy

The account below comes from *The DevOps Handbook*, which draws largely on talks and writing by Etsy's own engineers. It is a success story told in retrospect, not an independent evaluation.

### 8.1 Starting point

In 2009, deploying at Etsy was a source of stress and fear [1, ch. 12]. A layer called **Sprouter** sat between the PHP application and the Postgres database. New features usually needed database administrators to write stored procedures, so developers waited on another team [1, ch. 7]. A change to business logic could involve three layers, and almost every deployment caused a small outage [1, ch. 7].

### 8.2 What changed

| Area | Change |
|---|---|
| Leadership and priorities | From spring 2009, a new CTO invested heavily in site stability and had developers deploy their own code [1, ch. 7] |
| Architecture | Business logic moved into the application and Sprouter was retired gradually over two years [1, ch. 7] |
| Testing and CI | Thousands of automated tests ran on changes, split across machines to keep feedback fast [1, ch. 12] |
| Deployment | A self-service tool, Deployinator, let engineers deploy, with a shared queue in chat [1, ch. 12] |
| Telemetry | Developers added metrics as part of daily work, and deployments were marked on graphs [1, ch. 14] |

### 8.3 Results

- Deployments became routine, at 25 to 50 per day by 2011 [1, ch. 12].
- New engineers could deploy to production on their first day [1, ch. 12].
- Removing Sprouter reduced handoffs and improved deployment success, site stability and developer productivity [1, ch. 7].
- Tracked production metrics passed 200,000 by 2011 and 800,000 by 2014 [1, ch. 14].

### 8.4 Lessons (**Assessment**)

- **Architecture and team boundaries matter.** Faster pipelines alone would not have removed the wait for another team.
- **Speed and safety were built together.** Self-service deployment rested on tests and telemetry.
- **Migration can be gradual.** The old component stayed in service while it was replaced.
- **Do not copy the numbers.** Deployments per day reflect Etsy's product and context. A team should compare itself with its own past.

---

## 9. DevOps maturity assessment framework

**Assessment:** this whole framework is a proposal written for this document. It has not been validated by research. It borrows the idea of rating several aspects across levels from the CNCF Platform Engineering Maturity Model, which uses five aspects and four levels [40], and uses DORA's metrics as outcome evidence [3].

### 9.1 Levels

| Level | Name | In short |
|---|---|---|
| 1 | Ad hoc | Manual and dependent on individuals |
| 2 | Repeatable | Documented and partly automated |
| 3 | Consistent | Automated and shared across the team |
| 4 | Improving | Measured, reviewed and refined routinely |

### 9.2 Dimensions and evidence

| Dimension | 1: Ad hoc | 2: Repeatable | 3: Consistent | 4: Improving |
|---|---|---|---|---|
| **Culture and ownership** | Work is thrown between teams; blame after failures | Handoffs documented; some joint incident reviews | One team owns build and run; blameless reviews are normal | Review actions are completed and checked for effect |
| **Flow and CI** | Long-lived branches; manual builds | Version control and automated build | Daily integration; broken builds fixed first | Batch size and delays are tracked and reduced |
| **Testing** | Manual, late | Some automated tests | Automated tests gate every change | Escaped defects lead to new tests; slow or flaky tests are fixed |
| **Delivery and deployment** | Hand-run, risky releases | Scripted deployment with a checklist | One pipeline with a rehearsed rollback | Progressive rollout with automated health checks |
| **Infrastructure** | Servers configured by hand | Some scripts | Environments created from reviewed code | Drift is detected and environments are routinely rebuilt |
| **Observability** | Users report faults | Basic monitoring and alerts | Metrics and logs tied to deployments | Alerts and dashboards are refined from incidents |
| **Security** | Checked before release, if at all | Some scanning | Scanning, least privilege and secret management in the pipeline | Supply chain provenance verified; findings drive changes |
| **Automation accountability** | No clear owner for scripts or agents | Owners named informally | Every automated action has an owner, logs and limited access | Permissions and failures are reviewed regularly |

### 9.3 How to run an assessment

1. **Pick one application or service.** Do not score a whole organisation at once.
2. **Gather evidence** for each dimension, such as pipeline records, incident reviews and repository settings.
3. **Score each dimension** at the highest level where that level and all below it are met.
4. **Record the DORA metrics** alongside the scores as a baseline [3].
5. **Choose one or two constraints** to improve, usually where a low score is hurting delivery.
6. **Reassess** after three to six months.

Keep the scores as a profile rather than averaging them, because an average can hide one serious weakness. Do not use them to rank teams; DORA gives the same caution about competing on its metrics [3].

### 9.4 Recording template

| Dimension | Level (1–4) | Evidence | Next action | Owner | Review date |
|---|---|---|---|---|---|
| Culture and ownership | | | | | |
| Flow and CI | | | | | |
| Testing | | | | | |
| Delivery and deployment | | | | | |
| Infrastructure | | | | | |
| Observability | | | | | |
| Security | | | | | |
| Automation accountability | | | | | |

---

## Glossary

Definitions are short working summaries. A number points to the source for the concept; entries without one are general vocabulary written for this document.

| Term | Meaning |
|---|---|
| **Agile** | An approach to software development favouring small increments and frequent delivery [1, Part I] |
| **Artifact** | A built output, such as a package or container image |
| **Blameless retrospective** | A review of an incident that seeks causes and learning, not someone to punish [1, ch. 19] |
| **Blue/Green deployment** | Switching traffic between two near-identical production environments [9] |
| **Canary release** | Releasing to a small group before everyone [10] |
| **Change lead time** | Time from committing a change to running it in production [3] |
| **CI/CD** | Continuous integration with continuous delivery or deployment [12] |
| **Configuration management** | Keeping systems in a defined, repeatable state |
| **Container** | An isolated, packaged process with its dependencies |
| **Continuous Delivery** | Keeping software always ready to release on demand [7] |
| **Continuous Deployment** | Automatically releasing changes that pass the pipeline [7] |
| **Continuous Integration** | Merging work into a shared codebase at least daily, verified by automated builds [6] |
| **Deployment** | Putting a version of software into an environment |
| **DORA** | DevOps Research and Assessment, a research programme on software delivery [3] |
| **Feature flag** | A switch that turns functionality on or off without a new deployment [1, ch. 12] |
| **IaC** | Infrastructure as Code: defining infrastructure in versioned files [1, Part I] |
| **Orchestration** | Automated scheduling and management of many containers |
| **Pipeline** | The automated path a change follows towards production |
| **Platform engineering** | Providing internal self-service platforms to developers [40] |
| **Provenance** | A record of how, where and from what an artifact was built [16] |
| **Release** | Making functionality available to users |
| **Rolling deployment** | Replacing running instances a few at a time [11] |
| **SRE** | Site Reliability Engineering [39] |
| **Telemetry** | Metrics, logs and other signals emitted by a system [1, ch. 14] |
| **Value stream** | The sequence of activities that turns a request into delivered value [1, ch. 1] |

---

## Bibliography

Web sources were accessed on 27 December 2026.

1. Kim, G., Humble, J., Debois, P., Willis, J. and Forsgren, N. (2021). *The DevOps Handbook*, 2nd ed. IT Revolution Press. (Chapter references are given in the text.)
2. Kim, G., Behr, K. and Spafford, G. (2013). *The Phoenix Project*. IT Revolution Press. (A novel, used for illustration.)
3. DORA. [DORA's software delivery performance metrics](https://dora.dev/guides/dora-metrics/).
4. AWS. [What is AWS CloudFormation?](https://github.com/awsdocs/aws-cloudformation-user-guide/blob/main/doc_source/Welcome.md) (archived documentation source).
5. Netflix Technology Blog. "Full Cycle Developers at Netflix: Operate What You Build" ([copy consulted](https://users.aalto.fi/~ltuuri/apu/full-cycle/)).
6. Fowler, M. [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html).
7. Fowler, M. [Continuous Delivery](https://martinfowler.com/bliki/ContinuousDelivery.html).
8. Fowler, M. [Software Delivery Guide](https://www.martinfowler.com/delivery.html) (Deployment Pipeline).
9. Fowler, M. [Blue Green Deployment](https://www.martinfowler.com/bliki/BlueGreenDeployment.html).
10. [Canary Release](https://www.martinfowler.com/bliki/CanaryRelease.html), martinfowler.com.
11. Kubernetes. [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/).
12. OWASP. [CI/CD Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/CI_CD_Security_Cheat_Sheet.md).
13. GitHub. [Secure use reference for GitHub Actions](https://github.com/github/docs/blob/main/content/actions/reference/security/secure-use.md).
14. Souppaya, M., Scarfone, K. and Dodson, D. (2022). [NIST SP 800-218, SSDF 1.1](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-218.pdf).
15. Booth, H. et al. (2025). [NIST SP 800-218r1, initial public draft](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218r1.ipd.pdf).
16. SLSA. [Specification 1.2](https://slsa.dev/spec/v1.2/onepage).
17. [Git README](https://github.com/git/git/blob/master/README.md).
18. GitHub Docs. [About GitHub and Git](https://docs.github.com/en/get-started/start-your-journey/about-github-and-git).
19. [GitLab README](https://github.com/gitlabhq/gitlabhq/blob/master/README.md).
20. GitHub Docs. [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions).
21. GitLab. [Get started with GitLab CI/CD](https://github.com/gitlabhq/gitlabhq/blob/master/doc/ci/_index.md).
22. [Jenkins README](https://github.com/jenkinsci/jenkins/blob/master/README.md).
23. CircleCI. [CircleCI overview](https://circleci.com/docs/guides/about-circleci/about-circleci/index.md).
24. [Ansible README](https://github.com/ansible/ansible/blob/devel/README.md).
25. [Chef Infra README](https://github.com/chef/chef/blob/main/README.md).
26. [Puppet README](https://github.com/puppetlabs/puppet/blob/main/README.md).
27. Docker. [What is Docker?](https://docs.docker.com/get-started/docker-overview/)
28. [Podman README](https://github.com/containers/podman/blob/main/README.md).
29. [Kubernetes README](https://github.com/kubernetes/kubernetes/blob/master/README.md).
30. [Terraform README](https://github.com/hashicorp/terraform/blob/main/README.md).
31. [OpenTofu README](https://github.com/opentofu/opentofu/blob/main/README.md).
32. Linux Foundation (2023). [Announcing OpenTofu](https://www.linuxfoundation.org/press/announcing-opentofu).
33. [Pulumi README](https://github.com/pulumi/pulumi/blob/master/README.md).
34. [Prometheus README](https://github.com/prometheus/prometheus/blob/main/README.md).
35. [Grafana README](https://github.com/grafana/grafana/blob/main/README.md).
36. [Elasticsearch README](https://github.com/elastic/elasticsearch/blob/main/README.asciidoc).
37. [Logstash README](https://github.com/elastic/logstash/blob/main/README.md).
38. [Kibana README](https://github.com/elastic/kibana/blob/main/README.md).
39. Google. [How SRE Relates to DevOps](https://sre.google/workbook/how-sre-relates/), *The Site Reliability Workbook*, ch. 1.
40. CNCF TAG App Delivery. [Platform Engineering Maturity Model](https://tag-app-delivery.cncf.io/whitepapers/platform-eng-maturity-model/).
41. Google (2025). [How are developers using AI? Inside our 2025 DORA report](https://blog.google/innovation-and-ai/technology/developers-tools/dora-report-2025/).
42. DORA (2025). [State of AI-assisted Software Development](https://dora.dev/dora-report-2025/).
43. Google Cloud (2025). [Announcing the 2025 DORA Report](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report).
