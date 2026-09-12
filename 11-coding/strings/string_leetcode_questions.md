# String LeetCode Questions

## 1. 58. Length of Last Word

**LeetCode:** https://leetcode.com/problems/length-of-last-word/description/

### Problem Statement

Given a string `s` containing words and spaces, return the length of the **last word**.

A word is a sequence of non-space characters.

### Example

```text
Input:  s = "Hello World"
Output: 5
```

The last word is `"World"`, so its length is `5`.

```text
Input:  s = "   fly me   to   the moon  "
Output: 4
```

The last word is `"moon"`, so its length is `4`.

### My Approach

1. First use `trim()` to remove spaces from the beginning and end.
2. Split the string into words using space.
3. The last word will be at `words[words.length - 1]`.
4. Return the length of that word.

### My Solution

```javascript
function lastWordLength(str) {
    let str2 = str.trim();
    let words = str2.split(" ");

    return words[words.length - 1].length;
}
```

### Complexity

Let `n` = length of the input string.

- **Time:** `O(n)`
  - `trim()` + `split()` + accessing the last word are overall linear.
- **Space:** `O(n)`
  - `split()` creates an array of words.

---

## 2. 2942. Find Words Containing Character

**LeetCode:** https://leetcode.com/problems/find-words-containing-character/description/

### Problem Statement

Given an array of strings `words` and a character `x`, return the indices of the words that contain `x`.

### Example

```text
Input:  words = ["leet", "code"], x = "e"
Output: [0, 1]
```

`"e"` is present in both `"leet"` and `"code"`, so the indices are `0` and `1`.

```text
Input:  words = ["abc", "bcd", "aaaa", "cbc"], x = "a"
Output: [0, 2]
```

### My Approach

1. Traverse every word in the array.
2. Use `includes(x)` to check whether the word contains the given character.
3. If it does, add that word's index to the result array.
4. Return the result array.

### My Solution

```javascript
function charsContainingWordsArr(words, x) {
    let indicesArr = [];

    for (let i = 0; i < words.length; i++) {
        if (words[i].includes(x)) {
            indicesArr.push(i);
        }
    }

    return indicesArr;
}
```

### Complexity

Let `n` = number of words and `m` = maximum length of a word.

- **Time:** `O(n × m)`
  - We check each word, and `includes()` can take up to `O(m)`.
- **Space:** `O(n)`
  - In the worst case, all word indices are stored in the result array.

---

## 3. 771. Jewels and Stones

**LeetCode:** https://leetcode.com/problems/jewels-and-stones/description/

### Problem Statement

Given:

- `jewels` = characters representing jewel types.
- `stones` = characters representing the stones we have.

Count how many stones are also jewels.

Characters are **case-sensitive**, so `"a"` and `"A"` are different.

### Example

```text
Input:  jewels = "aA", stones = "aAAbbbb"
Output: 3
```

`a`, `A`, and `A` are jewels, so the answer is `3`.

### My Approach — Brute Force

1. Convert `jewels` and `stones` into arrays.
2. For every jewel, check every stone.
3. If they match, increase the count.
4. Return the count.

### My Brute-Force Solution

```javascript
function numJewelsInStones(jewels, stones) {
    let jewelsArr = jewels.split("");
    let stonesArr = stones.split("");

    let count = 0;

    for (let i = 0; i < jewelsArr.length; i++) {
        for (let j = 0; j < stonesArr.length; j++) {
            if (jewelsArr[i] === stonesArr[j]) {
                count++;
            }
        }
    }

    return count;
}
```

### Brute-Force Complexity

Let `j` = number of jewels and `s` = number of stones.

- **Time:** `O(j × s)`
- **Space:** `O(j + s)`
  - Two arrays are created using `split()`.

### My Optimized Approach — Hashing

1. Put every jewel into a `Set`.
2. Traverse the stones.
3. For each stone, check whether it exists in the `Set`.
4. If it exists, increase the count.

### My Optimized Solution

