# Azure SRE Agent Sandbox with Managed Grafana and VM Incident Simulation

> A hands-on Azure SRE/AIOps project using **Azure SRE Agent**, **Azure Managed Grafana**, **Azure Monitor**, and a real **Ubuntu VM running Nginx**. The lab simulates a CPU incident and uses the SRE Agent to investigate the probable root cause.

---

## 1. Project Summary

This project demonstrates how a Cloud/SRE team can use Azure SRE Agent and Azure Managed Grafana to investigate infrastructure issues faster.

In this lab, I deployed an Azure SRE Agent sandbox, added a real Ubuntu VM workload, installed Nginx, simulated a high CPU incident, and used the SRE Agent to analyze the VM, detect the CPU spike, correlate it with `az vm run-command`, and suggest next troubleshooting/remediation steps.

### Simple Explanation

When an application or server becomes slow, engineers usually check many places manually: VM metrics, logs, dashboards, activity logs, and recent changes. This project shows how Azure SRE Agent can help summarize what is happening and point toward the probable root cause faster.

### Technical Explanation

The project uses Azure SRE Agent with Azure resource context and Azure Managed Grafana connected to Azure Monitor metrics. A demo VM workload is deployed, Nginx is installed, a CPU spike is simulated, and the SRE Agent performs an investigation by reading Azure resource data, metrics, and activity signals.

---

## 2. Architecture

```text
User Browser
    |
    | HTTP
    v
Public IP
    |
    v
Ubuntu VM: vm-sre-demo
    |
    v
Nginx Web Server
    |
    v
Azure Monitor Metrics
    |
    v
Azure Managed Grafana
    |
    v
Azure SRE Agent
    |
    v
Investigation Summary + Probable Root Cause + Recommended Actions
```

### Azure Resources Used

| Resource | Purpose |
|---|---|
| Azure SRE Agent | AI-assisted SRE investigation and incident analysis |
| Azure Managed Grafana | Visualization of Azure Monitor metrics |
| Managed Identity | Secure identity used by Azure resources without storing secrets |
| Ubuntu VM | Real workload for the project |
| Nginx | Simple web server running on the VM |
| Public IP | Allows browser access to the Nginx page |
| Network Security Group | Allows/controls inbound HTTP traffic |
| Virtual Network/Subnet | Network foundation for VM |
| Azure Monitor | Stores and exposes VM metrics such as Percentage CPU |
| Azure Resource Graph | Helps query Azure resources and metadata |
| RBAC | Controls access for user, Grafana, and SRE Agent managed identity |

---

## 3. Problem This Project Solves

In production, when an application is slow or unavailable, cloud engineers and SRE teams often need to manually check:

- VM status
- CPU, memory, disk, and network metrics
- Application availability
- Activity logs
- Recent deployment/change events
- Grafana dashboards
- Azure Monitor metrics
- Root cause indicators

This manual investigation increases Mean Time To Resolution (MTTR).

This project shows how Azure SRE Agent can assist by:

- Finding affected resources
- Summarizing VM health
- Detecting CPU anomalies
- Correlating the spike with recent activity
- Suggesting probable root cause
- Recommending next troubleshooting steps

---

## 4. Real Use Case

### Scenario

A web application hosted on a VM becomes slow.

### Investigation Flow

1. Nginx web server is running on an Azure VM.
2. A high CPU process is started intentionally.
3. Azure Monitor captures CPU metrics.
4. Grafana shows the CPU metric visually.
5. Azure SRE Agent investigates the VM.
6. The agent identifies a CPU spike and correlates it with recent `run-command` activity.
7. The CPU process is stopped.
8. The SRE Agent summarizes the incident and remediation.

---

## 5. Benefits

- Demonstrates real SRE-style incident investigation
- Uses real Azure resources, not just theory
- Shows Azure SRE Agent in action
- Integrates Azure Managed Grafana with Azure Monitor
- Simulates a production-like CPU incident
- Improves understanding of RBAC, Managed Identity, Azure Monitor, Grafana, and troubleshooting
- Provides strong GitHub portfolio proof with screenshots
- Useful for Azure Cloud Engineer, SRE, DevOps, Platform Engineer, and Monitoring roles

---

## 6. Skills Practiced

