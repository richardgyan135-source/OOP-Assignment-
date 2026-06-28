# OOP-Assignment-
Dunder methods
"""
Python Dunder (Magic) Methods Reference Guide
=============================================
A comprehensive single-file compilation of Python's double underscore methods,
categorized by functionality, complete with brief structural templates.
"""

# -----------------------------------------------------------------------------
# 1. Initialization and Construction
# -----------------------------------------------------------------------------
# These methods handle the object lifecycle: creation, initialization, and destruction.

class LifecycleExample:
    def __new__(cls, *args, **kwargs):
        """
        Called to create a new instance of a class. It's a static method that 
        takes the class as the first argument and must return a new instance.
        """
        return super().__new__(cls)

    def __init__(self, value):
        """
        Called after the instance has been created to initialize its attributes.
        This is the most commonly used dunder method.
        """
        self.value = value

    def __del__(self):
        """
        Destructor method. Called when the instance is about to be destroyed 
        (when its reference count reaches zero).
        """
        pass


# -----------------------------------------------------------------------------
# 2. Object Representation
# -----------------------------------------------------------------------------
# These methods control how your object is converted to a string or displayed.

class RepresentationExample:
    def __str__(self):
        """
        Defines the informal, user-friendly string representation. 
        Triggered by str(obj) or print(obj). Must return a string.
        """
        return f"User-friendly string representation"

    def __repr__(self):
        """
        Defines the official, unambiguous string representation. Target audience 
        is developers; ideally looks like valid Python code to recreate the object.
        Triggered by repr(obj) or inspecting an object in the REPL.
        """
        return f"RepresentationExample(value={self.value!r})"

    def __format__(self, format_spec):
        """
        Defines how the object behaves inside f-strings or format() when a 
        specific format string is provided (e.g., f"{obj:.2f}").
        """
        return "Formatted string representation"

    def __bytes__(self):
        """
        Defines a byte-string representation of the object. Triggered by bytes(obj).
        """
        return b"bytes representation"


# -----------------------------------------------------------------------------
# 3. Comparison Operators
# -----------------------------------------------------------------------------
# Rich comparison methods that allow you to use standard comparison operators (<, >, ==, etc.).

class ComparisonExample:
    def __eq__(self, other):
        """Defines behavior for the equality operator (==)."""
        return True

    def __ne__(self, other):
        """Defines behavior for the inequality operator (!=)."""
        return False

    def __lt__(self, other):
        """Defines behavior for the less-than operator (<)."""
        return True

    def __le__(self, other):
        """Defines behavior for the less-than-or-equal-to operator (<=)."""
        return True

    def __gt__(self, other):
        """Defines behavior for the greater-than operator (>)."""
        return True

    def __ge__(self, other):
        """Defines behavior for the greater-than-or-equal-to operator (>=)."""
        return True

    def __hash__(self):
        """
        Allows the object to be hashable (usable in sets or as dictionary keys). 
        Must be implemented alongside __eq__.
        """
        return hash(self.value)


# -----------------------------------------------------------------------------
# 4. Numeric & Arithmetic Operators
# -----------------------------------------------------------------------------
# Methods to emulate numeric behavior, covering basic math operations.

class ArithmeticExample:
    # Standard Binary Operators
    def __add__(self, other):      return self.value + other       # self + other
    def __sub__(self, other):      return self.value - other       # self - other
    def __mul__(self, other):      return self.value * other       # self * other
    def __matmul__(self, other):   return self.value @ other       # self @ other (Matrix Multiplication)
    def __truediv__(self, other):  return self.value / other       # self / other
    def __floordiv__(self, other): return self.value // other      # self // other
    def __mod__(self, other):      return self.value % other       # self % other
    def __divmod__(self, other):   return divmod(self.value, other)# divmod(self, other)
    def __pow__(self, other):      return self.value ** other      # self ** other

    # Reflected (Right-hand) Operators
    # These are called if the left operand doesn't support the operation and the operands are of different types.
    def __radd__(self, other):     return other + self.value       # other + self
    def __rsub__(self, other):     return other - self.value       # other - self
    def __rmul__(self, other):     return other * self.value       # other * self
    def __rmatmul__(self, other):  return other @ self.value       # other @ self
    def __rtruediv__(self, other): return other / self.value       # other / self
    def __rfloordiv__(self, other):return other // self.value      # other // self
    def __rmod__(self, other):     return other % self.value       # other % self
    def __rpow__(self, other):     return other ** self.value      # other ** self

    # In-place (Augmented) Assignment Operators
    # Triggered by +=, -=, etc. Modifies the object in place if mutable.
    def __iadd__(self, other):     return self                     # self += other
    def __isub__(self, other):     return self                     # self -= other
    def __imul__(self, other):     return self                     # self *= other
    def __imatmul__(self, other):  return self                     # self @= other
    def __itruediv__(self, other): return self                     # self /= other
    def __ifloordiv__(self, other):return self                     # self //= other
    def __imod__(self, other):     return self                     # self %= other
    def __ipow__(self, other):     return self                     # self **= other

    # Unary Operators
    def __neg__(self):             return -self.value              # -self
    def __pos__(self):             return +self.value              # +self
    def __abs__(self):             return abs(self.value)          # abs(self)
    def __invert__(self):          return ~self.value              # ~self (Bitwise inversion)


# -----------------------------------------------------------------------------
# 5. Bitwise Operators
# -----------------------------------------------------------------------------
# Customizing logical bitwise manipulations.

