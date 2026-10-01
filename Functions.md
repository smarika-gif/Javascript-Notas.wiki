### Functions

Anonymous Functions
Example:
```javascript
const sum = function(num1, num2){
return num1 + num2;
};
console.log(sum(3, 4));
```
In this example, we have a _const_ variable called _sum_ and we are assigning it an anonymous function that returns the sum of _num1_ and _num2_. We are able to call _sum_ and pass in the numbers **3** and **4** to get the result of **7**.
 
**Arrow Function**
```javascript
const greetings = (name) => {
console.log("Hello, " + name + "!");
};
```
Here we are creating a _const_ variable called _greeting_ and assigning it an anonymous function. Most of the syntax will look familiar to you except for the missing _function_ keyword and the addition of the arrow (**=>**) between the _name_ parameter and the function body. 

* When first learning about functions, you have to wrap the function body in curly braces. But if your function body only contains a single line of code, you can remove the curly braces like this:
```javascript
const greetings = name => console.log("Hello," + name + "!");
```
* It is important to note that removing the parentheses and curly braces for regular function syntax will not work. You will get errors if you tried to do something like this:
```javascript
function greetings name console.log("Hello,"+ name + "!");
```
**Global Scope**
A variable declared in the global scope can be accessed from different parts of the program, including functions and blocks. Global variables can be useful when the same value needs to be used in many places, but using too many of them can cause naming conflicts and make the code more dificult to understand and maintain.
```javascript
let globalVar = "I'm a global variable";

function printGlobalVar(){
console.log(globalVar);
}
printGlobalVar();
```
* In this example, globalVar is declared in the global scope and can be accessed inside the _printGlobalVar_ function. 

**Local Scope**
It on the other hand refers to variables that are only accessible within a function.
Example:

```javascript
function greet() {
let message = "Hello, local scope!";
console.log(message);
}

greet(); // "Hello, local scope!"
// console.log(message); This will throw an error
```
* In this code, _message_ is a local variable within the _greet_ function. It can be used inside the function, but trying to access it outside the function will result in an error.

**Block scope**
It is a concept introduced with the _let_ and _const_ keywords in ES6. A block is any code section within curly braces, {}, such as in _if_ statements, _for_ loops, or _while_ loops. Variables declared with _let_ or _const_ inside a block are only accessible within that block.
Here's an example of block scope:
```javascript
if (true) {
let blockVar ="I'm in a block";
console.log(blockVar); // "I'm in a block"
}
console.log(blockVar); // This will throw an error
```
In this example, _blockVar_ is only accessible within the _if_ block. Trying to access it outside the block will result in an error. 

**Building a Card Counting Assistant**
```javascript
let count = 0;
function cardCounter(card){
 if (card >= 2 && card <= 6) {
  count++;
}
else if (card === 10 || card === "J" || card === "Q" || card === "K" || card === "A") {
  count--;
}
if (count > 0){
  return count + " Bet";
}
else {
   return count + " Hold";
}
}
```