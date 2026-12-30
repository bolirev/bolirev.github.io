---
title: "Learning a Cloud by Migrating to It: BigQuery to a DuckDB Lake, Mostly Written by an Agent"
categories:
  - Blog
tags:
  - AI
  - software engineering
  - data engineering
  - Azure
---

For about three years, my personal data platform has lived on GCP: downloaders running as Cloud Run jobs or on my local Raspberry Pi, BigQuery as main storage, dbt for the transformations, crons on a Raspberry Pi for scheduling, and Looker Studio for dashboards. It tracked brokerage accounts, market prices, the cost of the LLM APIs I use, and the energy of my home.

I am changing roles, and my new environment will be primarily Azure. In addition to reading documentation and doing tutorials, I decided to get hands-on experience with the platform by migrating my home data warehouse and reporting.

I first thought of doing it step by step manually, but instead I opted to try an AI-assisted migration. After all, I had been doing AI-assisted coding for more than a year, and knew that when the architecture is clear, the AI manages really well at inferring the rest. My strategy relied on:

- A strong separation of concerns: one repo per task. One downloader, one repo. One kind of report, one repo. The coherent transformation, one repo.
- A clear meta-documentation that both the AI and I can read: I named it kdabase, a knowledge base of markdown files documenting the interplay of the different repos, i.e. the overarching structure.
- As much as possible as code: tests as code, infrastructure as code, reports as code, transformations as code.

As a private home project, I didn't want to spend huge monthly amounts on capacity and scalability I do not need. This vastly shaped the decisions.

In about four weeks, across a dozen repositories, the platform moved over. I wrote almost none of the code: Claude Code wrote the downloaders, the dbt models, the Terraform and the dashboards. My contributions were decisions, corrections of the infrastructure code, and running the steps on the Raspberry Pi.

In two earlier posts I argued, in the abstract, that engineers move [from builders to stress-testers](/blog/the-shift-from-builders-to-stress-testers/) and that an AI factory needs [an explicit liability boundary](/blog/the-ai-software-factory-and-the-liability-boundary/). This post is a small field report: how the three principles above held up, and how cost shaped the result.

### Before and After

```text
[ GCP ]
Cloud Run jobs / Pi ──> BigQuery ──> dbt on BigQuery ──> Looker Studio
        ^
   crons on the Pi

[ Azure ]
Container Apps Jobs / Pi ──> ADLS bronze ──> dbt on DuckDB ──> ADLS silver/gold ──> Go apps
        ^                     (Parquet)      (Container Apps Job)   (Parquet)       (scale to zero,
   Data Factory                                                                      Entra ID sign-in)
```

The lake, not a database, is the system of record. DuckDB starts, reads Parquet, rebuilds silver and gold, writes Parquet, and disappears. Every workload has its own identity with the smallest access it needs, often a single folder of the lake.

### One Repo per Task: Small Enough to Hold in Context

Separation of concerns paid off more with an agent than it ever did for me alone. A downloader repo is small enough for the agent to read entirely before it changes anything. Porting a source meant one repo, one pull request, one clear definition of done. I could run several agent sessions in parallel, each on its own downloader or report, without them stepping on each other.

The exception is the infrastructure repository, the one place where everything meets: every downloader, job and app needs its identity, its storage grant, its schedule. I considered splitting it up front as well, using Terragrunt, but it would have made a lot of tiny repos. Instead, each parallel agent session worked in its own git worktree.

Separation of concerns is not only a design principle anymore. It is how you make parallel agents function.

### The Knowledge Base: Shared Memory for Two Readers

kdabase holds three kinds of documents: architecture (what the system looks like now), decisions (why it was built this way, as append-only architecture decision records), and knowledge (how to operate it). Every session started from it, and the agent kept it up to date as part of the work.

Two observations.

**The agent can reconstruct *how*, never *why*.** The agent wrote the first records by reading the existing code, and it could describe every pipeline. But the most basic question, *why move to Azure at all?*, stayed as an empty checklist marked "to confirm" until I filled it in, because the answer was only in my head. Code records implementation; intent has to be supplied.

**A decision needs a "how to apply".** Beside the knowledge base, the agent keeps its own notes between sessions, and its notes on my decisions all have the same shape: *what was decided, why, how to apply it*. The last part matters most. Without it, the agent politely proposes the rejected option again a week later.

