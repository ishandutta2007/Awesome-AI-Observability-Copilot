# Awesome-AI-Observability-Copilot

# Awesome AI Observability Copilot [![Awesome](https://awesome.re)](https://awesome.re)



Top AI Observability Copilot (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source AI observability copilots, AIOps incident investigation & root-cause analysis (RCA) agents, natural-language PromQL/LogQL/TraceQL query assistants, Kubernetes AI troubleshooting & SRE copilots, LLM & AI telemetry platforms, and commercial SaaS AI observability assistants.



## Contents



- [Open-Source Software](#open-source-software)

  - [AIOps Incident Investigation, Root-Cause Analysis (RCA) & SRE Copilots](#aiops-incident-investigation-root-cause-analysis-rca--sre-copilots)

  - [Kubernetes & Cloud-Native AI Troubleshooting Assistants](#kubernetes--cloud-native-ai-troubleshooting-assistants)

  - [Open-Source Observability Platforms with AI & Natural-Language Querying](#open-source-observability-platforms-with-ai--natural-language-querying)

  - [AI-Assisted Log Analysis, Anomaly Detection & Alert Correlation](#ai-assisted-log-analysis-anomaly-detection--alert-correlation)

  - [LLM & AI Agent Observability Copilots (OpenTelemetry / Tracing)](#llm--ai-agent-observability-copilots-opentelemetry--tracing)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### AIOps Incident Investigation, Root-Cause Analysis (RCA) & SRE Copilots



* [HolmesGPT (Robusta)](https://holmesgpt.dev) - Open-source AI agent for alert investigation and root-cause analysis that connects to Prometheus, Kubernetes, Loki, and GitHub to diagnose incidents automatically. ([Source Code](https://github.com))

* [Keep](https://keephq.dev) - Open-source AIOps and alert management platform featuring AI-driven alert correlation, deduplication, noise reduction, and automated incident workflows. ([Source Code](https://github.com))

* [OpsMate](https://github.com) - Open-source SRE AI assistant and workflow engine empowering engineers to troubleshoot infrastructure, run diagnostics, and automate runbooks via natural language.

* [IncidentFox](https://github.com) - Open-source AI SRE agent designed to triage production alerts, correlate metrics/logs/deployments, and draft incident postmortems.

* [RCAgent](https://github.com) - Open-source tool-augmented LLM autonomous agent framework from Alibaba engineered for cloud root-cause analysis and log diagnostics.



### Kubernetes & Cloud-Native AI Troubleshooting Assistants



* [K8sGPT](https://k8sgpt.ai) - CNCF open-source tool for scanning Kubernetes clusters, diagnosing pod/node/network issues, and triaging errors in plain English using local or cloud LLMs. ([Source Code](https://github.com))

* [kubectl-ai (Google Cloud Platform)](https://github.com) - Open-source AI-powered Kubernetes assistant translating natural-language intent into `kubectl` commands, manifest fixes, and cluster diagnostics.

* [Botkube](https://botkube.io) - Open-source collaborative troubleshooting and monitoring assistant for Kubernetes integrated with Slack, Microsoft Teams, Discord, and AI diagnostics. ([Source Code](https://github.com))

* [Kopylot](https://github.com) - Open-source AI assistant for Kubernetes built to audit deployments, diagnose failing workloads, and explain cluster state.

* [k9s with AI Plugins](https://k9scli.io) - Terminal-based Kubernetes UI frequently extended with local Ollama/LLM plugins for instant pod log explanation and manifest troubleshooting. ([Source Code](https://github.com))



### Open-Source Observability Platforms with AI & Natural-Language Querying



* [Grafana (with Grafana LLM App)](https://grafana.com) - Industry-standard open-source observability console featuring the open-source `grafana-llm-app` plugin for AI-assisted PromQL/LogQL generation, panel summaries, and incident insights. ([Source Code](https://github.com))

* [SigNoz](https://signoz.io) - Open-source APM, logs, and distributed tracing platform built on OpenTelemetry and ClickHouse for full-stack troubleshooting (open-source Datadog/New Relic alternative). ([Source Code](https://github.com))

* [OpenSearch & OpenSearch Assistant](https://opensearch.org) - Open-source search, log analytics, and observability suite featuring natural-language PPL/SQL query generation and anomaly detection dashboards. ([Source Code](https://github.com))

* [Uptrace](https://uptrace.dev) - Open-source OpenTelemetry APM tool offering distributed tracing, metrics, logs, and SQL-like query exploration across microservices. ([Source Code](https://github.com))

* [HyperDX](https://hyperdx.io) - Open-source developer-friendly observability platform built on ClickHouse and OpenTelemetry unifying session replays, logs, metrics, and traces. ([Source Code](https://github.com))

* [Sentry (Self-Hosted)](https://sentry.io) - Open-source application monitoring and error-tracking platform offering stack-trace diagnostics, performance profiling, and issue grouping. ([Source Code](https://github.com))



### AI-Assisted Log Analysis, Anomaly Detection & Alert Correlation



* [Drain3 (IBM)](https://github.com) - Open-source online log template mining and streaming log parser used in AIOps pipelines to cluster millions of raw logs into structured events.

* [LogAI (Salesforce)](https://github.com) - Open-source library for log analytics and intelligence supporting deep-learning log anomaly detection, clustering, and summarization.

* [Netdata](https://netdata.cloud) - Real-time, high-resolution infrastructure monitoring engine featuring built-in unsupervised machine learning anomaly detection across every collected metric. ([Source Code](https://github.com))

* [VictoriaLogs & VictoriaMetrics](https://victoriametrics.com) - High-performance, cost-efficient open-source time-series and log databases with fast LogsQL querying ideal for AI copilot backends. ([Source Code](https://github.com))



### LLM & AI Agent Observability Copilots (OpenTelemetry / Tracing)



* [Arize Phoenix](https://arize.com) - Open-source AI observability and evaluation platform built on OpenTelemetry for debugging LLM traces, RAG retrieval, and agent trajectories. ([Source Code](https://github.com))

* [Langfuse](https://langfuse.com) - Open-source LLM engineering and observability platform providing nested trace inspection, prompt management, token cost tracking, and automated evals. ([Source Code](https://github.com))

* [OpenLIT](https://openlit.io) - OpenTelemetry-native AI observability stack capturing LLM traces, vector DB spans, token costs, and GPU health metrics. ([Source Code](https://github.com))

* [Traceloop OpenLLMetry](https://traceloop.com) - Open-source OpenTelemetry instrumentation suite giving instant end-to-end observability into LLM frameworks and vector databases. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Microsoft Copilot for Azure & Security](https://microsoft.com) | Cloud operations AI copilot helping SREs and admins query Azure Monitor logs (KQL), troubleshoot AKS clusters, and optimize infrastructure. | $0/mo add-on in Azure Portal (requires active Azure subscription; underlying Azure Monitor resources billed separately) | Azure Free Account: $200 credit for 30 days + 12 months of popular free services | ~$3.5T market cap (~$346.4B TTM revenue) |
| [GitHub Copilot (for Azure / Observability Extensions)](https://github.com) | AI developer assistant bridging application code, CI/CD logs, and live production telemetry to diagnose runtime exceptions. | $10/mo (Pro) or $19/user/mo (Business) | Free forever: 2,000 code completions/mo + limited chat & agent access | ~$3.5T parent market cap (Microsoft; ~$1B+ Copilot ARR) |
| [Datadog Bits AI](https://datadoghq.com) | Autonomous AI observability copilot embedded across Datadog that investigates alerts, summarizes incidents, generates queries, and proposes code fixes. | $15/host/mo (Infrastructure Pro, billed annually) | Free forever: up to 5 Basic hosts, 1-day metric retention; 14-day full-platform free trial | ~$55B–$65B market cap (~$4.3B TTM revenue) |
| [Splunk AI Assistant](https://splunk.com) | Generative AI companion for Splunk Cloud and Enterprise that writes, explains, and optimizes SPL queries from natural language. | ~$150/GB/day list price (Ingest) or Workload SVC packs (starting in thousands/mo) | 14–15 day Splunk Cloud free trial capped at 5 GB/day (self-hosted Splunk Free: 500 MB/day) | $28B acquisition by Cisco (~$4.2B ARR) |
| [Dynatrace Davis CoPilot](https://dynatrace.com) | Generative AI observability assistant combined with causal Davis AI to explain anomalies, generate DQL queries, create workflows, and guide incident remediation. | $7/mo per host (Foundation) or $29/mo per host (Infrastructure); $58/mo per 8 GiB host (Full-Stack) | 15-day free trial with unlimited seats (no permanent free tier) | ~$13B–$13.6B market cap (~$2.18B TTM revenue) |
| [New Relic AI](https://newrelic.com) | Generative AI observability assistant integrated into New Relic One providing plain-English NRQL querying, guided root-cause analysis, and error explanations. | $0.40/GB beyond free tier (Core users ~$49/mo; Pro full-platform seats ~$349/user/mo) | Free forever: 100 GB/mo data ingest, 1 Full Platform User, unlimited Basic Users | $6.5B PE acquisition (~$900M+ ARR) |
| [Grafana Assistant (Grafana Cloud)](https://grafana.com/products/cloud/) | Context-aware AI copilot in Grafana Cloud helping engineers author PromQL/LogQL queries, build dashboards, and investigate alerts. | $19/mo + usage (Pro tier) | Free forever: 10,000 Prometheus metric series, 50 GB logs, 50 GB traces, 14-day retention, 3 users | $6B valuation (~$400M+ ARR) |
| [Chronosphere Lens / AI](https://chronosphere.io) | Cloud-native observability platform leveraging AI-assisted root-cause isolation and telemetry optimization for high-scale microservice environments. | Enterprise annual commitment (typically high 5- to 6-figures/yr via AWS Marketplace / sales) | 2–3 week guided enterprise POC/pilot (no self-serve free tier) | $3.4B acquisition by Palo Alto Networks (~$160M ARR) |
| [Sentry AI (Autofix & Seer)](https://sentry.io) | AI-powered debugging agent inside Sentry that analyzes stack traces, traces root causes across repositories, and generates pull-request fixes. | $26/mo (Team tier, billed annually) | Free forever (Developer): 1 user, 5,000 errors/mo, 10,000 transactions, 50 replays/mo, 30-day retention | ~$3B valuation (~$100M–$130M ARR) |
| [Coralogix Olly](https://coralogix.com) | Full-stack observability AI assistant delivering real-time log/trace insights, natural-language DataPrime queries, and automated incident summaries. | $0.42/GB logs, $0.16/GB traces, $0.05/GB metrics (via $1.50/CXU) | 14-day full-stack free trial, no credit card required (no permanent free tier) | $1.6B valuation (~$150M–$200M ARR) |
| [PagerDuty Advance](https://pagerduty.com) | Generative AI assistant for incident management that surfaces diagnostic context, drafts stakeholder status updates, and automates postmortems in Slack and Teams. | $21/user/mo (Professional, billed annually; Advance add-on ~$415+/mo) | Free forever: up to 5 users, 1 on-call schedule, 1 escalation policy, 100 SMS/phone notifications/mo, 3-mo retention | ~$1.1B–$1.2B market cap (~$493M–$500M ARR) |
| [Honeycomb Query Assistant](https://honeycomb.io) | Natural-language observability copilot translating plain-English debugging questions into structured high-cardinality Honeycomb queries and heatmaps. | $150/mo (Pro tier, 50M events/mo) | Free forever: 20M events/mo, 100M metrics data points/mo, 2,000 EPS rate limit, 2 triggers | $480M valuation (~$11M–$44M est. ARR) |
