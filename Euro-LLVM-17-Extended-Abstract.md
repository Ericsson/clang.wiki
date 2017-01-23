# Motivation
The goal of this project is to improve clang static analyzer to be able to detect bugs that span multiple translation units (TU). 

Today Clang SA can perform (context-sensitive) inter-procedural analysis by ''inlining'' the called function into the callers context. This means that function parameters (including all constraints) are passed to the called function and the return value of the function is passed back to the caller. This works well for function calls within a translation unit, but when the symbolic execution reaches a function that is implemented in another TU, the analyzer engine handles it as ''unknown''.

# Description of the CTU prototype
The project is analyzed in two stages.

**1st pass:**
First, the AST binary (using the clang -cc1 -emit-pch http://clang.llvm.org/docs/PCHInternals.html) of each TU is generated into a temporary directory called _preanalyze-dir_. Then the mangled name and location of all externally linkable function is collected into a text file (externalFnMap.txt). This file will be used as a map to look up definition of ''extrnal'' functions. 

**2nd pass:**
Clang Static Analyzer is executed for all translation units., and when during inlining an externally defined function is reached, we lookup the definition of that function in the corresponding AST file (based on the info in externalFnMap.txt) and import the function definition into the caller's context using the ASTImpoter library.


# Results on Open Source projects
|Analyzed project| New findings | Disappeared findings | Successfully analyzed | Failed to analyze | Analysis Time (NonXTU)|Analysis Time XTU|Average bug path length in baseline|Average bug path length XTU|
|---|---|---|---|---|---|---|---|---|---|
|FFMpeg| 151 (core.*(120), unix.malloc(31)| 55| 1409 files | 198 files |?|?|?|

# Remainign problems to work on
* AST Importer problems
* What to do with too long paths?
* Do we loose true positives and coverage?
* Performance issues

# References
* Link to CodeChecker analysis results on open source projects.



# TODO: possible points to include

* CTU is great to test the ASTImporter. We found bugs where the AST is imported successfully but the resulting AST is not correct (assertion fails triggered by the analyzer, due to faulty import).
* Uniqueing needs to be done between different TUs.
* The size of the dumped ASTs. The possibility to improve the situation.
* Possible problems with the coverage. The plan to measure it. Different strategy to build the exploded graph?

