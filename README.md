# Special Methods In Python (Dunder Methods)

This repository contains a reference notebook (Specialized_Methods.ipynb) that covers 12 core categories of Python Specialized Methods (also known as Dunder or Magic Methods). These methods allow custom objects to integrate seamlessly with Python's built-in syntax, operators, and lifecycle events.

### Core Concepts Covered

`1. Object Lifecycle: Implementation of constructors (__init__) for object initialization and destructors (__del__) for memory cleanup and resource management.
`  
`2. String Representations: The distinction between informal user-facing strings (__str__) and formal developer-focused representations (__repr__).
`  
`3. Operator Overloading: Customizing standard mathematical behaviors for addition (__add__), subtraction (__sub__), and multiplication (__mul__) on user-defined classes.
`  
`4. Emulating Containers: Making custom objects behave like native Python collections using length tracking (__len__), item access (__getitem__), item assignment (__setitem__), and membership testing (__contains__).
`  
`5. Advanced Object Protocols: Methods for configuring equality comparisons (__eq__), truthiness evaluation (__bool__), functional calling (__call__), and full looping support via iteration protocols (__iter__ and __next__).
`      

`Each concept in the notebook is accompanied by minimal, runnable class components (such as Student, Vector, and Counter) to demonstrate standard Pythonic object-oriented design`