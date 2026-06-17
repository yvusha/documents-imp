S.No	
1	Create Namespace
2	take licence key from vault
	helm repo add newrelic https://helm-charts.newrelic.com -n newrelic
	helm upgrade --install newrelic-bundle newrelic/nri-bundle -f newrelic-qa01.yml -n newrelic
	
	#Use below commmand to uninstall the newrelic help repo
	#helm uninstall newrelic-bundle -n newrelic

  New Relic is an Application Performance Monitoring (APM) and Observability platform used to monitor:

AKS cluster health
Pods and containers
Application performance
Logs
Infrastructure metrics
Distributed tracing
Alerts and dashboards

With New Relic on AKS, you can see:

AKS Cluster
 ├─ Nodes CPU/Memory
 ├─ Pod CPU/Memory
 ├─ Container Restarts
 ├─ Application Response Time
 ├─ Error Rates
 ├─ Logs
 └─ Alerts
How New Relic is configured in AKS
Step 1: Create New Relic Account

Get:

Account ID
License Key

From New Relic

Step 2: Add New Relic Helm Repository
helm repo add newrelic https://helm-charts.newrelic.com
helm repo update
Step 3: Create Namespace
kubectl create namespace newrelic
Step 4: Create Secret for License Key
kubectl -n newrelic create secret generic newrelic-license-key \
  --from-literal=licenseKey=<YOUR_LICENSE_KEY>
Step 5: Install New Relic Bundle
helm upgrade --install newrelic-bundle newrelic/nri-bundle \
  --namespace=newrelic \
  --set global.licenseKey=<LICENSE_KEY> \
  --set global.cluster=aks-prod

This installs:

Infrastructure agent
Kubernetes integration
Logging integration
Metrics collection
kube-state-metrics
Verify Installation
kubectl get pods -n newrelic

Typical pods:

newrelic-infrastructure
newrelic-logging
kube-state-metrics
nri-metadata-injection
What Data Gets Collected?
Cluster Metrics
Node CPU
Node Memory
Node Disk
Network Usage
Kubernetes Metrics
Pod Restarts
Pod Status
Deployments
DaemonSets
Namespaces
Application Metrics

For Java/.NET/Node.js applications:

Install the language-specific APM agent.

Example (.NET):

NEW_RELIC_LICENSE_KEY
NEW_RELIC_APP_NAME

Then New Relic shows:

Response Time
Throughput
Exceptions
Database Calls
External API Calls
Logging Integration

To collect container logs:

logging:
  enabled: true

Then view logs in New Relic UI.

Common AKS Commands

Check New Relic pods:

kubectl get pods -n newrelic

Check daemonsets:

kubectl get ds -n newrelic

Check logs:

kubectl logs -n newrelic <pod-name>
Typical Production Setup
AKS
 ├─ New Relic Infrastructure Agent
 ├─ kube-state-metrics
 ├─ Log Forwarder
 ├─ APM Agent (.NET/Java)
 └─ Alert Policies

Azure Monitor
       +
New Relic

Many companies use Azure Monitor together with New Relic—Azure Monitor for Azure platform monitoring and New Relic for deep application performance monitoring and troubleshooting.
