---
layout: page
title: cv
hide_title: true
content_margin_top: 3
permalink: /cv/
nav: true
nav_order: 3
---

<div class="cv-document" markdown="1">

[Download PDF]({{ '/assets/pdf/satpreet_makhija_cv.pdf' | relative_url }})
{: .cv-download }

## Summary

Software engineer who <mark>built core infrastructure for Google's air-gapped cloud</mark> and Firebolt. Having done research in program synthesis and formal verification, works closely with researchers to turn new ideas into production systems.

## Experience

### [Ashoka University](https://www.ashoka.edu.in/) <span class="cv-date">Jun 2026 – Oct 2026</span>

Research Associate · Programming Languages
{: .cv-organization }

- Designed a novel algorithm for example-guided program synthesis that exploits program semantics.
- Formalized causal interventions and mechanized the graph-surgery/do-operator correspondence in Lean 4.

### [Firebolt](https://www.firebolt.io/) <span class="cv-date">Nov 2025 – Mar 2026</span>

Software Engineer · Self-hosted Platform <span class="cv-note">(company-wide staff reduction)</span>
{: .cv-organization }

- <mark>Built an air-gapped feature flag system from scratch, saving ~&#36;50K a year</mark>; brought Temporal workflow orchestration to air-gapped installs, backed by local PostgreSQL for state management.
- Led early-customer proofs of concept to production on the founding team of the air-gapped product.

### [Google](https://cloud.google.com/distributed-cloud-air-gapped) <span class="cv-date">Mar 2024 – Sep 2025</span>

Software Engineer · Google Cloud, Distributed Cloud Team
{: .cv-organization }

- <mark>Designed a Harbor-based artifact registry for a 40kg air-gapped portable data center</mark>, a P0 requirement that <mark>unlocked sales to 3 large customers</mark>.
- Architected the registry backend using Kubernetes controllers, with self-healing, Cosign signature verification, fallback mirrors for high availability, and fully offline bootstrap.
- Built Prometheus/Grafana monitoring with a customer-facing metrics and alerting API.
- <mark>Led the monitoring API's move from v1 to v2</mark>, extending coverage from pods to nodes, namespaces, and clusters, and phased out v1 with a deprecation plan.
- Designed an OpenTelemetry metrics adapter that took monitoring from Prometheus-only to OpenTelemetry as its internal standard, and mentored the intern who built it, later hired full time.

### [Google](https://cloud.google.com/) <span class="cv-date">Jul 2022 – Mar 2024</span>

Strategic Cloud Engineer · Google Cloud
{: .cv-organization }

- <mark>Researched and prototyped LLM text-to-SQL that shipped in Google Cloud</mark> (Data Insights), with schema guardrails and accuracy/latency evaluation; validated by proofs of concept with 5 customers.
- <mark>Led a &#36;1B+ retail SaaS's AWS-to-GCP migration</mark>, designing Terraform modules for GKE, VPCs, IAM, and organization policies, reused across staging, development, and production.
- Built an open-source <mark>MongoDB-to-BigQuery Dataproc template that auto-scales to 10TB+ on Spark</mark>.

## Technical Skills

**Languages:** Python, Go, TypeScript, SQL, Lean 4, Rocq
{: .cv-skill }

**Infrastructure:** Kubernetes, Docker, Helm, Terraform, GCP, Temporal, FastAPI, gRPC, CI/CD
{: .cv-skill }

**Data & Observability:** PostgreSQL, BigQuery, Spark, Prometheus, Grafana, OpenTelemetry
{: .cv-skill }

## Research & Writing

Graph Surgery and the Do-Operator: A Precise Correspondence for Acyclic Structural Causal Models. Satpreet Makhija, Aug 2026. [arXiv](https://arxiv.org/abs/2608.17634) · [Code](https://github.com/SatpreetMakhija/graph-surgery-do-operator)

How to avoid prompt injection attack by following prompt engineering best practices. Google Cloud Community, 2023.

## Teaching

### Data Structures and Algorithms <span class="cv-date">Monsoon 2026</span>

Fellow with Prof. Aalok Thakkar, [Ashoka University](https://www.ashoka.edu.in/)
{: .cv-organization }

### Machine Learning <span class="cv-date">Summer 2022</span>

TA with Prof. Debayan Gupta, AshokaX
{: .cv-organization }

### Computer Organization and Systems <span class="cv-date">Monsoon 2021</span>

TA with Prof. Manu Awasthi, [Ashoka University](https://www.ashoka.edu.in/)
{: .cv-organization }

## Education

### [Ashoka University](https://www.ashoka.edu.in/) <span class="cv-date">Aug 2018 – Apr 2022</span>

Bachelor of Science (Honours) in Computer Science; Major CGPA: 3.74/4
{: .cv-organization }

</div>
