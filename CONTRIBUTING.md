# Contributing to Django REST API Starter

Thank you for your interest in contributing to the Django REST API Starter template! 🎉

This document provides guidelines and information about contributing to this project.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [How to Contribute](#how-to-contribute)
- [Pull Request Process](#pull-request-process)
- [Style Guidelines](#style-guidelines)
- [Testing](#testing)
- [Documentation](#documentation)

## 📜 Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- Docker and Docker Compose
- Git
- Basic understanding of Django and Django REST Framework

### Development Setup

1. **Fork and Clone**
   ```bash
   git clone https://github.com/YOUR_USERNAME/django-rest-api-starter.git
   cd django-rest-api-starter
   ```

2. **Set up Development Environment**
   ```bash
   # Create virtual environment
   python -m venv venv
   
   # Activate virtual environment
   # Windows
   venv\Scripts\activate
   # Linux/Mac
   source venv/bin/activate
   
   # Install development dependencies
   pip install -r requirements/development.txt
   ```

3. **Set up Environment Variables**
   ```bash
   cp .env.example .env
   # Edit .env with your local settings
   ```

4. **Run with Docker (Recommended)**
   ```bash
   docker-compose up -d
   ```

5. **Run Tests**
   ```bash
   python manage.py test
   ```

## 🤝 How to Contribute

### Types of Contributions

We welcome several types of contributions:

- 🐛 **Bug Reports**: Found a bug? Please create an issue
- ✨ **Feature Requests**: Have an idea? We'd love to hear it
- 📝 **Documentation**: Help improve our docs
- 💻 **Code Contributions**: Bug fixes, new features, improvements
- 🧪 **Testing**: Add or improve tests
- 🔧 **DevOps**: Improve CI/CD, Docker configs, etc.

### Before You Start

1. **Check Existing Issues**: Search existing issues to avoid duplicates
2. **Create an Issue**: For significant changes, create an issue first to discuss
3. **Get Feedback**: Wait for maintainer feedback on your proposal

## 🔄 Pull Request Process

### Step 1: Create a Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/issue-number-description
```

### Step 2: Make Your Changes

- Follow our [style guidelines](#style-guidelines)
- Add tests for new functionality
- Update documentation as needed
- Ensure all tests pass

### Step 3: Commit Your Changes

```bash
# Stage your changes
git add .

# Commit with a descriptive message
git commit -m "feat: add user authentication endpoints

- Add login/logout endpoints
- Add JWT token refresh
- Add password reset functionality
- Include comprehensive tests"
```

### Step 4: Push and Create PR

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub with:
- Clear title and description
- Link to related issues
- Screenshots if applicable
- Testing instructions

### Pull Request Requirements

- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Tests added for new functionality
- [ ] All tests pass
- [ ] Documentation updated
- [ ] Commit messages are clear
- [ ] No merge conflicts

## 🎨 Style Guidelines

### Python Code Style

We follow PEP 8 with some modifications:

```python
# Use Black for formatting
black .

# Use isort for imports
isort .

# Use flake8 for linting
flake8 .
```

### Commit Message Format

Use conventional commits format:

```
type(scope): description

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Test additions/changes
- `chore`: Build process or auxiliary tool changes

**Examples:**
```
feat(auth): add JWT authentication system
fix(api): resolve pagination issue in user list
docs(readme): update installation instructions
```

### Code Organization

- **Models**: Keep models simple and focused
- **Views**: Use class-based views with mixins
- **Serializers**: One serializer per model, use nested serializers when needed
- **URLs**: Use namespaces and meaningful names
- **Settings**: Use environment-specific settings files

## 🧪 Testing

### Running Tests

```bash
# Run all tests
python manage.py test

# Run specific test file
python manage.py test apps.users.tests

# Run with coverage
coverage run --source='.' manage.py test
coverage report
coverage html
```

### Writing Tests

- Write tests for all new functionality
- Aim for high test coverage (>90%)
- Use descriptive test names
- Follow AAA pattern (Arrange, Act, Assert)

```python
class UserAPITestCase(APITestCase):
    def test_user_can_register_with_valid_data(self):
        # Arrange
        user_data = {
            'username': 'testuser',
            'email': 'test@example.com',
            'password': 'securepass123'
        }
        
        # Act
        response = self.client.post('/api/auth/register/', user_data)
        
        # Assert
        self.assertEqual(response.status_code, 201)
        self.assertTrue(User.objects.filter(username='testuser').exists())
```

## 📚 Documentation

### Types of Documentation

1. **README**: Project overview and quick start
2. **API Documentation**: Swagger/OpenAPI specs
3. **Code Comments**: Inline documentation
4. **Docstrings**: Function and class documentation

### Writing Documentation

- Use clear, concise language
- Include code examples
- Update docs when changing code
- Use proper markdown formatting

## 🏷️ Issue Labels

We use these labels to categorize issues:

- `bug`: Something isn't working
- `enhancement`: New feature or request
- `documentation`: Improvements or additions to documentation
- `good first issue`: Good for newcomers
- `help wanted`: Extra attention is needed
- `question`: Further information is requested
- `wontfix`: This will not be worked on

## 🔄 Release Process

1. Update version numbers
2. Update CHANGELOG.md
3. Create and test release candidate
4. Create GitHub release
5. Update documentation

## ❓ Getting Help

If you need help:

1. Check the [documentation](README.md)
2. Search [existing issues](../../issues)
3. Create a new issue with the `question` label
4. Join our community discussions

## 🎉 Recognition

Contributors will be:
- Added to the contributors list
- Mentioned in release notes for significant contributions
- Given proper attribution in code comments

## 📞 Contact

- **Project Maintainer**: [Aniket Kumar](https://github.com/Aniket-Dev-IT)
- **Email**: devaniket.official@gmail.com
- **Issues**: [GitHub Issues](../../issues)

---

Thank you for contributing to Django REST API Starter! 🚀

Every contribution, no matter how small, makes a difference.