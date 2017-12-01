
# **Creation of modules and packages**

# Table of contents
1. [Introduction](#introduction)
2. [Difference between module and packages](#Difference_between_module_and_packages)
    1. [Take away](#take_away)
2. [Further Thoughts](#Further_Thoughts)
3. [References](#References)

# Introduction <a name="introduction"></a>
How to distinguis between modules and packages in Python, largely base on https://www.youtube.com/watch?v=aJeb1j_dlOA&t=185s.

## Difference between module and packages <a name="Difference_between_module_and_packages"></a>

A module is a single file (or files) that are imported under one import and used. e.g.
`import my_module`
A package is a collection of modules in directories that give a package hierarchy.
`from my_package.timing.danger.internets import function_of_love`

 
 
### Take away <a name="take_away"></a>
Packages are a way of structuring Python’s module namespace by using “dotted module names”. For example, the module name A.B designates a submodule named B in a package named A
Packages are a way of structuring Python's module namespace by using "dotted module names". For example, the module name ‘A.B’ designates a submodule named ‘B’ in a package named ‘A’. Just like the use of modules saves the authors of different modules from having to worry about each other's global variable names, the use of dotted module names saves the authors of multi-module packages like NumPy or the Python Imaging Library from having to worry about each other's module names.

# Example of file
see https://github.com/rafaelvalero/module_packages/blob/master/file_example.py 


# Example of module 
see https://github.com/rafaelvalero/module_packages/blob/master/file_example_module.py
# Example of package
https://github.com/rafaelvalero/module_packages/blob/master/file_example_package.py 
## References
* https://stackoverflow.com/questions/7948494/whats-the-difference-between-a-python-module-and-a-python-package


#Further Thoughts  <a name="Further_Thoughts"></a>
1. The role of `__init__`, `__self__` ...

# References <a name="References"></a>
## Websites
* With examples and learning by doing: https://www.learnpython.org/en/Modules_and_Packages


## Videos tutorials
* Excellent tutorial comparing both, modules and packages: https://www.youtube.com/watch?v=aJeb1j_dlOA&t=185s 
* Creation of module: https://www.youtube.com/watch?v=xRQA1Fy1HFQ 
* Creation of package: https://www.youtube.com/watch?v=qmsTqQbcBNM 
