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

## Summary

Backend and platform engineer with experience in Kubernetes infrastructure for air-gapped and self-hosted environments, and recent research in program synthesis and formal verification. Built the artifact registry for Google's portable data center, created the LLM text-to-SQL prototype behind Google Cloud's Data Insights, and helped take Firebolt's air-gapped product to its first production customers.

## Experience

### [Ashoka University](https://www.ashoka.edu.in/) <span class="cv-date">Jun 2026 – Oct 2026</span>

Research Associate · Programming Languages <span class="cv-note">(fixed-term)</span>
{: .cv-organization }

- Built an OCaml program synthesis tool with a novel branch-and-bound search that exploits program semantics; solves 72 of 75 problems (96%) versus 59% for the standard relaxation baseline.
- Formalized causal interventions and mechanized the graph-surgery / do-operator correspondence in Lean 4, with 15 theorems.

### [Firebolt](https://www.firebolt.io/) <span class="cv-note">(acquired by MongoDB)</span> <span class="cv-date">Nov 2025 – Mar 2026</span>

Software Engineer · Self-hosted Platform
{: .cv-organization }

- Led first-customer proofs of concept to production on the founding team of the air-gapped product.
- Ported Temporal workflow orchestration from SaaS to air-gapped installs, backed by local PostgreSQL for state, unblocking 50+ engineers across teams who had been depending on it.
- Built an air-gapped feature flag system serving 500+ flags, replacing a third-party SaaS license and saving around &#36;50K a year.

### [Google](https://cloud.google.com/) · Google Cloud <span class="cv-date">Jul 2022 – Sep 2025</span>

*Software Engineer · Distributed Cloud Team* <span class="cv-date">(Mar 2024 – Sep 2025)</span>
{: .cv-subrole }

- Designed a Harbor-based artifact registry for a 40kg air-gapped portable data center, serving 300+ internal engineers plus customer workloads. A launch-critical requirement that unlocked sales to three enterprise customers.
- Built the registry backend as Kubernetes controllers in Go, with Cosign signature verification, self-healing, fallback mirrors for high availability, and fully offline bootstrap.
- Built a customer-facing metrics and alerting API on Prometheus and Grafana, and led its v1-to-v2 migration — extending coverage from pods to nodes, namespaces, and clusters.
- Designed an OpenTelemetry metrics adapter that let third-party and customer OTel workloads feed into the internal Cortex stack, and mentored the intern who built it (later hired full time).

*Strategic Cloud Engineer* <span class="cv-date">(Jul 2022 – Mar 2024)</span>
{: .cv-subrole }

- Prototyped an LLM text-to-SQL engine in Python that shipped in Google Cloud's Data Insights, with schema guardrails and accuracy/latency evaluation; validated in proofs of concept with five customers.
- Led a &#36;1B+ retail SaaS's AWS-to-GCP migration, designing Terraform modules for GKE, VPCs, IAM, and organization policies, reused across staging, development, and production.
- Contributed a Python Spark MongoDB-to-BigQuery template to [GoogleCloudPlatform/dataproc-templates](https://github.com/GoogleCloudPlatform/dataproc-templates) that auto-scales to 10TB+.

## Technical Skills

**Languages:** Python, Go, TypeScript, OCaml, SQL, Nix, Lean 4, Rocq
{: .cv-skill }

**Infrastructure:** Kubernetes, Docker, Bazel, Helm, Terraform, GCP, Temporal, gRPC, CI/CD
{: .cv-skill }

**Data & Observability:** PostgreSQL, BigQuery, Spark, Prometheus, Grafana, OpenTelemetry
{: .cv-skill }

**Research Areas:** program synthesis, formal verification, causal inference, language semantics, type systems, SAT-based methods
{: .cv-skill }

## Research & Writing

Maximum Synthesis of Conjunctive Queries by Example-Guided Branch and Bound, Satpreet Makhija. Oct 2026.

Graph Surgery and the Do-Operator: A Precise Correspondence for Acyclic Structural Causal Models. Satpreet Makhija, Aug 2026. [arXiv](https://arxiv.org/abs/2608.17634) · [Lean formalization](https://github.com/SatpreetMakhija/graph-surgery-do-operator/tree/main/mechanization)

How to avoid prompt injection attacks by following prompt engineering best practices. Google Cloud Community, 2023.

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
