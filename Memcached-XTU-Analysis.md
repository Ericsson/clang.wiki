### Baseline:
Memcached without xtu - clang 4.0
http://cc.elte.hu:8080/#run=179

### Memcached XTU with XTU - clang 4.0
http://cc.elte.hu:8080/#run=180

###Summary

|Analyzed project| All Non-CTU Findings (baseline)|All CTU Findings|New CTU findings | Disappeared findings | Successfully analyzed | Failed to analyze | Analysis Time (baseline)[s]|Analysis Time XTU (1st Phase + 2nd Phase)[s]|Median of bug path length (BPL) in baseline|Median of BPL CTU|Median of BPL of new findings|Median of BPL of disappeared findings|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|MemcacheD| 17| 28 | 12 | 3 | 35 files | 0 files |35.05|1.53 + 55.14|10|8.5|8|58|

```
------------------- NEW Bugs grouped by checker ------------------
---------------------------------
Checker ID                | Count
---------------------------------
core.CallAndMessage       | 1    
core.DivideZero           | 1    
core.NonNullParamChecker  | 2    
core.NullDereference      | 2    
core.uninitialized.Assign | 2    
unix.Malloc               | 4    
---------------------------------


------------------- Metrics ------------------
Total # of bugs:             12
MIN BugPath length:          1
MAX BugPath length:          29
Mean length:                 10.75

 %:      25% percentile: 2.0
 %:      50% percentile: 8.0
 %:      75% percentile: 18.5
 %:      90% percentile: 24.0
```

### Resolved false positives:
- memcached core.NonNullParamChecker
  http://cc.elte.hu:8080/#run=180&report=18033

### Remaining false positives:
- cache.c unix.MallocSizeof
  http://cc.elte.hu:8080/#run=62&report=6820
  http://cc.elte.hu:8080/#run=62&report=6824

### Lost true positives:
in the last but one version there were lost true positives, but this version performed much better in this respect

### Remaining true positives:
- slabs.c core.NullDereference
  http://cc.elte.hu:8080/#run=62&report=6822
  http://cc.elte.hu:8080/#run=62&report=6823
  http://cc.elte.hu:8080/#run=62&report=6825
- memcached.c deadcode.DeadStores
  http://cc.elte.hu:8080/#run=62&report=6826
  http://cc.elte.hu:8080/#run=62&report=6827
  http://cc.elte.hu:8080/#run=62&report=6830
  http://cc.elte.hu:8080/#run=62&report=6832
- testapp.c deadcode.DeadStores
  http://cc.elte.hu:8080/#run=62&report=6844
- memcached.c unix.API
  http://cc.elte.hu:8080/#run=62&report=6846


###New true positives
- MOST IMPORTANT XTU-SPECIFIC finding:
  memcached.c core.DivideZero
  http://cc.elte.hu:8080/#run=62&report=6833
  safe_strtol sets the output c-string to null, and if  a range overflow error happens (or str == endptr, see line 126 in util.c), it remains null.
- items.c core.uninitialized.Assign
  if allocation fails, there is a branch, where a -= operator is called with unitialized value on the left side

