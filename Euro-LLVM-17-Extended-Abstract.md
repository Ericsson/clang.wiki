# Motivation
We could find bugs that traverse through multiple translation units.
# Description of the CTU prototype
Current prototype is based on the ASTImporter and on the Samsungs work.
Two pass analysis.
# Results on Open source projects
In table form we show analysis results on C/C++ projects where the proto successfully runs on at least 70% of the files.
# Issues to fix
AST Importer problems
What to do with too long paths?
Do we loose true positives and coverage?
Performance issues

