name: documentation-presentation
layout: true

---

class: center, middle

# Documenting Code in Python Using Docstrings

---

## Learning Objectives

By the end of this presentation, you will understand:

- What Python docstrings are
- How docstrings differ from comments
- One-line vs. multiline docstrings
- How to access docstrings at runtime
- Common docstring formats
- Using docstrings with type annotations
- Best practices for modules, functions, and classes
- Common docstring antipatterns to avoid

---

## What Are Docstrings?

Docstrings are string literals used to document Python code.

They can describe:

- Modules
- Functions
- Classes
- Methods

They are usually written with triple double quotes:

```python
def greet(
    name: str,
) -> str:
    """Return a greeting for the given name."""
    return f"Hello, {name}!"
```

---

## Why Docstrings Matter

Docstrings help:

- Explain what code does
- Describe parameters and return values
- Support automated documentation tools
- Improve collaboration
- Help future maintainers, including future you

Docstrings are part of Python's built-in documentation system.

---

## Docstrings vs. Comments

.columns[
.column[
### Docstrings

Docstrings describe the purpose or behavior of a code object.

- Document code objects
- Available at runtime
- Written as string literals
- Usually describe purpose and usage

```python
def format_name(name):
    """Return the name formatted in title case."""
    return name.title()
```
]
.column[
### Comments

Comments usually explain implementation details.

- Explain code to developers
- Ignored by Python at runtime
- Written with `#`
- Usually describe implementation details

```python
name = name.title()  # Convert name to title case before displaying it
```
]
]

---

## PEP 257

PEP 257 provides conventions for writing Python docstrings.

Key recommendations:

- Use triple double quotes: `"""`
- Place the docstring immediately after the definition line
- Keep one-line docstrings concise
- For multiline docstrings, put the closing quotes on a separate line
- Start with a short summary

---

## One-Line vs. Multiline Docstrings

.columns[
.column[
### One-Line Docstrings

Use one-line docstrings for simple functions, methods, or classes.

- Short and concise
- Fits on one line
- Best for simple behavior
- Closing quotes on same line

```python
def roll_die():
    """Return a random number from 1 to 6."""
```

Best for:

- Simple behavior
- Obvious inputs and outputs
- Short utility functions
]
.column[
### Multiline Docstrings

Use multiline docstrings when more detail is needed.

- More detailed
- Spans multiple lines
- Best for parameters, returns, exceptions, examples
- Closing quotes on separate line

```python
def calculate_total(
    price: float,
    quantity: int,
    tax_rate: float,
) -> float:
    """Calculate the total cost including tax.

    :param price: The price of a single item.
    :param quantity: The number of items purchased.
    :param tax_rate: The tax rate as a decimal.
    :returns: The total cost including tax.
    """
```
]
]

---

## Accessing Docstrings

Python provides several ways to access docstrings:

1. `.__doc__` attribute
2. `help()` function
3. `pydoc` tool

These make docstrings useful beyond simply reading source code.

---

## The `.__doc__` Attribute

Every documented object can expose its docstring through `.__doc__`.

```python
def greet(
    name: str,
) -> str:
    """Return a greeting for the given name."""
    return f"Hello, {name}!"

print(greet.__doc__)
```

Output:

```text
Return a greeting for the given name.
```

---

## The `help()` Function

The built-in `help()` function displays documentation interactively.

```python
help(greet)
```

Example output:

```text
Help on function greet:

greet(name: str) -> str
    Return a greeting for the given name.
```

Use `help()` when you want a more user-friendly documentation view.

---

## The `pydoc` Tool

`pydoc` generates documentation from Python docstrings.

View documentation in the terminal:

```bash
python -m pydoc my_module
```

Generate HTML documentation:

```bash
python -m pydoc -w my_module
```

`pydoc` can extract module, function, and class docstrings.

---

## Common Docstring Formats

Python docstrings can follow several common styles:

- reStructuredText
- Google-style
- NumPy-style
- Doctest-style

The most important rule:

> Pick one style and use it consistently.

---

## reStructuredText Docstrings

.columns[
.column[
reStructuredText, or reST, is commonly used with Sphinx.

A typical reST function docstring includes:

- A short summary
- A longer explanation, if needed
- `:param name:` for parameters
- `:type name:` when type annotations are not used
- `:returns:` for return values
- `:rtype:` when return annotations are not used
- `:raises Exception:` for exceptions
]
.column[
```python
def divide(
    a: float,
    b: float,
) -> float:
    """Divide one number by another.

    :param a: The numerator.
    :param b: The denominator.
    :returns: The result of dividing ``a`` by ``b``.
    :raises ZeroDivisionError: If ``b`` is zero.
    """
    return a / b
```
]
]

