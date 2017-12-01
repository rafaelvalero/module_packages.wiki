
# **Creation of modules and packages**

# Table of contents
1. [Introduction](#introduction)
2. [Difference between module and packages](#Difference between module and packages)
    1. [Take away](###Take away)
3. [References](# References)

# Introduction <a name="introduction"></a>
How to distinguis between modules and packages in Python, largely base on https://www.youtube.com/watch?v=aJeb1j_dlOA&t=185s.

## Difference between module and packages <a name="Difference between module and packages"></a>

A module is a single file (or files) that are imported under one import and used. e.g.
`import my_module`
A package is a collection of modules in directories that give a package hierarchy.
`from my_package.timing.danger.internets import function_of_love`

 
 
### Take away
Packages are a way of structuring Python’s module namespace by using “dotted module names”. For example, the module name A.B designates a submodule named B in a package named A
Packages are a way of structuring Python's module namespace by using "dotted module names". For example, the module name ‘A.B’ designates a submodule named ‘B’ in a package named ‘A’. Just like the use of modules saves the authors of different modules from having to worry about each other's global variable names, the use of dotted module names saves the authors of multi-module packages like NumPy or the Python Imaging Library from having to worry about each other's module names.

# Example of file
see https://github.com/rafaelvalero/module_packages/blob/master/file_example.py 


# Example in module 
see https://github.com/rafaelvalero/module_packages/blob/master/file_example_module.py
# Example in package
https://github.com/rafaelvalero/module_packages/blob/master/file_example_package.py 
## References
* https://stackoverflow.com/questions/7948494/whats-the-difference-between-a-python-module-and-a-python-package
# References
## Websites
* With examples and learning by doing: https://www.learnpython.org/en/Modules_and_Packages


## Videos tutorials
* Excellent tutorial comparing both, modules and packages: https://www.youtube.com/watch?v=aJeb1j_dlOA&t=185s 
* Creation of module: https://www.youtube.com/watch?v=xRQA1Fy1HFQ 
* Creation of package: https://www.youtube.com/watch?v=qmsTqQbcBNM 
