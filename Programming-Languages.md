# Programming languages

Here is a list of all of the programming languages that are either currently supported, or we are planning to add support for them:

1. Golang
2. GDScript
3. Python
4. CSharp
5. Rust

<hr />

# Golang

Current implementation of The CCL fully supports the Go programming language.

# GDScript

Current implementation of The CCL fully supports GDScript. (tested with Godot 4.0+; if you are using Godot 3.0, please help us by testing it!)

Since GDScript itself does not have different types for `float64` and `float32` (it only has `float`), these two types are mapped to `float`; so if you want to use `float` type, the safest way would be to convert it to string and use string type in your ccl definition.

From Godot docs:
> [The float built-in type is a 64-bit double-precision floating-point number, equivalent to double in C++.](https://docs.godotengine.org/en/stable/classes/class_float.html)

which means if you are planning to use float in other languages to match Godot's float, you should be using float64.

# Python

Support for Python is not added yet! We plan to add it soon, but if you think you can help us, please contribute to us!

# CSharp

Support for CSharp (C#) is not added yet! We plan to add it soon, but if you think you can help us, please contribute to us!

# Rust

Support for Rust is not added yet! We plan to add it soon, but if you think you can help us, please contribute to us!