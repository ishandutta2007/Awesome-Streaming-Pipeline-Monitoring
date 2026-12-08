# Awesome-Streaming-Pipeline-Monitoring

![Awesome Streaming Pipeline Monitoring Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="http://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Streaming-Pipeline-Monitoring/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Streaming-Pipeline-Monitoring?style=flat-square&logo=github&color=gold" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Streaming-Pipeline-Monitoring/forks"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Streaming-Pipeline-Monitoring?style=flat-square&logo=github&color=blue" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Streaming-Pipeline-Monitoring/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Streaming-Pipeline-Monitoring?style=flat-square&logo=github&color=red" alt="Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Streaming-Pipeline-Monitoring/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Streaming-Pipeline-Monitoring?style=flat-square&color=green" alt="License"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github&color=purple" /></a>
  <img src="https://img.shields.io/badge/Last%20Updated-December%202026-brightgreen?style=flat-square" alt="Last Updated"/>
</p>

## 🎯 Top Streaming Pipeline Monitoring Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Apache Kafka, Redpanda, Pulsar, Flink & RabbitMQ Observability, Consumer Lag Tracking, End-to-End Trace Latency & Broker Health*

**Last updated: December 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Streaming Pipeline Monitoring**. These tools visualize event-driven topologies, track consumer group lag, measure end-to-end message latency across brokers and stream processors, inspect topic payloads and schemas, and alert on backpressure or throughput drops.

---

### 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [🤝 Support](#-support)
- [📝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The **Streaming Pipeline Monitoring & Observability** market is estimated at **$8.5B+ (2026)** and growing at ~22% CAGR, driven by enterprise adoption of event-driven architectures, Kafka/Pulsar/Flink standardization, and regulatory requirements for data lineage. The sector is **moderately concentrated** — the top 5 vendors (Datadog, Confluent, New Relic, Dynatrace, Grafana Labs) capture ~60% of enterprise spend, but a vibrant open-source ecosystem (Kafka UI, Redpanda Console, Burrow, Grafana, OpenTelemetry) prevents winner-take-all dynamics and keeps pricing pressure on SaaS incumbents.

---

## ☁️ SaaS/Hosted Platforms

Sorted by **company valuation/revenue (descending)** — largest enterprises first.

| 🏢 Product | 💰 Starting Price (USD/mo) | 🆓 Free Tier / Trial Details | 📈 Company Scale (Valuation/Revenue) | 🔗 Link |
|------------|---------------------------|------------------------------|--------------------------------------|---------|
| **Datadog Data Streams Monitoring** | $31/host/mo (APM + Infrastructure) + $0.10/GB logs | 14-day full trial; Free tier: 5 hosts, 1M spans/mo, 50 GB logs/mo forever | ~$38B market cap / $2.1B ARR (2024) | [datadoghq.com](https://datadoghq.com) |
| **Confluent Control Center (Confluent Cloud)** | $0.11/GB in + $0.10/GB out + $0.25/partition/mo | Free tier: 100 GB/mo ingress, 10 partitions, 30-day retention forever | ~$10B market cap / $950M ARR (2024) | [confluent.io](https://confluent.io) |
| **New Relic (Kafka & Streaming Monitoring)** | $0.25/GB ingest (Pro) / $0.50/GB (Enterprise) | Free tier: 100 GB/mo ingest forever + 1 full-platform user | ~$8B market cap / $1.1B ARR (2024) | [newrelic.com](https://newrelic.com) |
| **Dynatrace** | ~$0.08/host/hr (~$58/host/mo) for full stack | 15-day trial; No permanent free tier (PoC only) | ~$14B market cap / $1.5B ARR (2024) | [dynatrace.com](https://dynatrace.com) |
| **Grafana Cloud** | Free: 3 users, 50 GB logs, 10 GB traces, 10k metrics | Free tier forever: 3 users, 50 GB logs/mo, 10 GB traces/mo, 10k series | ~$6B valuation / $200M+ ARR (2024) | [grafana.com](https://grafana.com) |
| **IBM Instana** | Custom enterprise pricing (~$75/host/mo est.) | 14-day trial; No permanent free tier | Part of IBM ($160B market cap) / ~$1B observability revenue | [ibm.com](https://ibm.com) |
| **Lenses.io** | $2,500/mo (Team) / Custom (Enterprise) | 30-day trial; No permanent free tier (Community edition discontinued) | ~$200M valuation (acquired by Celonis 2023) | [lenses.io](https://lenses.io) |
| **Conduktor** | $500/mo (Team, 5 users) / $2,000/mo (Enterprise) | 14-day trial; Free tier: 1 user, 1 cluster, limited features forever | ~$150M valuation / $15M ARR (2024) | [conduktor.io](https://conduktor.io) |
| **Redpanda Cloud & Console** | BYOC: $0.20/GB/hr / Serverless: $0.50/GB | Free tier: 1 cluster, 100 GB/mo ingress, 30-day retention forever | ~$1B valuation / $50M+ ARR (2024) | [redpanda.com](https://redpanda.com) |
| **StreamNative Cloud (Apache Pulsar)** | $0.15/GB in + $0.10/GB out + $0.20/partition/mo | Free tier: 50 GB/mo ingress, 10 partitions, 7-day retention forever | ~$200M valuation / $20M ARR (2024) | [streamnative.io](https://streamnative.io) |

> **Notes:** Prices are **starting/list prices** as of Dec 2026; actual enterprise contracts often include volume discounts, committed use discounts, and bundled suites. "Free tier forever" means a perpetual free plan (not a trial). Trials are time-boxed with full features.

---

## 🔓 Open-Source GitHub Projects

Sorted by **GitHub_Stars (descending)** — most popular first. Each badge links to the repo's stargazers page.

| ⭐ GitHub_Stars | 🔧 Project | 📝 Description | 🔗 Link |
|---------|-----------|----------------|---------|
| [![Grafana Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) | **Grafana** | Industry-standard open-source visualization and alerting platform widely used to build unified streaming NOC dashboards combining broker JMX, lag, and processor metrics. | [grafana/grafana](https://github.com/grafana/grafana) |
| [![Kafka UI Stars](https://img.shields.io/github/stars/provectus/kafka-ui?style=social&color=white)](https://github.com/provectus/kafka-ui/stargazers) | **Kafka UI** (`provectus/kafka-ui`) | Popular, fast open-source web UI for managing and monitoring Apache Kafka clusters, inspecting topics/messages, tracking consumer group lag, and managing schemas. | [provectus/kafka-ui](https://github.com/provectus/kafka-ui) |
| [![Redpanda Console Stars](https://img.shields.io/github/stars/redpanda-data/console?style=social&color=white)](https://github.com/redpanda-data/console/stargazers) | **Redpanda Console** (formerly Kowl) | Developer-friendly open-source web UI for Apache Kafka and Redpanda offering real-time message filtering, consumer group offsets, schema views, and ACL management. | [redpanda-data/console](https://github.com/redpanda-data/console) |
| [![AKHQ Stars](https://img.shields.io/github/stars/akhq/akhq?style=social&color=white)](https://github.com/akhq/akhq/stargazers) | **AKHQ** (formerly KafkaHQ) | Feature-rich open-source web GUI for Apache Kafka supporting live topic data tailing, consumer group lag alerts, Kafka Connect monitoring, and RBAC/SSO. | [akhq/akhq](https://github.com/akhq/akhq) |
| [![Apache Flink Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers) | **Apache Flink** (Web UI & Metrics Reporter) | Stateful stream processing engine featuring a rich built-in operational dashboard for watermarks, backpressure, checkpointing health, and Prometheus/OTel metrics. | [apache/flink](https://github.com/apache/flink) |
| [![Apache NiFi Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers) | **Apache NiFi** | Visual dataflow and streaming orchestration platform offering real-time queue backpressure visibility, throughput metrics, and end-to-end data provenance. | [apache/nifi](https://github.com/apache/nifi) |
| [![OpenTelemetry Collector Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) | **OpenTelemetry Collector** | Vendor-neutral CNCF telemetry hub with native Kafka, Pulsar, RabbitMQ, and Flink receivers for unified metrics and distributed context propagation across streams. | [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) |
| [![Strimzi Stars](https://img.shields.io/github/stars/strimzi/strimzi-kafka-operator?style=social&color=white)](https://github.com/strimzi/strimzi-kafka-operator/stargazers) | **Strimzi** (with Prometheus & Grafana Monitoring) | CNCF Kubernetes operator for running Apache Kafka with built-in JMX Exporter configurations, Cruise Control integration, and ready-to-use Grafana dashboards. | [strimzi/strimzi-kafka-operator](https://github.com/strimzi/strimzi-kafka-operator) |
| [![Apache Pulsar Stars](https://img.shields.io/github/stars/apache/pulsar?style=social&color=white)](https://github.com/apache/pulsar/stargazers) | **Apache Pulsar** (Pulsar Manager) | Official open-source web-based management and monitoring console for Apache Pulsar clusters, tenants, namespaces, topics, and subscription backlogs. | [apache/pulsar](https://github.com/apache/pulsar) |
| [![RisingWave Stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers) | **RisingWave** | Open-source distributed SQL streaming database with built-in Prometheus/Grafana observability for barrier latency, source throughput, and materialized view lag. | [risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave) |
| [![Benthos / Redpanda Connect Stars](https://img.shields.io/github/stars/redpanda-data/benthos?style=social&color=white)](https://github.com/redpanda-data/benthos/stargazers) | **Benthos / Redpanda Connect** | Declarative stateless stream processor exporting granular OpenTelemetry traces and Prometheus metrics across message transformation pipelines. | [redpanda-data/benthos](https://github.com/redpanda-data/benthos) |
| [![Cruise Control Stars](https://img.shields.io/github/stars/linkedin/cruise-control?style=social&color=white)](https://github.com/linkedin/cruise-control/stargazers) | **Cruise Control** (LinkedIn) | Open-source system designed to continuously monitor Kafka broker resource utilization, detect workload anomalies, and self-heal partition imbalances. | [linkedin/cruise-control](https://github.com/linkedin/cruise-control) |
| [![Kafdrop Stars](https://img.shields.io/github/stars/obsidiandynamics/kafdrop?style=social&color=white)](https://github.com/obsidiandynamics/kafdrop/stargazers) | **Kafdrop** | Lightweight, zero-config web UI to view Kafka topics, browse Avro/Protobuf/JSON messages, and inspect consumer groups. | [obsidiandynamics/kafdrop](https://github.com/obsidiandynamics/kafdrop) |
| [![Burrow Stars](https://img.shields.io/github/stars/linkedin/Burrow?style=social&color=white)](https://github.com/linkedin/Burrow/stargazers) | **Burrow** (LinkedIn) | Specialized open-source monitoring companion for Apache Kafka that evaluates consumer lag across sliding time windows without requiring static threshold rules. | [linkedin/Burrow](https://github.com/linkedin/Burrow) |
| [![Vector Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers) | **Vector** | High-performance Rust observability pipelines collecting, transforming, and routing streaming broker logs and metrics. | [vectordotdev/vector](https://github.com/vectordotdev/vector) |
| [![Apache Spark Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers) | **Apache Spark** (Structured Streaming UI) | Unified analytics engine providing a dedicated Structured Streaming web UI tracking input rates, processing latency, batch durations, and state store memory. | [apache/spark](https://github.com/apache/spark) |
| [![CMAK Stars](https://img.shields.io/github/stars/yahoo/CMAK?style=social&color=white)](https://github.com/yahoo/CMAK/stargazers) | **CMAK** (Cluster Manager for Apache Kafka) | Established open-source management and monitoring tool originally built at Yahoo for inspecting Kafka cluster states, brokers, topics, and partition replicas. | [yahoo/CMAK](https://github.com/yahoo/CMAK) |
| [![Jaeger Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers) | **Jaeger** | Visualizing end-to-end OpenTelemetry distributed traces across asynchronous producer-to-consumer streaming hops. | [jaegertracing/jaeger](https://github.com/jaegertracing/jaeger) |
| [![Prometheus JMX Exporter Stars](https://img.shields.io/github/stars/prometheus/jmx_exporter?style=social&color=white)](https://github.com/prometheus/jmx_exporter/stargazers) | **Prometheus JMX Exporter** | Essential open-source collector exposing deep JVM and broker JMX MBeans (ISR shrinks, under-replicated partitions, request queues) for Kafka and Flink. | [prometheus/jmx_exporter](https://github.com/prometheus/jmx_exporter) |
| [![kafka_exporter Stars](https://img.shields.io/github/stars/danielqsj/kafka_exporter?style=social&color=white)](https://github.com/danielqsj/kafka_exporter/stargazers) | **kafka_exporter** | Lightweight open-source Prometheus exporter written in Go that exposes Kafka broker, topic, partition offset, and consumer group lag metrics. | [danielqsj/kafka_exporter](https://github.com/danielqsj/kafka_exporter) |
| [![Kafka Lag Exporter Stars](https://img.shields.io/github/stars/lightbend/kafka-lag-exporter?style=social&color=white)](https://github.com/lightbend/kafka-lag-exporter/stargazers) | **Kafka Lag Exporter** | Open-source Prometheus exporter built in Scala/Akka that calculates both offset lag and estimated time lag (in seconds) for Kafka consumer groups. | [lightbend/kafka-lag-exporter](https://github.com/lightbend/kafka-lag-exporter) |
| [![RabbitMQ Management Plugin Stars](https://img.shields.io/github/stars/rabbitmq/rabbitmq-management?style=social&color=white)](https://github.com/rabbitmq/rabbitmq-management/stargazers) | **RabbitMQ Management Plugin** | Built-in open-source web UI and HTTP API for monitoring RabbitMQ queue depths, message rates, consumer utilization, and node health. | [rabbitmq/rabbitmq-management](https://github.com/rabbitmq/rabbitmq-management) |
| [![NATS Surveyor / NUI Stars](https://img.shields.io/github/stars/nats-io/nats-surveyor?style=social&color=white)](https://github.com/nats-io/nats-surveyor/stargazers) | **NATS Surveyor / NUI** | Open-source Prometheus exporter and visual dashboard ecosystem for monitoring NATS JetStream streams, consumer acknowledgments, and cluster latency. | [nats-io/nats-surveyor](https://github.com/nats-io/nats-surveyor) |
| [![Keep Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers) | **Keep** | Open-source AIOps alert hub deduplicating and routing consumer lag spikes and under-replicated partition alerts. | [keephq/keep](https://github.com/keephq/keep) |
| [![kcat Stars](https://img.shields.io/github/stars/edenhill/kcat?style=social&color=white)](https://github.com/edenhill/kcat/stargazers) | **kcat** (formerly kafkacat) | Indispensable open-source CLI swiss-army knife used by engineers to inspect metadata, offsets, and live payloads. | [edenhill/kcat](https://github.com/edenhill/kcat) |

---

### 🛠️ Frameworks for Building Custom Systems

Combine **Kafka UI** or **Redpanda Console** (live topic & payload inspection), **Burrow + Prometheus JMX Exporter** (consumer time-lag & broker MBean collection), **OpenTelemetry + Jaeger** (end-to-end producer-to-consumer trace latency), and **Grafana** (unified streaming health dashboards & alerting) for a complete open-source **Streaming Pipeline Monitoring** stack.

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Streaming-Pipeline-Monitoring&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Streaming-Pipeline-Monitoring&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Streaming-Pipeline-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Streaming-Pipeline-Monitoring&type=date&legend=top-left)

---

## 🤝 Support

🙏 **Thank you for visiting this curated list!**  

If you find this repository useful, please consider:
- ⭐ **Starring** this repo to help others discover it
- 🍴 **Forking** to customize for your team
- 📢 **Sharing** with colleagues and on social media
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support keeps this list fresh and comprehensive! 💜

---

## 📝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Open a PR with a clear description of changes.
4. Keep descriptions factual and link to official sites.

---

## ⚠️ Disclaimer

This list is curated for informational purposes only. Pricing, features, and free-tier details change frequently — always verify with the vendor/project before making decisions. Inclusion does not imply endorsement. The author is not affiliated with any listed company or project.

---

<div align="center">
  <sub>Made with ❤️ by <a href="https://github.com/ishandutta2007">ishandutta2007</a> • Last updated: December 2026</sub>
</div>
