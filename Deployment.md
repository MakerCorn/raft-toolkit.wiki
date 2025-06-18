# Deployment Guide

## Kubernetes Deployment

### Prerequisites
- Kubernetes cluster (GKE, EKS, AKS, or local)
- kubectl configured
- Docker images available

### Quick Deploy
```bash
# Deploy web application
kubectl apply -f https://raw.githubusercontent.com/MakerCorn/raft-toolkit/main/deploy/kubernetes/

# Check deployment status
kubectl get pods -n raft-toolkit
```

### Custom Deployment
```yaml
# raft-web-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: raft-web
  namespace: raft-toolkit
spec:
  replicas: 3
  selector:
    matchLabels:
      app: raft-web
  template:
    metadata:
      labels:
        app: raft-web
    spec:
      containers:
      - name: raft-web
        image: ghcr.io/MakerCorn/raft-toolkit:web-latest
        ports:
        - containerPort: 8000
        env:
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: raft-secrets
              key: openai-api-key
        - name: REDIS_URL
          value: "redis://redis:6379"
```

## Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  raft-web:
    image: ghcr.io/MakerCorn/raft-toolkit:web-latest
    ports:
      - "8000:8000"
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
    volumes:
      - ./data:/app/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```

## Cloud Deployment

### AWS ECS
```bash
# Create ECS task definition
aws ecs register-task-definition --cli-input-json file://raft-task-definition.json

# Create ECS service
aws ecs create-service \
  --cluster raft-cluster \
  --service-name raft-web \
  --task-definition raft-web:1 \
  --desired-count 2
```

### Google Cloud Run
```bash
# Deploy to Cloud Run
gcloud run deploy raft-toolkit \
  --image gcr.io/project-id/raft-toolkit:web-latest \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

### Azure Container Instances
```bash
# Deploy to ACI
az container create \
  --resource-group raft-rg \
  --name raft-web \
  --image ghcr.io/MakerCorn/raft-toolkit:web-latest \
  --ports 8000 \
  --environment-variables OPENAI_API_KEY=your-key
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `OPENAI_API_KEY` | OpenAI API key (required) | None |
| `REDIS_URL` | Redis connection URL | `redis://localhost:6379` |
| `DATABASE_URL` | Database connection URL | SQLite |
| `RAFT_LOG_LEVEL` | Logging level | `INFO` |
| `RAFT_WORKERS` | Number of worker processes | `4` |
| `RAFT_HOST` | Host to bind to | `0.0.0.0` |
| `RAFT_PORT` | Port to bind to | `8000` |
