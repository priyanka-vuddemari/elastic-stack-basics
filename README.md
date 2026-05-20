# ELK Stack Overview & Setup Notes

This repository contains essential notes and configuration steps for setting up and managing the **ELK Stack** (Elasticsearch, Logstash, Kibana).

## ⭐ Key Features of ELK


| Component | Core Capability | Key Technical Features |
| :--- | :--- | :--- |
| **Elasticsearch** | **Search & Store** | Distributed indexing, Full-text search, Near Real-Time (NRT) results, RESTful JSON APIs, and Horizontal Scalability. |
| **Logstash** | **Ingest & Transform** | ETL pipeline (Extract, Transform, Load), 200+ plugins, Grok for log parsing, and enrichment (e.g., GeoIP from IP addresses). |
| **Kibana** | **Visualize & Manage** | Real-time interactive dashboards, geospatial mapping (Elastic Maps), Canvas (live slide decks), and alerting systems. |
| **Beats** | **Lightweight Shipping** | Single-purpose agents (Filebeat, Metricbeat) that use minimal CPU/RAM on host machines to ship data to the stack. |

## 🚀 1. Components
* **Elasticsearch**: A distributed, RESTful search and analytics engine.
* **Logstash**: A server-side data processing pipeline that ingests, transforms, and sends data.
* **Kibana**: A visualization tool for Elasticsearch data.

## 🛠️ 2. Quick Start (Docker)
The fastest way to stand up the stack for development is via Docker.

### Elasticsearch
```bash
docker run -d --name my-es -p 9200:9200 -p 9300:9300 \
-e "discovery.type=single-node" \
docker.elastic.co/elasticsearch/elasticsearch:7.17.0