- Azure SRE Agent
- Azure Managed Grafana
- Azure Monitor metrics
- Azure Resource Graph
- RBAC and Managed Identity
- VM deployment and troubleshooting
- Linux/Nginx operations
- Incident simulation
- Root cause analysis
- Grafana dashboards
- Azure CLI
- Azure Developer CLI (`azd`)
- Production-style documentation

---

## 7. Prerequisites

Required tools:

- Git
- Azure CLI
- Azure Developer CLI (`azd`)
- Azure subscription
- PowerShell
- Browser access to Azure Portal, Azure SRE Agent, and Grafana

Check tools:

```powershell
git --version
az version
azd version
```

---

## 8. Initial Setup


```markdown
### Project Workspace

```powershell
cd C:\Users\admin\Documents\Azure-SRE-Lab\azure-sre-agent-sandbox

### Azure Login

```powershell
az login
azd auth login --tenant-id <tenant-id>
az account set --subscription <subscription-id>
```

### Create AZD Environment

```powershell
azd env new sreagent-sbx
azd env set AZURE_LOCATION eastus2
azd env set AZURE_SUBSCRIPTION_ID <subscription-id>
azd env get-values
```

### Register Required Providers

```powershell
az provider register --namespace Microsoft.App
az provider register --namespace Microsoft.Dashboard
az provider register --namespace Microsoft.ManagedIdentity
```

Check provider registration:

```powershell
az provider show --namespace Microsoft.App --query registrationState -o tsv
az provider show --namespace Microsoft.Dashboard --query registrationState -o tsv
az provider show --namespace Microsoft.ManagedIdentity --query registrationState -o tsv
```

Expected output:

```text
Registered
Registered
Registered
```

### Validate Bicep

```powershell
az bicep build --file infra/main.bicep
```

---

## 9. Deploy Azure SRE Agent Sandbox

```powershell
azd up
```

Expected resources:

- Resource group
- Azure SRE Agent
- Azure Managed Grafana
- Managed Identity
- RBAC assignments

Check deployment outputs:

```powershell
azd env get-values
```

Useful outputs:

```text
AZURE_ENV_NAME
AZURE_LOCATION
AZURE_RESOURCE_GROUP
AZURE_GRAFANA_ENDPOINT
AZURE_GRAFANA_MCP_ENDPOINT
AZURE_SRE_AGENT_NAME
AZURE_SRE_AGENT_ID
AZURE_USER_ASSIGNED_IDENTITY_ID
```

---

## 10. Verify Azure Resources

```powershell
az resource list -g rg-sreagent-sbx-sre --query "[].{Name:name,Type:type,Location:location}" -o table
```

Expected base resources:

```text
id-sreagent-sbx
amg-sreagent-sbx
sre-sreagent-sbx
```

After adding the VM, additional resources appear:

```text
vm-sre-demo
vm-sre-demoVMNic
Public IP
NSG
Disk
VNet
```

---

## 11. RBAC Configuration

### Give User SRE Agent Administrator Access

```powershell
$objectId = az ad signed-in-user show --query id -o tsv

$sreAgentId = "/subscriptions/<subscription-id>/resourceGroups/rg-sreagent-sbx-sre/providers/Microsoft.App/agents/sre-sreagent-sbx"

az role assignment create `
  --assignee $objectId `
  --role "SRE Agent Administrator" `
  --scope $sreAgentId
```

### Give SRE Agent Managed Identity Reader Access

```powershell
$agentPrincipalId = az identity show `
  --resource-group rg-sreagent-sbx-sre `
  --name id-sreagent-sbx `
  --query principalId `
  -o tsv

az role assignment create `
  --assignee-object-id $agentPrincipalId `
  --assignee-principal-type ServicePrincipal `
  --role "Reader" `
  --scope "/subscriptions/<subscription-id>"
```

### Give User Grafana Admin Access

```powershell
$objectId = az ad signed-in-user show --query id -o tsv

$grafanaId = "/subscriptions/<subscription-id>/resourceGroups/rg-sreagent-sbx-sre/providers/Microsoft.Dashboard/grafana/amg-sreagent-sbx"

az role assignment create `
  --assignee $objectId `
  --role "Grafana Admin" `
  --scope $grafanaId
```

