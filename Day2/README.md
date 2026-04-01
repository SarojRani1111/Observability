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