Welcome to the XTU CLang StaticAnalyzer wiki!

# Statistics:

## xerces-c-3.1.4 timing:
(on Intel Xeon X5650 @2.6GHz 16 cores, 32G RAM)

### build step
    time ../clang/tools/xtu-build-new/xtu-build.py -b buildlog.json -j16 --clang-path ../build_reldeb/bin/
    real    0m18.307s
    user    3m0.376s
    sys     0m17.560s

### buildgraph step
    time ../clang/tools/xtu-build-new/xtu-build-graph.py -b buildlog.json -o buildgraph.json
    real    0m2.803s
    user    0m2.640s
    sys     0m0.124s

### analyze step XTU
    time ../clang/tools/xtu-build-new/xtu-analyze.py -b buildlog.json -g buildgraph.json -j16 --clang-path ../build_reldeb/bin/ --analyze-cc-path ../clang/tools/scan-build-py/bin/
    --- Total running time: 165.25s
    ----- self time for 0.12s (0%)
    ----- using 1 processes for 48.22s (29%)
    ----- using 2 processes for 30.99s (19%)
    ----- using 3 processes for 20.86s (13%)
    ----- using 4 processes for 11.57s (7%)
    ----- using 5 processes for 6.48s (4%)
    ----- using 6 processes for 7.09s (4%)
    ----- using 7 processes for 5.71s (3%)
    ----- using 8 processes for 5.30s (3%)
    ----- using 9 processes for 1.98s (1%)
    ----- using 10 processes for 1.15s (1%)
    ----- using 11 processes for 2.41s (1%)
    ----- using 12 processes for 2.59s (2%)
    ----- using 13 processes for 1.61s (1%)
    ----- using 14 processes for 0.87s (1%)
    ----- using 15 processes for 1.99s (1%)
    ----- using 16 processes for 16.31s (10%)
    real    2m45.298s
    user    12m9.964s
    sys     0m42.800s
    24 warnings found

### analyze step novisit-XTU
    time ../clang/tools/xtu-build-new/xtu-analyze.py -b buildlog.json -j16 --clang-path ../build_reldeb/bin/ --analyze-cc-path ../clang/tools/scan-build-py/bin/ --reanalyze-xtu-visited
    --- Total running time: 139.90s
    ----- self time for 0.11s (0%)
    ----- using 1 processes for 11.45s (8%)
    ----- using 2 processes for 3.93s (3%)
    ----- using 3 processes for 5.48s (4%)
    ----- using 4 processes for 5.14s (4%)
    ----- using 5 processes for 0.46s (0%)
    ----- using 6 processes for 0.60s (0%)
    ----- using 7 processes for 0.64s (0%)
    ----- using 8 processes for 0.58s (0%)
    ----- using 9 processes for 0.52s (0%)
    ----- using 10 processes for 0.15s (0%)
    ----- using 11 processes for 0.17s (0%)
    ----- using 12 processes for 0.32s (0%)
    ----- using 13 processes for 0.11s (0%)
    ----- using 14 processes for 0.35s (0%)
    ----- using 15 processes for 0.21s (0%)
    ----- using 16 processes for 109.68s (78%)
    real    2m19.946s
    user    29m19.904s
    sys     0m58.952s
    44 warnings found

### analyze step no-XTU
    time ../clang/tools/xtu-build-new/xtu-analyze.py -b buildlog.json -j16 --clang-path ../build_reldeb/bin/ --analyze-cc-path ../clang/tools/scan-build-py/bin/ --no-xtu
    --- Total running time: 139.88s
    ----- self time for 0.11s (0%)
    ----- using 1 processes for 0.58s (0%)
    ----- using 2 processes for 14.19s (10%)
    ----- using 3 processes for 4.40s (3%)
    ----- using 4 processes for 4.10s (3%)
    ----- using 5 processes for 2.02s (1%)
    ----- using 6 processes for 1.45s (1%)
    ----- using 7 processes for 0.05s (0%)
    ----- using 8 processes for 0.35s (0%)
    ----- using 9 processes for 0.65s (0%)
    ----- using 10 processes for 0.40s (0%)
    ----- using 11 processes for 0.07s (0%)
    ----- using 12 processes for 0.13s (0%)
    ----- using 13 processes for 0.58s (0%)
    ----- using 14 processes for 0.10s (0%)
    ----- using 15 processes for 0.19s (0%)
    ----- using 16 processes for 110.49s (79%)
    real    2m19.927s
    user    29m39.644s
    sys     1m2.432s
    44 warnings found

