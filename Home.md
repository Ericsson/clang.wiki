Clang Cross Translational Unit (CTU) Static Analysis
====================================================

The goal of this project is to improve the Clang Static Analyzer to be able to detect bugs that span multiple translation units (TUs). CTU analysis has been presented at [**EuroLLVM '17**](http://llvm.org/devmtg/2017-03//2017/02/20/accepted-sessions.html#7) (see the submitted [Extended abstract](Euro-LLVM-17-Extended-Abstract) for a more in-depth overview.)

## Usage

To use CTU static analysis, you **need to build** a version of Clang which supports this feature. (See in _Compilation_.) Invoking the analyzer requires some special arguments (for an in-depth explanation, see _Approach_), we suggest **using [CodeChecker](http://github.com/Ericsson/codechecker)** to invoke the analyzer. (See [Cross Translation Unit analysis with CodeChecker](https://github.com/Ericsson/codechecker/blob/master/docs/user_guide.md#cross-translation-unit-ctu-analysis-mode).) [`scan-build-py`](https://github.com/rizsotto/scan-build/pull/87) is currently in the process of supporting CTU.

To analyze your project in strict mode (error on import failures) pass this parameter to clang:
```
-Werror=odr
```

## Compilation

You can build a version of Clang by checking out our repository. The commits below tell you which [LLVM](https://github.com/llvm-mirror/llvm/) and [clang-tools-extra](https://github.com/llvm-mirror/clang-tools-extra) Git commit to use. To build clang, use [the same procedure as usual](http://clang.llvm.org/get_started.html), but with the commits described below.

### Branches

The `ctu-os` branch collects commits and changes that are [currently undergoing review by the community](http://reviews.llvm.org/D30691).

`ctu-master` and `ctu-clang5` contain extra functionality that are continuously aimed to make CTU more viable, especially for C++ projects. `-master` follows the `master` version of Clang, while `-clang5` is branched from the (currently release-candidated) Clang 5.0 version. **We suggest using `ctu-clang5` to build your Clang binaries from.**

### Which LLVM commit to use?

Branch `ctu-clang5` -> LLVM commit `657c31173ea30090583e40c7a9204561d9c2d8c4`

Branch `ctu-master` -> LLVM commit `8a2fcfe5bef82d0c9249af74990ab54612f0dfc4`

Branch `ctu-os` -> LLVM commit `0112bbceb82f580a617d5a819b15f8fb419f0b77`

### *If* you want to use `clang-tools-extra` (e.g. `clang-tidy`):

Branch `ctu-clang5` -> CTE commit `58cffec4d74b21c1097de4298e637a31c637851a`

Branch `ctu-master` -> CTE commit `e790a95e604b660264b68d74af6d891e576fa42a`

Branch `ctu-os` -> CTE commit `02963446e0b01f4fec5fdc0829050ce9a2c811f0`

----

## Approach

Today, Clang SA can perform (context-sensitive) inter-procedural analysis by "inlining" the called function into the callers context. This means that function parameters (including all constraints) are passed to the called function and the return value of the function is passed back to the caller. This works well for function calls within a translation unit, but when the symbolic execution reaches a function that is implemented in another TU, the analyzer engine handles it as "unknown".

In this project we are working on a method which enables CTU analysis by inlining external function definitions using Clang's existing [`ASTImporter`](http://clang.llvm.org/doxygen/classclang_1_1ASTImporter.html) functionality.

The [EuroLLVM '17 Extended abstract](Euro-LLVM-17-Extended-Abstract) contains a more in-depth description in white paper style.

### Two-pass analysis

To perform the analysis we need to run Clang on the whole source code two times.

#### 1st pass

We generate a binary AST dump (using Clang's [`-cc1 -emit-pch`](http://clang.llvm.org/docs/PCHInternals.html) feature) of each TU into a temporary directory called _preanalyze-dir_. We collect the _Unified Symbol Resolution_ (USR) of all externally linkable functions into a text file (`externalFnMap.txt`).

#### 2nd pass

We run the Clang Static Analysis for all translation units, and if during inlining an externally defined function is reached, we look up the definition of that function in the corresponding AST file (based on the info in `externalFnMap.txt`) and import the function definition into the caller's context using the `ASTImpoter` library.

## Results

We have run comparative analysis on several open source projects, such as openssl, FFMpeg, Git, Xerces, tmux, etc. We found several additional bugs compared to the normal (non cross-translation-unit capable) analysis.

See the results on [`cc.elte.hu/`](http://cc.elte.hu), with memory usage and result comparison.

## Credits

This work is based on earlier work of Aleksei Sidorin, Artem Dergachev, et al.
See http://lists.llvm.org/pipermail/cfe-dev/2015-October/045730.html.
