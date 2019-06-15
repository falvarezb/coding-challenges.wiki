## Problem description

Given an array 'arr' containing k distinct numbers taken from 1,2 ... n with k < n, find the n - k missing numbers


## Solutions

### Solution 1

Solution only valid when **`n - k = 1`**

1. calculate the sum of 1 ... n using the formula of the sum of the first n natural numbers
2. calculate the sum of all the elements in the array
3. the difference of both sums is the solution


### Solution 2

Generic solution valid for any **`n - k`**

1. sort the elements of the array
2. traverse the array and for every element **`a[n]`** check if **`a[n]+1 == a[n+1]`**: if not, the sequence of
numbers between a[n] and a[n+1] is the solution


### Solution 3

Generic solution: it's an optimisation over **Solution 2**

1. create an array **`b`** of n boolean elements with all elements initialised to false (such an array is a BitSet)
2. map each element of the original array **`arr`** to its corresponding position in the new array **`b`**: the value of
an element in **`arr`** minus 1 represents the index of its position in **`b`** (as **`arr`** is a 1-indexed array and 'b'
a 0-indexed one)
3. the elements in **`b`** that can be mapped to an element in **`arr`** are set to true
4. the index plus 1 of the remaining false values in **`b`** are the solution


The 3 solutions have been implemented in [Scala](https://github.com/falvarezb/coding-challenges/tree/master/scala/src/main/scala/challenges/missingnumberarray) and [Python](https://github.com/falvarezb/coding-challenges/blob/master/python/missingnumberarray/mna_solution.py).


## Benchmark

### Scala

* Test parameter: array of 10,000,000 elements with one element missing (5000001)
* Test framework: [Scalameter](https://scalameter.github.io)

Given that solutions 1 and 3 accept as parameter `GenSeq[Int]`, we compared the results when passing a sequential array `Array[Int]` and a parallel one `ParArray[Int]`.

**Note:** solution 2 only accepts sequential arrays as Scala parallel arrays do not have sorting methods. Although in the implementation, the array is sorted in parallel by using Java API (`util.Arrays.parallelSort(arr)`)


```
solution2: 31 ms

solution1 with parallel array: 42 ms
solution3 with parallel array: 18 ms

solution1 with sequential array: 74 ms
solution3 with sequential array: 377 ms
```

Therefore, 
```
solution3 (with parallel array) < solution2 < solution1 (with parallel array)
```

### Python

* Test parameter: array of 10,000,000 elements with one element missing (5000001)
* Test library: [timeit](https://docs.python.org/2/library/timeit.html)

```
solution1: 561 ms
solution2: 1588 ms
solution3: 1650 ms
```

In this case, solution1 is the winner.

It's worth noting how Python results are 2 orders of magnitude higher than Scala ones.