## Xerces:
### Non-XTU
* 76765 AnalysisConsumer - The # of basic blocks in the analyzed functions.
* 3711 AnalysisConsumer - The # of functions and blocks analyzed (as top level with inlining turned on).
* 135971 AnalysisConsumer - The # of functions at top level.
* 79.6028412921 AnalysisConsumer - The % of reachable basic blocks.
* 237 AnalysisConsumer - The maximum number of basic blocks in a function.
* 118288 CoreEngine       - The # of paths explored by the analyzer.
* 42146586 CoreEngine       - The # of steps executed.
* 356.304832274 CoreEngine       - The avg # of steps executed in a path.
* 157039 ExprEngine       - The # of aborted paths due to reaching the maximum block count in a top level function
* 0 ExprEngine       - The # of aborted paths due to reaching the maximum block count in an inlined function
* 9688235 ExprEngine       - The # of times RemoveDeadBindings is called
* 1048331 ExprEngine       - The # of times we inlined a call
* 2098 ExprEngine       - The # of times we re-evaluated a call without inlining

### XTU
* 75445 AnalysisConsumer - The # of basic blocks in the analyzed functions.
* 3734 AnalysisConsumer - The # of functions and blocks analyzed (as top level with inlining turned on).
* 136410 AnalysisConsumer - The # of functions at top level.
* 79.7650765457 AnalysisConsumer - The % of reachable basic blocks.
* 237 AnalysisConsumer - The maximum number of basic blocks in a function.
* 117149 CoreEngine       - The # of paths explored by the analyzer.
* 41020942 CoreEngine       - The # of steps executed.
* 350.270681057 CoreEngine       - The avg # of steps executed in a path.
* 148589 ExprEngine       - The # of aborted paths due to reaching the maximum block count in a top level function
* 9363259 ExprEngine       - The # of times RemoveDeadBindings is called
* 1007742 ExprEngine       - The # of times we inlined a call
* 2095 ExprEngine       - The # of times we re-evaluated a call without inlining

### XTU novisit
* 76727 AnalysisConsumer - The # of basic blocks in the analyzed functions.
* 3733 AnalysisConsumer - The # of functions and blocks analyzed (as top level with inlining turned on).
* 133667 AnalysisConsumer - The # of functions at top level.
* 79.6113180531 AnalysisConsumer - The % of reachable basic blocks.
* 237 AnalysisConsumer - The maximum number of basic blocks in a function.
* 117910 CoreEngine       - The # of paths explored by the analyzer.
* 41776303 CoreEngine       - The # of steps executed.
* 354.342762388 CoreEngine       - The avg # of steps executed in a path.
* 152966 ExprEngine       - The # of aborted paths due to reaching the maximum block count in a top level function
* 9576415 ExprEngine       - The # of times RemoveDeadBindings is called
* 1036426 ExprEngine       - The # of times we inlined a call
* 2100 ExprEngine       - The # of times we re-evaluated a call without inlining

## VI:
### Non-XTU
* 7809 AnalysisConsumer - The # of basic blocks in the analyzed functions.
* 195 AnalysisConsumer - The # of functions and blocks analyzed (as top level with inlining turned on).
* 458 AnalysisConsumer - The # of functions at top level.
* 73.9488636364 AnalysisConsumer - The % of reachable basic blocks.
* 355 AnalysisConsumer - The maximum number of basic blocks in a function.
* 12941 CoreEngine       - The # of paths explored by the analyzer.
* 6260709 CoreEngine       - The # of steps executed.
* 46447 ExprEngine       - The # of aborted paths due to reaching the maximum block count in a top level function
* 1276540 ExprEngine       - The # of times RemoveDeadBindings is called
* 20181 ExprEngine       - The # of times we inlined a call
* 112 ExprEngine       - The # of times we re-evaluated a call without inlining

### XTU 
* 1888 AnalysisConsumer - The # of basic blocks in the analyzed functions.
* 36 AnalysisConsumer - The # of functions and blocks analyzed (as top level with inlining turned on).
* 95 AnalysisConsumer - The # of functions at top level.
* 74.213836478 AnalysisConsumer - The % of reachable basic blocks.
* 212 AnalysisConsumer - The maximum number of basic blocks in a function.
* 1718 CoreEngine       - The # of paths explored by the analyzer.
* 1877562 CoreEngine       - The # of steps executed.
* 11108 ExprEngine       - The # of aborted paths due to reaching the maximum block count in a top level function
* 338701 ExprEngine       - The # of times RemoveDeadBindings is called
* 8116 ExprEngine       - The # of times we inlined a call
* 30 ExprEngine       - The # of times we re-evaluated a call without inlining

### XTU novisit
* 1970 AnalysisConsumer - The # of basic blocks in the analyzed functions.
* 39 AnalysisConsumer - The # of functions and blocks analyzed (as top level with inlining turned on).
* 95 AnalysisConsumer - The # of functions at top level.
* 74.7628083491 AnalysisConsumer - The % of reachable basic blocks.
* 212 AnalysisConsumer - The maximum number of basic blocks in a function.
* 1776 CoreEngine       - The # of paths explored by the analyzer.
* 1941745 CoreEngine       - The # of steps executed.
* 12256 ExprEngine       - The # of aborted paths due to reaching the maximum block count in a top level function
* 346954 ExprEngine       - The # of times RemoveDeadBindings is called
* 8094 ExprEngine       - The # of times we inlined a call
* 31 ExprEngine       - The # of times we re-evaluated a call without inlining