# Todo Chatbot Kubernetes Troubleshooting Guide

## Common Issues and Solutions

### 1. Pods Failing to Start

#### Symptom: Pod stuck in Pending or CrashLoopBackOff state
**Possible Causes and Solutions:**

- **Insufficient Resources**: Check if the node has enough memory/CPU
  ```bash
  kubectl describe node
  kubectl top nodes
  ```
  Solution: Reduce resource requests or increase node capacity

- **Image Pull Issues**: Check if images exist locally or in registry
  ```bash
  kubectl describe pod <pod-name>
  ```
  Solution: Ensure images are built and tagged correctly

- **Health Check Failures**: Liveness/readiness probes failing
  ```bash
  kubectl logs <pod-name>
  ```
  Solution: Adjust probe parameters or check application startup

### 2. Service Connectivity Issues

#### Symptom: Frontend cannot reach backend API
**Solutions:**

- Check service name resolution:
  ```bash
  kubectl get svc
  kubectl exec -it <frontend-pod> -- nslookup todo-chatbot-backend
  ```

- Verify backend service is running:
  ```bash
  kubectl get pods -l app=backend
  kubectl logs -l app=backend
  ```

- Check network policies (if any are applied)

### 3. Application Not Accessible Externally

#### Symptom: Cannot access frontend from browser
**Solutions:**

- Check service type and ports:
  ```bash
  kubectl get svc todo-chatbot-frontend
  ```

- For Minikube, use the service URL:
  ```bash
  minikube service todo-chatbot-frontend --url
  ```

- Check ingress configuration if using ingress controller

### 4. High Resource Usage

#### Symptom: Nodes becoming resource-constrained
**Solutions:**

- Check resource usage:
  ```bash
  kubectl top pods
  kubectl describe pod <pod-name>
  ```

- Adjust resource requests/limits in the deployment

- Scale down replicas temporarily

### 5. Scaling Issues

#### Symptom: Horizontal Pod Autoscaler not working
**Solutions:**

- Check if metrics-server is running:
  ```bash
  kubectl get pods -n kube-system | grep metrics-server
  ```

- Verify HPA configuration:
  ```bash
  kubectl get hpa
  kubectl describe hpa <hpa-name>
  ```

## Diagnostic Commands

### Check All System Components
```bash
kubectl get all
kubectl get events --sort-by='.lastTimestamp'
```

### Check Specific Resources
```bash
# Deployments
kubectl get deployments
kubectl describe deployment <deployment-name>

# Pods
kubectl get pods -o wide
kubectl describe pod <pod-name>

# Services
kubectl get svc
kubectl describe svc <svc-name>

# ConfigMaps/Secrets
kubectl get configmaps
kubectl get secrets
```

### View Logs
```bash
# Recent logs
kubectl logs <pod-name> --tail=50

# Previous container logs (after restart)
kubectl logs <pod-name> --previous

# Follow logs
kubectl logs -f <pod-name>

# Logs for all pods with label
kubectl logs -l app=frontend
```

### Interactive Troubleshooting
```bash
# Execute commands inside a pod
kubectl exec -it <pod-name> -- /bin/sh

# Port forward for local testing
kubectl port-forward svc/todo-chatbot-frontend 3000:3000
```

## kubectl-ai Assisted Diagnostics

The following kubectl-ai commands can assist with troubleshooting:

```bash
# Analyze deployment issues
kubectl ai "analyze why deployment todo-chatbot-frontend is not ready"

# Get pod status information
kubectl ai "show me all pods that are not running"

# Resource usage analysis
kubectl ai "show me resource usage for all pods in default namespace"

# Find issues with services
kubectl ai "check if there are any connectivity issues between frontend and backend services"
```

## Performance Issues

### Slow Response Times
1. Check backend performance:
   ```bash
   kubectl top pods
   ```

2. Verify database connectivity and performance

3. Check for high CPU or memory usage

### High Latency Between Services
1. Check network connectivity between pods
2. Verify that pods are scheduled on nodes with low latency
3. Review resource limits that might cause throttling

## Recovery Procedures

### Application Recovery
```bash
# Restart all pods in a deployment
kubectl rollout restart deployment/todo-chatbot-frontend

# Force delete a problematic pod (will recreate)
kubectl delete pod <pod-name>

# Reset deployment to original state
kubectl rollout undo deployment/<deployment-name>
```

### Configuration Recovery
- Use ConfigMaps and Secrets to manage configuration
- Store values in version control
- Use Helm upgrade/rollback for configuration changes