### Give Grafana Permission to Read Azure Monitor Metrics

```powershell
$grafanaPrincipalId = az resource show `
  --ids "/subscriptions/<subscription-id>/resourceGroups/rg-sreagent-sbx-sre/providers/Microsoft.Dashboard/grafana/amg-sreagent-sbx" `
  --query identity.principalId `
  -o tsv

az role assignment create `
  --assignee-object-id $grafanaPrincipalId `
  --assignee-principal-type ServicePrincipal `
  --role "Monitoring Reader" `
  --scope "/subscriptions/<subscription-id>/resourceGroups/rg-sreagent-sbx-sre"

az role assignment create `
  --assignee-object-id $grafanaPrincipalId `
  --assignee-principal-type ServicePrincipal `
  --role "Reader" `
  --scope "/subscriptions/<subscription-id>/resourceGroups/rg-sreagent-sbx-sre"
```

---

## 12. Create Demo VM Workload

### Create Ubuntu VM

```powershell
az vm create `
  --resource-group rg-sreagent-sbx-sre `
  --name vm-sre-demo `
  --image Ubuntu2204 `
  --admin-username azureuser `
  --generate-ssh-keys `
  --size Standard_B1s
```

### Open HTTP Port 80

```powershell
az vm open-port `
  --resource-group rg-sreagent-sbx-sre `
  --name vm-sre-demo `
  --port 80 `
  --priority 100
```

### Install Nginx

```powershell
az vm run-command invoke `
  --resource-group rg-sreagent-sbx-sre `
  --name vm-sre-demo `
  --command-id RunShellScript `
  --scripts "sudo apt update && sudo apt install nginx -y && sudo systemctl enable nginx && sudo systemctl start nginx"
```

### Get Public IP

```powershell
az vm show `
  --resource-group rg-sreagent-sbx-sre `
  --name vm-sre-demo `
  -d `
  --query publicIps `
  -o tsv
```

Open in browser:

```text
http://<vm-public-ip>
```

Expected output:

```text
Welcome to nginx!
```

---

## 13. Validate VM and Nginx from PowerShell

### VM Status

```powershell
az vm show `
  --resource-group rg-sreagent-sbx-sre `
  --name vm-sre-demo `
  -d `
  --query "{Name:name,PowerState:powerState,PublicIP:publicIps,Location:location}" `
  -o table
```

### Nginx Status

```powershell
az vm run-command invoke `
  --resource-group rg-sreagent-sbx-sre `
  --name vm-sre-demo `
  --command-id RunShellScript `
  --scripts "systemctl is-active nginx && curl -I http://localhost"
```

Expected result:

```text
active
HTTP/1.1 200 OK
```

---

## 14. Azure SRE Agent Prompts Used

Open Azure SRE Agent:

```text
https://sre.azure.com
```

Select:

```text
sre-sreagent-sbx
```

### Prompt 1: Resource Discovery

```text
What Azure resources are available in this SRE Agent environment?
```

### Prompt 2: VM Discovery

```text
Can you identify the VM named vm-sre-demo and summarize its current status?
```

### Prompt 3: Resource Group Summary

```text
What resources are currently deployed in rg-sreagent-sbx-sre?
```

### Prompt 4: CPU Investigation

```text
Investigate the VM named vm-sre-demo. Check if there is any recent CPU or performance issue and summarize the possible root cause.
```

### Prompt 5: Metrics and Activity Check

```text
Check recent metrics and activity for vm-sre-demo and suggest next troubleshooting steps.
```

### Prompt 6: Remediation Summary

```text
The high CPU process has been stopped. Can you summarize the incident, probable root cause, impact, and remediation?
```

---

## 15. Simulate High CPU Incident

Start high CPU process:

```powershell
az vm run-command invoke `
  --resource-group rg-sreagent-sbx-sre `
  --name vm-sre-demo `
  --command-id RunShellScript `
  --scripts "yes > /dev/null &"
```

Wait 5â€“10 minutes for Azure Monitor metrics to appear.

Check CPU metric from Azure Monitor:

```powershell
az monitor metrics list `
  --resource "/subscriptions/<subscription-id>/resourceGroups/rg-sreagent-sbx-sre/providers/Microsoft.Compute/virtualMachines/vm-sre-demo" `
  --metric "Percentage CPU" `
  --interval PT1M `
  --aggregation Average `
  --output table
```

