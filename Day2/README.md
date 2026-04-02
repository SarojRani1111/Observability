#  Day 2 – Monitoring Tools (Prometheus & Grafana)

##  Introduction

Monitoring tools help collect, store, and visualize system performance data. In DevOps, Prometheus and Grafana are widely used for real-time monitoring.

---

##  What is Prometheus?

Prometheus is an open-source monitoring and alerting tool.

###  Features:
- Collects metrics using HTTP endpoints
- Stores time-series data
- Uses PromQL (query language)
- Supports alerting

###  Example Metrics:
- CPU usage  
- Memory usage  
- Request count  
- Error rate  

---

##  What is Grafana?

Grafana is a visualization tool used to create dashboards from monitoring data.

###  Features:
- Interactive dashboards  
- Graphs and charts  
- Supports multiple data sources  
- Alert visualization  

---

##  Prometheus + Grafana Workflow

Application → Prometheus → Grafana Dashboard

---

##  Architecture

- Application exposes metrics  
- Prometheus collects metrics  
- Grafana visualizes data  

---

##  Why Use Prometheus & Grafana?

- Real-time monitoring  
- Easy visualization  
- Open-source  
- Scalable  

---

##  Use Cases

- Monitor application performance  
- Track system resources  
- Detect anomalies  
- Alert on failures  

---

##  Conclusion

Prometheus and Grafana together provide a powerful monitoring solution for DevOps teams.

---

## Prometheus Setup (Basic Commands)

# Download Prometheus
wget https://github.com/prometheus/prometheus/releases/latest/download/prometheus-*.tar.gz

# Extract
tar -xvf prometheus-*.tar.gz

# Navigate to folder
cd prometheus-*

# Run Prometheus
./prometheus --config.file=prometheus.yml

## Prometheus runs on:
http://localhost:9090

---

## Grafana Setup (Basic Steps)

# Install Grafana (Ubuntu example)

sudo apt update
sudo apt install -y grafana

# Start Grafana
sudo systemctl start grafana-server

# Enable on boot
sudo systemctl enable grafana-server

# Access Grafana:
http://localhost:3000

# Default login:

Username: admin
Password: admin

# Architecture Diagram

Application → Prometheus → Grafana → User Dashboard

---

## How Prometheus Works
Prometheus scrapes metrics from applications
Stores data in time-series format
Grafana visualizes the data

---

## How Grafana Works
Connects to Prometheus as a data source
Creates dashboards using queries
Displays metrics visually (graphs, charts)


## Summary
Prometheus = Data collection & storage
Grafana = Visualization
Together = Complete monitoring solution


# Day 2 - Monitoring Setup

## Tools Used
- Prometheus
- Node Exporter
- Grafana
- Docker

## Files
- prometheus.yml
- docker-compose.yml

![promtheus](day2-images/prometheus.yml-img-1.png)

![docker-compose](day2-images/Docker-composefile-img-2.png)

![grafana](day2-images/grafana-dashboard-img-3.png)

![CPU+Memory-Graph](day2-images/CPU+Memory-Usage-img-4.png)


