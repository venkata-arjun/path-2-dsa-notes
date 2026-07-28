# Next Permutation

> A complete guide to understanding, implementing, and mastering the **Next Permutation** algorithm for coding interviews.

---

# Table of Contents

1. What is Next Permutation?
2. Intuition
3. Step-by-Step Approach
4. Complete Algorithm
5. Time & Space Complexity
6. Python Implementation
7. Java Implementation
8. Detailed Dry Run
9. Practice Example
10. Solution & Explanation
11. Edge Cases
12. Common Interview Questions
13. Common Mistakes
14. Tips to Remember
15. Quick Revision Summary

---

# 1. What is Next Permutation?

Given an array representing a permutation of numbers, find the **next lexicographically greater permutation**.

If no such permutation exists (the current permutation is already the largest possible), rearrange it into the **smallest permutation (ascending order).**

### Example

| Input | Output |
|--------|---------|
| `[1,2,3]` | `[1,3,2]` |
| `[1,3,2]` | `[2,1,3]` |
| `[3,2,1]` | `[1,2,3]` |
| `[1,1,5]` | `[1,5,1]` |

---

# 2. Intuition

Imagine all permutations are arranged in dictionary order.

Example:

```
123
132
213
231
312
321
```

If the current permutation is

```
132
```

the next one should be

```
213
```

The challenge is finding this **without generating every permutation.**

---

## Key Observation

Look from the right.

Why?

Because the right side changes most frequently in lexicographical order.

Example

```
1 4 3 2
```

Notice

```
4 > 3 > 2
```

The suffix

```
4 3 2
```

is already the **largest arrangement**.

So the only way to get a larger permutation is by modifying something before this decreasing suffix.

This is the core idea.

---

# 3. Step-by-Step Approach

---

## Step 1 — Find the Pivot

Traverse from right to left.

Find the first index where

```
nums[i] < nums[i+1]
```

This is called the **pivot**.

Example

```
1 3 5 4 2
      ↑
```

Here

```
3 < 5
```

Pivot = 3

Everything after the pivot is in decreasing order.

---

## Step 2 — Find the Successor

Again move from the right.

Find the first number greater than the pivot.

Example

```
1 3 5 4 2
        ↑
```

The first element larger than 3 from the right is

```
4
```

---

## Step 3 — Swap

Swap pivot and successor.

```
Before

1 3 5 4 2

After

1 4 5 3 2
```

---

## Step 4 — Reverse the Suffix

Currently the suffix is still in descending order.

```
5 3 2
```

Reverse it.

```
2 3 5
```

Final answer

```
1 4 2 3 5
```

This is the smallest permutation larger than the original.

---

# Why Reverse Instead of Sort?

Important interview point.

After finding the pivot,

the suffix is **already in descending order.**

Example

```
7 6 5 3 2
```

Descending order reversed becomes

```
2 3 5 6 7
```

which is ascending.

Since reversing takes

```
O(n)
```

while sorting takes

```
O(n log n)
```

we simply reverse.

---

# 4. Complete Algorithm

```
1. Start from the right.
2. Find the first index where nums[i] < nums[i+1].
3. If no such index exists:
      Reverse the whole array.
      Return.
4. Find the first element from the right that is greater than nums[i].
5. Swap them.
6. Reverse everything after index i.
```

---

# 5. Time & Space Complexity

| Operation | Complexity |
|------------|------------|
| Find Pivot | O(n) |
| Find Successor | O(n) |
| Reverse Suffix | O(n) |

Overall

```
Time : O(n)

Space : O(1)
```

In-place algorithm.

---

# 6. Python Implementation

```python
class Solution:
    def nextPermutation(self, nums):
        n = len(nums)

        # Step 1: Find the pivot
        pivot = n - 2
        while pivot >= 0 and nums[pivot] >= nums[pivot + 1]:
            pivot -= 1

        # Step 2: If pivot exists, find successor and swap
        if pivot >= 0:
            successor = n - 1

            while nums[successor] <= nums[pivot]:
                successor -= 1

            nums[pivot], nums[successor] = nums[successor], nums[pivot]

        # Step 3: Reverse the suffix
        left = pivot + 1
        right = n - 1

        while left < right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1
```

---

# 7. Java Implementation

