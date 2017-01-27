### Baseline:
VIM without xtu - clang 4.0
http://cc.elte.hu:8080/#run=75

### VIM XTU with XTU - clang 4.0
http://cc.elte.hu:8080/#run=76

###Summary

Bug numbers do not match those on the linked viewer. The reason behind this is that we used bug deduplication not yet committed into the CodeChecker codebase.

|Analyzed project| All Non-CTU Findings (baseline)|All CTU Findings|New CTU findings | Disappeared findings | Successfully analyzed | Failed to analyze | Analysis Time (baseline)[s]|Analysis Time XTU (1st Phase + 2nd Phase)[s]|Median of bug path length (BPL) in baseline|Median of BPL CTU|Median of BPL of new findings|Median of BPL of disappeared findings|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|vim| 51| 74 | 40 | 17 | 50 files | 12 files |89.13|162.55|9|11|17|15|


|Checker ID                         | Number of new findings |
|-----------------------------------|------------------------|
_NOT FOUND_                          | 2       
core.CallAndMessage                | 2       
core.NonNullParamChecker           | 8       
core.NullDereference               | 15      
core.UndefinedBinaryOperatorResult | 4       
core.uninitialized.Assign          | 1       
core.uninitialized.Branch          | 1       
unix.Malloc                        | 7       


### Most important true positives found with XTU
1. core.NullDereference http://md-mtas2.tsp.eth.ericsson.se:4999/#baseline=7&newcheck=8&report=1049

### False positives
1. http://md-mtas2.tsp.eth.ericsson.se:4999/#baseline=7&newcheck=8&report=1046 (actually the conclusion is correct, but does not consider that there is such a programming convention in c)

