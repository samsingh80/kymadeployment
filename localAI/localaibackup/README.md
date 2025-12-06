# LocalAI Kyma Deployment

This directory contains Kubernetes manifests for deploying the LocalAI VaultGemma server on Kyma runtime.

## Overview

The LocalAI service is a containerized AI inference server that provides:
- VaultGemma model inference capabilities
- RESTful API endpoints for AI operations
- Health monitoring and observability
- Persistent storage for models and configuration

## Architecture

The deployment includes:
- **StatefulSet**: Main LocalAI application with persistent identity and storage
- **Services**: ClusterIP and headless services for internal communication
- **ConfigMap**: Configuration parameters including lazy loading settings
- **Secret**: Sensitive configuration (API keys, tokens)
- **VolumeClaimTemplates**: Persistent storage for models, config, benchmarks, and cache
- **ServiceMonitor**: Prometheus monitoring integration

## Docker Image Compatibility

✅ **Kyma Compatible**: The LocalAI Dockerfile is fully compatible with Kyma runtime because:

- **Container-based**: Properly containerized Go application
- **Non-root execution**: Runs as `localai` user (UID 1000)
- **Health checks**: Built-in `/healthz` endpoint
- **Standard networking**: Exposes port 8081
- **Volume support**: Supports persistent storage via volumes
- **Environment configuration**: Configurable via environment variables

## Storage Requirements (Updated for Large Models)

- **Models**: 200Gi for multiple large AI models and embeddings
- **Model Cache**: 100Gi for downloaded/processed model cache
- **Config**: 5Gi for complex application configurations
- **Benchmarks**: 20Gi for extensive benchmark data and results
- **Temporary**: 4Gi each for `/tmp` and `/var/tmp` (increased for model processing)

**Total Storage**: ~325Gi per StatefulSet replica

## Resource Requirements

### Updated Allocation for Lazy Loading
- **CPU Requests**: 2000m (2 cores)
- **CPU Limits**: 8000m (8 cores)
- **Memory Requests**: 8Gi
- **Memory Limits**: 32Gi

### Recommended for Production with Large Models
- **CPU**: 8-16 cores for optimal multi-model inference
- **Memory**: 64-128Gi for large language models (7B+ parameters)
- **Storage**: NVMe SSD storage class for fast model loading
- **GPU** (optional): 1-2 GPUs for accelerated inference

## Deployment Instructions

### Prerequisites

1. **Kyma Cluster**: Running Kyma runtime cluster
2. **kubectl**: Configured to access your cluster
3. **Storage Classes**: Fast SSD storage class available
4. **Container Registry**: Access to `docker.io/plturrell/amodel_pro:localai-latest`

### Build and Push Docker Image

First, build the LocalAI image from the Dockerfile:

```bash
# From project root directory
docker build -f services/localai/Dockerfile -t localai:latest .

# Tag for your registry
docker tag localai:latest docker.io/plturrell/amodel_pro:localai-latest

# Push to registry
docker push docker.io/plturrell/amodel_pro:localai-latest
```

### Deploy to Kyma

1. **Deploy using Kustomize** (recommended):
```bash
kubectl apply -k infrastructure/kyma/localai/
```

2. **Deploy individual manifests**:
```bash
kubectl apply -f infrastructure/kyma/localai/namespace.yaml
kubectl apply -f infrastructure/kyma/localai/configmap.yaml
kubectl apply -f infrastructure/kyma/localai/secret.yaml
kubectl apply -f infrastructure/kyma/localai/statefulset.yaml
kubectl apply -f infrastructure/kyma/localai/service.yaml
kubectl apply -f infrastructure/kyma/localai/servicemonitor.yaml
```

### Verify Deployment

```bash
# Check StatefulSet status
kubectl get statefulsets -n kube-scb -l app.kubernetes.io/name=localai

# Check pod status (note: StatefulSet pods have ordinal names)
kubectl get pods -n kube-scb -l app.kubernetes.io/name=localai

# Check persistent volume claims
kubectl get pvc -n kube-scb -l app.kubernetes.io/name=localai

# Check service endpoints
kubectl get svc -n kube-scb -l app.kubernetes.io/name=localai

# View logs (use specific pod name for StatefulSet)
kubectl logs -n kube-scb localai-0 -f

# Check health endpoint
kubectl port-forward -n kube-scb svc/localai 8081:8081
curl http://localhost:8081/healthz
```

