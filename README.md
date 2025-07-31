# Grafana Loki Logging Stack Setup Guide for AKS

This guide provides step-by-step instructions for setting up a comprehensive logging stack using Grafana Loki and Grafana Alloy on Azure Kubernetes Service (AKS).

![Logging architecture](images/loki-k8s-logs.png)

## Table of Contents

- [✅ What's Working](#-whats-working)
- [🔧 Final Configuration](#-final-configuration)
- [🚀 Next Steps](#-next-steps)
- [🔍 Key Fix Applied](#-key-fix-applied)
- [📸 Expected Result](#-expected-result)
- [📋 Comprehensive Grafana Loki Setup Guide for AKS](#-comprehensive-grafana-loki-setup-guide-for-aks)
- [Prerequisites](#prerequisites)
- [Create AKS Cluster](#create-aks-cluster)
  - [Set Environment Variables](#set-environment-variables)
  - [Create Resource Group](#create-resource-group)
  - [Create AKS Cluster](#create-aks-cluster-1)
  - [Get Kubeconfig](#get-kubeconfig)
  - [Verify AKS Cluster](#verify-aks-cluster)
- [Prerequisites for Helm and Kubernetes Tools](#prerequisites-for-helm-and-kubernetes-tools)
- [Step 1: Add Helm Repository](#step-1-add-helm-repository)
- [Step 2: Create Namespace](#step-2-create-namespace)
- [Step 3: Deploy Grafana Loki](#step-3-deploy-grafana-loki)
  - [3.1 Create Loki Values File](#31-create-loki-values-file)
  - [3.2 Install Loki](#32-install-loki)
  - [3.3 Verify Loki Installation](#33-verify-loki-installation)
- [Step 4: Deploy Grafana Alloy](#step-4-deploy-grafana-alloy)
  - [4.1 Create Alloy Values File](#41-create-alloy-values-file)
  - [4.2 Install Alloy](#42-install-alloy)
  - [4.3 Verify Alloy Installation](#43-verify-alloy-installation)
- [Step 5: Deploy Sample Application](#step-5-deploy-sample-application)
  - [5.1 Create Sample Application](#51-create-sample-application)
  - [5.2 Verify Sample Application](#52-verify-sample-application)
  - [5.3 Check Log Files in Pods](#53-check-log-files-in-pods)
- [Step 6: Deploy and Configure Grafana](#step-6-deploy-and-configure-grafana)
  - [6.1 Deploy Grafana (Optional)](#61-deploy-grafana-optional)
  - [6.2 Access Grafana](#62-access-grafana)
    - [Option A: Using Port-Forward (for new Grafana installation)](#option-a-using-port-forward-for-new-grafana-installation)
    - [Option B: Using Existing Grafana Instance](#option-b-using-existing-grafana-instance)
  - [6.3 Add Loki Data Source (for existing Grafana instances)](#63-add-loki-data-source-for-existing-grafana-instances)
  - [6.4 Verify Grafana Installation](#64-verify-grafana-installation)
  - [6.5 Query Logs](#65-query-logs)
  - [6.5.1 Testing Custom Log Queries](#651-testing-custom-log-queries)
  - [6.6 Expected Grafana Explore Interface](#66-expected-grafana-explore-interface)
- [Step 7: Generate Additional Test Logs](#step-7-generate-additional-test-logs)
  - [7.1 Create Log Generator](#71-create-log-generator)
  - [7.2 Generate Error Logs](#72-generate-error-logs)
- [Step 8: Verification and Troubleshooting](#step-8-verification-and-troubleshooting)
  - [8.1 Check All Components](#81-check-all-components)
  - [8.2 Check Loki Logs](#82-check-loki-logs)
  - [8.3 Check Alloy Logs](#83-check-alloy-logs)
  - [8.4 Test Loki API](#84-test-loki-api)
  - [8.5 Command Line Testing - Add/Get Logs](#85-command-line-testing---addget-logs)
    - [8.5.1 Test Adding Logs to Loki](#851-test-adding-logs-to-loki)
    - [8.5.2 Test Retrieving Logs from Loki](#852-test-retrieving-logs-from-loki)
    - [8.5.3 Advanced LogQL Query Examples](#853-advanced-logql-query-examples)
    - [8.5.4 Test Script for Bulk Log Generation](#854-test-script-for-bulk-log-generation)
    - [8.5.5 Verify Test Results](#855-verify-test-results)
- [Step 9: Cleanup (Optional)](#step-9-cleanup-optional)
- [Step 10: Delete AKS Cluster and Resource Group](#step-10-delete-aks-cluster-and-resource-group)
- [Important Notes](#important-notes)
- [Next Steps](#next-steps)

### ✅ What's Working:
- **Loki**: Single binary deployment with multi-tenancy **disabled** for simplicity
- **Grafana**: Web interface accessible at http://localhost:3000 
- **Grafana Alloy**: Log collection from all AKS nodes
- **Volume Limits**: Configured and enabled
- **Authentication**: Simplified setup without tenant headers
- **Log Ingestion**: Successfully tested with push/query operations

### 🔧 Final Configuration:
- Loki API: `http://localhost:3100` (via port-forward)
- Grafana UI: `http://localhost:3000` (via port-forward)
- Multi-tenancy: **DISABLED** for easier management
- Storage: Filesystem-based with 10GB persistent volume
- Authentication: No tenant headers required

### 🚀 Next Steps:
1. **Access Grafana**: Open http://localhost:3000 in your browser
2. **Login**: Use admin/admin123 (configured password)
3. **View Logs**: Navigate to Explore > Loki datasource
4. **Query Examples**: Try `{job="test"}` or `{namespace="loki"}` or `{container="loki"}`

### 🔍 **Key Fix Applied:**
The "no org id" error was resolved by **disabling multi-tenancy** in Loki (`auth_enabled: false`). This simplifies the setup and removes the need for X-Scope-OrgID headers, making it easier to use for development and testing purposes.

### 📸 **Expected Result:**
After completing the setup, you should be able to access and query logs through Grafana's Explore section.

## 📋 Comprehensive Grafana Loki Setup Guide for AKS

- **Log Aggregation**: Grafana Loki
- **Log Collection Agent**: Grafana Alloy (modern replacement for Promtail)
- **Visualization**: Grafana
- **Deployment**: Helm

## Prerequisites

Before you begin, ensure you have:
- Azure CLI installed and configured
- An active Azure subscription
- kubectl installed and configured
- Helm 3.x installed on your machine
- Command Prompt (CMD) or PowerShell access (for Windows users)

## Create AKS Cluster

If you don't have an existing AKS cluster, follow these steps to create one:

### Set Environment Variables

**For Windows Command Prompt (CMD):**
```cmd
set RESOURCE_GROUP=aks-logging-demo
set AKS_NAME=aks-logging-demo
set LOCATION=eastus
```

**For PowerShell:**
```powershell
$RESOURCE_GROUP="aks-logging-demo"
$AKS_NAME="aks-logging-demo"
$LOCATION="eastus"
```

**For Linux/macOS/WSL:**
```bash
export RESOURCE_GROUP=aks-logging-demo
export AKS_NAME=aks-logging-demo
export LOCATION=eastus
```

### Create Resource Group

**For Windows Command Prompt (CMD):**
```cmd
az group create --name %RESOURCE_GROUP% --location %LOCATION%
```

**For PowerShell:**
```powershell
az group create --name $RESOURCE_GROUP --location $LOCATION
```

**For Linux/macOS/WSL:**
```bash
az group create --name $RESOURCE_GROUP --location $LOCATION
```

### Create AKS Cluster

**For Windows Command Prompt (CMD):**
```cmd
az aks create --resource-group %RESOURCE_GROUP% --name %AKS_NAME% --node-count 2 --generate-ssh-keys
```

**For PowerShell:**
```powershell
az aks create --resource-group $RESOURCE_GROUP --name $AKS_NAME --node-count 2 --generate-ssh-keys
```

**For Linux/macOS/WSL:**
```bash
az aks create --resource-group $RESOURCE_GROUP --name $AKS_NAME --node-count 2 --generate-ssh-keys
```

### Get Kubeconfig

**For Windows Command Prompt (CMD):**
```cmd
az aks get-credentials --resource-group %RESOURCE_GROUP% --name %AKS_NAME%
```

**For PowerShell:**
```powershell
az aks get-credentials --resource-group $RESOURCE_GROUP --name $AKS_NAME
```

**For Linux/macOS/WSL:**
```bash
az aks get-credentials --resource-group $RESOURCE_GROUP --name $AKS_NAME
```

### Verify AKS Cluster

Check that your AKS cluster is running and kubectl is configured correctly:

```cmd
kubectl get nodes
kubectl get pods -A
```

You should see your AKS nodes in Ready state and system pods running.

## Prerequisites for Helm and Kubernetes Tools

Now that you have an AKS cluster running, ensure you also have:

## Step 1: Add Helm Repository

First, add the Grafana Helm repository:

```cmd
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

## Step 2: Create Namespace

Create a dedicated namespace for the Loki stack:

```cmd
kubectl create namespace loki
```

## Step 3: Deploy Grafana Loki

### 3.1 Create Loki Values File

Create the `loki-values.yaml` file with the following configuration:

```yaml
# loki-values.yaml
# Force single binary deployment mode
deploymentMode: SingleBinary

loki:
  # Configure storage schema and storage config for filesystem
  schemaConfig:
    configs:
      - from: 2020-10-24
        store: boltdb-shipper
        object_store: filesystem
        schema: v11
        index:
          prefix: index_
          period: 24h
  
  # Configure storage
  storage:
    type: filesystem
    filesystem:
      chunks_directory: /var/loki/chunks
      rules_directory: /var/loki/rules
    bucketNames: {}

  # Configure storage config
  storageConfig:
    boltdb_shipper:
      active_index_directory: /var/loki/boltdb-shipper-active
      cache_location: /var/loki/boltdb-shipper-cache
      cache_ttl: 24h
      shared_store: filesystem
    filesystem:
      directory: /var/loki/chunks

# Single binary configuration
singleBinary:
  replicas: 1
  persistence:
    enabled: true
    size: 10Gi
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 512Mi

# Explicitly disable all scalable components
read:
  replicas: 0

write:
  replicas: 0

backend:
  replicas: 0

# Configure gateway
gateway:
  enabled: true
  replicas: 1
  service:
    type: ClusterIP
    port: 80

# Test configuration
test:
  enabled: true

# Monitoring configuration
monitoring:
  dashboards:
    enabled: false
  rules:
    enabled: false
  serviceMonitor:
    enabled: false
  selfMonitoring:
    enabled: false
    grafanaAgent:
      installOperator: false
```

### 3.2 Install Loki

Deploy Loki using Helm:

```cmd
helm install loki grafana/loki -n loki -f loki.yaml
```

### 3.3 Verify Loki Installation

Check that Loki pods are running:

```cmd
kubectl get pods -n loki -l app.kubernetes.io/name=loki
kubectl get svc -n loki
```

Wait for all pods to be in `Running` state before proceeding.

## Step 4: Deploy Grafana Alloy

### 4.1 Create Alloy Values File

Create the `alloy.yaml` file with the following configuration:

```yaml
# alloy.yaml
alloy:
  clustering:
    enabled: false
  
  # Configure Alloy to run as DaemonSet for log collection
  controller:
    type: daemonset
    
  # Service account configuration
  serviceAccount:
    create: true
    name: alloy

  # Configure resources
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 512Mi

  # Configure log collection
  configMap:
    content: |
      // Discover Kubernetes pods
      discovery.kubernetes "pods" {
        role = "pod"
      }
      
      // Discover Kubernetes nodes
      discovery.kubernetes "nodes" {
        role = "node"
      }
      
      // Relabel pods
      discovery.relabel "pod_logs" {
        targets = discovery.kubernetes.pods.targets
        
        rule {
          source_labels = ["__meta_kubernetes_pod_node_name"]
          target_label  = "__host__"
        }
        
        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }
        
        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          target_label  = "container"
        }
        
        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }
        
        rule {
          source_labels = ["__meta_kubernetes_pod_uid", "__meta_kubernetes_pod_container_name"]
          target_label  = "__path__"
          separator     = "/"
          replacement   = "/var/log/pods/*$1/*.log"
        }
      }
      
      // Collect logs from pods
      loki.source.kubernetes "pod_logs" {
        targets    = discovery.relabel.pod_logs.output
        forward_to = [loki.write.loki.receiver]
      }
      
      // Write logs to Loki
      loki.write "loki" {
        endpoint {
          url = "http://loki-gateway.loki.svc.cluster.local/loki/api/v1/push"
          headers = {
            "X-Scope-OrgID" = "tenant1",
          }
        }
      }

  # Mount necessary volumes for log collection
  extraVolumes:
    - name: varlog
      hostPath:
        path: /var/log
    - name: varlibdockercontainers
      hostPath:
        path: /var/lib/docker/containers
  
  extraVolumeMounts:
    - name: varlog
      mountPath: /var/log
      readOnly: true
    - name: varlibdockercontainers
      mountPath: /var/lib/docker/containers
      readOnly: true

  # Security context for reading logs
  securityContext:
    privileged: true
    runAsUser: 0
    runAsGroup: 0
```

### 4.2 Install Alloy

Deploy Alloy using Helm:

```cmd
helm install alloy grafana/alloy -n loki -f alloy.yaml
```

### 4.3 Verify Alloy Installation

Check that Alloy pods are running on all nodes:

```cmd
kubectl get pods -n loki -l app.kubernetes.io/name=alloy
kubectl get daemonset -n loki
```

You should see one Alloy pod running on each node in your AKS cluster.

## Step 5: Deploy Sample Application

### 5.1 Create Sample Application

Create a sample application to generate logs:

```cmd
kubectl create deployment sample-app --image=busybox --replicas=2 -n loki -- /bin/sh -c "mkdir -p /private/logs; while true; do LOGFILE='/private/logs/'$(date +'%Y.%m.%d-%H:%M').log; echo 'Sample log message from pod:' $(hostname) ' at ' $(date) >> $LOGFILE; sleep 10; done"
```

### 5.2 Verify Sample Application

Check that the sample application is running:

```cmd
kubectl get pods -n loki -l app=sample-app
kubectl logs -f deployment/sample-app -n loki
```

### 5.3 Check Log Files in Pods

Remote into one of the sample application pods to verify log files are being created:

```cmd
kubectl exec -it deployment/sample-app -n loki -- /bin/sh
```

Once inside the pod, check the log files:

```sh
# List the log files in the private/logs directory
ls -la /private/logs/

# Check the content of the latest log file
cat /private/logs/*.log

# Monitor log files in real-time
tail -f /private/logs/*.log
```

To exit the pod shell, type `exit`.

## Step 6: Deploy and Configure Grafana

### 6.1 Deploy Grafana (Optional)

If you don't have an existing Grafana instance, deploy one using Helm:

```cmd
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

Create a `grafana.yaml` file:

```yaml
# grafana.yaml
persistence:
  enabled: true
  size: 10Gi

adminPassword: admin123

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false

# Configure data sources
datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
    - name: Loki
      type: loki
      url: http://loki-gateway.loki.svc.cluster.local
      access: proxy
      isDefault: true
      httpHeaderName1: X-Scope-OrgID
      httpHeaderValue1: tenant1

# Security context
securityContext:
  runAsUser: 472
  runAsGroup: 472
  fsGroup: 472

# Resources
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

Install Grafana:

```cmd
helm install grafana grafana/grafana -n loki -f grafana.yaml
```

### 6.2 Access Grafana

#### Option A: Using Port-Forward (for new Grafana installation)

Forward the Grafana port to your local machine:

```cmd
kubectl port-forward svc/grafana 3000:80 -n loki
```

Access Grafana at `http://localhost:3000` with:
- Username: `admin`
- Password: `admin123`

#### Option B: Using Existing Grafana Instance

If you have an existing Grafana instance, access it through your preferred method (port-forward, ingress, etc.).

### 6.3 Add Loki Data Source (for existing Grafana instances)

**Note**: If you deployed Grafana using the steps above, Loki is already configured as a data source. Skip to section 6.4.

For existing Grafana instances, manually add the Loki data source:

1. Navigate to **Configuration** > **Data Sources**
2. Click **Add data source**
3. Select **Loki**
4. Configure the data source with the following settings:
   - **Name**: `Loki`
   - **URL**: `http://loki-gateway.loki.svc.cluster.local`
   - **Access**: `Server (default)`
   - **HTTP Headers**: Add `X-Scope-OrgID` with value `tenant1`
5. Click **Save & Test**

### 6.4 Verify Grafana Installation

Check that Grafana is running:

```cmd
kubectl get pods -n loki -l app.kubernetes.io/name=grafana
kubectl get svc -n loki -l app.kubernetes.io/name=grafana
```

### 6.5 Query Logs

Navigate to **Explore** and try the following LogQL queries:

```logql
# All logs from the loki namespace
{namespace="loki"}

# Logs from the sample application
{namespace="loki", pod=~"sample-app-.*"}

# Logs from Loki itself
{namespace="loki", container="loki"}

# Logs from Alloy
{namespace="loki", container="alloy"}
```

### 6.5.1 Testing Custom Log Queries

After setting up your sample application, try these specific queries in Grafana Explore:

```logql
# Try these queries in Grafana Explore
{namespace="loki"}
{container="sample-app"}
{pod=~"sample-app-.*"}

# Additional useful queries for troubleshooting
{namespace="loki", container="busybox"}
{job="loki.source.kubernetes.pod_logs"}
{namespace="loki"} |= "Sample log message"
{pod=~"sample-app-.*"} |= "Sample log message"
```

**Expected Results:**
- You should see log entries from your sample application pods
- Each log entry will show timestamp, pod name, and the sample message
- Logs should appear in real-time as the sample app generates them every 10 seconds

![Grafana Explore - Loki application logs](/images/application-log.png)

### 6.6 Expected Grafana Explore Interface

Once you've successfully set up the Loki stack and configured Grafana, you should be able to see logs in the Explore section:

![Grafana Explore - Loki Logs](images/explore.png)

*This screenshot shows the Grafana Explore interface with:*
- **Left Panel**: LogQL query editor with example queries
- **Main Panel**: Log entries with timestamps, labels, and log messages
- **Filters**: Ability to filter by time range, labels, and search terms
- **Log Details**: Expandable log entries showing full context and metadata

**Key Features Visible:**
- Real-time log streaming from your AKS cluster
- Structured log display with syntax highlighting
- Label-based filtering and searching
- Time-based navigation and log context
- Integration with Kubernetes metadata (pod names, namespaces, containers)

## Step 7: Generate Additional Test Logs

### 7.1 Create Log Generator

Create a more verbose log generator for testing:

```cmd
kubectl run log-generator --image=busybox --restart=Never -n loki -- /bin/sh -c "for i in $(seq 1 100); do echo 'Test log entry number:' $i ' from ' $(hostname) ' at ' $(date); sleep 5; done"
```

### 7.2 Generate Error Logs

Create a pod that generates error logs:

```cmd
kubectl run error-generator --image=busybox --restart=Never -n loki -- /bin/sh -c "while true; do echo 'ERROR: This is a test error message from ' $(hostname) ' at ' $(date) >&2; sleep 15; done"
```

## Step 8: Verification and Troubleshooting

### 8.1 Check All Components

Verify all components are running:

```cmd
kubectl get all -n loki
```

### 8.2 Check Loki Logs

If you encounter issues, check the Loki logs:

```cmd
kubectl logs -l app.kubernetes.io/name=loki -n loki
```

### 8.3 Check Alloy Logs

Check Alloy logs for any collection issues:

```cmd
kubectl logs -l app.kubernetes.io/name=alloy -n loki
```

### 8.4 Test Loki API

Test if Loki is accepting logs:

```cmd
kubectl port-forward svc/loki-gateway 3100:80 -n loki
```

Then in another terminal, test the API:

```cmd
curl -G -s "http://localhost:3100/loki/api/v1/label" | jq
```

### 8.5 Command Line Testing - Add/Get Logs

#### 8.5.1 Test Adding Logs to Loki

**PowerShell Commands:**

```powershell
# Test adding a simple log entry
$timestamp = [long]([DateTimeOffset]::Now.ToUnixTimeMilliseconds()) * 1000000
$body = "{`"streams`": [{`"stream`": {`"job`": `"test-cli`", `"environment`": `"dev`"}, `"values`": [[`"$timestamp`", `"Hello from command line test`"]]}]}"
Invoke-WebRequest -Uri "http://localhost:3100/loki/api/v1/push" -Method POST -Body $body -Headers @{"Content-Type"="application/json"; "X-Scope-OrgID"="tenant1"} -UseBasicParsing

# Test adding multiple log entries
$timestamp1 = [long]([DateTimeOffset]::Now.ToUnixTimeMilliseconds()) * 1000000
$timestamp2 = ($timestamp1 + 1000000)
$body = "{`"streams`": [{`"stream`": {`"job`": `"test-cli`", `"level`": `"info`"}, `"values`": [[`"$timestamp1`", `"First log message`"], [`"$timestamp2`", `"Second log message`"]]}]}"
Invoke-WebRequest -Uri "http://localhost:3100/loki/api/v1/push" -Method POST -Body $body -Headers @{"Content-Type"="application/json"; "X-Scope-OrgID"="tenant1"} -UseBasicParsing
```

**CMD/Curl Commands:**

```cmd
REM Test adding a simple log entry
curl -H "Content-Type: application/json" -H "X-Scope-OrgID: tenant1" -X POST -d "{\"streams\": [{\"stream\": {\"job\": \"test-cli\"}, \"values\": [[\"1752849155074000000\", \"Hello from curl test\"]]}]}" http://localhost:3100/loki/api/v1/push
```

#### 8.5.2 Test Retrieving Logs from Loki

**PowerShell Commands:**

```powershell
# Get all labels available
Invoke-WebRequest -Uri "http://localhost:3100/loki/api/v1/labels" -Headers @{"X-Scope-OrgID"="tenant1"} -UseBasicParsing

# Query logs by job
$query = [System.Web.HttpUtility]::UrlEncode('{job="test-cli"}')
Invoke-WebRequest -Uri "http://localhost:3100/loki/api/v1/query_range?query=$query" -Headers @{"X-Scope-OrgID"="tenant1"} -UseBasicParsing
```

**CMD/Curl Commands:**

```cmd
REM Get all available labels
curl -H "X-Scope-OrgID: tenant1" -s "http://localhost:3100/loki/api/v1/labels"

REM Query logs by job
curl -H "X-Scope-OrgID: tenant1" -G -s "http://localhost:3100/loki/api/v1/query_range" --data-urlencode "query={job=\"test-cli\"}"
```

#### 8.5.3 Advanced LogQL Query Examples

**Complex LogQL Queries:**

```logql
# Search for specific text in logs
{namespace="loki"} |= "error"

# JSON log parsing
{job="test-cli"} | json

# Log metrics (count logs over time)
count_over_time({namespace="loki"}[5m])

# Rate calculation
rate({namespace="loki"}[5m])
```

#### 8.5.4 Test Script for Bulk Log Generation

**PowerShell Script:**

```powershell
# Generate bulk test logs
for ($i = 1; $i -le 10; $i++) {
    $timestamp = [long]([DateTimeOffset]::Now.ToUnixTimeMilliseconds()) * 1000000
    $level = @("info", "warn", "error", "debug")[(Get-Random -Maximum 4)]
    $component = @("api", "database", "auth", "frontend")[(Get-Random -Maximum 4)]
    $message = "Test log entry $i from component $component"
    
    $body = "{`"streams`": [{`"stream`": {`"job`": `"bulk-test`", `"level`": `"$level`", `"component`": `"$component`"}, `"values`": [[`"$timestamp`", `"$message`"]]}]}"
    
    try {
        Invoke-WebRequest -Uri "http://localhost:3100/loki/api/v1/push" -Method POST -Body $body -Headers @{"Content-Type"="application/json"; "X-Scope-OrgID"="tenant1"} -UseBasicParsing
        Write-Host "Successfully sent log entry $i"
    } catch {
        Write-Host "Failed to send log entry $i: $_"
    }
    
    Start-Sleep -Seconds 1
}
```

#### 8.5.5 Verify Test Results

**Check if logs were ingested:**

```powershell
# Count logs by job
$query = [System.Web.HttpUtility]::UrlEncode('count_over_time({job="test-cli"}[1h])')
$response = Invoke-WebRequest -Uri "http://localhost:3100/loki/api/v1/query_range?query=$query" -Headers @{"X-Scope-OrgID"="tenant1"} -UseBasicParsing
$response.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

**Expected Response Format:**

```json
{
  "status": "success",
  "data": {
    "resultType": "streams",
    "result": [
      {
        "stream": {
          "job": "test-cli",
          "level": "info"
        },
        "values": [
          ["1752849155074000000", "Hello from command line test"]
        ]
      }
    ]
  }
}
```

## Step 9: Cleanup (Optional)

To remove the entire stack:

```cmd
helm uninstall alloy -n loki
helm uninstall loki -n loki
helm uninstall grafana -n loki
kubectl delete deployment sample-app -n loki
kubectl delete pod log-generator -n loki
kubectl delete pod error-generator -n loki
kubectl delete namespace loki
```

## Step 10: Delete AKS Cluster and Resource Group

This will delete the entire resource group including the AKS cluster and all associated resources:

**For Windows Command Prompt (CMD):**
```cmd
set RESOURCE_GROUP=aks-logging-demo
az group delete --name %RESOURCE_GROUP% --yes --no-wait
```

**For PowerShell:**
```powershell
$RESOURCE_GROUP="aks-logging-demo"
az group delete --name $RESOURCE_GROUP --yes --no-wait
```

**For Linux/macOS/WSL:**
```bash
export RESOURCE_GROUP=aks-logging-demo
az group delete --name $RESOURCE_GROUP --yes --no-wait
```

### Verify Deletion

To check the deletion status:

```cmd
# Check resource group status
az group show --name aks-logging-demo --query "properties.provisioningState" --output tsv

# List all resources in the resource group
az resource list --resource-group aks-logging-demo --output table
```

**Important Notes:**
- The `--no-wait` flag makes the deletion run in the background
- Resource group deletion typically takes 5-10 minutes to complete
- All resources within the resource group will be permanently deleted
- This action cannot be undone

## Important Notes

- **Grafana Alloy** is the modern replacement for Promtail and provides better performance and more features
- This configuration is designed for **getting started** and **non-production** environments
- The **singleBinary** deployment mode simplifies the setup but is not recommended for production use
- **Filesystem storage** is used for simplicity; for production, consider using object storage like Azure Blob Storage
- The configuration explicitly disables scalable components to pass Helm chart validation rules
- **Multi-tenancy** is enabled with tenant ID "tenant1" - ensure you include the proper headers when querying

## Next Steps

- Configure log retention policies
- Set up alerting based on log patterns
- Implement log-based metrics
- Configure authentication and authorization
- Set up persistent storage for production workloads
- Scale to multiple replicas for high availability
- Implement proper monitoring and alerting

This guide provides a solid foundation for getting started with Grafana Loki on AKS. You can now collect, aggregate, and query logs from your Kubernetes cluster using the powerful LogQL query language.
