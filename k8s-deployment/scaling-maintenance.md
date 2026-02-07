# Todo Chatbot Scaling and Maintenance Procedures

## Scaling Procedures

### Horizontal Pod Autoscaling (HPA)
The Todo Chatbot application supports horizontal pod autoscaling based on CPU utilization:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: todo-chatbot-frontend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: todo-chatbot-frontend
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: todo-chatbot-backend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: todo-chatbot-backend
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### Manual Scaling
To manually scale deployments:

```bash
# Scale frontend to 3 replicas
kubectl scale deployment todo-chatbot-frontend --replicas=3

# Scale backend to 4 replicas
kubectl scale deployment todo-chatbot-backend --replicas=4

# Check current replica count
kubectl get deployments
```

## Maintenance Procedures

### Updating Application Versions
To update the application images:

```bash
# Update frontend image
kubectl set image deployment/todo-chatbot-frontend frontend=todo-chatbot-frontend:new-tag

# Update backend image
kubectl set image deployment/todo-chatbot-backend backend=todo-chatbot-backend:new-tag

# Check rollout status
kubectl rollout status deployment/todo-chatbot-frontend
kubectl rollout status deployment/todo-chatbot-backend
```

### Rolling Back Changes
If an update causes issues, rollback to the previous version:

```bash
# Rollback frontend
kubectl rollout undo deployment/todo-chatbot-frontend

# Rollback backend
kubectl rollout undo deployment/todo-chatbot-backend

# Rollback to specific revision
kubectl rollout undo deployment/todo-chatbot-frontend --to-revision=2
```

### Resource Monitoring
Monitor resource usage with:

```bash
# Monitor pods
kubectl top pods

# Monitor nodes
kubectl top nodes

# Describe pod for detailed info
kubectl describe pod <pod-name>
```

### Backup and Restore
The application uses persistent storage for the SQLite database:

```bash
# Create backup of database
kubectl exec <backend-pod-name> -- cp /app/todo_ai_local.db /backup/

# Or use volume snapshots if using persistent volumes
```

## Health Checks and Diagnostics

### Check Overall System Health
```bash
# Check all resources
kubectl get all

# Check events for issues
kubectl get events --sort-by='.lastTimestamp'

# Check logs
kubectl logs -l app=frontend --tail=50
kubectl logs -l app=backend --tail=50
```

### Liveness and Readiness Probes
The application has built-in health checks:
- Backend: `/health` endpoint
- Frontend: Root path `/`

These are configured in the deployments with appropriate timeouts and thresholds.

### Performance Monitoring
```bash
# Monitor application performance
kubectl top pods

# Monitor with Prometheus metrics if available
minikube addons enable metrics-server
kubectl top pods
```

## Routine Maintenance Tasks

### Daily Checks
- Verify all pods are running
- Check application logs for errors
- Monitor resource usage

### Weekly Tasks
- Update base images
- Review and rotate secrets if needed
- Clean up old image versions

### Monthly Tasks
- Update Helm chart if needed
- Review resource allocations
- Check backup integrity

## Emergency Procedures

### Service Outage Response
1. Check pod status: `kubectl get pods`
2. Check service status: `kubectl get svc`
3. Check logs: `kubectl logs <failed-pod>`
4. Restart affected deployments if needed

### Resource Exhaustion
1. Check resource usage: `kubectl top nodes`
2. Scale down non-critical services temporarily
3. Increase node resources if using cloud provider
4. Optimize resource requests/limits in deployments