### When to Use

- You are using Sphinx
- You want precise documentation markup
- You need generated HTML or PDF documentation
- Your project already follows Python documentation conventions

reST is powerful, but slightly more technical than some alternatives.

---

## Google-Style Docstrings

.columns[
.column[
Google-style docstrings are clean and readable.

Common sections include:

- `Args`
- `Returns`
- `Raises`
- `Examples`

]
.column[
```python
def retrieve_item(
    item_name: str,
    inventory: dict,
):
    """
    Retrieve an item from the inventory.

    Args:
        item_name: The name of the item to retrieve.
        inventory: A dictionary of available items.

    Returns:
        The requested item if found.

    Raises:
        KeyError: If the item is not in the inventory.
    """
```
]
]

### When to Use

- General-purpose Python projects
- Teams that value readability
- Functions with multiple parameters
- Projects using documentation generators

---

## NumPy-Style Docstrings

.columns[
.column[
NumPy-style docstrings use clearly separated sections.
]
.column[
```python
def calculate_average(
    values: list,
) -> float:
    """Calculate the average of a list of numbers.

    Parameters
    ----------
    values : list of float
        The numeric values to average.

    Returns
    -------
    float
        The arithmetic mean of the values.
    """
```
]
]

### When to Use

- Scientific computing
- Data analysis
- Academic projects
- Libraries using NumPy, pandas, or SciPy conventions

They are especially useful when documentation needs structured sections.

---

## Doctest-Style Docstrings

.columns[
.column[
Doctest-style docstrings include executable examples.

These examples can be tested automatically.
]
.column[
```python
def add(
    a: float,
    b: float,
) -> float:
    """Add two numbers.

    >>> add(2, 3)
    5
    >>> add(-1, 1)
    0
    """
    return a + b
```
]
]

### Running Doctests

Run doctests from the terminal:

```bash
python -m doctest my_script.py
```

Doctest checks whether examples in the docstring produce the expected output.

This makes docstrings both documentation and lightweight tests.

---

## Better Function Documentation With Type Annotations

.columns[
.column[
Type annotations make signatures easier to understand at a glance.

Type annotations add explicit type information to Python code.

They help clarify:

- What types parameters should accept
- What type a function should return
- What data structures are expected
- How code should be used by developers and tools
]
.column[
```python
def divide(
    a: float,
    b: float,
) -> float:
    """Divide one number by another.

    :param a: The numerator.
    :param b: The denominator.
    :returns: The result of dividing ``a`` by ``b``.
    :raises ZeroDivisionError: If ``b`` is zero.
    """
    return a / b
```
]
]

---

## How Type Annotations Improve Docstrings

Type annotations reduce the need to repeat obvious type information in docstrings.

.columns[
.column[
### Without annotations:

```python
def greet(name):
    """Return a greeting for the given name.

    :param name: The name of the target.
    :type name: str
    :returns: The greeting.
    :rtype: str
    """
    return f"Hello, {name}!"
```
]
.column[
### With Type Annotations

```python
def greet(
    name: str
) -> str:
    """Return a greeting for the given name.

    :param name: The name of the target.
    :returns: The greeting.
    """
    return f"Hello, {name}!"
```
With annotations, the docstring can focus on meaning.

The signature explains the expected types.

The docstring explains purpose and usage.
]
]

---

## Type Annotations Help Tools

Type annotations improve support from:

- IDEs
- Linters
- Type checkers
- Documentation generators
- Autocomplete tools
- Refactoring tools

Common type-checking tools include:

- `mypy`
- `pyright`
- `pyre`
- `pylance`

---

## Type Annotations and Documentation Generators

Documentation tools can use type annotations to generate clearer API docs.

Generated documentation can show:

- Function name
- Parameter name
- Parameter type
- Return type
- Description from the docstring

---

## Type Annotations vs. Docstrings

Type annotations and docstrings serve different but complementary purposes.

Type annotations explain structure. Docstrings explain meaning.

.columns[
.column[
### Type Annotations

- Describe expected types
- Used by IDEs and type checkers
- Improve autocomplete and static analysis
- Live directly in function signatures
]
.column[
### Docstrings

- Explain purpose and behavior
- Used by readers and documentation tools
- Explain meaning, constraints, and examples
- Live inside documented objects
]
]

