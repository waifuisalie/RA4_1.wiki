# Understanding Python `@dataclass` Decorator

**For:** RA4_Compiladores Team
**Topic:** Why we use `@dataclass` in TAC instruction classes
**Date:** 2025-11-21

---

## What is `@dataclass`?

`@dataclass` is a Python **decorator** (introduced in Python 3.7) that **automatically generates common methods** for classes that primarily store data.

Think of it as a tool that writes boilerplate code for you!

---

## Without `@dataclass` (The Hard Way)

Let's see what we would have to write **manually** for a single TAC instruction:

```python
class TACAssignment:
    """Simple assignment: dest = source"""

    def __init__(self, dest: str, source: str, line: int, data_type: Optional[str] = None):
        """Constructor - we have to write this manually!"""
        self.dest = dest
        self.source = source
        self.line = line
        self.data_type = data_type

    def __repr__(self):
        """String representation - we have to write this manually!"""
        return f"TACAssignment(dest={self.dest!r}, source={self.source!r}, line={self.line}, data_type={self.data_type!r})"

    def __eq__(self, other):
        """Equality comparison - we have to write this manually!"""
        if not isinstance(other, TACAssignment):
            return False
        return (self.dest == other.dest and
                self.source == other.source and
                self.line == other.line and
                self.data_type == other.data_type)

    def __hash__(self):
        """Hash for using in sets/dicts - we have to write this manually!"""
        return hash((self.dest, self.source, self.line, self.data_type))

    # ... and we still need our custom methods!
    def to_string(self) -> str:
        return f"{self.dest} = {self.source}"
```

**That's 30+ lines just for basic functionality!** 😰

And we have **12 instruction classes** to write! That's 360+ lines of repetitive code!

---

## With `@dataclass` (The Easy Way)

Now with `@dataclass`, the **exact same functionality** becomes:

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class TACAssignment:
    """Simple assignment: dest = source"""
    dest: str
    source: str
    line: int
    data_type: Optional[str] = None

    def to_string(self) -> str:
        return f"{self.dest} = {self.source}"
```

**Only 10 lines!** 🎉

The `@dataclass` decorator automatically creates:
- ✅ `__init__()` constructor
- ✅ `__repr__()` string representation
- ✅ `__eq__()` equality comparison
- ✅ *(optional)* `__hash__()` for hashability

---

## How `@dataclass` Works

### 1. **Type Annotations Define Attributes**

```python
@dataclass
class TACBinaryOp:
    result: str      # ← This becomes self.result
    operand1: str    # ← This becomes self.operand1
    operator: str    # ← This becomes self.operator
    operand2: str    # ← This becomes self.operand2
    line: int        # ← This becomes self.line
```

When you write `result: str`, Python knows:
- This is an attribute of the class
- It should be a parameter in `__init__()`
- It has type `str` (for type checking)

### 2. **Default Values**

```python
@dataclass
class TACAssignment:
    dest: str
    source: str
    line: int
    data_type: Optional[str] = None  # ← Optional parameter with default
```

This means:
```python
# You can create with or without data_type
instr1 = TACAssignment("t0", "5", line=1)                    # OK
instr2 = TACAssignment("t0", "5", line=1, data_type="int")   # Also OK
```

### 3. **Automatic `__init__()` Generation**

The decorator creates this constructor automatically:

```python
def __init__(self, dest: str, source: str, line: int, data_type: Optional[str] = None):
    self.dest = dest
    self.source = source
    self.line = line
    self.data_type = data_type
```

You don't have to write it! ✨

### 4. **Automatic `__repr__()` for Debugging**

```python
instr = TACAssignment("t0", "5", line=1, data_type="int")
print(instr)
# Output: TACAssignment(dest='t0', source='5', line=1, data_type='int')
```

Very helpful for debugging!

### 5. **Automatic `__eq__()` for Comparison**

```python
instr1 = TACAssignment("t0", "5", line=1)
instr2 = TACAssignment("t0", "5", line=1)
instr3 = TACAssignment("t1", "10", line=2)

print(instr1 == instr2)  # True - same values
print(instr1 == instr3)  # False - different values
```

---

## Why We Use It in Our TAC Classes

### **Reason 1: Less Code = Fewer Bugs**

We have **12 TAC instruction classes**:
- TACAssignment
- TACCopy
- TACBinaryOp
- TACUnaryOp
- TACLabel
- TACGoto
- TACIfGoto
- TACIfFalseGoto
- TACMemoryRead
- TACMemoryWrite
- TACCall
- TACReturn

**Without `@dataclass`:** ~360 lines of boilerplate
**With `@dataclass`:** ~120 lines total

**We saved 240 lines of repetitive code!**

### **Reason 2: Clearer Intent**

Compare:

**Without dataclass:**
```python
class TACBinaryOp:
    def __init__(self, result, operand1, operator, operand2, line, data_type=None):
        self.result = result          # What type is result?
        self.operand1 = operand1      # What type is operand1?
        # ... harder to understand
```

**With dataclass:**
```python
@dataclass
class TACBinaryOp:
    result: str      # ← Clear! It's a string
    operand1: str    # ← Clear! It's a string
    operator: str    # ← Clear! It's a string
    operand2: str    # ← Clear! It's a string
    line: int        # ← Clear! It's an integer
```

The class definition reads like a **data structure specification**!

### **Reason 3: Type Safety**

Type hints work with your IDE:

```python
instr = TACBinaryOp("t0", "X", "+", "5", line=1)

# IDE knows instr.result is a string
# IDE can autocomplete and warn about type errors
result_upper = instr.result.upper()  # ✅ IDE knows this is valid
```

### **Reason 4: Easy Testing**

```python
def test_binary_op():
    instr = TACBinaryOp("t0", "a", "+", "b", line=1)

    # Can easily compare objects
    expected = TACBinaryOp("t0", "a", "+", "b", line=1)
    assert instr == expected  # ✅ Works because of auto-generated __eq__
