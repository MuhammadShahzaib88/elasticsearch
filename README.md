# 🚀 Elasticsearch on Kubernetes | DevOps Monitoring Project

## 📌 Project Overview

This project demonstrates hands-on experience deploying and managing Elasticsearch resources in a self-managed Kubernetes cluster running on AWS EC2.

It also explores Kubernetes monitoring and observability using Prometheus and Grafana.

## 🏗️ Infrastructure

- Cloud Provider: AWS EC2
- Kubernetes: v1.36.8
- Operating System: Ubuntu 26.04.1
- Container Runtime: containerd
- Cluster: 1 Master + 2 Worker Nodes

## ⚙️ Elasticsearch Deployment

Created a dedicated Kubernetes namespace:

`devopsmolvi-elasticsearch`

Configured Elasticsearch service:

- Service Name: `es-cluster`
- Service Type: ClusterIP
- Port: 9200 (HTTP)
- Port: 9300 (Transport)

## 📊 Monitoring Stack

Worked with the following monitoring technologies:

- Prometheus – Metrics collection
- Grafana – Dashboard visualization
- Kubernetes – Container orchestration
- Helm – Monitoring stack installation

Installed the Prometheus community monitoring stack using Helm.

## 📈 Monitoring Activities

- Kubernetes pod network monitoring
- Incoming and outgoing bandwidth
- Received and transmitted packets
- Packet drop monitoring
- Namespace-level metrics visualization

## 🔧 Troubleshooting Experience

Worked on investigating Kubernetes infrastructure issues, including:

- Worker node DiskPressure
- Ephemeral storage utilization
- Pod eviction
- ImagePullBackOff
- Kubernetes scheduling issues

## 💡 Key Learnings

- Kubernetes namespace and service management
- Elasticsearch service deployment
- Helm chart installation
- Prometheus and Grafana monitoring
- Kubernetes troubleshooting
- AWS EC2 infrastructure management

## 🚀 Future Improvements

- Elasticsearch persistent storage
- Resource requests and limits
- Advanced Grafana dashboards
- Prometheus alert rules
- Automated deployment using GitOps

---

**Learn • Build • Monitor • Improve**
