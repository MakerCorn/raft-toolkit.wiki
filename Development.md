# Development Guide

## Setting Up Development Environment

### Prerequisites
- Python 3.11 or 3.12
- Git
- Docker (optional)

### Clone and Setup
```bash
# Clone repository
git clone https://github.com/MakerCorn/raft-toolkit.git
cd raft-toolkit

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate  # Windows

# Install development dependencies
pip install -e .[dev,all]

# Install pre-commit hooks
pre-commit install
```

## Project Structure

```
raft-toolkit/
├── core/              # Core RAFT functionality
├── cli/               # Command-line interface
├── web/               # Web application
├── tests/             # Test suites
├── deploy/            # Deployment configurations
├── docs/              # Documentation
├── scripts/           # Utility scripts
└── pyproject.toml     # Project configuration
```

## Running Tests

```bash
# Run all tests
pytest

# Run specific test categories
pytest tests/unit/
pytest tests/integration/
pytest tests/api/

# Run with coverage
pytest --cov=core --cov=cli --cov=web
```

## Code Quality

```bash
# Format code
black .
isort .

# Lint code
flake8 .

# Type checking
mypy core/ cli/ web/

# Security checks
bandit -r core/ cli/ web/
safety check
```

## Building Docker Images

```bash
# Build CLI image
docker build --target cli -t raft-toolkit:cli .

# Build web image
docker build --target production -t raft-toolkit:web .

# Build development image
docker build --target development -t raft-toolkit:dev .
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Run quality checks
6. Submit a pull request

### Commit Messages

Follow conventional commit format:
```
feat: add new feature
fix: fix bug
docs: update documentation
test: add tests
refactor: refactor code
```