## Configuration

### Environment Variables

Key configuration options in `configmap.yaml`:

**Core Settings:**
- `MODELS_DIR`: Directory for AI models (`/models`)
- `PORT`: Service port (`8081`)
- `THREADS`: CPU threads for inference (`8`) - increased
- `CONTEXT_SIZE`: Model context size (`4096`) - increased

**Lazy Loading Configuration:**
- `PRELOAD_MODELS`: Enable/disable model preloading (`false`)
- `MODEL_DOWNLOAD_TIMEOUT`: Timeout for model downloads (`600s`)
- `MODEL_CACHE_SIZE`: Cache size for loaded models (`32Gi`)
- `MEMORY_LIMIT_MB`: Memory limit for models (`28672`)
- `MODEL_UNLOAD_TIMEOUT`: Auto-unload unused models (`3600s`)

**Performance Settings:**
- `GARBAGE_COLLECTION_ENABLED`: Enable memory cleanup (`true`)
- `LOG_LEVEL`: Logging level (`info`)

### Secrets

The deployment is configured for local model usage without API authentication. The secret file includes placeholders for future use:

- `API_KEY`: (Optional) LocalAI API authentication key - commented out for local models
- `ADMIN_TOKEN`: (Optional) Administrative access token - commented out for local models  
- `MODEL_LICENSE_KEY`: Model licensing (empty for open source models)

**Note**: API keys are not required for local model inference and can be enabled later when needed.

### Storage Classes

Update `storageClassName` in StatefulSet VolumeClaimTemplates if needed:
- Default: `fast-ssd` (recommended for model loading performance)
- Alternatives: `premium-ssd`, `standard`, `local-ssd`
- **Note**: Fast storage is critical for lazy loading performance

## Networking

### Internal Services
- **Primary Service**: `localai.kube-scb.svc.cluster.local:8081`
- **Headless Service**: `localai-headless.kube-scb.svc.cluster.local:8081`

### External Access
For external access, add an Ingress or configure port-forwarding:

```bash
# Port forward for testing
kubectl port-forward -n kube-scb svc/localai 8081:8081
```

## Monitoring

The deployment includes a ServiceMonitor for Prometheus integration:
- **Metrics Endpoint**: `/metrics`
- **Scrape Interval**: 30 seconds
- **Namespace**: `kube-scb`

## Troubleshooting

### Common Issues

1. **StatefulSet startup failures**:
   - Check node capacity for large memory/CPU requirements (32Gi RAM, 8 CPU)
   - Verify storage class can provision 325Gi total storage
   - Review image pull secrets and registry access
   - Check for available storage across multiple PVCs

2. **Model loading timeouts**:
   - Increase `MODEL_DOWNLOAD_TIMEOUT` in ConfigMap
   - Verify fast storage class is used
   - Check network connectivity for model downloads
   - Monitor startup probe failure count (set to 90 for large models)

3. **Memory issues with large models**:
   - Increase StatefulSet memory limits beyond 32Gi if needed
   - Adjust `MEMORY_LIMIT_MB` and `MODEL_CACHE_SIZE` in ConfigMap
   - Enable garbage collection with `GARBAGE_COLLECTION_ENABLED`
   - Consider model sharding for very large models

4. **Performance issues**:
   - Use NVMe/premium storage classes for model storage
   - Consider GPU nodes for accelerated inference
   - Adjust `THREADS` based on actual CPU cores
   - Monitor model cache hit rates

### Debug Commands

```bash
# Pod details
kubectl describe pod -n kube-scb -l app.kubernetes.io/name=localai

# PVC status
kubectl get pvc -n kube-scb

# Events
kubectl get events -n kube-scb --sort-by='.lastTimestamp'

# Resource usage
kubectl top pods -n kube-scb -l app.kubernetes.io/name=localai
```

## Security

The deployment follows Kyma security best practices:
- Non-root container execution
- Read-only root filesystem where possible
- Dropped capabilities
- Pod security context
- Secret management for sensitive data

## Updates

To update the deployment:

1. **Update image tag** in `kustomization.yaml`
2. **Apply changes**:
```bash
kubectl apply -k infrastructure/kyma/localai/
```

