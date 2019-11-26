# Sorting

Use sorting to pre-process the data.

### Inefficient but easy to understand sorting algorithms

- Insertion Sort
- Selection Sort
- Bubble Sort

### Efficient algorithms

- Merge Sort
- Quick Sort

### Merge Sort

#### Algorithm

- Divide and recursively call until in the base case we have individual values.
- On returning we will merge the returned arrays from each half and return the merged array.

## In-place

No copies.
Merge sort is not in-place.


## Stable

Items of same value stay in original order.
Merge sort is stable.
Insertion sort is stable.

## In-Place & Stable

### Merge Sort

- Stable
- Not In-Place

Quadratic Formula

??? Math markdown???

### Master Theorem

![Master Theorem](assets/Master-Theorem.png)

- T(n) = aT(n/b) + O(n^d)

O(n lg n)

- n - While loop on each level
- lg(n) - Height

Book: Cormen Algorithms
https://www.amazon.com/Introduction-Algorithms-3rd-MIT-Press/dp/0262033844

## Quick Sort

### Algorithm

- Recursively
  - Pick a pivot value in the given range
  - Compare each number in the range to the pivot and move to left or right of the pivot accordingly.
  - Call recursively on the range to the left and the range on the right.


- implement by splitting the range two ways or three ways
  - two ways
    - lower
    - equal or higher
  - three ways
    - lower
    - equal (leave in place)
    - higher
- use variables
  - i
  - fh = first high



---

This math is inline $`a^2+b^2=c^2`$.

This is on a separate line

```math
a^2+b^2=c^2
```

