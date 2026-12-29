# Code Reuse and Organisation

## 1. What Is Code Reuse?

Code reuse means using previously written and tested code in another application or project instead of developing the same functionality again.

## 2. Why Is Code Reuse Important?

- Reduces development time.
- Avoids repeating existing work.
- Improves development consistency.
- Helps teams build faster.
- Encourages modular development.
- Makes maintenance easier.

## 3. Common Forms of Code Reuse

### Functions

Reusable blocks of code that perform specific operations.

### Modules

Files containing related functions and classes.

### Libraries

Collections of reusable code that provide specific functionality.

### Frameworks

Structured platforms that provide reusable components and development patterns.

### APIs

Interfaces that allow applications to access existing services.

## 4. Example of Code Reuse

Without reuse:

A developer writes the same validation logic separately in multiple files.

With reuse:

The validation logic is written once and imported wherever required.

Example:

```python
def validate_email(email):
    return "@" in email and "." in email
```

Usage:

```python
from validators import validate_email

result = validate_email("user@example.com")
print(result)
```

## 5. Code Organisation

A project should be divided into logical folders and files.

Example:

```text
project/
│
├── frontend/
├── backend/
│   ├── routes/
│   ├── services/
│   ├── models/
│   └── utils/
│
├── tests/
├── docs/
└── README.md
```

## 6. Creating a Reusable Code Library

Teams can maintain commonly used components such as:

- Authentication utilities.
- API communication functions.
- Data preprocessing functions.
- Input validation.
- Error handling.
- Reusable UI components.

## 7. Important Considerations

Before reusing code:

1. Understand what the code does.
2. Check whether it works correctly.
3. Verify its licence.
4. Check dependencies.
5. Adapt it to project requirements.
6. Test it after integration.
7. Give appropriate attribution when required.

## 8. Common Mistakes

- Copying code without understanding it.
- Reusing outdated implementations.
- Ignoring software licences.
- Duplicating unnecessary code.
- Reusing code without testing.
- Making shared components too complicated.

## 9. Best Practices

- Keep reusable code modular.
- Use meaningful function and file names.
- Document important functions.
- Avoid unnecessary duplication.
- Maintain reusable components separately.
- Test shared code before using it.

## 10. Hackathon Application

After completing a hackathon:

1. Identify useful reusable components.
2. Separate project-specific code from reusable code.
3. Document dependencies.
4. Verify licensing.
5. Store reusable components in an organised location.
6. Record examples of how to use them.

## Final Takeaway

Organised and reusable code helps teams avoid unnecessary repetition and accelerate future software development.