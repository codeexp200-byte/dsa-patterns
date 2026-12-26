# Sliding Window

Use it when a question is about items **in a row**. Keep one window and update it as it moves, instead of starting again each time.

## The idea

A tea shop sells `2 1 5 1 3 2` cups. What is the best total for three days in a row?

![Animation: a window of three days slides across the tea shop sales and finds the best total, 9](images/tea-shop.svg)

When the window slides, one day leaves and one day joins. The middle stays the same, so you only need two small steps:

```text
new total = old total - day that left + day that joined
```

## How to spot it

1. The items are **in a row**: a subarray or a substring.
2. You want the **longest, shortest, biggest or smallest**.
3. You can **update quickly** when one item joins or leaves.

## Which window to use

| The question | Use |
|---|---|
| gives you the window size | Fixed window |
| asks for the longest | Variable window: fix it, then record |
| asks for the shortest | Variable window: record, then shrink |
| is about a sum with negative numbers, and gives no size | Prefix sums, not a sliding window (see example 6) |

## Pseudo code

**Fixed window**

```text
total = sum of arr[0 .. k-1]
best = total
for i from k to n - 1:
    total = total + arr[i] - arr[i - k]
    best = max(best, total)
return best
```

**Variable window, longest**

```text
left = 0
for right from 0 to n - 1:
    let arr[right] in
    while the window is broken:
        let arr[left] out
        left = left + 1
    record the answer
```

**Variable window, shortest**

```text
left = 0
for right from 0 to n - 1:
    let arr[right] in
    while the window is still good:
        record the answer
        let arr[left] out
        left = left + 1
```

**Why it is O(n):** `left` and `right` only move forward, so together they take at most `2n` steps.

## Examples

Click an example to open it.

<details>
<summary><b>1. Tea shop</b></summary>
<br>

Sales are `2 1 5 1 3 2`. What is the best total for 3 days in a row?

![Animation: totals 8, 7, 9 and 6 as the window slides, so the best is 9](images/tea-shop.svg)

**Answer: 9**, from the days `5 1 3`. Time O(n), space O(1).

**Steps**

1. Add up the first `k` days. That is your total, and your best so far.
2. Slide one day: add the day that joins, subtract the day that leaves.
3. If the new total is bigger than the best, save it as the best.
4. Repeat steps 2 and 3 until the window reaches the last day. Return the best.

**Pseudo code**

```text
n = length of sales
if k is 0 or k > n: return "no answer"

total = sum of sales[0 .. k-1]
best = total
for i from k to n - 1:
    total = total + sales[i] - sales[i - k]
    best = max(best, total)
return best
```

**To know which days won,** also save where the window starts whenever the best changes.

**Edge cases**

- `k` is bigger than the list: there is no answer.
- `k` equals the length: there is exactly one window.
- `k = 1`: the answer is the biggest day.
- Empty list or `k = 0`: nothing to check, so return early.

</details>

<details>
<summary><b>2. Anagrams</b></summary>
<br>

Where does `onion` contain an anagram of `no`? An anagram uses the same letters in any order.

![Animation: a two-letter window slides across onion and matches at index 0 and index 3](images/anagrams.svg)

**Answer: index 0 and index 3**. Time O(n) for a fixed alphabet such as a to z, space for one count per letter.

**Steps**

1. Count the letters in the word you are looking for.
2. Count the letters in the first window. The window is as long as the word.
3. If the two counts are equal, save where the window starts.
4. Slide one letter: add one for the letter that joins, take one off for the letter that leaves. Then check again (step 3).
5. Stop after the last letter. Return the saved positions.

**Pseudo code**

```text
n = length of text
k = length of word
found = empty list
if k is 0 or k > n: return found

need = letter counts of word
window = letter counts of text[0 .. k-1]
if window equals need: add 0 to found

for i from k to n - 1:
    add 1 to window[text[i]]
    subtract 1 from window[text[i - k]]
    if window equals need: add i - k + 1 to found
return found
```

A letter with a count of 0 is the same as a letter that is not there.

**Edge cases**

- The word is longer than the string: return an empty list.
- Matches can overlap: `no` in `non` gives `[0, 1]`.
- No match is an empty list, not an error.

</details>

<details>
<summary><b>3. Coins</b></summary>
<br>

You save `2 1 5 2` coins on four days. What is the fewest days in a row that add up to at least 7?

![Animation: the window grows until it has 7 coins, then shrinks from the left, and finds an answer of 2 days](images/coins.svg)

**Answer: 2 days**, the 5 and the 2. Time O(n), space O(1).

**Steps**

1. Start with an empty window: `left = 0`, `total = 0`.
2. Move `right` one day and add its coins to the total.
3. While the total is enough: save the length if it is the shortest, then drop the left day.
4. When the total is not enough any more, go back to step 2.
5. Stop after the last day. Return the best length, or 0 if the total was never enough.

**Pseudo code**

```text
n = length of coins
left = 0
total = 0
best = infinity

for right from 0 to n - 1:
    total = total + coins[right]
    while total >= target:
        best = min(best, right - left + 1)
        total = total - coins[left]
        left = left + 1

if best is infinity: return 0
return best
```