class BitwiseExample:
    def __lshift__(self, other):   return self.value << other      # self << other
    def __rshift__(self, other):   return self.value >> other      # self >> other
    def __and__(self, other):      return self.value & other       # self & other
    def __or__(self, other):       return self.value | other       # self | other
    def __xor__(self, other):      return self.value ^ other       # self ^ other

    # Reflected Bitwise
    def __rlshift__(self, other):  return other << self.value
    def __rrshift__(self, other):  return other >> self.value
    def __rand__(self, other):     return other & self.value
    def __ror__(self, other):      return other | self.value
    def __rxor__(self, other):     return other ^ self.value

    # In-place Bitwise
    def __ilshift__(self, other):  return self                     # self <<= other
    def __irshift__(self, other):  return self                     # self >>= other
    def __iand__(self, other):     return self                     # self &= other
    def __ior__(self, other):      return self                     # self |= other
    def __ixor__(self, other):     return self                     # self ^= other


# -----------------------------------------------------------------------------
# 6. Type Conversion & Coercion
# -----------------------------------------------------------------------------
# Methods called when explicitly converting an object's type.

class CoercionExample:
    def __bool__(self):     return True                # bool(self) - controls truthiness
    def __int__(self):      return int(self.value)     # int(self)
    def __float__(self):    return float(self.value)   # float(self)
    def __complex__(self):  return complex(self.value) # complex(self)
    def __index__(self):
        """
        Must return an integer. Called when the object is used as an integer index 
        (like slicing container[obj]) or when slice() or bin() is called on it.
        """
        return 0


# -----------------------------------------------------------------------------
# 7. Attribute Access Control
# -----------------------------------------------------------------------------
# Methods that manage how properties and attributes are read, written, or deleted.

class AttributeExample:
    def __getattr__(self, name):
        """
        Called ONLY when the requested attribute cannot be found via normal means. 
        Acts as a fallback catch-all handler.
        """
        return f"Fallback for missing attribute: {name}"

    def __getattribute__(self, name):
        """
        Called unconditionally whenever ANY attribute is accessed. 
        Danger: highly susceptible to infinite recursion loops if not coded carefully.
        """
        return super().__getattribute__(name)

    def __setattr__(self, name, value):
        """Called whenever an attribute assignment is attempted: obj.name = value."""
        super().__setattr__(name, value)

    def __delattr__(self, name):
        """Called whenever an attribute deletion is attempted: del obj.name."""
        super().__delattr__(name)

    def __dir__(self):
        """Called when dir(obj) is invoked. Must return a sequence of strings."""
        return []


# -----------------------------------------------------------------------------
# 8. Emulating Container & Sequence Types
# -----------------------------------------------------------------------------
# Methods allowing objects to act like lists, tuples, or dictionaries.

class ContainerExample:
    def __len__(self):
        """Returns the length of the container. Triggered by len(obj)."""
        return 0

    def __getitem__(self, key):
        """Defines item retrieval. Triggered by obj[key]. Handles slicing too."""
        return None

    def __setitem__(self, key, value):
        """Defines item assignment. Triggered by obj[key] = value."""
        pass

    def __delitem__(self, key):
        """Defines item deletion. Triggered by del obj[key]."""
        pass

    def __contains__(self, item):
        """Defines membership testing. Triggered by 'item in obj'."""
        return False

    def __reversed__(self):
        """Called when reversed(obj) is invoked. Should return a reversed iterator."""
        return iter([])


# -----------------------------------------------------------------------------
# 9. Iterators & Generators
# -----------------------------------------------------------------------------
# Customizing loops and iteration cycles.

class IteratorExample:
    def __iter__(self):
        """
        Called when an iterator is requested for a container (e.g., in a 'for' loop). 
        Should return an object with a __next__ method.
        """
        return self

    def __next__(self):
        """
        Returns the next item in the sequence. 
        Must raise StopIteration when out of elements.
        """
        raise StopIteration


# -----------------------------------------------------------------------------
# 10. Context Managers
# -----------------------------------------------------------------------------
# Setup and teardown actions tied to the execution of 'with' statements.

class ContextExample:
    def __enter__(self):
        """
        Sets up the runtime context. 
        Returns the object target assigned via 'with context as target:'.
        """
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        """
        Tears down the runtime context. Handles cleanups.
        If it returns True, any exception raised within the with-block is suppressed.
        """
        return False # Propagates exceptions if any occurred


# -----------------------------------------------------------------------------
# 11. Callable Objects
# -----------------------------------------------------------------------------
# Turning instances into functional constructs.

class CallableExample:
    def __call__(self, *args, **kwargs):
        """
        Allows an instance of a class to be called like a standard function.
        Triggered by obj(*args, **kwargs).
        """
        return "Object called like a function!"


# -----------------------------------------------------------------------------
# 12. Miscellaneous & Advanced Meta-Programming
# -----------------------------------------------------------------------------
# Specialized dunders for class patterns and descriptors.

class DescriptorExample:
    """Used to build custom properties/managed attributes."""
    def __get__(self, instance, owner): return value
    def __set__(self, instance, value): pass
    def __delete__(self, instance): pass
    def __set_name__(self, owner, name):
        """Called at class creation time to capture the name assigned to the descriptor attribute."""
        pass

class AdvancedClassDunders:
    def __init_subclass__(cls, **kwargs):
        """Called whenever this class is subclassed, allowing customized hook configurations."""
        super().__init_subclass__(**kwargs)

    def __instancecheck__(self, instance):
        """Customizes the logic for isinstance(instance, class). Used on metaclasses."""
        return True

    def __subclasscheck__(self, subclass):
        """Customizes the logic for issubclass(subclass, class). Used on metaclasses."""
        return True

    def __copy__(self):
        """Defines behavior for copy.copy(obj)."""
        return self

    def __deepcopy__(self, memo):
        """Defines behavior for copy.deepcopy(obj, memo)."""
        return self
