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

Software engineer who <mark>built core infrastructure for Google's air-gapped cloud</mark> and Firebolt, and now builds realtime infrastructure for AI red teaming at Truth Audit Labs. With research in program synthesis and formal verification, works closely with researchers to turn new ideas into production systems.

## Experience

### [Truth Audit Labs](https://truthauditlabs.ai/) <span class="cv-date">Oct 2026 – Present</span>

AI Research Engineer · AI Evaluation & Red Teaming
{: .cv-organization }

- <mark>Built infrastructure for adversarial red teaming of voice agents</mark> over LiveKit: realtime session workers sustain live attack runs of 6–7 hours, with recorded audio evidence for every finding.
- Designed the voice runtime for compressed benchmarking, which evaluates voice agents over phone calls.

### [Ashoka University](https://www.ashoka.edu.in/) <span class="cv-date">Jun 2026 – Oct 2026</span>

Research Associate · Programming Languages
{: .cv-organization }

- Designed a novel algorithm for example-guided program synthesis that exploits program semantics.
- Formalized causal interventions and mechanized the graph-surgery/do-operator correspondence in Lean 4.

### [Firebolt](https://www.firebolt.io/) <span class="cv-date">Nov 2025 – Mar 2026</span>

Software Engineer · Self-hosted Platform <span class="cv-note">(company-wide staff reduction)</span>
{: .cv-organization }

- <mark>Built an air-gapped feature flag system from scratch, saving ~&#36;50K a year</mark>; ported Temporal workflow orchestration to air-gapped installs.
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
- Built GKE and VPC Terraform modules and an open-source MongoDB-to-BigQuery Dataproc template.

## Technical Skills

**Infrastructure:** Kubernetes, Docker, Helm, Terraform, GCP, Harbor, Temporal, gRPC, CI/CD
{: .cv-skill }

**Languages:** Go, Python, TypeScript, SQL, Lean 4, Rocq
{: .cv-skill }

**Data & Observability:** PostgreSQL, BigQuery, Spark, Prometheus, Grafana, OpenTelemetry
{: .cv-skill }

**AI & LLMs:** LLM evaluation, red teaming, voice agents, LiveKit, SIP, text-to-SQL, LLM guardrails
{: .cv-skill }

## Research & Writing

Graph Surgery and the Do-Operator: A Precise Correspondence for Acyclic Structural Causal Models. Satpreet Makhija, Aug 2026. [arXiv](https://arxiv.org/abs/2608.17634) · [Code](https://github.com/SatpreetMakhija/graph-surgery-do-operator)

How to avoid prompt injection attack by following prompt engineering best practices. Google Cloud Community, 2023.

## Education

### [Ashoka University](https://www.ashoka.edu.in/) <span class="cv-date">Aug 2018 – Apr 2022</span>

Bachelor of Science (Honours) in Computer Science; Major CGPA: 3.74/4
{: .cv-organization }

</div>