```javascript
function numJewelsInStones(jewels, stones) {
    let count = 0;

    let mySet = new Set();

    for (let i = 0; i < jewels.length; i++) {
        mySet.add(jewels[i]);
    }

    for (let i = 0; i < stones.length; i++) {
        if (mySet.has(stones[i])) {
            count++;
        }
    }

    return count;
}
```

### Optimized Complexity

Let `j` = length of `jewels` and `s` = length of `stones`.

- **Time:** `O(j + s)`
  - Build the `Set`: `O(j)`
  - Check all stones: `O(s)`
- **Space:** `O(j)`
  - The `Set` stores the unique jewel characters.

---

## 4. 3541. Find Most Frequent Vowel and Consonant

**LeetCode:** https://leetcode.com/problems/find-most-frequent-vowel-and-consonant/description/

### Problem Statement

Given a string containing lowercase English letters:

1. Find the vowel with the maximum frequency.
2. Find the consonant with the maximum frequency.
3. Return the sum of those two maximum frequencies.

If there are no vowels or no consonants, that frequency is considered `0`.

### Example

```text
Input:  s = "successes"
Output: 6
```

- `e` → frequency `2`
- `s` → frequency `4`
- Answer = `2 + 4 = 6`

### My Approach — Hashing

1. Keep an array containing the vowels: `a, e, i, o, u`.
2. Create one `Map` for vowels and another `Map` for consonants.
3. Traverse the string:
   - If the character is a vowel, update `vowelsMap`.
   - Otherwise, update `constMap`.
4. Traverse both maps and find the maximum frequency.
5. Return `maxVowelOcc + maxConstOcc`.

### My Solution

```javascript
function maxFreqSum(s) {
    let vowelsArr = ['a', 'e', 'i', 'o', 'u'];

    let vowelsMap = new Map();
    let constMap = new Map();

    for (let i = 0; i < s.length; i++) {
        if (vowelsArr.includes(s[i])) {
            if (vowelsMap.has(s[i])) {
                vowelsMap.set(s[i], vowelsMap.get(s[i]) + 1);
            } else {
                vowelsMap.set(s[i], 1);
            }
        } else {
            if (constMap.has(s[i])) {
                constMap.set(s[i], constMap.get(s[i]) + 1);
            } else {
                constMap.set(s[i], 1);
            }
        }
    }

    let maxVowelOcc = 0;
    let maxConstOcc = 0;

    for (let [key, val] of vowelsMap) {
        if (val > maxVowelOcc) {
            maxVowelOcc = val;
        }
    }

    for (let [key, val] of constMap) {
        if (val > maxConstOcc) {
            maxConstOcc = val;
        }
    }

    return maxVowelOcc + maxConstOcc;
}
```

### Complexity

Let `n` = length of the string.

- **Time:** `O(n)`
  - One pass through the string plus passes through the maps.
  - Since there are only 26 lowercase English letters, the map traversal is effectively constant.
- **Space:** `O(1)`
  - At most 26 lowercase letters can be stored.

---

## 5. 14. Longest Common Prefix

**LeetCode:** https://leetcode.com/problems/longest-common-prefix/description/

### Problem Statement

Given an array of strings, find the longest prefix that is common to all strings.

If there is no common prefix, return `""`.

### Example

```text
Input:  strs = ["flower", "flow", "flight"]
Output: "fl"
```

`"fl"` is the longest prefix common to all three strings.

```text
Input:  strs = ["dog", "racecar", "car"]
Output: ""
```

There is no common prefix.

### My Approach

1. First find the shortest word because the common prefix cannot be longer than the shortest word.
2. Starting from `0`, create possible prefixes from the shortest word.
3. Check whether each prefix is present at the start of every string using `startsWith()`.
4. Keep updating the largest valid prefix.
5. Return the largest common prefix.

### My Solution

