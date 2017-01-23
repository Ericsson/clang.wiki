### Baseline:
Memcached without xtu - clang 4.0
http://cc.elte.hu:8080/#run=3

### Memcached XTU with XTU - clang 4.0
http://cc.elte.hu:8080/#run=4

###Summary

|Analyzed project| New findings | Disappeared findings | Successfully analyzed | Failed to analyze | Analysis Time (NonXTU)|Analysis Time XTU|Average bug path length in baseline|Average bug path length XTU|
|---|---|---|---|---|---|---|---|---|---|
|Memcached| 3 (core.*(1), unix.malloc(1)| 15| 35 files | 0 files |?|42.47s|7|



### Potential true positives with XTU

1. Memory Leak (unix.Malloc) http://cc.elte.hu:8080/#run=4&report=936
2. Null Dereference (core.NullDereference) http://cc.elte.hu:8080/#run=4&report=936

### False positives

1. Incompatible Sizeof (unix.Malloc) http://cc.elte.hu:8080/#run=4&report=937

