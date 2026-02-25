# 🧠 Advanced Core Python Assessment  
## Dynamic Rule Evaluation Engine

---

## 📌 Objective

This assessment evaluates your **core Python knowledge and implementation ability**.

We are testing:

- Syntax accuracy
- Logical reasoning
- String parsing ability
- Operator precedence handling
- Object-Oriented Programming (OOP)
- Custom exception handling
- File handling
- State management
- Clean and maintainable code structure

This is **not a CRUD-based task**.  
This is a logic-heavy implementation challenge.

---

# 🧩 Problem Overview

You must build a **Dynamic Rule Evaluation Engine**.

The engine must:

- Accept rules written as strings
- Parse and evaluate them safely
- Avoid using `eval()` or `exec()`
- Handle invalid syntax and operators
- Track evaluation statistics
- Load rules from a file

---

# 🧱 Functional Requirements

## 1️⃣ Rule Format

Rules are written as string expressions.

Example:

```python
"age > 18 AND country == 'India'"
```

---

## Supported Operators

### Logical Operators
- `AND`
- `OR`

### Comparison Operators
- `==`
- `!=`
- `>`
- `<`
- `>=`
- `<=`

### Grouping
- Parentheses `(` and `)`

---

## 🧠 Operator Precedence Rules

Highest precedence first:

1. Parentheses `()`
2. Comparison operators (`>`, `<`, `==`, etc.)
3. `AND`
4. `OR`

Example:

```python
age > 18 AND salary > 40000 OR experience > 10
```

Must behave as:

```python
(age > 18 AND salary > 40000) OR experience > 10
```

You must implement precedence handling manually.

---

# 📥 Example Input

```python
rules = [
    "age > 18 AND country == 'India'",
    "salary >= 50000 OR experience >= 5",
    "department == 'IT' AND (experience > 3 OR salary > 70000)"
]

user = {
    "age": 25,
    "country": "India",
    "salary": 60000,
    "experience": 2,
    "department": "IT"
}
```

---

# 📤 Expected Output

```python
[True, True, False]
```

Each rule must be evaluated independently.

---

# 🏗 Required Class Structure

You must implement the following class:

```python
class RuleEngine:

    def __init__(self):
        pass

    def add_rule(self, rule: str):
        pass

    def remove_rule(self, rule: str):
        pass

    def evaluate(self, data: dict) -> dict:
        """
        Returns:
        {
            "results": [True, False, ...],
            "total_rules": int,
            "passed": int,
            "failed": int
        }
        """
        pass
```

---

# 📊 Expected Usage Example

```python
engine = RuleEngine()

engine.add_rule("age > 18 AND country == 'India'")
engine.add_rule("salary > 50000")

result = engine.evaluate({
    "age": 25,
    "country": "India",
    "salary": 60000
})

print(result)
```

Expected Output:

```python
{
    "results": [True, True],
    "total_rules": 2,
    "passed": 2,
    "failed": 0
}
```

---

# ⚠️ Restrictions

You are NOT allowed to use:

- `eval()`
- `exec()`
- Third-party libraries
- `ast.literal_eval()`

You must:

- Parse rule strings manually
- Implement logical evaluation yourself
- Handle nested parentheses
- Validate syntax properly

---

# 🚨 Edge Cases (Must Handle)

### 1️⃣ Missing Keys

Example:

```python
height > 170
```

If `"height"` does not exist in the data dictionary → return `False`.

---

### 2️⃣ Invalid Operator

Example:

```python
age >> 18
```

Must raise a custom exception.

---

### 3️⃣ Empty Rule

```python
""
```

Must raise an error.

---

### 4️⃣ Invalid Syntax

Examples:

```python
AND age > 18
age >
age > 18 OR
```

Must raise a proper custom exception.

---

# 🧾 Custom Exceptions

You must define:

```python
class RuleSyntaxError(Exception):
    pass

class InvalidOperatorError(Exception):
    pass
```

Use these exceptions appropriately instead of generic errors.

---

# 📁 File Handling Requirement

Implement the following function:

```python
def load_rules_from_file(filename: str) -> list:
    pass
```

Requirements:

- Each line in the file represents one rule
- Ignore empty lines
- Use proper file handling (context manager)
- Handle file errors gracefully

---

# 📈 Engine Statistics Tracking

The engine must maintain internal statistics:

```python
{
    "total_evaluations": int,
    "total_rules_executed": int,
    "last_execution_time": float
}
```

These values must update every time `evaluate()` is called.

---

# 📌 Implementation Expectations

Your solution should demonstrate:

- Proper class design
- Clean separation of logic
- Meaningful variable names
- Good error handling
- Clear parsing logic
- Pythonic constructs where appropriate
- Readable and maintainable code

Avoid:

- Deeply nested unreadable logic
- Hardcoding rule patterns
- Overcomplicated unnecessary structures

---

# 📦 Submission Requirements

- Submit a single `.py` file
- Code must run without syntax errors
- Include sample test cases inside the file
- No external dependencies

---

# 🎯 What We Are Testing

We are not testing memorization.

We are testing:

- Your logical thinking ability
- Your ability to implement structured parsing
- Your understanding of Python fundamentals
- Your error-handling mindset
- Your ability to write clean and maintainable code

---

End of Assignment.
