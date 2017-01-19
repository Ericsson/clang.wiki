# Welcome to the Clang Cross Translational Unit Analaysis Project Page!

## Motivation

The goal of this project is to improve clang static analyzer to be able to detect bugs that span multiple translation units (TU). 

Today Clang SA can perform (context-sensitive) inter-procedural analysis by ''inlining'' the called function into the callers context. This means that function parameters (including all constraints) are passed to the called function and the return value of the function is passed back to the caller. This works well for function calls within a translation unit, but when the symbolic execution reaches a function that is implemented in another TU, the analyzer engine handles it as ''unknown''.

## Approach

In this project we are working on a method which enables CTU analysis by inlining external function definitions using clang's existing ASTImporter(see http://clang.llvm.org/doxygen/classclang_1_1ASTImporter.html) functionality.


## Credits

This work is based on earlier work of Aleksei Sidorin <a.sidorin@samsung.com> et al.



