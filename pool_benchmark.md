# Test case
It is a basic producer/consumer test. There are : 
* N thread(s) create item with object pool
* M thread(s) release item
The communication between producer and consumer is done via queue.

## Which value of N and M ?

 N | M 
---| ---
1  | 30
30 |  1
15 | 15

## What is measured ?

* item's allocation (min/max/avg)
* item's release (min/max/avg)
* time to process the benchmark
* memory

## Which computer ?

* linux (Red Hat 6.7)
* g++ (4.8.2-15)
* 2 processors (_Intel(R) Xeon(R) CPU E5-2667 v2 @ 3.30GHz_) 8 cores

# Implementation
## none

global :

 N | M | Nb Item by Producer | Sizeof item (octet) | Time to process (Ms) | sizeof pool (octet)
---|---|---------------------|---------------------|----------------------|--------------------
30 | 1 |              100000 |               10240 |                40601 | 0
15 | 15|              100000 |               10240 |                3402  | 0
 1 | 30|              100000 |               10240 |                2029  | 0

memory allocation :

 N | M | Min (micro) | Max (micro) | Avg (Micro)
---|---|-------------|-------------|------------
30 | 1 |           0 |       13921 | 373
15 | 15|           0 |      172928 | 3
 1 | 30|           0 |        2036 | 2

memory free :

 N | M | Min (micro) | Max (micro) | Avg (Micro)
---|---|-------------|-------------|------------
30 | 1 |           0 |       13921 | 373
15 | 15|           0 |      172928 | 3
 1 | 30|           0 |        2036 | 2

 
## mutex + list
## segment linear
## segment tree
## segment tree (v2)
# Conclusion
# Links
[source] (../blob/master/tests/perf_object_pool_01.cc)