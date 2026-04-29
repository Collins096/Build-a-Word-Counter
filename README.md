# 🔤 Character Printer & Word Match Counter (JavaScript)

This project demonstrates two simple JavaScript functions for working with strings and arrays using loops and conditional logic.

## 🚀 Features

- Print each character of a string
- Count how many times a word appears in an array
- Log step-by-step matching process

## 🧠 Functions

### printCharacters(str)
Loops through a string and prints each character.

### getMatchedWordCount(sentence, match)
Loops through an array of words, compares each word to a target, counts matches, and logs progress.

## 💻 Full Code

```js
function printCharacters(str) {
  for (const char of str) {
    console.log(char);
  }
}
printCharacters("hello");

function getMatchedWordCount(sentence, match) {
  let count = 0;
  
  for (const word of sentence) {
    if (word === match) {
      count++;
    }
    console.log(`Checking "${word}" against "${match}" | Running count: ${count}`);
  }
  
  return count;
}

console.log(
  getMatchedWordCount(
    ["I", "really", "really", "really", "like", "to", "code"],
    "really"
  )
);

console.log(
  getMatchedWordCount(
    ["Do", "not", "fear", "the", "dandy", "lion"],
    "dandy"
  )
);

🛠️ Concepts Covered
for...of loops

Arrays and strings

Conditional statements (if)

Counting patterns

Template literals

Debug logging