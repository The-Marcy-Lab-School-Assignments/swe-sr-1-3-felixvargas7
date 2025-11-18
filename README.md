# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

According to MDN, the `findIndex()` method of `Array` instances returns the index of the first element in an array that satisfies the provided testing function. The `indexOf()` method of `Array` instances refers to the returning of the first index at which a given element can be found in the array, return -1 if it is not present.

The key distinction between these two methods is that `findIndex()` actively looks for a **condition** for the first **element** in a array, and it only returns that index, whereas `indexOf()` simply searches for a given element that is present and returns that index. Both however return -1 if their test does not end up referencing anything.

Consider the following examples:
```js
const fruits = ["apple", "pear", "bananas", "mango", "strawberry"];

const shortFruit = ((fruit) => fruit.length < 5);
console.log(fruits(findIndexOf(fruits))); // Expected output: 1
```

```js
const fruits = ["apple", "pear", "bananas", "mango", "strawberry"];

console.log(fruits.findIndex("banana")); // Expected output: 2
```

Above we have two identical `fruits` arrays. For the first `fruits` array, we utilize `findIndexOf()` to find a element that *passes* a specific condition, in this case being the element with the length of less than 5. Since `"pear"` is the only fruit that passes this test, we return the index of that fruit, being 1. The second `fruits` array is simply using `findIndex()` to search for the index of a given element, in this case `banana`. After it find that element, it will return its index, which is 2.