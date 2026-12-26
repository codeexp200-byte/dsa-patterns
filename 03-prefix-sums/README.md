# Prefix Sums

Use it when you keep asking for the **sum of a range**. Add everything up once, and every answer after that is one subtraction.

## The idea

You read a book every day and write down the pages: `3 1 4 2 5`. How many pages did you read from day 2 to day 4?

![Animation: the running total grows to 15, then days 2 to 4 are found with 10 minus 3, which is 7](images/bookmark.svg)

Keep a running total, just like a bookmark. After day 4 it was at 10. After day 1 it was at 3. So in between, you read `10 - 3 = 7` pages.

```text
sum of days L to R = P[R] - P[L - 1]
```

`P[4]` is the total of days 1 to 4. `P[0]` is 0, because before day 1 you have read nothing.

**Why it helps:** with a million days and a million questions, adding up every range can take about a trillion steps. With prefix sums it takes about two million: one pass to build, then one step per question.

## How to spot it

1. You get **many questions** about the sum of a range.
2. A **subarray** (items in a row) must add up to a target, especially with **negative numbers**.
3. The **left side** is compared with the **right side**.

## Which kind to use

| The question | Use |
|---|---|
| asks for many range sums | Build the totals, then subtract |
| counts subarrays that add up to k | Running total and a notebook of totals seen |
| compares the left side with the right side | Total of everything and a running left sum |
| asks for the product of everything else | Product before × product after |

If you need the longest or shortest part and there are no negatives, a sliding window may be simpler. See the [sliding window notes](../01-sliding-window).

**One limit:** if the numbers keep changing, you have to rebuild the totals each time, which takes O(n). A Fenwick tree is made for that.

## Pseudo code

In code, positions start at 0. So the list of totals is one longer than the list, and the formula moves by one.

**Build the totals**

```text
P = a list of n + 1 zeros
for i from 0 to n - 1:
    P[i + 1] = P[i] + arr[i]
return P
```

**Ask for a range, from position L to position R**

```text
return P[R + 1] - P[L]
```

**Count the subarrays that add up to k**

```text
total = 0
count = 0
seen = {0: 1}
for i from 0 to n - 1:
    total = total + arr[i]
    count = count + seen[total - k]
    seen[total] = seen[total] + 1
return count
```

`seen` is the notebook. It stores how many times each total has come up. A total that isn't there counts as 0.

**Why it is O(n):** building and counting each walk the list once. After building, every range question is O(1). Both use O(n) extra space.

## Examples

Click an example to open it.

<details>
<summary><b>1. Cricket scores</b></summary>
<br>

The runs in each over are `4 6 2 0 7`. How many runs came in overs 2 to 4, in overs 1 to 3, and in overs 4 to 5?

![Animation: the scoreboard shows 0, 4, 10, 12, 12, 19, and each answer is one subtraction](images/cricket.svg)

**Answer: 8, 12 and 7.** Building takes O(n) time and space. Each question takes O(1).

The scoreboard is already a running total: `0 4 10 12 12 19`.

| Overs | Score at the end | Score before | Runs |
|---|---|---|---|
| 2 to 4 | 12 | 4 | 8 |
| 1 to 3 | 12 | 0 | 12 |
| 4 to 5 | 19 | 12 | 7 |

**Steps**

1. Start the scoreboard at 0.
2. After each over, add its runs and write down the new score.
3. For a question, take the score after the last over you want.
4. Subtract the score just before the first over you want.

**Pseudo code**

```text
n = length of runs
P = a list of n + 1 zeros
for i from 0 to n - 1:
    P[i + 1] = P[i] + runs[i]
return P[last] - P[first - 1]
```

`first` and `last` are over numbers, counted from 1.

**Why the 0 at the start matters:** without it, a range from over 1 has nothing to subtract.

**Edge cases**

- One over, like over 2 alone: `P[2] - P[1] = 10 - 4 = 6`.
- The whole match: `P[5] - P[0] = 19`.
- An over with no runs: the score stays the same, and the answer is still right.
- Negative numbers are fine, because you only add and subtract.

</details>

<details>
<summary><b>2. Balance point</b></summary>
<br>

A seesaw has five weights on it: `2 3 1 4 1`. Under which one should the hinge go, so that the left side weighs the same as the right side?

![Animation: the hinge moves from index 0 to index 2, where both sides weigh 5](images/seesaw.svg)

**Answer: index 2.** Both sides weigh 5. Time O(n), space O(1).

```text
right = total - left - weight on the hinge
```

The weight on the hinge belongs to neither side. You never add up the right side again.

**Steps**

1. Add up all the weights. That is the total. Start `left` at 0.
2. Put the hinge under the first weight.
3. Work out `right`. If it is equal to `left`, return this index.
4. If not, add this weight to `left` and move the hinge one step right.
5. If you pass the last weight, there is no balance point. Return -1.

**Pseudo code**

```text
n = length of weights
total = sum of weights
left = 0
for i from 0 to n - 1:
    right = total - left - weights[i]
    if left == right: return i
    left = left + weights[i]
return -1
```