```javascript
function longestCommonPrefix(strs) {
    let largestPrfx = "";

    let shortestWord = strs[0];

    for (let i = 0; i < strs.length; i++) {
        if (strs[i].length < shortestWord.length) {
            shortestWord = strs[i];
        }
    }

    for (let i = 0; i <= shortestWord.length; i++) {
        let prefix = shortestWord.substring(0, i);
        let count = 0;

        for (let j = 0; j < strs.length; j++) {
            if (strs[j].startsWith(prefix)) {
                count++;
            }
        }

        if (count === strs.length) {
            largestPrfx = prefix;
        }
    }

    return largestPrfx;
}
```

> **Note:** Your original code had `if (count === 3)`. I changed this to `if (count === strs.length)` so the solution works for any number of strings, not only three.

### Complexity

Let `n` = number of strings and `m` = length of the shortest string.

- **Time:** `O(n × m²)`
  - We generate up to `m` prefixes.
  - For each prefix, we check all `n` strings.
  - `startsWith()` can take up to `O(m)` in the worst case.
- **Space:** `O(m)`
  - Prefix strings are created during the process.

---

## 6. 242. Valid Anagram

**LeetCode:** https://leetcode.com/problems/valid-anagram/description/

### Problem Statement

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`; otherwise return `false`.

Two strings are anagrams when they contain the same characters with the same frequencies, just possibly in a different order.

### Example

```text
Input:  s = "anagram", t = "nagaram"
Output: true
```

Both strings contain exactly the same characters with the same frequencies.

```text
Input:  s = "rat", t = "car"
Output: false
```

The characters are different, so they are not anagrams.

### My Approach

1. If the two strings have different lengths, immediately return `false`.
2. Convert both strings to lowercase arrays.
3. Sort both arrays.
4. Join them back into strings.
5. If both sorted strings are the same, they are anagrams.

### My Solution

```javascript
function isAnagram(s, t) {
    if (s.length !== t.length) {
        return false;
    }

    let sArr = s.toLowerCase().split("");
    let tArr = t.toLowerCase().split("");

    sArr.sort();
    tArr.sort();

    if (sArr.join() !== tArr.join()) {
        return false;
    }

    return true;
}
```

### Complexity

Let `n` = length of the strings.

- **Time:** `O(n log n)`
  - Creating arrays: `O(n)`
  - Sorting: `O(n log n)`
  - Joining/comparison: `O(n)`
  - Overall: `O(n log n)`
- **Space:** `O(n)`
  - Two arrays of size `n` are created.

---

## 7. Largest Odd Number in String

### Problem Statement

Given a string representing a number, find the **largest odd number** that can be obtained by taking a substring from the given number.

The answer must remain in the same order as the original string.

### Example

```text
Input:  str = "504"
Output: "5"
```

```text
Input:  str = "2042"
Output: ""
```

```text
Input:  str = "21042"
Output: "21"
```

### My Approach

- We need to find the largest odd number.
- The number is given as a string.
- We can either use the complete number or remove digits from the end.
- We should find the **last odd digit**.
- Once we find the last odd digit at index `i`, `substring(0, i + 1)` gives the largest odd number.
- We scan from right to left because we want the longest possible prefix ending with an odd digit.

### My Solution

```javascript
function largestOddNum(str) {
    for (let i = str.length - 1; i >= 0; i--) {
        if (str[i] % 2 !== 0) {
            return str.substring(0, i + 1);
        }
    }

    return "";
}
```

### Complexity

Let `n` = length of the string.

- **Time:** `O(n)`
  - In the worst case, we scan the complete string.
- **Space:** `O(n)`
  - `substring()` creates the returned result string.

---

## 8. Valid Palindrome

**LeetCode:** https://leetcode.com/problems/valid-palindrome/description/

### Problem Statement

A string is a palindrome if, after:

1. Converting uppercase letters to lowercase.
2. Removing all non-alphanumeric characters.

the string reads the same forward and backward.

Alphanumeric characters include letters and numbers.

### Example

```text
Input:  s = "A man, a plan, a canal: Panama"
Output: true
```

After removing non-alphanumeric characters and converting to lowercase:

```text
"amanaplanacanalpanama"
```

It reads the same forward and backward.

```text
Input:  s = "race a car"
Output: false
```

### My Approach

1. First remove all non-alphanumeric characters.
2. One way is using a regular expression.
3. Another way is using `if` conditions.
4. A character is alphanumeric if it falls into one of these ranges:

```javascript
(str[i] >= 'a' && str[i] <= 'z') ||
(str[i] >= 'A' && str[i] <= 'Z') ||
(str[i] >= '0' && str[i] <= '9')
```

5. If a character does not fall into these ranges, it can be a space, `@`, `:`, or another non-alphanumeric character, so we skip it.
6. After creating the cleaned string, use the two-pointer approach.
7. Compare the first and last characters, then move both pointers toward the center.
8. If any pair is different, return `false`.

### My Solution

```javascript
function isPalindrome(str) {
    let str2 = "";

    for (let i = 0; i < str.length; i++) {
        if (
            (str[i] >= 'a' && str[i] <= 'z') ||
            (str[i] >= 'A' && str[i] <= 'Z') ||
            (str[i] >= '0' && str[i] <= '9')
        ) {
            str2 += str[i].toLowerCase();
        }
    }

    let i = 0;
    let j = str2.length - 1;

    while (i < j) {
        if (str2[i] !== str2[j]) {
            return false;
        }

        i++;
        j--;
    }

    return true;
}
```

### Complexity

Let `n` = length of the input string.

- **Time:** `O(n)`
  - One pass to create the cleaned string.
  - One pass using two pointers to compare characters.
- **Space:** `O(n)`
  - `str2` stores the cleaned string.

---

## 9. 1221. Split a String in Balanced Strings

[leetcode.com/problems/split-a-string-in-balanced-strings/description](https://leetcode.com/problems/split-a-string-in-balanced-strings/description/)

### Problem Statement

Given a balanced string containing `L` and `R`, split it into the maximum number of balanced substrings.

A balanced string has the same number of `L` and `R`.

### Example

```text
Input:  s = "RLRRLLRLRL"
Output: 4
```

The string can be split into 4 balanced substrings.

```text
Input:  s = "RLRRRLLRLL"
Output: 2
```

### My Approach

Use a balance counter:

- If the character is `R`, increase `balanced`.
- If the character is `L`, decrease `balanced`.
- Whenever `balanced` becomes `0`, we have found one balanced substring.
- Increase the count.

### My Solution

```javascript
function balancedStringSplit(s) {
    let balanced = 0;
    let count = 0;

    for (let i = 0; i < s.length; i++) {
        if (s[i] === 'R') {
            balanced++;
        } else {
            balanced--;
        }

        if (balanced === 0) {
            count++;
        }
    }

    return count;
}
```

### Complexity

Let `n` = length of the string.

- **Time:** `O(n)`
  - We traverse the string once.
- **Space:** `O(1)`
  - Only two variables are used.

---

# Pending Questions

## 1. Isomorphic Strings

https://leetcode.com/problems/isomorphic-strings/description/


# 205. Isomorphic Strings

## Q — Question

Given two strings `s` and `t`, determine if they are **isomorphic**.

### Examples

```text
s = "egg", t = "add" → true
e → a
g → d
```

```text
s = "f11", t = "b23" → false
1 → 2
1 → 3  ❌
```

```text
s = "bar", t = "foo" → false
a → o
r → o  ❌
```

## Conditions

1. **Each character must map to only one different character.**

```text
foo → bar

