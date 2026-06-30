# Contributing to AI Resume Screening System

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

Be respectful and professional in all interactions with other contributors.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/your-username/AI-Resume-Screening-System.git`
3. Create a new branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Commit: `git commit -m 'Add your feature'`
6. Push: `git push origin feature/your-feature-name`
7. Open a Pull Request

## Development Setup

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

### Frontend
```bash
cd frontend
npm install
cp .env.example .env
```

## Coding Standards

### Python
- Follow PEP 8
- Use type hints where possible
- Write docstrings for functions and classes
- Run black for formatting: `black app/`
- Run flake8 for linting: `flake8 app/`

### TypeScript/React
- Use functional components with hooks
- Add TypeScript types
- Follow ESLint configuration
- Use meaningful variable names

## Testing

Before submitting a PR, ensure all tests pass:

```bash
# Backend tests
cd backend
pytest tests/ -v

# Frontend tests (when available)
cd frontend
npm test
```

## Pull Request Process

1. Update documentation if needed
2. Add tests for new features
3. Ensure all tests pass
4. Update CHANGELOG.md
5. Create PR with clear description
6. Address review comments

## Issues

- Check existing issues before creating new ones
- Provide detailed description
- Include steps to reproduce (for bugs)
- Suggest solutions if possible

## Questions?

Open an issue with the "question" label or contact the maintainers.

Thank you for contributing!
