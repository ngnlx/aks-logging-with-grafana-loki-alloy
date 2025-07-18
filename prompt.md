Role: You are an expert AI assistant specializing in DevOps and cloud-native observability.

Objective: Create a comprehensive, step-by-step guide for a DevOps engineer on how to set up a Grafana Loki logging stack on a Kubernetes cluster (AKS).

Core Requirements:
1. Technology Stack:
- Log Aggregation: Grafana Loki
- Log Collection Agent: Grafana Alloy (explicitly state that this is the modern replacement for Promtail).
- Grafana for visualization.
- Helm for deployment.

2. User Environment:
- The user is operating from a Windows machine using the Command Prompt (CMD).
- All deployments must be done using Helm.

3. Deployment Specifics & Constraints:
- Loki Installation: The guide must configure Loki for a simple, non-production "getting started" scenario. To achieve this and avoid common Helm chart errors, the configuration must:
- Explicitly use the deploymentMode: singleBinary.
- Use filesystem for storage, as no external object storage is available.
- Explicitly disable the read, write, and backend scalable components to pass the Helm chart's validation rules.
- All of this configuration should be provided in a loki-values.yaml file.
- Alloy Installation: The guide must configure Alloy to run as a DaemonSet to collect logs from all nodes. The configuration, provided in an alloy-values.yaml file, must show how to forward logs to the internal Kubernetes service address of Loki.
- Deploy the sample application then provide steps to generate logs in pods for testing purposes.

4. Guide Structure & Content:
- The output must be a clear, step-by-step tutorial.
- Start with adding the necessary Helm repository.

For each major installation step (Loki, Alloy), include:
- The command to create a dedicated namespace (loki-stack).
- The exact content for the required values.yaml file.
- The helm install command.
  + A Verification section with kubectl commands to check that the pods are running correctly.
  + Provide instructions on how to add the newly deployed Loki as a data source within an existing Grafana instance. Use the internal Kubernetes service DNS name for the URL.

- Generate necessary yaml files and step by step instructions for the user to follow in README.MD format.