Stop high CPU process:

```powershell
az vm run-command invoke `
  --resource-group rg-sreagent-sbx-sre `
  --name vm-sre-demo `
  --command-id RunShellScript `
  --scripts "sudo pkill yes"
```

Verify process is stopped:

```powershell
az vm run-command invoke `
  --resource-group rg-sreagent-sbx-sre `
  --name vm-sre-demo `
  --command-id RunShellScript `
  --scripts "pgrep yes || echo 'No high CPU yes process running'"
```

Expected output:

```text
No high CPU yes process running
```

---

## 16. Grafana Integration Steps

Open Grafana using the endpoint from:

```powershell
azd env get-values
```

### GUI Steps to Check Azure Monitor Data Source

1. Open Azure Managed Grafana.
2. Go to **Connections**.
3. Click **Data sources**.
4. Open **Azure Monitor**.
5. Confirm the data source is available.

### GUI Steps to View VM CPU Metric

1. Go to **Explore**.
2. Select **Azure Monitor** as data source.
3. Select **Service: Metrics**.
4. Select the VM resource:
   - Subscription: CloudMastery
   - Resource Group: `rg-sreagent-sbx-sre`
   - Resource Type: `Microsoft.Compute/virtualMachines`
   - Resource: `vm-sre-demo`
5. Select metric namespace:
   - `microsoft.compute/virtualmachines`
6. Select metric:
   - `Percentage CPU`
7. Select aggregation:
   - `Average`
8. Set time range:
   - Last 30 minutes or Last 1 hour
9. Click **Run query**.

### GUI Steps to Create Dashboard

1. Go to **Dashboards**.
2. Click **New Dashboard**.
3. Click **Add visualization**.
4. Select **Azure Monitor**.
5. Use:
   - Resource: `vm-sre-demo`
   - Metric: `Percentage CPU`
   - Aggregation: `Average`
6. Set panel title:

```text
VM CPU Utilization - vm-sre-demo
```

7. Save dashboard as:

```text
Azure SRE VM Monitoring Dashboard
```

---

## 17. Screenshots

Store all screenshots inside:

```text
screenshots/
```

Recommended screenshot naming:

```text
01-azure-resource-group-overview.png
02-azure-sre-agent-resource.png
03-azure-managed-grafana-resource.png
04-vm-sre-demo-overview.png
05-nginx-webserver-working.png
06-sre-agent-vm-discovery.png
07-sre-agent-cpu-spike-analysis.png
08-sre-agent-root-cause-analysis.png
09-sre-agent-recommended-next-steps.png
10-sre-agent-remediation-summary.png
11-grafana-azure-monitor-datasource.png
12-grafana-vm-cpu-metric.png
13-grafana-vm-cpu-dashboard.png
14-powershell-azd-deployment-success.png
15-powershell-azd-env-values.png
16-powershell-resource-list.png
17-powershell-vm-public-ip.png
18-powershell-nginx-status.png
19-powershell-high-cpu-simulation.png
20-powershell-azure-monitor-cpu-metric.png
21-powershell-stop-high-cpu-process.png
22-powershell-verify-cpu-process-stopped.png
23-powershell-cleanup-azd-down.png
24-powershell-resource-group-deleted.png
```

### Screenshot Gallery

