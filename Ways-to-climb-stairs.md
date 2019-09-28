# Problem description

There are n stairs, a person standing at the bottom wants to reach the top. The person can climb either p stair or q stairs at a time. Count the number of ways the person can reach the top (https://www.geeksforgeeks.org/count-ways-reach-nth-stair/)

The stairs problem is similar to the change problem: given a value n, if we want to make change for n cents, and we have infinite supply of each of p and q valued coins, how many ways can we make the change? (https://www.geeksforgeeks.org/coin-change-dp-7/)


# Approaches

Let's consider a specific example:

n = 8
values = [1, 4, 5]

where `values` is either the different number of steps that can be taken at a time of the face value of the coins.

## Recursive approach

The Scala implementations use a recursive algorithm. The recursive algorithm is easy to understand yet inefficient.

[[images/stairs_graph.jpg]]