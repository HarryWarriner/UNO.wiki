# Week2 Notes

## Contents
- [Notes from the lectures](#notes-from-the-lectures)
- [Testing the setup](#re-attempting-the-computing-1-exam-in-javascript)
- [My Results (and maybe some notes)](#my-results-(and-maybe-some-notes))

## Notes from the lectures

Ummmmmmm, yeah... nothing of note

## re-attempting the Computing 1 exam in JavaScript

The Computing 1 exam was in python. To get familiar with JavaScript the assignment for this week is to complete the exam in JavaScript. <br>

We need to install the package dependencies for each repository. `npm install`

### Notes from the assignment

When running tests use `console.log("blah blah");` to debug, in order to see the ouputs, manually run the tests using: 
```
    npx mocha
```
To run a specific test use:
```
    npx mocha --grep "Question 3"
```
`--grep` uses a regex match, so it's case sensitive by default.

## My Results (and maybe some notes)

### Question 1

Write a function to find the shortest word from a list of words.

```
Exam_questions.q1.shortest_word = function (word_array) {

    if(word_array == 0){
        return;
    }

    return word_array.reduce(function (accumulator, current_value){
        if (accumulator.length <= current_value.length){
            return accumulator;
        }
        return current_value;
    });


};
```

### Question 2

Write a function to find the sum of all the numerical values in a list that can contain an arbitrary number of arbitrary types

```
Exam_questions.q2.sum_of_numbers = function (array_of_any_type) {

    let sum =0;

   for (let i=0; i < array_of_any_type.length; i++){
    if (typeof array_of_any_type[i] === 'number' && !isNaN(array_of_any_type[i])){
        sum += array_of_any_type[i];
    }
   }
   return sum;

};
```

### Question 3

Write a function that finds the longest palindrome in an array of strings. If there is no palindrome in the input array, the function will return `undefined`. If there are two or more palindromes of the same length, return the first one in the list.

```

Exam_questions.q3.longest_palindrome = function (string_array) {

    let palindrome = undefined;

    for (let i =0; i < string_array.length; i++){
        let word = string_array[i];
        let cleaned = word.replace(/\s+/g,'');
        let reverse_text = cleaned.split('').reverse().join('');

        // console.log(`Input: ${cleaned}, Reversed: ${reverse_text}`);

        if (cleaned == reverse_text){
            if (!palindrome || word.length > palindrome.length){
                palindrome = word;
            }
            
        }       
    }
    console.log(`${palindrome}`)
            return palindrome
    
    


};

```
### Question 4

Write a function that, given two integer inputs a and b (with b ≥ a), returns a list of all the numbers between a and b (a and b included) whose square root is an integer.

```
Exam_questions.q4.perfect_squares = function (a, b) {
        const result =[];

        for (let i=Math.ceil(Math.sqrt(a)); i <= Math.floor(Math.sqrt(b)); i++){
            result.push(i * i);
        }
        console.log(result);
        return result;
};
```

### Question 5

Write a function that, given a list of numbers and an integer returns an object with two keys: "numbers" and "powers".
- The "numbers" property is the input list of numbers,
- The "powers" property is the n-th power of the numbers of the input list.

```
Exam_questions.q5.power_object = function (numbers, exponent) {


    return {
            "numbers": numbers,
            "powers": numbers.map((x) => x ** exponent)
     };
};
```

### Question 6
Write a function that accepts two string as inputs.
 - The second string should be the same as the first
 - but with characters in a different order and have one extra character.
 - The function should return that extra character in this case.
 - and `undefined` for all other inputs.

```
Exam_questions.q6.missing_character = function (short_string, long_string) {

    if (long_string.length !== short_string.length + 1){
        return undefined;
    }

    const short_sorted = short_string.split("").sort().join("");
    console.log(short_sorted);
    const long_sorted = long_string.split("").sort().join("");
    console.log(long_sorted);

    for (let i=0; i < short_sorted.length; i++){
        if(short_sorted[i] !== long_sorted[i]){
            console.log(long_sorted[i])
            return long_sorted[i]
        }
    }

    // If all matched, the extra character must be at the end
    console.log(long_sorted[long_sorted.length-1]);
    return long_sorted[long_sorted.length-1];
};
```

Also write the test functions to practice implementing them.

```

const missing_character = Exam_questions.q6.missing_character;
describe("Question 6", function () {
    
    it(
        "Checking if it can detect a singular change, where the letter is not in the orignal string.",
        function () {
            const short_string = "hello";
            const long_string = "hellon";
            const result = missing_character(short_string, long_string);
            const expected = "n";
            if (!R.equals(result, expected)) {
                throw new Error(
                    `Expected ${expected} instead got ${result}`
                );
            }
        }
    );

    it(
       "Checking if it can detect a singular change, where the letter is repeated.",
        function () {
            const short_string = "hello";
            const long_string = "helloo";
            const result = missing_character(short_string, long_string);
            const expected = "o";
            if (!R.equals(result, expected)) {
                throw new Error(
                    `Expected ${expected} instead got ${result}`
                );
            }
        }
    );

    it(
        "If the two strings differ by more than 1, undefined is returned",
        function () {
            const short_string = "test";
            const long_string = "testtt";
            const result = missing_character(short_string, long_string);
            const expected = undefined;
            if (!R.equals(result, expected)) {
                throw new Error(
                    `Expected ${expected} instead got ${result}`
                );
            }
        }
    );
});

```
### Question 7

Write a function that accepts two integers as an input. The function will return a list of all the numbers n between a and b (a and b included), such that every digit in n is even.

```

Exam_questions.q7.even_digits = function (a, b) {
    const result =[];
    let even_a = 0;
    let even_b = 0;

        if (a % 2 ==0){
            even_a = a;
        }else{
            even_a = a+1;
        }
        if (b % 2 ==0){
            even_b = b;
        }else{
            even_b = b-1;
        }


        for (let i=even_a; i <= even_b; i+=2){
            result.push(i);
        }
        console.log(result);
        return result;
};

```


The test functions:

```
const even_digits = Exam_questions.q7.even_digits;
describe("Question 7", function () {
    it(
        "Check that it only outputs even numbers",
        function () {
            const a = 2;
            const b = 24;
            const result = even_digits(a, b);
            const expected = [2,4,6,8,10,12,14,16,18,20,22,24];
            if (!R.equals(result, expected)) {
                throw new Error(
                    `Expected ${expected} instead got ${result}`
                );
            }
        }
    );
    it(
        "Check that it only outputs even numbers when it starts and ends with odd numbers",
        function () {
            const a = 1;
            const b = 7;
            const result = even_digits(a, b);
            const expected = [2,4,6];
            if (!R.equals(result, expected)) {
                throw new Error(
                    `Expected ${expected} instead got ${result}`
                );
            }
        }
    );
  
});
```