# Hi, I’m Keerthi Vasan

**Software engineer at CloudAssert · Coimbatore, India**

[LinkedIn](https://linkedin.com/in/keerthi0322) · [Email](mailto:keerthivasan.sde@gmail.com)

I used to assemble PCs at a repair shop. Today I write the software behind the **Create virtual machine** button.

I work on **Hybrid Cloud Platform software**, a multi-tenant cloud platform that lets service providers offer infrastructure under their own brand. Most days I move between ASP.NET applications, background workers and the cloud resources they manage.

## What happens when “Create” fails halfway through?

Suppose the disk is ready but the network request fails. A blind retry could leave a paid resource behind. Here’s how I think about recovery when the disk belongs to this request and the network step made no changes.

```mermaid
flowchart TD
    A[Disk created] --> B[Network request fails]
    B --> C{Continue provisioning?}
    C -->|Yes| D[Reuse the disk and retry networking]
    C -->|No| E[Release the disk]
    D -->|Network ready| F[Start the VM]
```

That question got me interested in the **saga pattern**. My favorite part of system design is working out what each step needs to remember so the next one can recover safely.

## Systems I’ve worked on

- **Kubernetes and LLM services** — I designed and implemented integrations in HCP by extending a provisioning flow that customers already used.
- **Multi-stage approvals** — I designed an n-tier C# system that stores decisions and state transitions in a database. Background workers carry the request forward long after the original HTTP call ends.
- **Hybrid connectivity** — I worked on a service that gives authorized Azure App Service applications secure access to on-premises resources.
- **Live configuration** — I tied cache invalidation to configuration updates, eliminating the 3–5 minute service restarts previously needed to pick up changes.

## Tools I reach for

| Area | Tools |
| --- | --- |
| Web and APIs | C#, .NET, ASP.NET MVC, React, TypeScript |
| Data | Entity Framework, LINQ, SQL Server, PostgreSQL |
| Cloud and virtualization | Azure, Hyper-V, Kubernetes, Docker, Terraform, Ansible |
| Delivery and observability | Azure DevOps, MSTest, Prometheus, Thanos |

## How I ended up on Fedora

My first experiments with technology happened in my father’s mobile shop. In fourth grade, I used the phones to record sounds and shoot short videos. Years later, my brother gave me an old Dell Latitude and told me I could wipe it. I recovered his photos first. I still remember his face when I handed him the USB drive.

Linux gave that laptop a second life. I spent a while installing distributions faster than I could learn them. These days I’m happy on **Fedora**, usually in Bash, and I still have a soft spot for PowerShell.

What I love about **open source** is being able to follow a question all the way into the code, change how a tool behaves and share what I learn.

---

If you’ve ever had a provisioning job fail in an interesting way, [I’d love to hear what happened](mailto:keerthivasan.sde@gmail.com).
