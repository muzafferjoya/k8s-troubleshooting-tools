# Kubernetes Pod Troubleshooting Script

A comprehensive bash script for collecting Kubernetes pod diagnostics and troubleshooting information.

## 🚀 Quick Start

```bash
# Make executable
chmod +x get-pod-details.sh

# Basic usage
./get-pod-details.sh <pod-name> [namespace]

# Examples
./get-pod-details.sh my-app-7d4c8b9f-xyz123
./get-pod-details.sh my-app-7d4c8b9f-xyz123 production
```

## 📋 What It Collects

- **Pod Status & Conditions** - Phase, readiness, scheduling status
- **Recent Events** - Kubernetes events sorted by timestamp  
- **Container Logs** - Current and previous container logs (last 50 lines)
- **Deployment YAML** - Parent deployment configuration
- **Resource Metrics** - CPU/Memory usage (if metrics-server available)
- **Network Info** - Pod IP and node assignment
- **GitOps Detection** - ArgoCD/Flux management status

## 🔧 Prerequisites

- `kubectl` configured with cluster access
- Bash shell environment
- Kubernetes RBAC permissions:
  - `get`, `list` for pods, events, deployments
  - `describe` for pods and nodes

## 📊 Sample Output

```
🔍 Gathering Pod Details for: my-app-123 in namespace: production
=======================================================================

📋 Pod Overview
---
NAME        READY   STATUS    RESTARTS   AGE   IP          NODE
my-app-123  1/1     Running   0          2d    10.96.4.22  node-1

📋 Pod Status
---
Running

📋 Recent Events
---
TYPE     REASON    MESSAGE                 FIRST               LAST
Normal   Scheduled Successfully assigned  2025-08-28T10:00:00 2025-08-28T10:00:00
Normal   Pulled    Container image pulled 2025-08-28T10:00:05 2025-08-28T10:00:05
Normal   Created   Created container       2025-08-28T10:00:06 2025-08-28T10:00:06
Normal   Started   Started container       2025-08-28T10:00:07 2025-08-28T10:00:07
```

## 🚨 Common Issues & Solutions

### ImagePullBackOff
```
Status: Pending
Events: Failed to pull image
```
**Check**: Image name, registry auth, network connectivity

### CrashLoopBackOff  
```
Status: CrashLoopBackOff
Restart Count: 5+
```
**Check**: Application logs, resource limits, configuration

### Pod Stuck Pending
```
Status: Pending  
Events: FailedScheduling
```
**Check**: Resource requests, node capacity, taints/tolerations

## 🔍 Advanced Usage

```bash
# Save output to file
./get-pod-details.sh my-app-123 production > debug.log

# Check multiple pods
for pod in $(kubectl get pods -l app=my-app -o name); do
  ./get-pod-details.sh ${pod##*/} production
done

# Use in scripts/automation
if ./get-pod-details.sh $POD production | grep -q "ImagePullBackOff"; then
  echo "Image pull issue detected"
fi
```

## 📁 Repository Structure

```
kubernetes/
├── get-pod-details.sh          # Main troubleshooting script
├── README.md                   # This file
└── troubleshooting-guide.md    # Detailed troubleshooting guide
```

## 🔄 Version History

- **v1.0** (Sep 2025) - Initial release
  - Pod status and events collection
  - Container logs (current and previous)
  - Deployment YAML extraction
  - GitOps detection
  - Resource metrics support

## 🤝 Contributing

1. Test changes in dev environment
2. Update documentation if needed  
3. Create pull request with description
4. Tag SRE team for review

## 📞 Support

- **SRE Team**: sre@company.com
- **Documentation**: [Internal Wiki Link]
- **Issues**: Create ticket in JIRA SRE project

## 📄 License

Internal tool for [Company Name] - Not for external distribution.

---

**Maintained by**: SRE Team  
**Last Updated**: September 2025