```

---

## Our Implementation Example

Here's our actual `TACBinaryOp` class:

```python
@dataclass
class TACBinaryOp(TACInstruction):
    """
    Binary operation: result = operand1 operator operand2

    Example: t2 = t0 + t1
    """
    result: str          # Variable to store result (e.g., "t2")
    operand1: str        # First operand (e.g., "t0" or "5")
    operator: str        # Operator (e.g., "+", "-", "*")
    operand2: str        # Second operand (e.g., "t1" or "3")
    line: int            # Original source line number
    data_type: Optional[str] = None  # Type: "int", "real", "boolean"

    # Custom methods (we still write these!)
    def to_string(self) -> str:
        return f"{self.result} = {self.operand1} {self.operator} {self.operand2}"

    def to_dict(self) -> Dict[str, Any]:
        return {
            "type": "binary_op",
            "result": self.result,
            "operand1": self.operand1,
            "operator": self.operator,
            "operand2": self.operand2,
            "line": self.line,
            "data_type": self.data_type
        }

    @property
    def defines_variable(self) -> Optional[str]:
        return self.result

    @property
    def uses_variables(self) -> List[str]:
        uses = []
        if not self.is_constant(self.operand1):
            uses.append(self.operand1)
        if not self.is_constant(self.operand2):
            uses.append(self.operand2)
        return uses
```

**What `@dataclass` gives us:**
- ✅ Constructor with 6 parameters
- ✅ String representation for debugging
- ✅ Equality comparison

**What we still write:**
- ✅ Our custom business logic (`to_string`, `to_dict`, etc.)
- ✅ Our optimization helper methods
- ✅ Documentation

---

## Common Questions

### Q: Is `@dataclass` cheating for an academic project?

**A: No!** It's a **standard Python feature** used in production code everywhere:
- Google uses it
- NASA uses it
- Major open-source projects use it
- It's in the official Python standard library

You're still learning compiler concepts (TAC, optimization, code generation). The `@dataclass` decorator just removes **mechanical boilerplate** so you can focus on the **actual compiler logic**.

### Q: Do we still need to understand `__init__`?

**A: Yes!** You should know what `@dataclass` is generating. It's equivalent to writing:

```python
def __init__(self, result: str, operand1: str, operator: str,
             operand2: str, line: int, data_type: Optional[str] = None):
    self.result = result
    self.operand1 = operand1
    self.operator = operator
    self.operand2 = operand2
    self.line = line
    self.data_type = data_type
```

### Q: Can we customize it?

**A: Yes!** You can:
- Add custom methods (we do this for `to_string()`, `to_dict()`, etc.)
- Override generated methods if needed
- Add properties (we use `@property` for `defines_variable`)
- Control generation with parameters:
  ```python
  @dataclass(frozen=True)  # Makes class immutable
  @dataclass(order=True)   # Adds comparison methods (<, >, etc.)
  ```

### Q: What if we need a custom `__init__`?

You can use `__post_init__`:

```python
@dataclass
class TACLabel:
    name: str
    line: int

    def __post_init__(self):
        # Runs after auto-generated __init__
        if not self.name.startswith("L"):
            raise ValueError("Label must start with 'L'")
```

---

## Comparison Table

| Feature | Without @dataclass | With @dataclass |
|---------|-------------------|-----------------|
| **Lines of code** (12 classes) | ~360 lines | ~120 lines |
| **Type hints** | Optional, not enforced | Built-in, clear |
| **IDE support** | Limited | Excellent autocomplete |
| **Debugging** | Manual `__repr__` | Automatic nice output |
| **Comparison** | Manual `__eq__` | Automatic |
| **Readability** | Mixed code/logic | Data structure focus |
| **Maintenance** | More to update | Less to update |

---

## Real-World Example

Let's create and use a TAC instruction:

```python
from dataclasses import dataclass

@dataclass
class TACAssignment:
    dest: str
    source: str
    line: int
    data_type: Optional[str] = None

    def to_string(self) -> str:
        return f"{self.dest} = {self.source}"

# Creating instances
instr1 = TACAssignment("t0", "5", line=1, data_type="int")
instr2 = TACAssignment("t1", "X", line=2, data_type="int")

# Using auto-generated methods
print(instr1)
# Output: TACAssignment(dest='t0', source='5', line=1, data_type='int')

print(instr1.to_string())
# Output: t0 = 5

# Comparison works automatically
instr3 = TACAssignment("t0", "5", line=1, data_type="int")
print(instr1 == instr3)  # True - same values
```

---

## Key Takeaways

1. ✅ **`@dataclass` reduces boilerplate** - No more repetitive `__init__` code
2. ✅ **Makes code more readable** - Class definition = data structure
3. ✅ **Type safety** - IDE can catch errors before runtime
4. ✅ **Standard Python** - Not a hack, it's best practice
5. ✅ **We still write custom logic** - Only mechanical parts are auto-generated
6. ✅ **Saves time and reduces bugs** - Less code to maintain

---

## Learn More

- **Official Python docs:** https://docs.python.org/3/library/dataclasses.html
- **PEP 557 (the proposal):** https://peps.python.org/pep-0557/
- **Real Python tutorial:** https://realpython.com/python-data-classes/

---

## Summary

`@dataclass` is like having a helpful assistant who writes all the boring constructor and comparison code for you, so you can focus on writing the **actual compiler logic** that matters for this project!

**Bottom line:** It's a productivity tool that makes your code cleaner, safer, and easier to maintain - exactly what professional developers use in real projects.

---
