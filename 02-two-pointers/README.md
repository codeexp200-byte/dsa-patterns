# Two Pointers

Use it when you would normally check **every pair**. Keep two positions in the list and move one at a time, so each step rules something out.

## The idea

A gift card is worth 10. The prices are `1 3 4 6 8`, sorted. Which two items add up to exactly 10?

![Animation: left and right pointers move in from both ends and find 4 and 6 after four checks](images/gift-card.svg)

Start with the cheapest and the most expensive, and add them:

```text
sum too small  ->  move left to a bigger price
sum too big    ->  move right to a smaller price
sum is exact   ->  found it
```

**Why it is safe to skip prices:** `1 + 8 = 9` is too small, and 8 is the biggest price left. So 1 can't reach 10 with anything, and you can drop it. One check rules out all four of its pairs.

## How to spot it

1. The input is **sorted**, and you need a **pair**.
2. You compare things from **both ends**.
3. You clean up a list **in place**, without making a new one.

## Which kind to use

| Kind | How the pointers move | Good for |
|---|---|---|
| Opposite ends | Start at both ends and walk toward each other | Pairs, palindromes, most water |
| Same direction | Both walk right, a slow one behind a fast one | Removing or moving items in place |

A sliding window is also two pointers moving in the same direction, with the window between them. See the [sliding window notes](../01-sliding-window).

## Pseudo code

**Opposite ends**

```text
left = 0
right = n - 1
while left < right:
    s = arr[left] + arr[right]
    if s == target: return left, right
    if s < target: left = left + 1
    else: right = right - 1
return none
```

**Same direction**

```text
if n == 0: return 0
slow = 0
for fast from 1 to n - 1:
    if arr[fast] != arr[slow]:
        slow = slow + 1
        arr[slow] = arr[fast]
return slow + 1
```

**Why it is O(n):** every step moves a pointer forward or inward, and it never goes back. So the list is walked once. Two pointers are all you store, so the extra space is O(1).

## Examples

Click an example to open it.

<details>
<summary><b>1. Gift card</b></summary>
<br>

The prices are `1 3 4 6 8`. Which two different items add up to exactly 10?

![Animation: the sums are 9, 11, 9 and then 10, so the pair is 4 and 6](images/gift-card.svg)

**Answer: 4 and 6**, found in 4 checks instead of 10 pairs. Time O(n), space O(1).

**Steps**

1. Put `left` on the first price and `right` on the last.
2. Add the two prices. If the sum is the target, return the pair.
3. If the sum is too small, move `left` one step right.
4. If the sum is too big, move `right` one step left.
5. Go back to step 2. If the pointers meet, there is no pair.

**Pseudo code**

```text
n = length of prices
left = 0
right = n - 1
while left < right:
    s = prices[left] + prices[right]
    if s == target: return left, right
    if s < target: left = left + 1
    else: right = right - 1
return none
```

This returns the two positions, counted from 0.

**Edge cases**

- The card is worth 20: every sum is too small, the pointers meet, and there is no pair.
- Two items with the same price, like 5 and 5, are fine. They are different items.
- Only one price: the loop never starts.
- The prices are not sorted: sort them first. That takes O(n log n) time.

</details>

<details>
<summary><b>2. Palindrome</b></summary>
<br>

Does `civic` read the same forwards and backwards?

![Animation: c matches c, i matches i, and the pointers meet on v, so civic is a palindrome](images/palindrome.svg)

**Answer: yes.** Time O(n), space O(1).

**Steps**

1. Put `left` on the first letter and `right` on the last.
2. If the letters are different, stop. It is not a palindrome.
3. If they match, move both pointers in by one.
4. When the pointers meet or cross, every pair has matched. It is a palindrome.

**Pseudo code**

```text
n = length of text
left = 0
right = n - 1
while left < right:
    if text[left] != text[right]: return false
    left = left + 1
    right = right - 1
return true
```

**One mismatch is enough.** In `comic`, c and c match, but o and i don't, so you stop right there.

**Edge cases**

