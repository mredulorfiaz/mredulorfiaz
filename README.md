# Hi, I'm Gazi Orfiaj Karim

**Senior SRE / Platform Engineer** at Optimizely (Dhaka, UTC+6). I run the distributed systems behind a large SaaS platform and build the tooling other engineers stand on.

## What I work on

- **Kubernetes at fleet scale** — 19 clusters across EKS + GKE at 99.95% uptime, hundreds of microservices, cluster upgrades managed through Terraform with no node-group downtime
- **Platform engineering** — rebuilt RabbitMQ and OpenSearch as Operator-pattern platforms (CRDs, DR failover, alerting) that service teams consume instead of configuring by hand
- **Multi-cloud delivery** — led a net-new EU production region on GCP + AWS end-to-end in 4 weeks across ten workstreams; cross-cloud workload identity with OIDC — no static credentials anywhere
- **Reliability** — cross-region DR with a 15-minute RTO, restore-verified backups, primary on-call with MTTR ≤ 30 minutes
- **Deep debugging** — lately: a 5-10x OOMKill spike across 93 EKS nodes traced to cgroup v2 + malloc-arena fragmentation via dmesg/cAdvisor forensics, fixed fleet-wide
- **AI platform infrastructure** — code-execution sandbox on KVM microVMs (Cloud Hypervisor) and agent-execution autoscaling on Kubernetes HPA; I use agentic workflows (Claude Code) daily for change sets and incident forensics

## Toolbox

Go · Python · Kubernetes (EKS/GKE) · Terraform / Terragrunt · Helm · FluxCD · GitHub Actions + self-hosted ARC runners · Datadog / Prometheus / Grafana / OpenTelemetry · GCP · AWS · Cloudflare

## Note

Most of my day job lives in private repositories — ~3,600 contributions this year (platform code, code review, incident response). The public repos below are older learning projects kept for the history; the work above is what I do now.

Find me on [LinkedIn](https://linkedin.com/in/orfiaj).