### Everything as Code: Reviewable, Therefore Correctable

My corrections went almost exclusively into the infrastructure code, and that was only possible because the infrastructure *is* code. A Terraform plan is a proposal I can read before anything changes; the list of resources it wants to destroy is the first thing I check. A plan made from a branch that lacks a feature's files would happily delete that feature.

Tests as code gave the migration its safety net. Each source followed the same recipe:

```text
copy the history once ──> reconcile row by row ──> cut over ──> remove the temporary access
```

The new models were reconciled against BigQuery before any downloader switched (for the energy meter: 25 months, zero differences), and dbt tests run after every transformation.

Reports as code was the principle that changed the plan the most. The first architecture decision said *Power BI for serving*, the textbook Azure answer. But a `.pbix` file is hard to review in a pull request, Power BI Desktop only runs on Windows, and I work on Linux. The reports became small Go web apps, one per domain (finance, energy, tickets, operations), each with its own identity and read access to the gold layer only. When the agent suggested adding an operations page to the finance app, I said no: with an agent writing it, a separate app is cheap, and it keeps domains from leaking into each other.

### Cost Shaped the Architecture

"Pay for runtime, not for idle" was written down as a principle early and used to settle arguments.

**Databricks became DuckDB.** The first plan also said *Databricks for transformation*. My data is measured in megabytes. Databricks would have cost an estimated 10–60 USD per month for one daily run, with cold starts of several minutes, a metastore and cluster policies on top. DuckDB inside a container does the same work in seconds. If one day I need Databricks, it gets added *next to* DuckDB, with the lake as the only contact point.

**Microsoft Fabric** was out: its capacity pricing is out of proportion for one user.

**Scale to zero, and accept the wait.** The report apps have no replica running when nobody looks. The first request after idle takes about 40 seconds, almost all of it platform start. I accepted that rather than pay for an always-on replica.

So, is it cheaper? No.

|  | GCP (migrated scope) | Azure (steady state) |
|---|---|---|
| Per month | about €3 | about €18 |
| Main drivers | registry and secrets; queries inside the free tier | orchestration steps, storage list operations, container registry |
| Compute | free tier | free grant |

On GCP, the migrated workloads stayed inside BigQuery's free terabyte of queries. On Azure, compute is effectively free at this size, but the operations around it are not: Data Factory bills every activity of every pipeline run, including the steps that wait for a job and check its status; storage bills every list call, and DuckDB scanning many small Parquet files lists a lot; the container registry has a flat fee.

The cost did not disappear, it moved: from data scanned to operations counted. Both are cheap, and far below the Databricks and Power BI options the plan started with. Learning where the bill comes from is part of learning the cloud.

### What Stayed Mine

The agent did the implementation. What remained on my side:

- **Decisions.** Big-bang cutover or phased? Port an old broker's history or drop it? The agent laid out options and usually recommended one. I chose.
- **Constraints the agent could not know.** One broker's login is bound to my device with 2FA on my phone, so that downloader stays on my laptop, run by hand. The energy meter is only reachable on my home network, so its downloader stays on the Raspberry Pi, signing in with a certificate. Ticket content must stay in the EU, so the LLM behind my ticket tracker runs in an EU data zone. None of this is in the code until someone says it.
- **Corrections** of the infrastructure code.
- **The physical and irreversible steps**: the Raspberry Pi cutovers, unlocking a Terraform state an agent had left locked, approving the applies that change production.

That last list is the [liability boundary](/blog/the-ai-software-factory-and-the-liability-boundary/) in practice: the agent works well inside the box, and the walls of the box are enforced by tools and by the human.

Did I learn Azure this way? Differently than by typing it. I did not learn the exact syntax of a Container App resource. I learned why a managed identity beats a connection string, how to restrict access to a single folder of a storage account, what Data Factory bills for, and how to put an app behind an Entra ID sign-in. I learned it by reviewing, questioning and deciding.

### Conclusion

Four weeks, a dozen repositories, a platform I use daily, and almost no code typed by me. The agent did not make that possible on its own. The three principles did: small repositories it could hold in context, a knowledge base we both read and wrote, and code everywhere so that every proposal could be reviewed and corrected. Cost, as a hard constraint, kept the architecture small enough for that to work.

