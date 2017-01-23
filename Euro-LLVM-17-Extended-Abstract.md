## Motivation

The goal of this project is to improve clang static analyzer to be able to detect bugs that span across multiple translation units (TU). 

Today Clang SA can perform (context-sensitive) inter-procedural analysis by ''inlining'' the called function into the callers context. This means that function parameters (including all constraints) are passed to the called function and the return value of the function is passed back to the caller. This works well for function calls within a translation unit, but when the symbolic execution reaches a function that is implemented in another TU, the analyzer engine evaluates it conservatively.

# Description of the CTU prototype
In this project we are working on a method which enables CTU analysis by inlining external function definitions using clang's existing ASTImporter (see http://clang.llvm.org/doxygen/classclang_1_1ASTImporter.html) functionality.

## 2-pass analysis
To perform the analysis we need to run clang on the whole source code two times.

**1st pass:**
The first analysis phase generates 3 important outputs: AST dump of all Tranlsation units, a map file for functions with external linkage, the global call flow graph.
The AST binary (using the clang -cc1 -emit-pch http://clang.llvm.org/docs/PCHInternals.html) of each TU is generated into a temporary directory called _preanalyze-dir_. The mangled name and location of all externally linkable functions are collected into a text file (externalFnMap.txt). The global call graph of the program is stored in a file called (cfg.txt).

**2nd pass:**
The Clang Static Analyzer is run for all translation units. When during the analysis a TU external function is reached, the definition of that function is looked up from externalFnMap.txt (based on the info in externalFnMap.txt) and import the function definition into the caller's context using the ASTImpoter library.

# Results on Open Source projects
|Analyzed project| New findings | Disappeared findings | Successfully analyzed | Failed to analyze | Analysis Time (NonXTU)|Analysis Time XTU|Average bug path length in baseline|Average bug path length XTU|
|---|---|---|---|---|---|---|---|---|---|
|FFMpeg| 151 (core.*(120), unix.malloc(31)| 55| 1409 files | 198 files |?|?|?|

# Remaining problems to work on

* AST Importer problems
* What to do with too long paths?
* Do we lose true positives and coverage?
* Performance issues

# References
* Cross-TU Analysis results on open source projects: http://cc.elte.hu/
* Artem Dergachev, Aleksei Sidorin Cross TU Analysis for Clang 3.4 http://lists.llvm.org/pipermail/cfe-dev/2015-October/045730.html


## Credits
This work is based on earlier work of Aleksei Sidorin , Artem Dergachev et al. See http://lists.llvm.org/pipermail/cfe-dev/2015-October/045730.html



# TODO: Possible points to include

* CTU is great to test the ASTImporter. We found bugs where the AST is imported successfully but the resulting AST is not correct (assertion fails triggered by the analyzer, due to faulty import).
* Uniquing needs to be done between different TUs.
* The size of the dumped ASTs. The possibility to improve the situation.
* Possible problems with the coverage. The plan to measure it. Different strategy to build the exploded graph?

