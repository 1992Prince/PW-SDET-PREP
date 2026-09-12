# Array Hashing with Map — Interview Questions

## Core Concept

Use a JavaScript `Map` to avoid repeated array searches.

There are two common patterns:

1. **Frequency Map** — `element → frequency`
2. **Lookup / Complement Map** — `element → index`

Both generally achieve **O(n) time** and **O(n) space**.

---

# Pattern 1: Frequency Map

## 1. Find Duplicate Elements in an Array

### Question

Given an array, find all elements that appear more than once. Each duplicate should be returned only once.

**Example**

```javascript
Input:  [1, 2, 3, 2, 4, 5, 1]
Output: [1, 2]
```

### Solution

```javascript
function findDuplicates(arr) {
    let map = new Map();
    let dupArr = [];

    // Count frequency
    for (let i = 0; i < arr.length; i++) {
        if (map.has(arr[i])) {
            map.set(arr[i], map.get(arr[i]) + 1);
        } else {
            map.set(arr[i], 1);
        }
    }

    // Collect duplicates
    for (let [key, value] of map) {
        if (value > 1) {
            dupArr.push(key);
        }
    }

    return dupArr;
}

let arr = [1, 2, 3, 2, 4, 5, 1];

console.log(findDuplicates(arr));
// Output: [1, 2]
```

---

## 2. Print Duplicate Numbers with Their Occurrence Count

### Question

Given an array, print all duplicate numbers along with the number of times they occur.

Only elements with frequency greater than `1` should be printed.

**Example**

```javascript
Input: [1, 2, 3, 2, 4, 5, 1, 1]

Output:
1 --> 3
2 --> 2
```

### Solution

```javascript
function findDuplicatesWithOccurences(arr) {
    let map = new Map();

    // Count frequency
    for (let i = 0; i < arr.length; i++) {
        if (map.has(arr[i])) {
            map.set(arr[i], map.get(arr[i]) + 1);
        } else {
            map.set(arr[i], 1);
        }
    }

    // Print duplicates with count
    for (let [key, value] of map) {
        if (value > 1) {
            console.log(key, "-->", value);
        }
    }
}

let arr = [1, 2, 3, 2, 4, 5, 1, 1];

findDuplicatesWithOccurences(arr);

// Output:
// 1 --> 3
// 2 --> 2
```

---

## 3. Highest Occurring Element in an Array

### Question

Given an array, find the element that occurs the maximum number of times along with its occurrence count.

**Example**

```javascript
Input: [1, 2, 2, 3, 3, 3, 1, 1, 1]

Output: [1, 4]
```

### Solution

```javascript
function highestOccuringElement(arr) {
    let map = new Map();

    // Count frequency
    for (let i = 0; i < arr.length; i++) {
        if (map.has(arr[i])) {
            map.set(arr[i], map.get(arr[i]) + 1);
        } else {
            map.set(arr[i], 1);
        }
    }

    let maxOccuringElement = arr[0];

    // Find highest frequency
    for (let [key, value] of map) {
        if (map.get(maxOccuringElement) < value) {
            maxOccuringElement = key;
        }
    }

    return [maxOccuringElement, map.get(maxOccuringElement)];
}

let arr = [1, 2, 2, 3, 3, 3, 1, 1, 1];

console.log(highestOccuringElement(arr));

// Output: [1, 4]
```

---

## 4. Print the Unique Numbers in an Array

### Question

Given an array, print all elements that occur exactly once.

**Example**

```javascript
Input:  [4, 2, 4, 5, 2, 3]
Output: [5, 3]
```

### Solution

```javascript
function uniqueElementInArr(arr) {
    let map = new Map();

    // Count frequency
    for (let i = 0; i < arr.length; i++) {
        if (map.has(arr[i])) {
            map.set(arr[i], map.get(arr[i]) + 1);
        } else {
            map.set(arr[i], 1);
        }
    }

    let uniqueElesArr = [];

    // Collect elements occurring once
    for (let [key, value] of map) {
        if (value === 1) {
            uniqueElesArr.push(key);
        }
    }

    return uniqueElesArr;
}

let arr = [4, 2, 4, 5, 2, 3];

console.log(uniqueElementInArr(arr));

// Output: [5, 3]
```

---

## Frequency Map — Quick Revision

```text
Array
  ↓
Create Map
  ↓
element → frequency
  ↓
Traverse Map
  ↓
Apply condition
```

Common conditions:

```javascript
value > 1     // Duplicate elements
value === 1   // Unique elements
maximum value // Highest occurring element
```

---

# Pattern 2: Lookup / Complement Map

## 5. Two Sum

### Question

Given an array of integers and a target value, find two numbers whose sum equals the target.

Depending on the question, return either:

- The two elements, or
- The indexes of the two elements.

The same element cannot be used twice.

**Example**

```javascript
Input:
arr = [2, 7, 11, 15]
target = 9

Output:
[0, 1]     // indexes
```

### Key Idea

For every element:

```javascript
complement = target - currentElement
```

Check whether the complement already exists in the `Map`.

The map stores:

```text
element → index
```

If the complement exists, the pair is found.

### Solution

```javascript
function twoSum(arr, target) {
    let map = new Map();

    let arr1 = [];     // Stores the two elements
    let indexes = [];  // Stores the indexes

    for (let i = 0; i < arr.length; i++) {
        let complement = target - arr[i];

        if (!map.has(complement)) {
            map.set(arr[i], i);
        } else {
            arr1.push(arr[i]);
            arr1.push(complement);

            indexes.push(i);
            indexes.push(map.get(complement));
        }
    }

    // If asked to return the elements
    // return arr1;

    // If asked to return the indexes
    return indexes;
}

let arr = [2, 7, 11, 15];

console.log(twoSum(arr, 9));

// Output: [1, 0]
```

### Two Sum — Quick Revision

```text
Array
  ↓
For each element
  ↓
Calculate complement
target - arr[i]
  ↓
Check Map
  ↓
Found → Pair exists
Not found → Store element + index
```

---

# Complexity

| Pattern | Time | Space |
|---|---:|---:|
| Frequency Map | O(n) | O(n) |
| Two Sum / Complement Map | O(n) | O(n) |

### Why?

- Array traversal takes **O(n)**.
- `Map` lookup and insertion are **O(1)** on average.
- The map can contain up to **n** elements, so extra space is **O(n)**.
