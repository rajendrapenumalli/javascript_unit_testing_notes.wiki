## Javascript Unit Testing Frameworks


* **Mocha** : Test framework for javascript and nodejs
* **Chai**  : Assertion Library
* **isthanbul**  : Library for js unit code coverage

* **Enzyme**     : (created by Airbnb)
  * Enzyme is a **_JavaScript Testing utility_** for React that makes it easier to **_assert, manipulate, and traverse_** your React Components’ output.
    * Enzyme works with only react 
    * To Assert, manipulate, and traverse React components (From Airbnb)
    * To render React components and to retrieve specific nodes(you need to focus on Enzyme API)
    * Enzyme helps to simulate user interaction with a component 
    * Refer: https://dzone.com/articles/unit-testing-in-reactjs-using-jest-and-enzyme
* **Jest**     : (used by Facebook ) 
  * Jest acts as a **test runner**, **assertion library**, and **mocking library**.
    * Jest is designed in a generic way to work with any from framework including react..) 
    * offers a set of matchers which makes assertions easy to read 
    * allows us to create mock functions with zero configuration (From Facebook).              
    * offers “snapshot testing” to verify the component rendering result.

***
  
* **Enzyme** and **Jest**
    * Both Jest and Enzyme are specifically designed to test React applications, Jest can be used with any other Javascript app but Enzyme only works with React.
    * Jest can be used without Enzyme to render components and test with snapshots, Enzyme simply adds additional functionality.
    * **_Enzyme can be used without Jest, however Enzyme must be paired with another test runner if Jest is not used_**
    * Jest as the test runner, assertion library, and mocking library
    * Enzyme to provide additional testing utilities to interact with elements

***
* **Nock**      :  HTTP server mocking and expectations library for Node.js
* **Sinon**     :  Mocking Framework 

### Editors`
* Visual Studio Code
* Atom

### Prerequisites: install node js
#### Check if nodejs s already installed? 
$ node --version

#### If not then 
* Navigate to www.nodejs.org/en
* Install latest stable version (LTS)
* Use OS specific installer

### Chai Installation:
$ npm install chai


### Keys items and concepts:
1. npm :   Npm is a package manager through which one can install various packages ( modules ) needed for web development. It’s a CLI tool which gives access to it’s online repository which contains thousands of open-source Node.js projects.
1. Node.js : a JavaScript runtime built on Chrome’s V8 JavaScript engine. 
    Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient.
1. React :  a JavaScript library for building user interfaces
1. Redux :  a JavaScript library developed for maintaining application states
1. Webpack: is a famous JavaScript module bundler.
1. Babel : is a JavaScript compiler next generation JavaScript, today!!!
1. Jest
1. Story Book
1. Story
4. Snapshot testing
5. Shallow Rendering
6. Full Rendering
7. Static Rendering
8. DOM
8. VDOM
8. Specifications
8. Knobs
8. Stories
8. Facker
8. Browser Compatibility
8. Utilities,Configs Seperation
9. Visual Unit Test for React : refer: https://dzone.com/articles/building-a-visual-unit-test-for-react
10. ES5
11. ES6
12. Trans-piling/Compiling
13. Compiling via Gradle
1. SPA Single Page Applications
1. Stateless component
1. Statelfull component
1. Redering
   * In browser
   * Headless rendering using via jsdom 
1. Events (DOM Events)
   * click
   * change
   * keydown
1. Higher-Order Components: (or HOCs) in React are functions that take a component and return a new component, enhancing the original in some way
#### Solid Learning Path
* https://reactjs.org/docs/glossary.html
* Understand JS Basics`
* Create Sample react application from scratch
* Write a Test for the same

#### Online  Play Grounds
* https://plnkr.co/edit/
* https://codepen.io/pen?&editable=true&editors=0010
* https://codesandbox.io/s/new
* https://glitch.com/edit/#!/vintage-cardinal

### Testing types
* Structural
* 





### Sample Project:
* https://github.com/facebook/create-react-app
* https://www.youtube.com/redirect?event=video_description&v=MLTRHc5dk6s&redir_token=eXZ8u7cdV5IwnZMkj8DEUwrqAhF8MTU2NzgyNzk1OUAxNTY3NzQxNTU5&q=http%3A%2F%2Ftraversymedia.com%2Fdownloads%2Fmochatest.zip


### Cheat Sheets
* https://devhints.io/react
* https://devhints.io/es6
* https://devhints.io/enzyme
* https://devhints.io/enzyme@2
* https://devhints.io/redux


### References:
1. https://academind.com/learn/javascript/javascript-testing-introduction/
1. Intro To JavaScript Unit Testing With Mocha JS & Chai: https://www.youtube.com/watch?v=MLTRHc5dk6s
1. www.mochajs.org
2. www.chaijs.com
2. nodejs in 3 hours:  https://www.youtube.com/watch?v=RLtyhwFtXQA
4. https://www.youtube.com/playlist?list=PL4cUxeGkcC9gcy9lrvMJ75z9maRw4byYp
5. code-coverage-with-mocha: https://stackoverflow.com/questions/16633246/code-coverage-with-mocha
6. https://yuriburger.net/2017/12/11/better-together-sonarqube-typescript-and-code-coverage/
7. https://yuriburger.net/2018/06/18/improving-angular-style-and-code-quality/
8. https://blog.jpalardy.com/posts/mocha-and-istanbul-in-5-minute/
9. When should-i-be-writing-snapshot-tests https://medium.com/javascript-in-plain-english/should-i-be-writing-snapshot-tests-47da13a62085
10. https://medium.com/javascript-scene/unit-testing-react-components-aeda9a44aae2
11. https://www.javaspringhibernate.com/javascript-training