- An even number of letters, like `noon`: there is no middle letter, so the pointers just cross.
- A single letter is always a palindrome.
- Capitals and spaces, like `Race car`: compare lowercase letters, and skip the spaces.

</details>

<details>
<summary><b>3. Remove repeats</b></summary>
<br>

The sorted list is `1 1 2 3 3`. Keep one of each number, in the same list.

![Animation: fast reads every number, and slow moves up only when fast finds a new one, so 1, 2, 3 are kept](images/remove-repeats.svg)

**Answer: 3 numbers**, `1 2 3`. Time O(n), space O(1).

**Steps**

1. Put `slow` on the first number. It marks the last number you kept.
2. Let `fast` read every other number, one by one.
3. If `fast` finds a new number, move `slow` up one box and copy the number there.
4. If it is a repeat, skip it.
5. After the last number, return `slow + 1`. That is how many you kept.

**Pseudo code**

```text
n = length of numbers
if n == 0: return 0
slow = 0
for fast from 1 to n - 1:
    if numbers[fast] != numbers[slow]:
        slow = slow + 1
        numbers[slow] = numbers[fast]
return slow + 1
```

**The boxes after `slow` are leftovers.** The answer is everything up to `slow`, so ignore the rest.

**Edge cases**

- No repeats: every number is copied onto itself, and nothing changes.
- Every number is the same, like `4 4 4`: keep just one.
- An empty list returns 0.

</details>

<details>
<summary><b>4. Most water</b></summary>
<br>

Four walls have heights `2 5 3 4`. Which two hold the most water between them?

![Animation: the amounts are 6, 8 and 3, so the most water is 8, between the walls of height 5 and 4](images/most-water.svg)

**Answer: 8**, between the 5 and the 4. Time O(n), space O(1).

```text
water = shorter height * distance between the walls
```

**Why you move the shorter wall**

The shorter wall sets the water level. If you move the taller one, the gap gets narrower and the level still can't rise above the short wall. So that never helps.

**Steps**

1. Put `left` on the first wall and `right` on the last.
2. Work out the water between them. If it is the most so far, save it.
3. Move the pointer on the shorter wall one step in.
4. Repeat steps 2 and 3 until the pointers meet. Return the best.

**Pseudo code**

```text
n = length of heights
left = 0
right = n - 1
best = 0
while left < right:
    water = min(heights[left], heights[right]) * (right - left)
    best = max(best, water)
    if heights[left] < heights[right]: left = left + 1
    else: right = right - 1
return best
```

**Edge cases**

- Both walls are the same height: you can move either one.
- Fewer than two walls: the answer is 0.

</details>

## Practice

<details>
<summary><b>Quick quiz</b></summary>
<br>

**1. The list is sorted and the target is 12. Left is on 2 and right is on 11. Which pointer moves?**

<details>
<summary>Show the answer</summary>

**Right**, one step left. 2 + 11 = 13 is too big, so you need a smaller number.

</details>

**2. In most water, left is on a wall of height 3 and right is on a wall of height 6. Which pointer moves?**

<details>
<summary>Show the answer</summary>

**Left.** Its wall is shorter, so it sets the water level.

</details>

**3. You are removing repeats, and `slow` ends on index 4. How many numbers did you keep?**

<details>
<summary>Show the answer</summary>

**5.** Indexes start at 0, so the count is slow + 1.

</details>

**4. You need a pair with a given sum, but the list is not sorted. Can you use opposite ends right away?**

<details>
<summary>Show the answer</summary>

**No.** Sort the list first. Without sorting, moving a pointer does not tell you whether the sum goes up or down.

</details>

</details>

<details>
<summary><b>Interview problems</b></summary>
<br>

**Solved in the examples above**

| Example | Problem |
|---|---|
| Gift card | [167. Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) (positions there start at 1, so add 1 to each) |
| Palindrome | [125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) (skip everything that isn't a letter or a digit) |
| Remove repeats | [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) |
| Most water | [11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/) |

**Try these next**

| Type | Problem |
|---|---|
| Same direction | [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/) |
| Challenge | [15. 3Sum](https://leetcode.com/problems/3sum/) |

</details>
