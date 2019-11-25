### ES6 Basics
* Boilerplate code to remember for arrow function:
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