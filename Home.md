### JavascriptNotas Wiki!

A Symbol is a special type of value in JavaScript that is always unique and cannot be changed. It's often used to create unique labels or identifiers for properties:
```javascript
Symbol('mySymbol');
```
 BigInt is used for very large numbers that exceed the limit of the Number type: 1234567890123456789012345678901234567890n; In this example, we create a BigInt by adding n at the end of a very large number.

```javascript
const name="Alice";
const greeting=`Hello,${name}!";

console.log(greeting);
```
Result: Hello, Alice!"
* Notice the use of backticks instead of single or double quotes. The ${name} syntax is an example of string interpolation, where the value of the variable name is directly inserted into the string.
For instance, you might use charCodeAt() to check if a character is uppercase, lowercase, or a digit by comparing its ASCII value.

On the other hand, fromCharCode() can be used to dynamically generate characters from their ASCII codes. While charCodeAt() helps you retrive the numeric code of a character, the fromCharCode() method allows you to do the opposite: convert a UTF-16 code unit (which matches ASCII for basic characters) into its corresponding charcter.

```javascript
let greeting="Hello,world!";
```
In this case, there are spaces before and after the visible text, Hello,world!.

The trim() method is the most commonly used way to remove whitespace from both the beginning and the end of a string.
Sometimes, you may only want to remove whitespace from either the begninning or the end of a string, but not both. This is where trimStart() and trimEnd() come in.

### The Ternary Operator
The ternary operator is a compact way to write simple if/else statements. It has three parts: a condition, a result if the condition is true, and a result if it is false. Here's the basic syntax:
```javascript
condition ? expressionIfTrue : expressionIfFalse;
```


```javascript

const temperature = 30;
const weather = temperature > 25 ?'sunny' : 'cool'

```

### What is the Math Object in JavaScript, and What are some common methods?
* Math.random(): method generates a random floating-point number between 0(inclusive) and 1(exclusive). This means the possible output can be 0, but it will never actually reach 1.
Formula:
```javascript
const randomNumber = Math.floor(Math.random() * 5) + 1;
```

* Math.min() and Math.max():  both take a set of numbers and return the minimum and maximum value, respectively.
* If you wanted to round numbers up or down to the nearest whole integer, you could use the Math.ceil()[only rounds numbers up] and Math.floor()[only rounds numbers down] methods.
* Math.round(): is the hybrid of Math.ceil() and Math.floor(). It rounds a number to its nearest integer, taking the decimal point into account.
* Math.trunc(): removes the decimal part of a number, returing only the integer portion, without rounding.
* If you need to get the square root or cube root of a number, you can use the Math.sqrt() and Math.cbrt() methods respectively.

### NaN = Not a Number
Example:
```javascript
let result = 0/0;
console.log(result);
```
Resut: NaN

In this case, dividing zero by zero is mathematically undefined, so JavaScript returns NaN. One peculiar property of NaN is that its not equal anything, including itself:
```javascript
console.log(NaN === NaN);
```
Result: false

The is **NaN()** function property is used to determine whether a value is NaN or not. However, its important to understand how isNaN() works, as it can sometimes produce unexpected results. Here's how isNaN() behaves:

```javascript
console.log(isNaN(Nan));            //true
console.log(isNaN(underfined));     //true
console.log(isNaN({}));             //true

console.log(isNaN(true));           //false
console.log(isNaN(null));           //false
console.log(isNaN(37));             //false

console.log(isNaN("37"));           //false: "37" is converted to 37
console.log(isNaN("37.37"));        //false: "37.37" is converted to 37
console.log(isNaN(""));             // false: empty string is converted to 0
console.log(isNaN(" "));            //false: string with a space is converted to 0
console.log(isNaN("blabla"));       //true: "blabla" is not a number
```
### parseFloat() and parseInt() Methods

**parseFloat()**: This method parses a string argument and returns a floating-point number. It's designed to extract a number from the beginning of a string, even if the string contains non-numeric characters later on. Here's how parseFloat() works:

```javascript     
                                       //Results
console.log(parseFloat("3.14"));       // 3.14
console.log(parseFloat("3.14 abc"));   // 3.14
console.log(parseFloat("3.14.5"));     // 3.14
console.log(parseFloat("abc 3.14"));   // NaN
```
**parseInt()**: stops parsing at the first non-digit it encounters. Foor floating-point numbers, it returns only the integer part. If it can't find a valid integer at the start of the string, it returns NaN.

* Both methods ignore leading whitespace.
* They handle plus and minus sign at the beginning of the string.



