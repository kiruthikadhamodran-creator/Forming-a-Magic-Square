Algorithm
Store all 8 possible 3 × 3 magic squares.
Flatten the input matrix into a single list.
For each magic square:
Calculate the total transformation cost.
Sum the absolute differences between corresponding elements.
Return the minimum cost among all magic squares.
Example

Input

4 9 2
3 5 7
8 1 5

Comparing with the magic square:

4 9 2
3 5 7
8 1 6

Only one change is needed:

5 → 6
Cost = |5 - 6| = 1

Output

1
Time Complexity
O(8 × 9) = O(1)
Only 8 possible magic squares are checked.
Space Complexity
O(1) (constant extra space).
