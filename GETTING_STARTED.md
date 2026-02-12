# Getting Started with Pydantic

A beginner-friendly guide to start your Pydantic journey in 15 minutes.

## Prerequisites

- **Python 3.8+** installed
- Basic understanding of Python type hints
- A code editor (VS Code, PyCharm, etc.)

## Step 1: Installation (2 minutes)

### 1.1 Create a Virtual Environment

```bash
# Create virtual environment
python -m venv pydantic-env

# Activate it
# On macOS/Linux:
source pydantic-env/bin/activate

# On Windows:
pydantic-env\Scripts\activate
```

### 1.2 Install Pydantic

```bash
pip install pydantic
```

Verify installation:
```bash
python -c "import pydantic; print(pydantic.__version__)"
```

## Step 2: Your First Model (3 minutes)

Create a file called `hello_pydantic.py`:

```python
from pydantic import BaseModel, EmailStr

class Student(BaseModel):
    name: str
    age: int
    email: EmailStr

# Create an instance
student = Student(
    name="Alice",
    age=20,
    email="alice@example.com"
)

print(student)
print(student.name)
```

Run it:
```bash
python hello_pydantic.py
```

**Output:**
```
name='Alice' age=20 email='alice@example.com'
Alice
```

## Step 3: Validation in Action (3 minutes)

Add this to the same file:

```python
# This will succeed
student1 = Student(name="Bob", age=21, email="bob@test.com")

# This will fail - age should be int
try:
    student2 = Student(name="Carol", age="twenty", email="carol@test.com")
except Exception as e:
    print(f"Error: {e}")

# This will fail - invalid email
try:
    student3 = Student(name="Dave", age=22, email="not-an-email")
except Exception as e:
    print(f"Error: {e}")
```

**This is the power of Pydantic** - automatic validation!

## Step 4: Adding Constraints (4 minutes)

```python
from pydantic import BaseModel, EmailStr, Field

class Student(BaseModel):
    name: str = Field(..., min_length=2, max_length=50)
    age: int = Field(gt=0, lt=150)  # greater than 0, less than 150
    email: EmailStr
    gpa: float = Field(ge=0.0, le=4.0)  # between 0 and 4

# Valid student
student = Student(
    name="Alice",
    age=20,
    email="alice@example.com",
    gpa=3.8
)
print("Student created successfully!")

# Invalid - will raise ValidationError
try:
    bad_student = Student(
        name="A",  # Too short
        age=200,   # Too large
        email="invalid",
        gpa=5.0    # Out of range
    )
except Exception as e:
    print(f"Validation failed: {e}")
```

## Step 5: Custom Validation (3 minutes)

```python
from pydantic import BaseModel, field_validator

class BankAccount(BaseModel):
    account_number: str
    balance: float

    @field_validator('account_number')
    @classmethod
    def account_number_must_be_numeric(cls, v):
        if not v.isdigit():
            raise ValueError('Account number must contain only digits')
        if len(v) != 10:
            raise ValueError('Account number must be 10 digits')
        return v

    @field_validator('balance')
    @classmethod
    def balance_must_be_positive(cls, v):
        if v < 0:
            raise ValueError('Balance cannot be negative')
        return v

# Test it
account = BankAccount(account_number="1234567890", balance=1000.00)
print("Account created!")

try:
    bad_account = BankAccount(account_number="123", balance=-100)
except Exception as e:
    print(f"Failed: {e}")
```

## Step 6: Nested Models (3 minutes)

```python
from pydantic import BaseModel

class Address(BaseModel):
    street: str
    city: str
    country: str

class Person(BaseModel):
    name: str
    age: int
    address: Address

# Create nested structure
person = Person(
    name="John",
    age=30,
    address=Address(
        street="123 Main St",
        city="New York",
        country="USA"
    )
)

print(person)
print(person.address.city)  # Access nested fields
```

## Step 7: Export Data (2 minutes)

```python
from pydantic import BaseModel

class User(BaseModel):
    username: str
    email: str
    is_active: bool = True

user = User(username="john_doe", email="john@example.com")

# Convert to dictionary
user_dict = user.model_dump()
print(user_dict)
# {'username': 'john_doe', 'email': 'john@example.com', 'is_active': True}

# Convert to JSON string
user_json = user.model_dump_json()
print(user_json)
# {"username":"john_doe","email":"john@example.com","is_active":true}

# Export only changed fields
user.is_active = False
user_dict = user.model_dump(exclude_unset=True)
print(user_dict)
# {'is_active': False}
```

## Common Patterns

### Optional Fields
```python
from typing import Optional

class Profile(BaseModel):
    name: str
    bio: Optional[str] = None  # Can be None
```

### Lists and Dicts
```python
from typing import List, Dict

class Team(BaseModel):
    name: str
    members: List[str]
    scores: Dict[str, int]

team = Team(
    name="Backend Team",
    members=["Alice", "Bob", "Carol"],
    scores={"Alice": 95, "Bob": 88}
)
```

### Default Values
```python
class Settings(BaseModel):
    timeout: int = 30
    retries: int = 3
    debug: bool = False

settings = Settings()  # All defaults used
```

## Troubleshooting

### Error: "ValidationError: X validation error for Model"

**Solution:** Check the error message - it tells you exactly what field failed and why.

```python
from pydantic import ValidationError

try:
    user = User(email="invalid")
except ValidationError as e:
    print(e)  # Shows exactly what failed
```

### Error: "module 'pydantic' has no attribute 'validator'"

**Solution:** You might be using Pydantic V2. Use `field_validator` instead of `validator`:

```python
# Old (V1)
@validator('field')

# New (V2)
@field_validator('field')
```

## Next Steps

1. **Complete the tutorials:** Run files 1-6 in the repository
2. **Experiment:** Modify examples and add your own constraints
3. **Build something:** Create a small project using Pydantic
4. **Integrate with FastAPI:** Use Pydantic models in a REST API

## Useful Commands

```bash
# Install with extra validators
pip install pydantic[email]

# Check Pydantic version
python -c "import pydantic; print(pydantic.VERSION)"

# Validate JSON from command line
echo '{"name":"John","age":30}' | python -m pydantic
```

## Resources

- **Type Hints Guide:** https://docs.python.org/3/library/typing.html
- **Pydantic Docs:** https://docs.pydantic.dev/
- **FastAPI + Pydantic:** https://fastapi.tiangolo.com/

## Summary

You now understand:
- ✅ Creating Pydantic models
- ✅ Type validation
- ✅ Field constraints
- ✅ Custom validators
- ✅ Nested models
- ✅ Data export

**You're ready to use Pydantic in real projects!** 🎉

---

Have questions? Check the tutorials or open an issue!