o → a
o → r  ❌
```

Same character cannot map to different characters.

2. **No two different characters can map to the same character.**

```text
bar → foo

a → o
r → o  ❌
```

Different characters cannot map to the same character.

---

## Approach

Create a `Map` and iterate through the first string.

For every `s[i]`:

* If `s[i]` is **not present** in the map:

  * Check if `t[i]` is **not already present** in `map.values()`.
  * If not present → add `s[i] → t[i]`.
  * If already present → return `false`.
* If `s[i]` is **already present**:

  * Get its mapped value.
  * Compare it with `t[i]`.
  * If they don't match → return `false`.

After the complete iteration, return `true`.

---

## Solution

```javascript
function isIsomorphic(s, t) {

    let map = new Map();

    for (let i = 0; i < s.length; i++) {

        if (!map.has(s[i]) && ![...map.values()].includes(t[i])) {

            map.set(s[i], t[i]);

        } else if (!map.has(s[i]) && [...map.values()].includes(t[i])) {

            return false;

        } else if (map.has(s[i])) {

            let val = map.get(s[i]);

            if (val !== t[i]) {
                return false;
            }
        }
    }

    return true;
}

console.log(isIsomorphic("egg", "add"));      // true
console.log(isIsomorphic("f11", "b23"));      // false
console.log(isIsomorphic("paper", "title"));  // true
console.log(isIsomorphic("bar", "foo"));      // false
```

### Key Idea

```text
s[i] → t[i]

