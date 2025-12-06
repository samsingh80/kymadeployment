# Zero-Downtime Scaling Guide for SAP BTP Kyma

This guide provides step-by-step instructions for scaling up your SAP BTP Kyma cluster to support LocalAI without impacting existing deployments.

## Overview

SAP BTP Kyma supports multiple zero-downtime scaling approaches:
- **Option A**: Add additional nodes (recommended)
- **Option B**: Scale existing node pools with managed rolling updates
- **Option C**: Hybrid approach with node taints and tolerations

## Prerequisites

- SAP BTP Cockpit access with cluster management permissions
- kubectl configured for your Kyma cluster
- Basic understanding of Kubernetes node management

## Option A: Add Additional Nodes (Zero Downtime)

### Step 1: Access BTP Cockpit
1. Login to **SAP BTP Cockpit**
2. Navigate to your **subaccount**
3. Go to **Kyma Environment**
4. Select your **cluster**

### Step 2: Add Node Pool
1. In cluster details, click **"Nodes"** section
2. Click **"Add Node Pool"** or **"Scale Node Pool"**
3. Configure new node pool:
   ```
   Name: localai-nodes
   Machine Type: Standard_D8s_v3 (or m5.2xlarge)
   Node Count: 1
   Min Nodes: 1
   Max Nodes: 3
   Disk Size: 100GB
   Auto-scaling: Enabled
   ```
4. Click **"Create"**

### Step 3: Verify New Nodes
```bash
# Check new nodes are added and ready
kubectl get nodes -o wide

# Verify node capacity
kubectl describe nodes | grep -A 10 "Capacity:\|Allocatable:"

# Check node labels
kubectl get nodes --show-labels
```

### Step 4: Label Nodes for LocalAI
```bash
# Label the new node(s) for LocalAI workloads
kubectl label nodes <new-node-name> workload-type=ai-inference

# Verify labeling
kubectl get nodes -l workload-type=ai-inference
```

### Step 5: Deploy LocalAI
```bash
# Deploy LocalAI with node selector
kubectl apply -f infrastructure/kyma/localai/namespace.yaml
kubectl apply -f infrastructure/kyma/localai/configmap.yaml
kubectl apply -f infrastructure/kyma/localai/secret.yaml
kubectl apply -f infrastructure/kyma/localai/statefulset.yaml
kubectl apply -f infrastructure/kyma/localai/service.yaml
kubectl apply -f infrastructure/kyma/localai/servicemonitor.yaml
```

## Option B: Scale Existing Node Pool (Managed Rolling Update)

### Step 1: Access Node Pool Configuration
1. In **BTP Cockpit**, go to cluster **"Node Pools"**
2. Select your existing node pool
3. Click **"Edit"** or **"Scale"**

### Step 2: Update Machine Type
1. Change **Machine Type** to larger instance:
   - From: `Standard_B2ms` (2 CPU / 8GB)
   - To: `Standard_D8s_v3` (8 CPU / 32GB)
2. Optionally adjust **node count** if needed
3. Click **"Save"** or **"Update"**

### Step 3: Monitor Rolling Update
SAP BTP Kyma automatically handles the rolling update:

```bash
# Monitor node replacement progress
kubectl get nodes -o wide --watch

# Check pod rescheduling
kubectl get pods -A -o wide --watch

# Monitor events for any issues
kubectl get events -A --sort-by='.lastTimestamp' --watch
```

### Step 4: Verify Update Completion
```bash
# Ensure all nodes are using new machine type
kubectl describe nodes | grep -A 5 "System Info"

# Check that all pods are rescheduled and running
kubectl get pods -A | grep -v Running
```

## Option C: Hybrid Approach with Taints

### Step 1: Add Dedicated LocalAI Nodes
Follow **Option A** steps 1-3 to add new nodes.

### Step 2: Taint New Nodes
```bash
# Taint nodes to dedicate them to LocalAI
kubectl taint nodes <new-node-name> dedicated=localai:NoSchedule

# Verify taint is applied
kubectl describe nodes <new-node-name> | grep Taints
```

### Step 3: Update StatefulSet with Tolerations
Create a custom StatefulSet with tolerations:

```yaml
# Add to statefulset.yaml under spec.template.spec:
tolerations:
- key: "dedicated"
  operator: "Equal"
  value: "localai"
  effect: "NoSchedule"
nodeSelector:
  workload-type: "ai-inference"
```

### Step 4: Deploy LocalAI on Dedicated Nodes
```bash
# Apply the updated StatefulSet
kubectl apply -f infrastructure/kyma/localai/statefulset.yaml

# Verify LocalAI is scheduled on tainted nodes
kubectl get pods -n kube-scb -o wide
```

## Verification and Testing

### Step 1: Check Resource Availability
```bash
# Verify cluster has sufficient resources
kubectl describe nodes | grep -A 10 -B 5 "Capacity:\|Allocatable:"

# Check storage provisioning
kubectl get storageclass
kubectl get pvc -A
```

### Step 2: Test LocalAI Deployment
```bash
# Check StatefulSet status
kubectl get statefulset -n kube-scb localai

# Check pod scheduling and status
kubectl get pods -n kube-scb -o wide

# Test health endpoint
kubectl port-forward -n kube-scb svc/localai 8081:8081 &
curl http://localhost:8081/healthz
```

### Step 3: Monitor Existing Workloads
```bash
# Ensure existing deployments are unaffected
kubectl get deployments -A
kubectl get pods -A | grep -v Running

# Check for any resource constraints
kubectl top nodes
kubectl top pods -A
```

## Rollback Plan

If issues occur during scaling:

### Option A Rollback:
```bash
# Remove new node pool via BTP Cockpit
# Or drain and delete specific nodes
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
kubectl delete node <node-name>
```

### Option B Rollback:
```bash
# Revert node pool to original machine type via BTP Cockpit
# Kyma will automatically handle the rollback
```

### Option C Rollback:
```bash
# Remove taints from nodes
kubectl taint nodes <node-name> dedicated=localai:NoSchedule-

# Remove node selector from StatefulSet
kubectl edit statefulset -n kube-scb localai
```

## Best Practices

1. **Plan During Low Traffic**: Perform scaling during maintenance windows
2. **Monitor Resources**: Watch CPU, memory, and storage usage during scaling
3. **Test Thoroughly**: Validate all applications after scaling
4. **Document Changes**: Keep records of scaling operations
5. **Backup Configurations**: Save current configurations before changes

## Troubleshooting

### Common Issues:

**Node scheduling failures**:
```bash
kubectl describe pods -n kube-scb
kubectl get events -n kube-scb --sort-by='.lastTimestamp'
```

**Storage provisioning issues**:
```bash
kubectl get pvc -n kube-scb
kubectl describe pvc -n kube-scb
```

**Resource constraints**:
```bash
kubectl top nodes
kubectl describe nodes | grep -A 10 "Resource.*Requests.*Limits"
```

## Support

For SAP BTP Kyma specific issues:
- Check **SAP BTP Documentation**
- Contact **SAP Support** via BTP Cockpit
- Review **Kyma Community** resources

For Kubernetes-level troubleshooting:
- Use `kubectl describe` commands
- Check cluster events and logs
- Monitor resource usage
