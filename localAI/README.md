# LocalAI Kyma Deployment

This directory contains Kubernetes manifests for deploying the LocalAI VaultGemma server on Kyma runtime.

> **✅ PRODUCTION-READY**: All critical issues have been identified and resolved. See [VALIDATION_SUMMARY.md](./VALIDATION_SUMMARY.md) for complete analysis.

## 🚀 Quick Start

### Deploy LocalAI
```bash
# Deploy all components
kubectl apply -k infrastructure/kyma/localai/

# Monitor deployment
kubectl get pods -n kube-scb -l app.kubernetes.io/name=localai -w
```

### Upload Models and Test
```bash
# Upload VaultGemma model (example)
kubectl cp /path/to/vaultgemma/ kube-scb/localai-0:/models/vaultgemma-1b-transformers/

# Test API
kubectl port-forward -n kube-scb svc/localai 8080:8080
curl http://localhost:8080/health
```

## 📋 Documentation

- **[DEPLOYMENT_SUMMARY.md](./DEPLOYMENT_SUMMARY.md)** - Executive summary and quick reference
- **[VALIDATION_SUMMARY.md](./VALIDATION_SUMMARY.md)** - Complete code validation results  
- **[ANALYSIS_AND_FIXES.md](./ANALYSIS_AND_FIXES.md)** - Detailed technical analysis
- **[zero-downtime-scaling.md](./zero-downtime-scaling.md)** - SAP BTP Kyma scaling guide

## 🔧 Architecture

### Components
- **StatefulSet**: Main LocalAI application with persistent storage
- **Services**: Internal networking (port 8080)
- **ConfigMaps**: Domain configuration with 8 AI models
- **Secrets**: Optional API keys and tokens
- **ServiceMonitor**: Prometheus monitoring integration
- **InitContainer**: Automated model directory setup

### Storage (325Gi total)
- **Models**: 200Gi - AI model files
- **Cache**: 100Gi - Model processing cache
- **Benchmarks**: 20Gi - Performance data
- **Config**: 5Gi - Additional configurations

### Supported Models
- **VaultGemma** (SafeTensors) - General assistant
- **Gemma 2B/7B** (GGUF) - Google instruction models
- **Phi-3.5-mini** (HuggingFace) - Microsoft reasoning
- **Granite-4.0** (HuggingFace) - IBM enterprise

## 🎯 API Endpoints

- **Health**: `GET /health`
- **Models**: `GET /v1/models`  
- **Chat**: `POST /v1/chat/completions`
- **Metrics**: `GET /metrics`

## 📊 Resource Requirements

```yaml
CPU: 2-8 cores (request: 2, limit: 8)
Memory: 8-32Gi (request: 8Gi, limit: 32Gi)
Storage: 325Gi total (4 persistent volumes)
Network: Port 8080 (HTTP)
```

## 🔒 Security Features

- ✅ Non-root container execution (UID 1000)
- ✅ Minimal privileges and dropped capabilities
- ✅ Read-only configuration mounts
- ✅ Proper security contexts
- ✅ Network policy ready

## 🛠 Troubleshooting

### Check Deployment Status
```bash
kubectl get pods -n kube-scb -l app.kubernetes.io/name=localai
kubectl describe pod -n kube-scb localai-0
```

### Check Logs
```bash
kubectl logs -n kube-scb localai-0 -c setup-models  # InitContainer
kubectl logs -n kube-scb localai-0 -c localai       # Main container
```

### Verify Storage
```bash
kubectl get pvc -n kube-scb
kubectl exec -n kube-scb localai-0 -- ls -la /models/
```

### Test Configuration
```bash
kubectl exec -n kube-scb localai-0 -- cat /workspace/config/domains.json
```

## 🔄 Updates

To update the deployment:
```bash
kubectl apply -k infrastructure/kyma/localai/
kubectl rollout restart statefulset/localai -n kube-scb
```

## 📈 Scaling

For SAP BTP Kyma scaling guidance, see [zero-downtime-scaling.md](./zero-downtime-scaling.md)

## ⚡ Performance

- **Lazy Loading**: Models load on-demand for efficiency
- **Multi-backend**: GGUF, TensorRT, HuggingFace, SafeTensors
- **Intelligent Routing**: Automatic domain detection
- **Caching**: Persistent model cache for faster subsequent loads

---

**Status**: ✅ Production-ready deployment validated for SAP BTP Kyma