New key?
  ↓
Is value already used?
  ↓
No → Add mapping
Yes → false

Existing key?
  ↓
Mapped value === t[i]?
  ↓
Yes → continue
No  → false
```

## 2. Reverse String II

https://leetcode.com/problems/reverse-string-ii/description/


# 541. Reverse String II

**Difficulty:** Easy

## Q — Question

Given a string `s` and an integer `k`, reverse the **first `k` characters for every `2k` characters** from the start of the string.

### Rules

1. If remaining characters = `2k` → reverse first `k`, leave next `k` unchanged.
2. If remaining characters `< 2k` but `>= k` → reverse first `k`, leave remaining unchanged.
3. If remaining characters `< k` → reverse **all remaining characters**.

### Example 1

```text
Input:  s = "abcdefg", k = 2
Output: "bacdfeg"
```

### Example 2

```text
Input:  s = "abcd", k = 2
Output: "bacd"
```

---

## Approach

### Step 1 — Create a `reverse()` function

Before solving the main problem, understand how to reverse the **complete string or only a subpart** of an array.

We use two pointers `i` and `j` and reverse only from index `i` to `j`.

```javascript
function reverse(arr, i, j) {

    while (i < j) {

        let temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;

        i++;
        j--;
    }

    console.log(arr);
}

reverse(['p','r','i','n','c','e'], 0, 1);
reverse(['p','r','i','n','c','e'], 4, 5);
```

> `reverse(arr, i, j)` → reverse only the elements from `i` to `j`; don't touch the remaining array.

### Step 2 — Solve the actual problem

* Convert string into an array using `split("")`.
* Move through the array in steps of `2 * k`.
* For every block, reverse the first `k` characters.
* Use `Math.min()` to handle both `>= k` and `< k` remaining characters.

```javascript
let start = i;
let end = Math.min(i + k - 1, sArr.length - 1);
```

`Math.min()` ensures that `end` never goes beyond the last index.

---

## Solution

```javascript
function reverseStr(s, k) {

    let sArr = s.split("");

    for (let i = 0; i < sArr.length; i = i + 2 * k) {

        let start = i;
        let end = Math.min(i + k - 1, sArr.length - 1);

        reverse(sArr, start, end);
    }

    let newStr = sArr.join("");

    console.log(newStr);
}


function reverse(arr, i, j) {

    while (i < j) {

        let temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;

        i++;
        j--;
    }
}

reverseStr("abcdefghi", 2);
reverseStr("abcd", 2);
```

## Explanation

For:

```text
s = "abcdefghi"
k = 2
```

We move by `2k = 4`:

```text
abcd | efgh | i
```

Reverse first `k = 2` from each block:

```text
abcd → bacd
efgh → fegh
i    → i
```

Result:

```text
"bacdfeghi"
```

### Key Logic

```javascript
i = i + 2 * k
```

➡️ Move to the next `2k` block.

```javascript
Math.min(i + k - 1, sArr.length - 1)
```

➡️ Reverse first `k` characters, or **all remaining characters if fewer than `k` are left**.

## 3. Group Anagrams

https://leetcode.com/problems/group-anagrams/description/
