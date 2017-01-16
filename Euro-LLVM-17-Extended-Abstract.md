# Motivation
Clang Static Analyzer could find bugs that traverse through multiple translation units.
# Description of the CTU prototype
* Current prototype is based on the ASTImporter and on the Samsung's earlier prototype and works with clang 4.0.
* Two pass analysis.
# Results on Open source projects
In table form we show analysis results on C/C++ projects where the proto successfully runs on at least 70% of the files.
I propose the following table structure.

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

