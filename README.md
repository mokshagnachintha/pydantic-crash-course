# Pydantic Crash Course

A comprehensive, hands-on guide to mastering **Pydantic** - a powerful Python library for data validation and parsing using Python type hints.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pydantic](https://img.shields.io/badge/Pydantic-2.0%2B-green)
![License](https://img.shields.io/badge/License-MIT-orange)

## 📚 Table of Contents

- [Overview](#overview)
- [Why Pydantic?](#why-pydantic)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Tutorial Structure](#tutorial-structure)
- [Use Cases](#use-cases)
- [Features Covered](#features-covered)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This repository is a progressive learning resource that takes you from Pydantic basics to advanced usage patterns. Through practical, real-world examples using a patient management system, you'll master data validation, serialization, and Python best practices.

**Perfect for:** Developers wanting to learn Pydantic, API developers, backend engineers, and anyone working with data validation in Python.

## ❓ Why Pydantic?

Pydantic provides:
- **Type Safety**: Leverage Python type hints for data validation
- **Data Parsing**: Seamlessly convert and validate data from multiple sources
- **Error Handling**: Clear, actionable validation errors
- **Performance**: Fast validation engine written in Rust (Pydantic V2)
- **IDE Support**: Full autocompletion and type checking
- **API Integration**: Perfect for FastAPI and other frameworks

### Real-World Benefits
```python
# ❌ Without Pydantic - Manual validation is error-prone
def process_patient(data):
    if not isinstance(data['age'], int) or data['age'] < 0:
        raise ValueError("Invalid age")
    if '@' not in data['email']:
        raise ValueError("Invalid email")
    # ... more manual checks

# ✅ With Pydantic - Automatic, declarative validation
from pydantic import BaseModel, EmailStr

class Patient(BaseModel):
    email: EmailStr
    age: int
    # Validation happens automatically!
```

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/mokshagnachintha/pydantic-crash-course.git
cd pydantic-crash-course
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## 🚀 Quick Start

```bash
# Run the first lesson
python 1_pydantic_why.py

# Output:
# nitish
# 30
# None
# None
# updated
```

This validates a patient record with various field constraints automatically!

## 📖 Tutorial Structure

This course progresses through 6 comprehensive modules:

| Module | Topic | Key Concepts |
|--------|-------|--------------|
| **1** | Pydantic Why & Basics | Field types, constraints, annotations |
| **2** | Field Validators | Custom validation, field-level rules |
| **3** | Model Validators | Cross-field validation, business logic |
| **4** | Computed Fields | Derived fields, calculations |
| **5** | Nested Models | Complex hierarchies, relationships |
| **6** | Serialization | Exporting, excluding, transforming data |

### Module Details

**1_pydantic_why.py** - Introduction to Pydantic
- EmailStr validation
- Type constraints (max_length, gt, lt)
- Field metadata and descriptions
- Default values

**2_field_validator.py** - Field-Level Validation
- Custom validators with `@field_validator`
- Domain validation
- Data transformation
- Multiple validators per field

**3_model_validator.py** - Model-Level Validation
- Cross-field validation with `@model_validator`
- Complex business logic
- Dependent field validation

**4_computed_fields.py** - Computed Fields
- Derived fields with `@computed_field`
- Dynamic calculations
- BMI calculation example

**5_nested_models.py** - Nested Models
- Hierarchical data structures
- Address nested in Patient
- Model composition

**6_serialization.py** - Serialization & Export
- Converting models to dictionaries
- Excluding/including fields
- Exporting only set fields

## 💡 Use Cases

### 1. **Web API Development**
```python
# Perfect for FastAPI route parameters
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class PatientCreate(BaseModel):
    name: str
    email: EmailStr
    age: int

@app.post("/patients/")
def create_patient(patient: PatientCreate):
    # Automatic validation and docs!
    return patient
```

### 2. **Configuration Management**
```python
# Type-safe configuration files
class AppConfig(BaseModel):
    database_url: str
    debug: bool = False
    max_connections: int = 10

config = AppConfig.model_validate_json(open("config.json").read())
```

### 3. **Data Pipeline Processing**
```python
# Validate and transform data across systems
class RawData(BaseModel):
    id: int
    value: str

class ProcessedData(BaseModel):
    id: int
    processed_value: str

raw = RawData(id=1, value="test")
processed = ProcessedData(**raw.model_dump())
```

### 4. **Machine Learning Pipelines**
```python
# Ensure data meets model requirements
class ModelInput(BaseModel):
    features: list[float]
    target: Optional[str] = None
```

## ⚡ Features Covered

- ✅ Type hints and validation
- ✅ Built-in validators (EmailStr, AnyUrl, etc.)
- ✅ Custom field validators
- ✅ Model-level validators
- ✅ Computed/derived fields
- ✅ Nested model hierarchies
- ✅ Data serialization (model_dump)
- ✅ Field constraints
- ✅ Default values
- ✅ Optional fields
- ✅ Complex data types (List, Dict, etc.)

## 📝 Example: Complete Patient Management

```python
from pydantic import BaseModel, EmailStr, Field, computed_field
from typing import Optional, List, Dict

class Address(BaseModel):
    city: str
    state: str
    pin: str

class Patient(BaseModel):
    name: str = Field(..., max_length=50)
    email: EmailStr
    age: int = Field(gt=0, lt=120)
    weight: float  # kg
    height: float  # meters
    address: Address
    allergies: Optional[List[str]] = None
    contact_details: Dict[str, str]

    @computed_field
    @property
    def bmi(self) -> float:
        return round(self.weight / (self.height ** 2), 2)

# Usage
patient = Patient(
    name="Nitish Kumar",
    email="nitish@example.com",
    age=35,
    weight=75.2,
    height=1.72,
    address=Address(city="Gurgaon", state="Haryana", pin="122001"),
    allergies=["pollen"],
    contact_details={"phone": "9876543210"}
)

print(f"Patient BMI: {patient.bmi}")  # 25.43
print(patient.model_dump())  # Complete data export
```

## 🎓 Learning Path

1. **Start here:** 1_pydantic_why.py
2. **Add validation:** 2_field_validator.py
3. **Cross-field rules:** 3_model_validator.py
4. **Calculated fields:** 4_computed_fields.py
5. **Data organization:** 5_nested_models.py
6. **Data export:** 6_serialization.py

**Estimated time:** 2-3 hours for complete understanding

## 🔗 Resources

- **Official Docs:** https://docs.pydantic.dev/
- **FastAPI Integration:** https://fastapi.tiangolo.com/
- **Pydantic GitHub:** https://github.com/pydantic/pydantic
- **Community Discussions:** https://github.com/pydantic/pydantic/discussions

## 🤝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Ways to Contribute
- Add more complex examples
- Improve documentation
- Fix bugs or typos
- Add advanced topics
- Provide better error explanations

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

**Happy Learning! 🚀**

For questions or suggestions, please open an issue or start a discussion.
