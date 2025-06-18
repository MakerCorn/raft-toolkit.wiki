# API Reference

The RAFT Toolkit Web application provides a comprehensive REST API for programmatic access.

## Base URL
```
http://localhost:8000/api/v1
```

## Authentication
Currently, the API uses simple API key authentication:
```bash
curl -H "X-API-Key: your-api-key" http://localhost:8000/api/v1/...
```

## Endpoints

### Health Check
```http
GET /health
```

### File Management
```http
POST /api/v1/upload          # Upload files
GET  /api/v1/files           # List uploaded files
GET  /api/v1/files/{id}      # Get file details
DELETE /api/v1/files/{id}    # Delete file
```

### Processing
```http
POST /api/v1/process         # Start processing
GET  /api/v1/jobs            # List processing jobs
GET  /api/v1/jobs/{id}       # Get job status
DELETE /api/v1/jobs/{id}     # Cancel job
```

### Results
```http
GET  /api/v1/results         # List results
GET  /api/v1/results/{id}    # Download result
DELETE /api/v1/results/{id}  # Delete result
```

## Interactive Documentation

Visit `/docs` for interactive Swagger UI documentation with:
- Complete endpoint documentation
- Request/response schemas
- Try-it-out functionality
- Example requests and responses

## OpenAPI Specification

Download the complete OpenAPI 3.0 specification from `/openapi.json`