The type says `discount` is a float. The docstring explains what that float means.

```python
def apply_discount(
    price: float,
    discount: float,
) -> float:
    """Apply a discount to a price.

    :param price: The original price before discount.
    :param discount: The discount percentage as a decimal between 0 and 1.
    :returns: The discounted price.
    :raises: ValueError: If discount is outside the valid range.
    """
```

---

## What Type Annotations Do Not Replace

Type annotations do not explain everything.

They usually do not describe:

- Business rules
- Units of measurement
- Valid ranges
- Side effects
- Exceptions
- Performance concerns
- Security implications
- Examples of correct usage

---

## Type Annotations Make Bad Docstrings More Obvious

The annotation helps, but the docstring is still vague.

```python
def process(
    data: list[str],
) -> list[str]:
    """Process data."""
```

### Problems

- What does "process" mean?
- How is the data changed?
- Is the original list modified?
- What does the returned list represent?

Types help, but clarity still depends on good naming and useful descriptions.

```python
def normalize_names(
    names: list[str],
) -> list[str]:
    """Normalize a list of names.

    :param names: Names to normalize by trimming whitespace and applying title case.
    :returns: The normalized names.
    """
```

---

## Writing Effective Docstrings

A strong docstring should answer:

- What does this code do?
- What inputs does it expect?
- What does it return?
- Can it raise exceptions?
- Are there important usage examples?
- Is the behavior clear without reading the implementation?

---

## Module Docstrings

Module docstrings appear at the top of a Python file.

```python
"""
Utilities for working with names.
=================================

This module provides helper functions for creating, searching, and displaying names.
"""
```

Good module docstrings describe:

- The purpose of the module
- Important functions or classes
- Usage examples, if helpful

---

## Class Docstrings

Class docstrings describe the overall purpose of a class.

Class docstrings often include:

- Purpose
- Attributes
- Important public methods
- Usage notes

.columns[
.column[
### With Annotations

Class attributes can also benefit from type annotations.

```python
class Wizard:
    """Represent a wizard character.

    :ivar name: The wizard's name.
    :ivar house: The wizard's house.
    :ivar level: The wizard's skill level.
    """

    name: str
    house: str
    level: int
```
]
.column[
### Without Annotations

If attributes are not annotated, include `:vartype:` fields.

```python
class Wizard:
    """Represent a wizard character.

    :ivar name: The wizard's name.
    :vartype name: str
    :ivar house: The wizard's house.
    :vartype house: str
    :ivar level: The wizard's skill level.
    :vartype level: int
    """
```
]
]

---

.columns[
.column[
## Function Docstrings

Function docstrings should describe behavior, parameters, returns, and exceptions.

```python
def divide(
    a: float,
    b: float,
) -> float:
    """Divide one number by another.

    :param a: The numerator.
    :param b: The denominator.
    :returns: The result of dividing ``a`` by ``b``.
    :raises ZeroDivisionError: If ``b`` is zero.
    """
    return a / b
```
]
.column[
## Method Docstrings

Methods should follow the same reST conventions as functions.

```python
class SpellBook:
    """Store and retrieve spell descriptions."""

    def get_spell(
        self,
        name: str,
    ) -> str:
        """Retrieve a spell description by name.

        :param name: The name of the spell.
        :returns: The spell description.
        :raises KeyError: If the spell is not found.
        """
```
]
]

---

## Questions to Ask Yourself

Before finalizing a docstring, ask:

- Is the purpose clear?
- Are all parameters documented?
- Are return values explained?
- Are exceptions documented?
- Are type annotations accurate?
- Is the formatting consistent?
- Would this help someone use the code correctly?

---

## Common Docstring Antipatterns

Avoid these mistakes:

- Vague descriptions
- Missing parameter details
- Missing return value explanations
- Inconsistent formatting
- Incorrect indentation
- Repeating the obvious
- Letting docstrings become outdated
- Letting annotations and docstrings disagree

---

## Antipattern: Vague Descriptions

.columns[
.column[
### Example

```python
def process(
    data: list[str],
) -> list[str]:
    """Do stuff with data.

    :param data: Some data.
    :returns: The result.
    """
```

### Problems

- "Do stuff" is unclear
- Parameter meaning is unknown
- Output meaning is unknown
- Reader must inspect the implementation
]
.column[
### Improved

```python
def normalize_values(
    data: list[float],
) -> list[float]:
    """Normalize numeric values to a 0-to-1 range.

    :param data: Numeric values to normalize.
    :returns: The normalized values.
    :raises ValueError: If ``data`` is empty.
    """
```

Clear docstrings reduce confusion and help prevent misuse.
]
]

