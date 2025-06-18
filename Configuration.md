# Configuration Guide

## Configuration File

RAFT Toolkit uses YAML configuration files for advanced settings.

### Example Configuration
```yaml
# raft-config.yaml

# Input/Output Settings
input:
  datapath: "documents/"
  supported_formats: ["pdf", "txt", "docx", "md"]
  chunk_size: 512
  overlap: 50

output:
  path: "training_data/"
  format: "jsonl"
  include_metadata: true

# Generation Settings
generation:
  questions_per_chunk: 5
  distractors_per_question: 3
  max_retries: 3
  temperature: 0.7

# OpenAI Configuration
openai:
  api_key: "${OPENAI_API_KEY}"
  model: "gpt-4"
  max_tokens: 2000
  timeout: 30

# Logging
logging:
  level: "INFO"
  format: "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
  file: "raft.log"

# Web Application (if applicable)
web:
  host: "0.0.0.0"
  port: 8000
  workers: 4
  redis_url: "redis://localhost:6379"
  enable_api_docs: true
```

## Environment Variables

Configuration can also be controlled via environment variables:

```bash
export RAFT_CONFIG_FILE="config.yaml"
export RAFT_LOG_LEVEL="DEBUG"
export OPENAI_API_KEY="your-api-key"
export REDIS_URL="redis://localhost:6379"
```

## Command Line Options

Most configuration options can be overridden via command line:

```bash
raft-cli \
  --config config.yaml \
  --datapath custom/path \
  --output custom/output \
  --questions 10 \
  --log-level DEBUG
```
