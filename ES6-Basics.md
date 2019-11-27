### ES6 Basics
1. var,const,let keywords
2. Arrow functions



#### Arrow Functions

##### 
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


#### References:
1. https://medium.com/better-programming/learning-javascript-arrow-functions-36cce13351c2