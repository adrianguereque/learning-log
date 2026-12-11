# LeetCode tracker

| Date | Problem | Pattern | Solved alone? | Re-solve date | Notes |
|---|---|---|---|---|---|
| 2026-12-10 | [Contains Duplicate](https://neetcode.io/problems/duplicate-integer/solution) | Arrays & Hashing | Yes | 2026-12-17 | Hash set: return true on first seen element. O(n) time, O(n) space. Sorting alt: O(n log n), O(1) extra. |
| 2026-12-10 | [Valid Anagram](https://neetcode.io/problems/is-anagram/solution) | Arrays & Hashing | Yes | 2026-12-17 | Length check, then count chars (hash map or 26-int array) and compare. O(n) time, O(1) space for fixed alphabet. Sorting alt: O(n log n). |
| 2026-12-11 | [Two Sum](https://neetcode.io/problems/two-integer-sum/solution) | Arrays & Hashing | No (with help) | 2026-12-14 | Hash map value → index; for each x check target - x before inserting. O(n) time, O(n) space. Mistake: sorting first loses original indices (+ j ran out of bounds). Sorted alt: (value, index) pairs + two pointers, O(n log n). |
