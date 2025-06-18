# Web Interface Guide

## Starting the Web Application

### Local Development
```bash
# Install with web dependencies
pip install raft-toolkit[web]

# Start the web server
raft-web --port 8000 --host 0.0.0.0

# Access the interface
open http://localhost:8000
```

### Docker Deployment
```bash
# Using Docker Compose
docker-compose up -d

# Manual Docker run
docker run -d \
  --name raft-web \
  -p 8000:8000 \
  -e OPENAI_API_KEY=your_api_key \
  -e REDIS_URL=redis://redis:6379 \
  ghcr.io/MakerCorn/raft-toolkit:web-latest
```

## Features

### 📁 File Upload
- Drag and drop document upload
- Support for PDF, TXT, DOCX files
- Batch processing capabilities

### ⚙️ Configuration
- Interactive parameter tuning
- Real-time preview
- Configuration export/import

### 📊 Progress Tracking
- Real-time processing status
- Progress bars and logs
- Background task monitoring

### 📋 Results Management
- Download processed datasets
- View generated questions
- Export in various formats

## API Access

The web application exposes a REST API at `/api/v1/`:

- **Documentation**: `/docs` (Swagger UI)
- **OpenAPI Spec**: `/openapi.json`
- **Health Check**: `/health`

### Example API Usage
```bash
# Health check
curl http://localhost:8000/health

# Upload file
curl -X POST \
  -F "file=@document.pdf" \
  http://localhost:8000/api/v1/upload

# Start processing
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"questions": 5, "distractors": 3}' \
  http://localhost:8000/api/v1/process
```