| Step | Screenshot |
|---|---|
| Azure Resource Group | ![Azure Resource Group](screenshots/01-azure-resource-group-overview.png) |
| Azure SRE Agent Resource | ![Azure SRE Agent Resource](screenshots/02-azure-sre-agent-resource.png) |
| Azure Managed Grafana Resource | ![Azure Managed Grafana Resource](screenshots/03-azure-managed-grafana-resource.png) |
| Nginx Web Server | ![Nginx Web Server](screenshots/05-nginx-webserver-working.png) |
| SRE Agent VM Discovery | ![SRE Agent VM Discovery](screenshots/06-sre-agent-vm-discovery.png) |
| SRE Agent CPU Spike Analysis | ![SRE Agent CPU Spike Analysis](screenshots/07-sre-agent-cpu-spike-analysis.png) |
| SRE Agent Recommended Next Steps | ![SRE Agent Recommended Next Steps](screenshots/09-sre-agent-recommended-next-steps.png) |
| SRE Agent Remediation Summary | ![SRE Agent Remediation Summary](screenshots/10-sre-agent-remediation-summary.png) |
| Grafana CPU Metric | ![Grafana CPU Metric](screenshots/12-grafana-vm-cpu-metric.png) |
| Grafana CPU Avg and Max Chart | ![Grafana CPU Avg and Max Chart](screenshots/13-grafana-vm-cpu-avg-max-chart.png) |
| Grafana CPU Full Timeline | ![Grafana CPU Full Timeline](screenshots/14-grafana-vm-cpu-full-timeline-chart.png) |
| PowerShell AZD Environment Values | ![PowerShell AZD Environment Values](screenshots/15-powershell-azd-env-values.png) |
| PowerShell VM Public IP | ![PowerShell VM Public IP](screenshots/17-powershell-vm-public-ip.png) |
| PowerShell Nginx Status | ![PowerShell Nginx Status](screenshots/18-powershell-nginx-status.png) |
| PowerShell High CPU Simulation | ![PowerShell High CPU Simulation](screenshots/19-powershell-high-cpu-simulation.png) |
| PowerShell Stop High CPU Process | ![PowerShell Stop High CPU Process](screenshots/21-powershell-stop-high-cpu-process.png) |
| PowerShell Verify CPU Process Stopped | ![PowerShell Verify CPU Process Stopped](screenshots/22-powershell-verify-cpu-process-stopped.png) |
---

## 18. Production View

In production, this kind of architecture can help monitor and investigate:

- VMs
- Web applications
- APIs
- Databases
- Storage
- Network components
- AKS/container workloads
- App Service
- Azure SQL/PostgreSQL/MySQL
- On-prem systems connected through Azure Arc or external monitoring tools

Production flow:

```text
Application / VM / Database / AKS
        |
        v
Azure Monitor / Application Insights / Log Analytics / Prometheus
        |
        v
Grafana Dashboards
        |
        v
Azure SRE Agent
        |
        v
Incident investigation + probable root cause + recommended actions
```

---

## 19. When to Use This Project Pattern

Use this pattern when:

- Multiple cloud resources need monitoring
- Engineers spend time checking dashboards manually
- Incidents require faster investigation
- Teams want AI-assisted root cause analysis
- Production workloads have logs, metrics, and dependencies
- SRE/DevOps teams need lower MTTR

Do not use this pattern as the only monitoring solution. It should complement existing monitoring, alerting, dashboards, and incident response processes.

---

## 20. Limitations

- Azure SRE Agent depends on available telemetry and permissions.
- If metrics/logs are missing, investigation quality will be limited.
- RBAC permissions must be configured correctly.
- Grafana requires proper data source and managed identity access.
- SRE Agent suggestions should be reviewed by engineers before production actions.
- Costs can increase if resources are left running.
- VM metrics can take a few minutes to appear in Azure Monitor/Grafana.
- This lab uses HTTP for Nginx, not HTTPS.
- This lab uses a simple VM workload, not a full production application.

---

## 21. Cost Considerations

This lab creates billable Azure resources:

- Azure SRE Agent
- Azure Managed Grafana
- Virtual Machine
- Disk
- Public IP
- Network resources
- Azure Monitor metric usage

To reduce cost:

- Run the lab only while testing.
- Stop CPU simulation after screenshots.
- Delete resources after completion.
- Avoid leaving the environment overnight.
- Avoid deploying AKS or larger VMs unless needed.

Cleanup command:

```powershell
azd down --purge --force
```

Verify deletion:

```powershell
az group exists --name rg-sreagent-sbx-sre
```

Expected output:

```text
false
```

---

## 22. Best Practices

### Security

- Use Managed Identity instead of secrets.
- Use least-privilege RBAC.
- Avoid committing subscription IDs, tenant IDs, or personal emails.
- Blur sensitive values in screenshots before uploading.
- Avoid exposing production Grafana URLs publicly.
- Use HTTPS for real workloads.

### Monitoring

- Use Azure Monitor metrics for platform signals.
- Use Log Analytics for logs.
- Use Application Insights for application performance and dependency tracking.
- Use Grafana dashboards for visualization.
- Use alert rules for production incidents.

