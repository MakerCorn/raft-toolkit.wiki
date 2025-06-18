# CLI Usage Guide

## Basic Commands

### Help
```bash
raft --help
raft-cli --help
```

### Generate RAFT Dataset
```bash
# Basic usage
raft-cli --datapath documents/ --output training_data/

# With custom parameters
raft-cli \
  --datapath sample_data/sample.pdf \
  --output ./output \
  --questions 5 \
  --distractors 3 \
  --preview
```

### Configuration
```bash
# Use configuration file
raft-cli --config config.yaml

# Set log level
raft-cli --log-level DEBUG
```

## Docker CLI Usage

```bash
# Mount data directory
docker run --rm -v $(pwd)/data:/data \
  ghcr.io/MakerCorn/raft-toolkit:cli-latest \
  raft --datapath /data/documents --output /data/output

# Interactive mode
docker run -it --rm -v $(pwd):/workspace \
  ghcr.io/MakerCorn/raft-toolkit:cli-latest bash
```

## Configuration File Example

```yaml
# config.yaml
datapath: "documents/"
output: "training_data/"
questions: 5
distractors: 3
chunk_size: 512
log_level: "INFO"

# OpenAI Configuration
openai:
  api_key: "${OPENAI_API_KEY}"
  model: "gpt-4"
```