```java
class Solution {

    public void nextPermutation(int[] nums) {

        int n = nums.length;

        // Step 1: Find the pivot
        int pivot = n - 2;

        while (pivot >= 0 && nums[pivot] >= nums[pivot + 1]) {
            pivot--;
        }

        // Step 2: Find successor and swap
        if (pivot >= 0) {

            int successor = n - 1;

            while (nums[successor] <= nums[pivot]) {
                successor--;
            }

            swap(nums, pivot, successor);
        }

        // Step 3: Reverse the suffix
        reverse(nums, pivot + 1, n - 1);
    }

    private void swap(int[] nums, int i, int j) {

        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }

    private void reverse(int[] nums, int left, int right) {

        while (left < right) {

            swap(nums, left, right);
            left++;
            right--;
        }
    }
}
```

---

# 8. Detailed Dry Run

Example

```
nums = [1,3,5,4,2]
```

---

### Initial

```
1 3 5 4 2
```

---

## Step 1 — Find Pivot

Move from right.

```
4 > 2
```

Continue.

```
5 > 4
```

Continue.

```
3 < 5
```

Found pivot.

```
Pivot = 3
Index = 1
```

Diagram

```
1 3 5 4 2
  ↑
```

---

## Step 2 — Find Successor

Move from right.

```
2 > 3 ?
No

4 > 3 ?
Yes
```

Successor = 4

```
1 3 5 4 2
      ↑
```

---

## Step 3 — Swap

Swap

```
3 ↔ 4
```

Result

```
1 4 5 3 2
```

---

## Step 4 — Reverse Suffix

Suffix

```
5 3 2
```

Reverse

```
2 3 5
```

Final

```
1 4 2 3 5
```

Answer

```
[1,4,2,3,5]
```

---

# 9. Practice Example

Find the next permutation of

```
[2,4,3,1]
```

Try solving it yourself before checking the answer.

---

# 10. Solution & Explanation

### Step 1

Pivot

```
2 < 4
```

Pivot = 2

---

### Step 2

Find successor.

From right,

```
1 > 2 ?
No

3 > 2 ?
Yes
```

Successor = 3

---

### Step 3

Swap

```
2 4 3 1

↓

3 4 2 1
```

---

### Step 4

Reverse suffix

```
4 2 1

↓

1 2 4
```

Final answer

```
[3,1,2,4]
```

---

# 11. Edge Cases

| Input | Output | Reason |
|--------|---------|--------|
| `[3,2,1]` | `[1,2,3]` | Already largest permutation |
| `[1,2,3]` | `[1,3,2]` | Simple next permutation |
| `[1]` | `[1]` | Single element |
| `[1,1]` | `[1,1]` | Duplicate values |
| `[1,5,1]` | `[5,1,1]` | Handles duplicates correctly |
| `[2,2,3]` | `[2,3,2]` | Duplicate elements |

---

# 12. Common Interview Questions

### Why search from the right?

Because the rightmost part changes first in lexicographical order.

---

### Why is the suffix always decreasing?

If it were increasing anywhere, we would have found the pivot earlier.

---

### Why reverse instead of sorting?

The suffix is already in descending order.

Reversing converts it into ascending order in **O(n)**.

Sorting would be slower (**O(n log n)**).

---

### Can duplicates exist?

Yes.

The algorithm works correctly even with duplicate values.

---

### Is the algorithm in-place?

Yes.

Space complexity is **O(1)**.

---

# 13. Common Mistakes

### Mistake 1

Searching pivot from the left.

Incorrect.

Always search from the right.

---

### Mistake 2

Choosing the first greater element from the left.

Incorrect.

Choose the **first greater element from the right**.

---

### Mistake 3

Sorting instead of reversing.

Works, but loses the optimal time complexity.

---

### Mistake 4

Forgetting to reverse the suffix.

Swapping alone does **not** produce the next permutation.

---

### Mistake 5

Using `>` instead of `>=` (or `<` instead of `<=`) in comparisons.

This can break the algorithm for arrays with duplicate values.

---

# 14. Tips to Remember

✔ Find the pivot from the right.

✔ Find the smallest number greater than the pivot by scanning from the right.

✔ Swap.

✔ Reverse the suffix.

Remember this pattern:

```
Pivot
↓

Swap
↓

Reverse
```

---

# 15. Quick Revision Summary

## Algorithm

```
Find Pivot
↓

Find Successor
↓

Swap
↓

Reverse Suffix
```

---

## Complexity

| Time | Space |
|------|-------|
| O(n) | O(1) |

---
