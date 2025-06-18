# Installation Guide

## PyPI Installation

### CLI Only
```bash
pip install raft-toolkit
```

### Web Application
```bash
pip install raft-toolkit[web]
```

### Full Installation (All Features)
```bash
pip install raft-toolkit[all]
```

## Docker Installation

### CLI Container
```bash
# Pull CLI image
docker pull ghcr.io/MakerCorn/raft-toolkit:cli-latest

# Run CLI commands
docker run --rm -v $(pwd):/data ghcr.io/MakerCorn/raft-toolkit:cli-latest raft --help
```

### Web Application Container
```bash
# Pull web image
docker pull ghcr.io/MakerCorn/raft-toolkit:web-latest

# Run web application
docker run -d -p 8000:8000 \
  -e OPENAI_API_KEY=your_api_key \
  ghcr.io/MakerCorn/raft-toolkit:web-latest
```

## Requirements

- Python 3.11 or 3.12
- OpenAI API key (for AI features)
- Redis (for web application background tasks)

## Verification

```bash
# Verify CLI installation
raft --version

# Verify web installation
raft-web --help
```
