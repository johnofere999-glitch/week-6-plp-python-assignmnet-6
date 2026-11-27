# Week 6 Assignment

- `safe_tools.py`: Defines `safe_divide()`, `safe_number()`, and `get_field()` using targeted `try`/`except` blocks so division by zero, invalid integer text, and missing dictionary keys return fallback messages instead of crashing.

A simple `if` check like `if text.isdigit():` only checks for digit characters and misses edge cases such as negative numbers (`"-5"`), decimal strings (`"3.14"`), or whitespace around digits, whereas `try`/`except ValueError` handles the actual `int()` conversion failure directly.
