### Jest
* Jest is a feature-rich JavaScript test framework running on Node.js

#### Create project from scratch and Install jest and chai 
```
mkdir testproject
cd testproject
mkdir test
cd test
touch module.test.js
npm init
npm install jest --save
npm install chai --save
```
### package.json contents looks like below:
```
{
  "name": "jestpractice",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "jest"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "chai": "^4.2.0",
    "jest": "^24.9.0"
  }
}

```

### Edit and add following content to  module.test.js file
##### Using normal testsuite/testcase function 
```
var assert = require('assert');
describe('Project Descript',function(){
describe("1-Test Suite Description",function(){
    it('1-testcase description',function(){
        assert.equal(1,1);        
    })

    it('2-testcase description',function(){
        assert.equal(1,1);        
    })


    it('3-testcase description',function(){
        assert.equal(1,1);        
    })


    it('4-testcase description',function(){
        assert.equal(1,1);        
    })

});

});
```

##### Using arrow testsuite/testcase function 

```
var assert = require('assert');
describe('Project Description',() =>{
describe("1-Test Suite Description",() =>{

    it('1-testcase description',()=> {
        assert.equal(1,1);        
    })

    it('2-testcase description',()=>{
        assert.equal(1,1);        
    })


    it('3-testcase description',()=>{
        assert.equal(1,1);        
    })


    it('4-testcase description',()=>{
        assert.equal(1,1);        
    })

});

});
```
### Run test using following command
```
npm test

or
npm test -- --grep "<filter string that match testcase>"
```
### Sample output will be like below
```
rajendra@1234:~/Desktop/testproject/test$ npm test

> testproject@1.0.0 test /home/rajendra/Desktop/testproject
> mocha
  Project Description
    1-Test Suite Description
      ✓ 1-testcase description
      ✓ 2-testcase description
      ✓ 3-testcase description
      ✓ 4-testcase description
  4 passing (6ms)
```

### To read documentation about module use following commands
```
* npm home jest
* npm home chai
```

### Cheatsheets
* https://javascript.info/
* https://htmlcheatsheet.com/js/
* https://devhints.io/jest

### References
* mocking-api-requests-with-jest: https://medium.com/@lucaspenzeymoog/mocking-api-requests-with-jest-452ca2a8c7d7​
* https://codeburst.io/how-to-test-javascript-with-mocha-the-basics-80132324752e


### References:
1. 3 Things I learned from Testing in JavaScript” by Moon https://link.medium.com/AP45hlLsz1
2. Testing React Components with Jest and Enzyme- In Depth:  https://blog.bitsrc.io/how-to-test-react-components-with-jest-and-enzyme-in-depth-145fcd06b90