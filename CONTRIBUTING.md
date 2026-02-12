# Contributing to Pydantic Crash Course

We appreciate your interest in contributing! This document provides guidelines for contributing to this project.

## 📋 Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Focus on ideas, not on people
- Help create a welcoming environment

## 🤝 Ways to Contribute

### 1. **Report Issues**
Found a bug or have a suggestion? Open an issue with:
- Clear description of the problem
- Steps to reproduce (for bugs)
- Expected vs actual behavior
- Python and Pydantic version

### 2. **Improve Documentation**
- Fix typos or unclear explanations
- Add more examples
- Clarify complex concepts
- Improve code comments

### 3. **Add Examples**
- Create practical, real-world examples
- Add edge cases and error handling
- Document best practices
- Include performance tips

### 4. **Add New Topics**
Suggested modules:
- Advanced validators
- Custom types
- Performance optimization
- Integration patterns (FastAPI, SQLAlchemy, etc.)
- Debugging Pydantic issues

### 5. **Code Quality**
- Improve existing examples
- Refactor for clarity
- Add better error handling
- Follow Python best practices

## 🔧 Getting Started

### 1. Fork and Clone
```bash
git clone https://github.com/YOUR_USERNAME/pydantic-crash-course.git
cd pydantic-crash-course
```

### 2. Create a Branch
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/issue-description
```

### 3. Setup Development Environment
```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install black flake8 pylint  # Optional: for code quality
```

### 4. Make Your Changes
- Keep changes focused and small
- Write clear commit messages
- Test your changes thoroughly

### 5. Push and Create Pull Request
```bash
git add .
git commit -m "Clear description of changes"
git push origin feature/your-feature-name
```

Then create a Pull Request via GitHub UI.

## 📝 Contribution Guidelines

### For New Examples
```python
"""
Module: topic_name.py
Topic: Brief description
Key Concepts: concept1, concept2, concept3
"""

# ✅ Good example comments
class Patient(BaseModel):
    """Patient model with comprehensive validation."""
    
    name: str = Field(..., max_length=50, description="Patient full name")
    # Include docstrings
    # Explain what each constraint does

# ❌ Avoid: cryptic comments or lack of documentation
```

### Code Style
- Use **Python 3.8+** compatible syntax
- Follow **PEP 8** naming conventions
- Add type hints to all functions
- Include docstrings for classes and functions
- Keep line length under 88 characters

### Commit Messages
```
# Good
git commit -m "Add advanced validation patterns example"
git commit -m "Fix typo in field validator documentation"
git commit -m "Add computed fields with cross-field dependencies"

# Avoid
git commit -m "fix"
git commit -m "updates"
git commit -m "changes"
```

### Pull Request Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] New example
- [ ] Documentation improvement
- [ ] Bug fix
- [ ] Performance improvement

## Related Issues
Closes #(issue number)

## Testing Done
- [ ] Ran the affected examples
- [ ] Tested with different Python versions
- [ ] Verified error handling

## Checklist
- [ ] Code follows project style
- [ ] Added comments for complex logic
- [ ] Updated relevant documentation
- [ ] Tested thoroughly
```

## 🎯 Project Structure

```
pydantic-crash-course/
├── 1_pydantic_why.py           # Basics
├── 2_field_validator.py        # Field validation
├── 3_model_validator.py        # Model validation
├── 4_computed_fields.py        # Computed fields
├── 5_nested_models.py          # Nested models
├── 6_serialization.py          # Serialization
├── README.md                   # Main documentation
├── GETTING_STARTED.md          # Beginner guide
├── CONTRIBUTING.md             # This file
├── requirements.txt            # Dependencies
├── LICENSE                     # MIT License
└── .gitignore                  # Git ignore patterns
```

### Where to Add Contributions

- **New examples:** Create files like `7_advanced_topic.py`
- **Docs improvements:** Edit `README.md` or `GETTING_STARTED.md`
- **Bug reports:** Open an issue
- **Feature ideas:** Start a discussion

## ⚙️ Testing Your Changes

Before submitting:

### 1. Run Examples
```bash
python 1_pydantic_why.py
python 2_field_validator.py
# ... test all affected files
```

### 2. Check Syntax
```bash
python -m py_compile your_file.py
```

### 3. Validate with Pydantic
```python
# Ensure examples actually work
python -c "from your_module import YourModel; m = YourModel(...)"
```

## 📚 Documentation Standards

When adding documentation:

### README.md
- Add to appropriate section
- Include code examples
- Link to related topics
- Explain the "why" not just the "how"

### Code Comments
```python
# ✅ Good: Explains the purpose
@field_validator('email')
@classmethod
def validate_email_domain(cls, v):
    """Ensure email is from approved domains for security."""
    valid_domains = ['company.com', 'secure.org']
    domain = v.split('@')[-1]
    if domain not in valid_domains:
        raise ValueError(f'Email must be from {valid_domains}')
    return v

# ❌ Avoid: Obvious or missing comments
@field_validator('email')
@classmethod
def validate_email(cls, v):
    domain = v.split('@')[-1]
    if domain not in ['company.com']:
        raise ValueError('Invalid domain')
    return v
```

## 🔄 Review Process

1. **Automated Checks:** Your PR must pass automated tests
2. **Code Review:** Maintainers review for:
   - Code quality
   - Clarity and documentation
   - Adherence to guidelines
   - Educational value
3. **Suggestions:** We may suggest improvements
4. **Merge:** Once approved, your contribution is merged!

## 🏆 Recognition

Contributors will be:
- Added to this file
- Mentioned in release notes
- Credited in commit history

## ❓ Questions?

- **Issues:** For specific problems
- **Discussions:** For questions and ideas
- **Email:** Contact through GitHub profile

## 📄 License

By contributing, you agree that your contributions will be licensed under the same MIT License as the project.

---

**Thank you for contributing to make Pydantic learning resources better for everyone!** 🙏

## Special Contributors

We especially welcome contributions in these areas:
- Real-world project examples
- Pydantic + FastAPI integration tutorials
- Performance optimization guides
- Common pitfalls and solutions
- Integration with ORMs (SQLAlchemy, tortoise-orm)
- API specification examples (OpenAPI)

---

Happy contributing! 🚀
