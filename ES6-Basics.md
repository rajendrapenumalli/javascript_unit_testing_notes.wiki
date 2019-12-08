### ES6 Basics
1. Primitive Types
1. var,const,let keywords and Variable scopes
1. Arrow functions
1. Promises


#### 1. Primitive Types
* Node.js includes following primitive types:
  * String
  * Number
  * Boolean
  * Undefined
  * Null
  * RegExp
* Everything else is an object in Node.js.
#### Scopes in Java Script
    1. Global
    2. Function
    3. Block Scope 

#### 1. var,const,let keywords
* var: legacy way to create variables in JavaScript
    * function scoped
    * undefined when accessing a variable before it's declared

* let: new way to create variables in JavaScript (ES6)
    * block scoped
    * ReferenceError when accessing a variable before it's declared

* const:new way to create variables in JavaScript (ES6)
    * block scoped
    * ReferenceError when accessing a variable before it's declared
  can't be reassigned
```
var declaration;
console.log(declaration); // undefined
declaration = 'This is an initialization';


let declaration;
console.log(declaration); // undefined
declaration = 'This is an initialization';


const constnat="define Constant Value"; // Declaration and initialization must happen in same time and remains constant throught out the project thereafter
console.log(constnat); 
```

#### 2. Arrow Functions
![Arrowfunction](https://github.com/rajendrapenumalli/javascript_unit_testing_notes/blob/master/arrowfunction.png)
* These functions two major benefits:
  *  Very clean concise syntax
  *  More intuitive scoping and this binding.

##### Arrow Function Basic Syntax
* The core structure looks like this:
* A list of arguments within parenthesis, followed by a 'fat arrow' (=>), followed by a function body.
```
(argument1, argument2, ... argumentN) => {
  // function body
}
```
##### Arrow Function Advanced Syntax
```
(name, description) => {name: name, description: description};
```
###### ES5 Sample function to convert into ES6 
```
function calcSquare(n) {
   let result = n ** 2;
   return result;
}
```

* Boilerplate code to remember for an arrow function:
```
  const functionName = () => {};
```
   1. If your function is anonymous, skip the variable assignment.
      ```
           () => {};
      ```
   1. If your function has one parameter, remove the parentheses.
      ```
          const calcSquare = (n) => { return(n**2) };

          const calcSquare = n => { return(n**2) };

      ```
   1. If your function has one statement in the body, remove the curly braces and do not bother with the return keyword.

       ```
         const calcSquare = n => { (n**2) };

      ```

***


### 3. Promises
* The Promise object represents the eventual completion (or failure) of an asynchronous operation, and its resulting value.
* In JavaScript a promise is an object which gives out a value sometime in the future. 
* It may return a successful output or give us the error result, but it won’t stop the execution of the program midway.
* Promises contain three states:
  * Fulfilled
  * Rejected
  * Pending


* **syntax**
  ```
  new Promise(executor);
  ```

#### References:
1. https://medium.com/better-programming/learning-javascript-arrow-functions-36cce13351c2
2. https://zendev.com/2018/10/01/javascript-arrow-functions-how-why-when.html