3. **Rolling update** (StatefulSet):
```bash
kubectl rollout restart statefulset/localai -n kube-scb
# Note: StatefulSets update pods one at a time to maintain data consistency
```

## Testing the Service

### Step 1: Verify Deployment

First, ensure the service is running properly:

```bash
# Check StatefulSet status
kubectl get statefulsets -n kube-scb localai

# Check pod status (should show Running)
kubectl get pods -n kube-scb localai-0

# Check logs for any startup issues
kubectl logs -n kube-scb localai-0 --tail=50

# Verify persistent volumes are mounted
kubectl describe pod -n kube-scb localai-0 | grep -A 5 "Mounts:"
```

### Step 2: Test Health Endpoint

```bash
# Port forward to access the service locally
kubectl port-forward -n kube-scb svc/localai 8081:8081 &

# Test health endpoint
curl http://localhost:8081/healthz

# Expected response: HTTP 200 with health status
```

### Step 3: Test API Endpoints

```bash
# List available models (if any are loaded)
curl http://localhost:8081/v1/models

# Get service info
curl http://localhost:8081/v1/info

# Test completions endpoint (basic test)
curl -X POST http://localhost:8081/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "vaultgemma",
    "prompt": "Hello, how are you?",
    "max_tokens": 50,
    "temperature": 0.7
  }'
```

### Step 4: Load a Test Model

If you need to load a specific model for testing:

```bash
# Copy a model file to the pod (example)
kubectl cp /path/to/your/model.bin kube-scb/localai-0:/models/

# Or exec into the pod to download a model
kubectl exec -it -n kube-scb localai-0 -- bash

# Inside the pod, you can:
# - List models: ls -la /models/
# - Check disk space: df -h
# - Test model loading via API calls
```

### Step 5: Test from Another Pod (Internal Network)

```bash
# Create a test pod to test internal connectivity
kubectl run -it --rm debug --image=curlimages/curl:latest --restart=Never -n kube-scb -- sh

# Inside the debug pod:
curl http://localai.kube-scb.svc.cluster.local:8081/healthz
curl http://localai-headless.kube-scb.svc.cluster.local:8081/v1/models
```

### Step 6: Performance Testing

```bash
# Test concurrent requests (requires 'ab' - Apache Bench)
# Install apache2-utils if needed
kubectl run -it --rm loadtest --image=httpd:alpine --restart=Never -n kube-scb -- sh

# Inside the pod, install ab and test:
apk add --no-cache apache2-utils
ab -n 10 -c 2 http://localai.kube-scb.svc.cluster.local:8081/healthz
```

### Step 7: Monitor Resource Usage

```bash
# Check resource usage
kubectl top pod -n kube-scb localai-0

# Check persistent volume usage
kubectl exec -n kube-scb localai-0 -- df -h

# Monitor logs in real-time during testing
kubectl logs -n kube-scb localai-0 -f
```

### Expected Test Results

✅ **Health Check**: Returns HTTP 200 with status information  
✅ **Models Endpoint**: Returns available models (may be empty initially)  
✅ **Internal Connectivity**: Accessible from other pods via service DNS  
✅ **Resource Usage**: Memory usage should be reasonable for loaded models  
✅ **Persistent Storage**: Models and config directories should be writable  

### Troubleshooting Test Issues

1. **Service not responding**:
   ```bash
   kubectl describe svc -n kube-scb localai
   kubectl get endpoints -n kube-scb localai
   ```

2. **Pod startup issues**:
   ```bash
   kubectl describe pod -n kube-scb localai-0
   kubectl get events -n kube-scb --sort-by=.metadata.creationTimestamp
   ```

3. **Model loading failures**:
   ```bash
   kubectl exec -n kube-scb localai-0 -- ls -la /models/
   kubectl logs -n kube-scb localai-0 | grep -i model
   ```

4. **Storage issues**:
   ```bash
   kubectl get pvc -n kube-scb
   kubectl exec -n kube-scb localai-0 -- df -h
   ```

## Integration

The LocalAI service integrates with other aModels components:
- **search-inference**: Uses LocalAI for embeddings and inference
- **OpenSearch**: Stores generated embeddings
- **Postgres**: Metadata and configuration storage

Update the search-inference ConfigMap to point to this LocalAI instance:
```yaml
LOCALAI_BASE_URL: "http://localai.kube-scb.svc.cluster.local:8081"
