# Test case
It is a basic producer/consumer test. There are : 
* N thread(s) create item with object pool
* M thread(s) release item
The communication between producer and consumer is done via queue.

## which value of N and M ?

 N | M 
---| ---
1  | 30
30 |  1
15 | 15

## What is measured ?

* item's allocation (min/max/avg)
* item's release (min/max/avg)
* time to process all of the test
* memory

## Which computer ?

* linux
* g++
* processor :
** model _Intel(R) Xeon(R) CPU E5-2667 v2 @ 3.30GHz_
** how many core ? 16

# Links
[source] (../blob/master/tests/perf_object_pool_01.cc)