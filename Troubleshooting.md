# Troubleshooting Guide

## Common Issues

### Installation Issues

#### "Package not found" errors
```bash
# Update pip
pip install --upgrade pip

# Clear pip cache
pip cache purge

# Install with verbose output
pip install -v raft-toolkit
```

#### Python version compatibility
```bash
# Check Python version
python --version

# RAFT Toolkit requires Python 3.11+
# Use pyenv to manage Python versions
pyenv install 3.11.0
pyenv local 3.11.0
```

### API Key Issues

#### OpenAI API key not working
```bash
# Test API key
curl -H "Authorization: Bearer your-api-key" \
  https://api.openai.com/v1/models

# Set environment variable
export OPENAI_API_KEY="your-api-key"

# Verify in Python
python -c "import os; print(os.getenv('OPENAI_API_KEY'))"
```

### Docker Issues

#### Container won't start
```bash
# Check container logs
docker logs container-name

# Run interactively for debugging
docker run -it --entrypoint bash raft-toolkit:latest

# Check resource usage
docker stats
```

#### Permission issues
```bash
# Fix file permissions
sudo chown -R $(id -u):$(id -g) ./data

# Use user flag
docker run --user $(id -u):$(id -g) raft-toolkit:latest
```

### Web Application Issues

#### Redis connection errors
```bash
# Check Redis status
redis-cli ping

# Start Redis
redis-server

# Use different Redis URL
export REDIS_URL="redis://localhost:6380"
```

#### Port already in use
```bash
# Find process using port
lsof -i :8000

# Kill process
kill -9 <PID>

# Use different port
raft-web --port 8080
```

## Performance Issues

### Slow processing
- Reduce chunk size
- Decrease number of questions per chunk
- Use faster OpenAI model (e.g., gpt-3.5-turbo)
- Increase timeout values

### Memory issues
- Process files individually instead of batches
- Reduce chunk overlap
- Use CLI instead of web interface for large files

## Getting Help

### Debug Information
```bash
# Enable debug logging
export RAFT_LOG_LEVEL=DEBUG

# Generate debug report
raft-cli --debug-info
```

### Support Channels
- [GitHub Issues](https://github.com/MakerCorn/raft-toolkit/issues)
- [GitHub Discussions](https://github.com/MakerCorn/raft-toolkit/discussions)
- [Documentation](https://github.com/MakerCorn/raft-toolkit/wiki)

When reporting issues, please include:
- Python version
- RAFT Toolkit version
- Operating system
- Full error message
- Steps to reproduce
