# Q - Check if a string contains only digits (Validate Numeric String)

### Examples

```text
"123456"  -> true
"123a56"  -> false
"12 34"   -> false
""         -> false
```

---

## Approach 1 - Using Array

```javascript
function validateDigits(str){
  
  
   let count = 0;
   
   for(let char of str){
      if(char < '0' || char > '9'){
          console.log(str," - not only digits");
          return;
      }
   }
   
   console.log(str, " - contains only digits");
   
   
}

validateDigits("123456");
validateDigits("123456@");
validateDigits("1234 56");
validateDigits("12a3456");
here empty string will not give corrent result


function isDigits(str) {
    if (str.length === 0) return false;

    const digits = ['0','1','2','3','4','5','6','7','8','9'];

    for (const ch of str) {
        if (!digits.includes(ch)) {
            return false;
        }
    }

    return true;
}

isDigits('12345')     // true
isDigits('123a45')    // false
isDigits('12 34')     // false
isDigits('')          // false
```

### Explanation

- Store all digits in an array.
- Check every character using `includes()`.
- If any character is not a digit, return `false`.
- If all characters are digits, return `true`.

---

## Approach 2 - Using Regular Expression (Recommended)

### Regex

```javascript
/^[0-9]+$/
```

### Explanation

- `^` → Start of string
- `[0-9]` → Any digit
- `+` → One or more digits
- `$` → End of string

Meaning:

> String should contain only digits from start to end.

### Code

```javascript
function validateDigits(str) {

    const regex = /^[0-9]+$/;

    return regex.test(str);
}

console.log(validateDigits("123456"));
console.log(validateDigits("1234a56"));
console.log(validateDigits("123456b"));
console.log(validateDigits("a123456"));
```

### Output

```text
true
false
false
false
```

---

## Note about `typeof`

Always compare `typeof` with a string.

```javascript
typeof num === "number";
typeof str === "string";
typeof isActive === "boolean";
typeof value === "undefined";
typeof obj === "object";
```

```javascript
typeof null === "object"; // true
```

> `null` is a primitive value, but JavaScript returns `"object"` because of a legacy behavior.

---

# Q - Check whether each character in a word is a vowel or consonant

### Examples

```text
Input : "hello"

Output:
h --> consonant
e --> vowel
l --> consonant
l --> consonant
o --> vowel
```

---

## Approach

```javascript
function validateVowelConsonant(str) {

    const vowels = ['a', 'e', 'i', 'o', 'u'];

    for (const char of str) {

        if (vowels.includes(char.toLowerCase())) {
            console.log(char, "--> vowel");
        } else {
            console.log(char, "--> consonant");
        }

    }
}

validateVowelConsonant("hello");
```

### Explanation

- Store vowels in an array.
- Convert each character to lowercase.
- Use `includes()` to check whether it's a vowel.
- Otherwise print consonant.

> Don't use `console.log(validateVowelConsonant("hello"))` because the function doesn't return anything.

---

# Q - Remove duplicate words from a sentence

### Examples

```text
Input:
"this is is a a test test"

Output:
"this is a test"
```

---

## Approach

```javascript

function removeDuplicateWords(str){
  
    let strArr = str.split(" ");
    let set = new Set(strArr);
  
    strArr = [...set];
  
    let newStr = strArr.join(" ");
  
    return newStr;
  
}

console.log(removeDuplicateWords("this is is a a test test"));

or

function removeDuplicateWords(sentence) {

    let words = sentence.split(" ");
    let uniqueWords = [];

    for (const word of words) {
        if (!uniqueWords.includes(word)) {
            uniqueWords.push(word);
        }
    }

    return uniqueWords.join(" ");
}

console.log(removeDuplicateWords("this is is a a test test"));
```

### Explanation

- Split the sentence into words.
- Store only unique words.
- Join them back into a sentence.

---

# Q - Count word frequency in a sentence

### Examples

```text
Input:
"apple mango apple orange mango apple"

Output:
{
  apple: 3,
  mango: 2,
  orange: 1
}
```

---

## Approach

```javascript
function wordFrequency(str){
  
    let strArr = str.split(" ");
    let map = new Map();
  
    for(let word of strArr){
        if(map.has(word)){
            map.set(word, map.get(word)+1);
        }else{
            map.set(word,1);
        }
    }
  
    for(let [key,val] of map){
        console.log(`${key} ==> ${val}`);
    }
  
}

wordFrequency("apple mango apple orange mango apple");

#or

function wordFrequency(sentence) {

    const words = sentence.split(" ");
    const freq = {};

    for (const word of words) {
        freq[word] = (freq[word] || 0) + 1;
    }

    return freq;
}

console.log(wordFrequency("apple mango apple orange mango apple"));
```

### Explanation

- Split the sentence into words.
- Use an object to store counts.
- Increase the count for every occurrence.

---

# Q - Find the first repeated word in a sentence

### Examples

```text
Input:
"cat dog bird dog cat"

Output:
dog
```

```text
Input:
"one two three"

Output:
No repeated word
```

---

## Approach

```javascript
function firstRepeatingStr(str) {

    let strArr = str.split(" ");
    let map = new Map();

    for (let word of strArr) {
        if (map.has(word)) {
            console.log("First repeating word is:", word);
            return word;
        } else {
            map.set(word, 1);
        }
    }

    console.log("No repeating word found");
    return null;
}

firstRepeatingStr("cat dog bird dog cat");
```

### Explanation

- Split the sentence into words.
- Store visited words in a `Set`.
- If a word already exists in the `Set`, return it immediately.
- If no repeated word is found, return `"No repeated word"`.