Here `target` is 7. The coins must not be negative.

**Edge cases**

- The total never reaches 7: return 0.
- One day is enough on its own: the answer is 1.
- Exactly 7 counts, because the rule is `>=` and not `>`.

</details>

<details>
<summary><b>4. Playlist</b></summary>
<br>

The songs are `pop rock pop jazz`. What is the longest run in a row where no genre repeats?

![Animation: the window drops the first pop when a second pop arrives, and finds an answer of 3 songs](images/playlist.svg)

**Answer: 3**, the run `rock pop jazz`. Time O(n), space for one set entry per genre.

**Steps**

1. Start with an empty window and an empty set.
2. Look at the next song on the right.
3. While it is already in the set: take the left song out of the set and move `left` forward.
4. Put the new song in the set. If the window is the longest so far, save its length.
5. Stop after the last song. Return the best length.

**Pseudo code**

```text
n = length of songs
left = 0
seen = empty set
best = 0

for right from 0 to n - 1:
    while songs[right] is in seen:
        remove songs[left] from seen
        left = left + 1
    put songs[right] in seen
    best = max(best, right - left + 1)
return best
```

**Edge cases**

- An empty playlist gives 0.
- One genre on repeat gives 1.
- No repeats at all gives the whole playlist.

</details>

<details>
<summary><b>5. Flip the zeros</b></summary>
<br>

The bits are `1 0 1 0 1 1`, and you may flip one zero. What is the longest run of ones you can make?

![Animation: the window shrinks when it holds two zeros, and finds an answer of 4](images/flip-zeros.svg)

**Answer: 4**, the window `1 0 1 1`. Time O(n), space O(1).

**The trick**

Any window with at most one zero can become all ones. So look for the **longest window with at most one zero**.

**Steps**

1. Start with an empty window: `left = 0`, `zeros = 0`.
2. Move `right` one bit. If it is a 0, add one to the zero count.
3. While there are more than `k` zeros: drop the left bit. If it was a 0, take one off the count.
4. Now the window is good. If it is the longest so far, save its length.
5. Stop after the last bit. Return the best length.

**Pseudo code**

```text
n = length of bits
left = 0
zeros = 0
best = 0

for right from 0 to n - 1:
    if bits[right] is 0: zeros = zeros + 1
    while zeros > k:
        if bits[left] is 0: zeros = zeros - 1
        left = left + 1
    best = max(best, right - left + 1)
return best
```

Here `k` is how many zeros you may flip.

**Edge cases**

- `k = 0`: the longest run of ones already there.
- `k` covers every zero: the whole row.
- Every bit is 0 and `k = 0`: the answer is 0.

</details>

<details>
<summary><b>6. Negative numbers</b></summary>
<br>

The numbers are `6 -4 7`. What is the fewest days in a row that add up to at least 7? The sliding window gets this one **wrong**.

![Animation: the window answers 3 days, but the 7 alone is enough, so the real answer is 1](images/negatives.svg)

**The window says 3. The real answer is 1**, the 7 alone.

**Why it fails**

Shrinking assumes that removing a number lowers the total. Removing -4 raises it, so the window gives up too early.

**What to use**

| Situation | Use |
|---|---|
| Fixed window, any numbers | Sliding window |
| Variable window on a sum, no negatives | Sliding window |
| Variable window on a sum, with negatives | [Prefix sums](../03-prefix-sums) |

**A trap in fixed windows**

If every number is negative, do not start `best` at 0, because no window has that total. Start it at the first window.

</details>

## Practice

<details>
<summary><b>Quick quiz</b></summary>
<br>

**1. The window total is 20. A 6 leaves and a 4 joins. What is the new total?**

<details>
<summary>Show the answer</summary>

**18.** 20 - 6 + 4 = 18. You never need to look at the numbers in the middle.

</details>

**2. A list has 10 items and the window size is 4. How many windows are there?**

<details>
<summary>Show the answer</summary>

**7.** The count is n - k + 1, so 10 - 4 + 1 = 7.

</details>

**3. You want the shortest good window. Do you record before or after you shrink?**

<details>
<summary>Show the answer</summary>

**Before.** The window is good right now, so save its length first. After you shrink it, it may not be good any more.

</details>

**4. A list has negative numbers, and you need the shortest part with a sum of at least 10. Is a sliding window safe?**

<details>
<summary>Show the answer</summary>

**No.** Dropping a negative number raises the total, so the window can stop shrinking too early. Use prefix sums.

</details>

</details>

<details>
<summary><b>Interview problems</b></summary>
<br>

**Solved in the examples above**

| Example | Problem |
|---|---|
| Anagrams | [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/) |
| Coins | [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) |
| Playlist | [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) |
| Flip the zeros | [1004. Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/) |

**Try these next**

| Type | Problem |
|---|---|
| Fixed window | [643. Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) |
| Fixed window | [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/) |
| Longest window | [424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) |
| Longest window | [904. Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/) |
| A little different | [713. Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/) |
| Challenge | [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) |

</details>