**Edge cases**

- No balance point, like `1 2 3`: return -1.
- The first index can be the answer. In `2 1 -1`, everything to the right of the 2 adds up to 0.
- More than one balance point: this returns the first one from the left.

</details>

<details>
<summary><b>3. Coin jar</b></summary>
<br>

Each day, coins go into a jar or come out: `2 -1 3 1`. How many stretches of days in a row add up to exactly 2?

![Animation: the jar holds 0, 2, 1, 4, 5 coins, and the notebook finds two stretches that add up to 2](images/coin-jar.svg)

**Answer: 2 stretches**, day 1 alone, and days 2 to 3. Time O(n), space O(n).

There is a negative number, so a sliding window doesn't work here.

**The idea:** what a stretch adds is the jar now, minus the jar at some earlier moment. So each day, ask one question: has the jar ever held the coins it has now, minus 2? If yes, the days in between added exactly 2.

**Steps**

1. Start with 0 coins, and write 0 in the notebook.
2. Add the next day's coins to the total.
3. Look up `total - k` in the notebook. Add the number of times it is there to the count.
4. Write the new total in the notebook.
5. Go back to step 2. After the last day, return the count.

**Pseudo code**

```text
n = length of coins
total = 0
count = 0
seen = {0: 1}
for i from 0 to n - 1:
    total = total + coins[i]
    count = count + seen[total - k]
    seen[total] = seen[total] + 1
return count
```

A total that isn't in `seen` counts as 0.

**Why the notebook starts with a 0:** it counts the stretches that begin on day 1, like day 1 alone.

**Look first, then write.** If you write the total first and `k` is 0, you also count an empty stretch.

**Edge cases**

- The same total comes up twice: count it twice, because each one starts a different stretch.
- The total goes down after a negative number: that is fine, the notebook doesn't care.
- An empty list returns 0.

</details>

<details>
<summary><b>4. Cover one box</b></summary>
<br>

The numbers are `1 2 3 4`. For each box, multiply all the **other** boxes, without dividing.

![Animation: the products before each box are 1, 1, 2, 6, the products after are 24, 12, 4, 1, and the answers are 24, 12, 8, 6](images/cover-one.svg)

**Answer: `24 12 8 6`.** Time O(n), and O(1) extra space besides the answer.

This is the same idea with multiplying instead of adding. Cover the 3: before it are 1 and 2, and after it is 4. So its answer is `1 × 2 × 4 = 8`.

| Number | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Before | 1 | 1 | 2 | 6 |
| After | 24 | 12 | 4 | 1 |
| Before × after | 24 | 12 | 8 | 6 |

**Steps**

1. Walk left to right. For each box, save the product of everything before it.
2. Walk right to left, with a running product of everything after each box.
3. Multiply the two for each box.

**Pseudo code**

```text
n = length of numbers
answer = a list of n zeros
before = 1
for i from 0 to n - 1:
    answer[i] = before
    before = before * numbers[i]
after = 1
for i from n - 1 down to 0:
    answer[i] = answer[i] * after
    after = after * numbers[i]
return answer
```

The second walk multiplies straight into the answer, so you don't need to store the "after" row.

**Why not multiply everything and divide?** That breaks when a number is 0.

**Edge cases**

- One zero, like `1 0 3`: every answer is 0, except the zero's own box, which gets 3.
- Two zeros: every answer is 0.
- One number has no others, so its answer is 1.

</details>

## Practice

<details>
<summary><b>Quick quiz</b></summary>
<br>

**1. The numbers are `5 2 6 1`. What are the prefix sums?**

<details>
<summary>Show the answer</summary>

**`0 5 7 13 14`.** Start with 0, so there is always one more total than there are numbers.

</details>

**2. The running total was 9 after day 3 and 20 after day 7. What is the sum of days 4 to 7?**

<details>
<summary>Show the answer</summary>

**11.** 20 - 9 = 11. You subtract the total after day 3, because day 4 is in the range.

</details>

**3. You are counting subarrays that add up to 5, and the running total is now 12. Which total do you look for in the notebook?**

<details>
<summary>Show the answer</summary>

**7.** 12 - 5 = 7. If the total was 7 before, everything since then added 5.

</details>

**4. You have one question about one range, and you will never ask again. Do prefix sums help?**

<details>
<summary>Show the answer</summary>

**No.** Building the totals takes a full pass, so just add up that one range. Prefix sums pay off when there are many questions.

</details>

</details>

<details>
<summary><b>Interview problems</b></summary>
<br>

**Solved in the examples above**

| Example | Problem |
|---|---|
| Cricket scores | [303. Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) (positions there start at 0) |
| Balance point | [724. Find Pivot Index](https://leetcode.com/problems/find-pivot-index/) |
| Coin jar | [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) |
| Cover one box | [238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) |

**Try these next**

| Type | Problem |
|---|---|
| Warm-up | [1480. Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/) |
| Challenge | [523. Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/) |

</details>
