# Kubernetes Monitoring with Prometheus and Grafana

## Overview
Production-grade monitoring setup for Kubernetes cluster using kube-prometheus-stack Helm chart deployed on a local Kind cluster.

## Architecture
Three-tier app (React + Node.js + MongoDB) monitored via:
- Prometheus → metrics collection
- Grafana → visualization and dashboards
- Alertmanager → alert routing
- Node Exporter → node-level metrics
- kube-state-metrics → Kubernetes object metrics

## Prerequisites
- Docker Desktop
- Kind cluster
- kubectl
- Helm v3+

## Installation

### 1. Add Helm Repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

### 2. Create Namespace and Install
kubectl create namespace monitoring
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack --namespace monitoring

### 3. Verify
kubectl get pods -n monitoring

## Access Grafana
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
URL: http://localhost:3000

## Access Prometheus
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090
URL: http://localhost:9090

## Key PromQL Queries
up
container_memory_usage_bytes{namespace="workshop"}
rate(container_cpu_usage_seconds_total{namespace="workshop"}[5m])

## Grafana Dashboards
- Kubernetes / Compute Resources / Cluster
- Kubernetes / Networking / Cluster
- Kubernetes / Kubelet
