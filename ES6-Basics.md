### ES6 Basics

#### Arrow Functions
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
          const squareNumber = (n) => { return(n*n) };

          const squareNumber = n => { return(n*n) };

      ```
   1. If your function has one statement in the body, remove the curly braces and do not bother with the return keyword.

       ```
         const squareNumber = n => { (n*n) };
      ```


#### References:
1. https://medium.com/better-programming/learning-javascript-arrow-functions-36cce13351c2