### Cost

- Keep lab resources temporary.
- Use small VM sizes for demos.
- Delete resources after testing.
- Set budgets and alerts in Azure Cost Management.

### Documentation

- Use clear screenshots.
- Number screenshots in order.
- Explain the incident flow.
- Include commands and expected outputs.
- Explain what each Azure resource does.

---

## 23. How This Can Be Improved

### Add Application Insights

Use Application Insights to track:

- Request duration
- Failed requests
- Exceptions
- Dependency calls
- Application Map

### Add Log Analytics

Use Log Analytics to collect:

- Syslog
- Nginx logs
- VM guest logs
- Custom application logs

### Add Azure Monitor Alerts

Create alerts for:

- CPU > 80%
- VM unavailable
- Disk usage high
- HTTP failures
- Memory pressure

### Add Database Monitoring

Add Azure SQL, PostgreSQL, or MySQL and monitor:

- CPU
- Storage
- Connections
- Query performance
- Deadlocks/slow queries

### Add AKS/Container Monitoring

Add AKS or Container Apps and monitor:

- Pod restarts
- Node CPU/memory
- Container logs
- Prometheus metrics

### Add Automation

Add GitHub Actions to deploy the project automatically:

- Validate Bicep
- Run deployment
- Check outputs
- Destroy resources after test

---

## 24. Interview Explanation

### Short Explanation

This project deploys Azure SRE Agent with Azure Managed Grafana and a real VM workload. I installed Nginx on the VM, simulated a CPU incident, and used the SRE Agent to investigate the issue and identify the probable root cause.

### Technical Explanation

I deployed Azure SRE Agent and Azure Managed Grafana using Azure Developer CLI and Bicep. I configured RBAC and managed identities so the SRE Agent and Grafana could read Azure resources and Azure Monitor metrics. Then I created an Ubuntu VM running Nginx, simulated a CPU spike using a Linux process, visualized CPU metrics in Grafana, and used the SRE Agent to correlate the spike with recent `az vm run-command` activity.

### Business Explanation

This project helps reduce manual troubleshooting during cloud incidents. Instead of engineers checking multiple dashboards and logs manually, Azure SRE Agent can assist in identifying the affected resource, probable root cause, and recommended next steps.

---

## 25. Cleanup

Stop high CPU process:

```powershell
az vm run-command invoke `
  --resource-group rg-sreagent-sbx-sre `
  --name vm-sre-demo `
  --command-id RunShellScript `
  --scripts "sudo pkill yes"
```

Delete resources:

```powershell
azd down --purge --force
```

Verify deletion:

```powershell
az group exists --name rg-sreagent-sbx-sre
```

Expected:

```text
false
```

---

## 26. Final Outcome

This project successfully demonstrates:

- Azure SRE Agent deployment
- Azure Managed Grafana integration
- Managed Identity and RBAC usage
- Real VM workload monitoring
- Nginx web server deployment
- CPU incident simulation
- SRE Agent root cause investigation
- Grafana CPU metric visualization
- Incident remediation workflow
- Production-style SRE documentation

---

## 27. Repository Structure

```text
azure-sre-agent-sandbox/
â”‚
â”œâ”€â”€ README.md
â”œâ”€â”€ infra/
â”œâ”€â”€ azure.yaml
â”œâ”€â”€ screenshots/
â”‚   â”œâ”€â”€ 01-azure-resource-group-overview.png
â”‚   â”œâ”€â”€ 04-vm-sre-demo-overview.png
â”‚   â”œâ”€â”€ 05-nginx-webserver-working.png
â”‚   â”œâ”€â”€ 06-sre-agent-vm-discovery.png
â”‚   â”œâ”€â”€ 07-sre-agent-cpu-spike-analysis.png
â”‚   â”œâ”€â”€ 08-sre-agent-root-cause-analysis.png
â”‚   â”œâ”€â”€ 10-sre-agent-remediation-summary.png
â”‚   â””â”€â”€ 12-grafana-vm-cpu-metric.png
```

---

## 28. Important Note

This repository is for learning and portfolio purposes. Do not leave resources running unnecessarily. Always clean up Azure resources after completing the lab.
