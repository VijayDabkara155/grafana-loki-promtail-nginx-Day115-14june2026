Day 114 - Kubernetes Centralized Logging with Grafana, Loki & Promtail

Today I built a centralized logging solution on Kubernetes using Grafana, Loki, and Promtail.

What I Implemented

✅ Created a Kubernetes monitoring namespace

✅ Deployed Loki for log aggregation

✅ Configured Loki Service and Ingress

✅ Deployed Grafana and exposed it through Ingress

✅ Added Loki as a Grafana Data Source

✅ Created Promtail ServiceAccount, ClusterRole, and ClusterRoleBinding

✅ Deployed Promtail as a DaemonSet to collect logs from all cluster nodes

✅ Configured Promtail to forward logs to Loki

✅ Deployed a sample Nginx application

✅ Created Kubernetes Service for Nginx

✅ Generated application traffic and verified log collection

✅ Queried logs in Grafana Explore using LogQL

Architecture
Application Pods
       │
       ▼
   Promtail
       │
       ▼
     Loki
       │
       ▼
   Grafana
       │
       ▼
 Log Visualization
Kubernetes Resources Created
Namespace
├── Grafana Deployment
├── Grafana Service
├── Grafana Ingress
├── Loki Deployment
├── Loki Service
├── Loki Ingress
├── Promtail DaemonSet
├── ServiceAccount
├── ClusterRole
├── ClusterRoleBinding
├── Nginx Deployment
└── Nginx Service
Verification
kubectl get pods -n monitoring

Output confirmed:

grafana   Running
loki      Running
promtail  Running
nginx     Running

Successfully verified:

Grafana ↔ Loki connectivity
Promtail log shipping
Nginx application logs
Log visualization in Grafana Explore
Skills Practiced
Kubernetes
Kustomize
Grafana
Loki
Promtail
RBAC
DaemonSets
Ingress
Observability
Log Aggregation