---

## Antipattern: Inconsistent reST Formatting

.columns[
.column[
### Example:

```python
def get_user(
    user_id: int,
) -> dict:
    """Get user.

    :param user_id The user ID.
    :return: user object
    :raises: missing user
    """
```

### Problems

- `:param:` syntax is incorrect
- `:return:` and `:returns:` are mixed
- Exception type is missing
- Return description is vague
]
.column[
### Improved

```python
def get_user(
    user_id: int,
) -> dict:
    """Retrieve a user by ID.

    :param user_id: The unique identifier of the user.
    :returns: A user record matching the given ID.
    :raises KeyError: If no user exists for ``user_id``.
    """
```

Consistency makes documentation easier to read and easier for tools to parse.
]
]

---

## Antipattern: Missing Return Details

.columns[
.column[
### Example

```python
def create_profile(
    name: str,
    age: int,
):
    """Create a profile.

    :param name: The user's name.
    :param age: The user's age.
    """
```

What does it return?

- A dictionary?
- An object?
- A string?
- Nothing?
]
.column[
### Improved

```python
def create_profile(
    name: str,
    age: int,
) -> dict:
    """Create a user profile.

    :param name: The user's name.
    :param age: The user's age.
    :returns: A dictionary containing the user's profile information.
    """
```
Readers should not have to inspect the code to understand the return value.
]
]

---

## Antipattern: Repeating Obvious Types

Avoid repeating type information that annotations already provide.

.columns[
.column[
### Example

```python
def send_email(
    address: str,
    subject: str,
) -> bool:
    """Send an email.

    :param address: A string containing the email address.
    :param subject: A string containing the email subject.
    :returns: A boolean.
    """
```
]
.column[
### Improved

```python
def send_email(
    address: str,
    subject: str,
) -> bool:
    """Send an email notification.

    :param address: The recipient's email address.
    :param subject: The email subject line.
    :returns: ``True`` if the email was sent successfully; otherwise, ``False``.
    """
```

The annotation gives the type.

The docstring explains the meaning and result.
]
]

---

## Antipattern: Type and Docstring Disagreement

.columns[
.column[
### Example

```python
def get_names() -> list[str]:
    """Retrieve user names.

    :returns: A comma-separated string of user names.
    """
```

### Problem

- The annotation says `list[str]`
- The docstring says string

This creates confusion and can lead to bugs.
]
.column[
### Improved

```python
def get_names() -> list[str]:
    """Retrieve user names.

    :returns: User names ordered alphabetically.
    """
```

When code changes, update both:

- Type annotations
- Docstrings
]
]

---

## Best Practices

- Write docstrings for public modules, functions, classes, and methods
- Add type annotations to function parameters and return values
- Avoid repeating obvious type information in docstrings
- Use docstrings to explain meaning, constraints, exceptions, and examples
- Keep the first line concise
- Document side effects and important behavior
- Keep formatting consistent
- Update annotations and docstrings when code changes

---

## Docstring Checklist

Before committing code, confirm that:

- Public objects have docstrings
- Function signatures have useful type annotations
- Parameters are explained clearly
- Return values are described
- Exceptions are documented
- Examples are included when helpful
- Formatting follows the project standard
- Docstrings and annotations match the actual behavior

---

## Key Takeaways

.columns[
.column[
### Docstrings

- Document Python code
- Are available at runtime
- Can be accessed with `.__doc__`, `help()`, and `pydoc`
- Can power generated documentation
- Should be clear, consistent, and specific
- Should explain parameters, returns, exceptions, and examples
- Help reduce bugs and improve maintainability
]
.column[
### Type annotations

- Make function signatures clearer
- Improve IDE support and autocomplete
- Help static type checkers catch bugs earlier
- Reduce repetitive type descriptions in docstrings
- Improve generated documentation
- Make mismatched or vague documentation easier to spot
]
]
.columns[
.column[
### Use docstrings for meaning

Docstrings explain why the code exists and how to use it correctly.
]
.column[
### Use type annotations for structure

Type annotations tell readers and tools what kind of data your code expects.
]
]

---

## Thank You

Clean code is good.

Clean documented code is better.
