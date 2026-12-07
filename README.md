# Awesome-Streaming-Pipeline-Monitoring

# Top Streaming Pipeline Monitoring Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Apache Kafka, Redpanda, Pulsar, Flink & RabbitMQ Observability, Consumer Lag Tracking, End-to-End Trace Latency & Broker Health*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Streaming Pipeline Monitoring**. These tools visualize event-driven topologies, track consumer group lag, measure end-to-end message latency across brokers and stream processors, inspect topic payloads and schemas, and alert on backpressure or throughput drops.

**Examples** include Datadog Data Streams Monitoring, Confluent Control Center, Redpanda Console, Lenses.io, Conduktor, AKHQ, New Relic, Dynatrace, IBM Instana, and Grafana (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source Kafka/Pulsar/NATS web consoles, lightweight consumer lag exporters, distributed tracing for event streams, stream processor UIs (Flink/Spark), and Prometheus/Grafana observability stacks — ideal for data engineers, SREs, and event-driven platform architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Data Streams Monitoring](https://datadoghq.com)**  
  End-to-end streaming observability platform mapping Kafka, RabbitMQ, SQS, and Kinesis topologies with real-time consumer lag and hop-by-hop pipeline latency.

- **[Confluent Control Center (Confluent Cloud)](https://confluent.io)**  
  Enterprise management and monitoring UI for Apache Kafka clusters offering broker health, consumer lag tracking, Schema Registry governance, and ksqlDB/Flink inspection.

- **[Redpanda Cloud & Console](https://redpanda.com)**  
  Managed streaming data platform featuring a unified developer UI for real-time topic inspection, consumer group lag, schema management, and broker telemetry.

- **[Lenses.io](https://lenses.io)**  
  DataOps and streaming governance portal providing real-time SQL data exploration, topology mapping, alerting, and RBAC across Kafka, MSK, and Event Hubs.

- **[Conduktor](https://conduktor.io)**  
  Enterprise Kafka management and observability platform offering real-time message inspection, consumer lag monitoring, data quality rules, and chaos testing.

- **[New Relic (Kafka & Streaming Monitoring)](https://newrelic.com)**  
  Full-stack observability platform with out-of-the-box Apache Kafka, Flink, and RabbitMQ integrations correlating broker metrics with distributed traces.

- **[Dynatrace](https://dynatrace.com)**  
  AI-powered observability platform automatically discovering Kafka brokers, producers, consumers, and stream processing bottlenecks with Davis AI root-cause analysis.

- **[IBM Instana](https://ibm.com)**  
  Automated enterprise APM and streaming observability tool tracing asynchronous message flows end-to-end across Kafka, RabbitMQ, and IBM MQ.

- **[Grafana Cloud](https://grafana.com)**  
  Managed observability stack offering pre-built Kafka, Redpanda, Flink, and Pulsar dashboards alongside Prometheus metrics and on-call alerting.

- **[StreamNative Cloud (Apache Pulsar)](https://streamnative.io)**  
  Cloud-native messaging and event streaming platform featuring built-in backlog monitoring, broker throughput metrics, and geo-replication observability.

## Open-Source GitHub Projects

- **[Kafka UI (`provectus/kafka-ui` & `kafbat/kafka-ui`)](https://github.com)**  
  Popular, fast open-source web UI for managing and monitoring Apache Kafka clusters, inspecting topics/messages, tracking consumer group lag, and managing schemas.

- **[AKHQ (formerly KafkaHQ)](https://github.com)**  
  Feature-rich open-source web GUI for Apache Kafka supporting live topic data tailing, consumer group lag alerts, Kafka Connect monitoring, and RBAC/SSO.

- **[Redpanda Console (formerly Kowl)](https://github.com)**  
  Developer-friendly open-source web UI for Apache Kafka and Redpanda offering real-time message filtering, consumer group offsets, schema views, and ACL management.

- **[CMAK (Cluster Manager for Apache Kafka)](https://github.com)**  
  Established open-source management and monitoring tool originally built at Yahoo for inspecting Kafka cluster states, brokers, topics, and partition replicas.

- **[Burrow (LinkedIn)](https://github.com)**  
  Specialized open-source monitoring companion for Apache Kafka that evaluates consumer lag across sliding time windows without requiring static threshold rules.

- **[kafka_exporter](https://github.com)**  
  Lightweight open-source Prometheus exporter written in Go that exposes Kafka broker, topic, partition offset, and consumer group lag metrics.

- **[Kafka Lag Exporter](https://github.com)**  
  Open-source Prometheus exporter built in Scala/Akka that calculates both offset lag and estimated time lag (in seconds) for Kafka consumer groups.

- **[Cruise Control (LinkedIn)](https://github.com)**  
  Open-source system designed to continuously monitor Kafka broker resource utilization, detect workload anomalies, and self-heal partition imbalances.

- **[Strimzi (with Prometheus & Grafana Monitoring)](https://github.com)**  
  CNCF Kubernetes operator for running Apache Kafka with built-in JMX Exporter configurations, Cruise Control integration, and ready-to-use Grafana dashboards.

- **[Apache Flink (Web UI & Metrics Reporter)](https://github.com)**  
  Stateful stream processing engine featuring a rich built-in operational dashboard for watermarks, backpressure, checkpointing health, and Prometheus/OTel metrics.

- **[Apache Spark (Structured Streaming UI)](https://github.com)**  
  Unified analytics engine providing a dedicated Structured Streaming web UI tracking input rates, processing latency, batch durations, and state store memory.

- **[Apache NiFi](https://github.com)**  
  Visual dataflow and streaming orchestration platform offering real-time queue backpressure visibility, throughput metrics, and end-to-end data provenance.

- **[RisingWave](https://github.com)**  
  Open-source distributed SQL streaming database with built-in Prometheus/Grafana observability for barrier latency, source throughput, and materialized view lag.

- **[Benthos / Redpanda Connect](https://github.com)**  
  Declarative stateless stream processor exporting granular OpenTelemetry traces and Prometheus metrics across message transformation pipelines.

- **[OpenTelemetry Collector](https://github.com)**  
  Vendor-neutral CNCF telemetry hub with native Kafka, Pulsar, RabbitMQ, and Flink receivers for unified metrics and distributed context propagation across streams.

- **[Prometheus JMX Exporter](https://github.com)**  
  Essential open-source collector exposing deep JVM and broker JMX MBeans (ISR shrinks, under-replicated partitions, request queues) for Kafka and Flink.

- **[Grafana](https://github.com)**  
  Industry-standard open-source visualization and alerting platform widely used to build unified streaming NOC dashboards combining broker JMX, lag, and processor metrics.

- **[Pulsar Manager](https://github.com)**  
  Official open-source web-based management and monitoring console for Apache Pulsar clusters, tenants, namespaces, topics, and subscription backlogs.

- **[RabbitMQ Management Plugin](https://github.com)**  
  Built-in open-source web UI and HTTP API for monitoring RabbitMQ queue depths, message rates, consumer utilization, and node health.

- **[NATS Surveyor / NUI](https://github.com)**  
  Open-source Prometheus exporter and visual dashboard ecosystem for monitoring NATS JetStream streams, consumer acknowledgments, and cluster latency.

### Additional Strong Open-Source Options

- **[Kafdrop](https://github.com)** for a lightweight, zero-config web UI to view Kafka topics, browse Avro/Protobuf/JSON messages, and inspect consumer groups.
- **[kcat (formerly kafkacat)](https://github.com)** for the indispensable open-source CLI swiss-army knife used by engineers to inspect metadata, offsets, and live payloads.
- **[Vector](https://github.com)** for high-performance Rust observability pipelines collecting, transforming, and routing streaming broker logs and metrics.
- **[Jaeger](https://github.com)** for visualizing end-to-end OpenTelemetry distributed traces across asynchronous producer-to-consumer streaming hops.
- **[Keep](https://github.com)** for an open-source AIOps alert hub deduplicating and routing consumer lag spikes and under-replicated partition alerts.

**Frameworks for building custom systems**: Combine **Kafka UI** or **Redpanda Console** (live topic & payload inspection), **Burrow + Prometheus JMX Exporter** (consumer time-lag & broker MBean collection), **OpenTelemetry + Jaeger** (end-to-end producer-to-consumer trace latency), and **Grafana** (unified streaming health dashboards & alerting) for a complete open-source Streaming Pipeline Monitoring stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
