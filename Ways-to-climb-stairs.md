# Problem description

There are *n* stairs, a person standing at the bottom wants to reach the top. The person can climb either *p* stair or *q* stairs at a time. Count the number of ways the person can reach the top (https://www.geeksforgeeks.org/count-ways-reach-nth-stair/)


This problem is similar to counting the number of ways to make change for *n* cents if there are infinite supply of each of *p* and *q* valued coins (https://www.geeksforgeeks.org/coin-change-dp-7/)


## Generalization

More generally, this problem can be formulated as: 

```enumerate all permutations with repetition of [p, q] such that the sum of its elements equals n```

This problem is an example of combinatorial searching. From the book *The Art of Programming*, there are five basic types of questions in combinatorial problems:

1. **existence**: are there any arrangements of a set of elements that conform to a given pattern?
2. **construction**: if so, can such arrangement be found quickly?
3. **enumeration**: how many different arrangements exist?
4. **generation**: can all arrangements be visited systematically?
5. **optimisation**: what arrangements maximise/minimise a given function (known as objective function)?


# Solutions

This problem can be solved using [dynamic programming](https://en.wikipedia.org/wiki/Dynamic_programming) by breaking down the originalproblem into simpler [overlapping sub-problems](https://en.wikipedia.org/wiki/Overlapping_subproblems) in a recursive manner.

Let's consider a specific example:

n = 8
values = [1, 4, 5]

where *values* is either the different number of steps that can be taken at a time of the face value of the coins.

The number of solutions *N* is 

```N(n=8) = N(n=7) + N(n=4) + N(n=3)```

## Recursive solution

The following diagram illustrates how the algorithm works by building a tree of all possible combinations.

In our example, there are 11 different combinations (combinations that cannot meet the requirement are not built): 

- #10 is the shortest/optimal one: [4,4] 
- #1 is the longest/least optimal one: [1,1,1,1,1,1,1,1]
- #11 is the greedy combination: [5,1,1,1]

[[images/stairs.jpg]]


## Solution with memoization

The recursive algorithm is easy to understand yet inefficient as the same sub-solutions are computed serveral times, e.g.

- the solution for n=4 is computed twice
- the solution for n=3 is computed 4 times

This can be avoided by using memoization: the sub-solutions are stored and re-used instead of being re-calculated again. The following diagram illustrates the bottom-up version.

```
N(0) = 1
N(1) = N(0) = 1
N(2) = N(1) = 1
N(3) = N(2) = 1
N(4) = N(3) + N(0) = 2
N(5) = N(4) + N(1) + N(0) = 4
N(6) = N(5) + N(2) + N(1) = 6
N(7) = N(6) + N(3) + N(2) = 8
N(8) = N(7) + N(4) + N(3) = 11
```


## Permutations

The above algorithms count/enumerate all possible solutions. However, many of these solutions are permutations of each other:

- (1,1,1,1,4), (1,1,1,4,1), (1,1,4,1,1), (1,4,1,1,1), (4,1,1,1,1)
- (1,1,1,5), (1,1,5,1), (1,5,1,1), (5,1,1,1)

Depending on the problem, it may make sense to ignore permutations. For instance, when calculating the ways to make change, permutations can be ignored as the order in which the coins are arranged is irrelevant.

However, when climbing the stairs, permutations may be relevant. Let's assume that we are told that the second rung is broken and must be avoided. With this constraint in mind, (1,4,1,1,1) and (4,1,1,1,1) are good solutions whereas (1,1,1,1,4), (1,1,1,4,1) and (1,1,4,1,1) would send us to hospital.

We define as *canonical combination* the representative of a set of permutations. The representative is the permutation with the smallest values on the left. For instance, (1,1,1,1,4) is the canonical permutation of the set of permutations {(1,1,1,1,4), (1,1,1,4,1), (1,1,4,1,1), (1,4,1,1,1), (4,1,1,1,1)}.



## Optimal solution

So far we have considered the problem of counting/enumerating all possible solutions. What if we only want the optimal solution?

In that case, we could just enumerate all possible solutions and then find the shortest one/s. Or we modify the original algorithm to keep only the shortest solutions as they are enumerated. That is what the functions `enumerateAnyOptimalCombination` and  `enumerate_optimal_combinations_dp` do.

`enumerateAnyOptimalCombination` is the recursive implementation in Scala: it returns the optimal combination or one of them, if the solution is not unique.

`enumerate_optimal_combinations_dp` is the dynamic programming implementation in Python: it returns all optimal combinations.

When running some benchmarks for the Scala solutions, it is worth noting that `enumerateAnyOptimalCombination` takes longer than enumerating all solutions and then finding the shortest ones.



