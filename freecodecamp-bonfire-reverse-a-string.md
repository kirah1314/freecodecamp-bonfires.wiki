![](http://caitlinreid.com.au/wp-content/uploads/2013/02/desserts-spelled-backwards.jpg)
## Wiki for FreeCodeCamp Bonfire: Reverse A String 

`Note all comments are my own opinions`

### Bonfire Instructions - Provided by FreeCodeCamp

**Objective:** Reverse the provided string.

You may need to turn the string into an array before you can reverse it.

Your result must be a string.

Remember to use Read-Search-Ask if you get stuck. Write your own code.

Here are some helpful links:
* [Global String Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
* [String.split()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)
* [Array.reverse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reverse)
* [Array.join()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)

### Additional Resources
It's a good idea to always start by reading the helpful links from FreeCodeCamp (FCC). In general, the helpful links are the methods to use in solving the bonfire. Here are a few other helpful resources I've used:
* [w3schools](http://www.w3schools.com/jsref/jsref_reverse.asp) - I find their language easier to understand for beginners 
* [devdocs](http://devdocs.io/javascript/global_objects/array/reverse) - similar to Mozilla but less clutter
* [repl.it](https://repl.it/) - used as a JavaScript console so you can `console.log()` to your hearts desire
* [eloquent javascript](http://eloquentjavascript.net/) - recommended JavaScript book by just about everyone

### My Approach
Always keep in mind what is our bonfire objective: **reverse a string**. Let's go through the starting default codes:
```js
function reverseString(str) {
  return str;
}

reverseString("hello");
```
`function reverseString(str)` - we know we're dealing with a function named `reverseString` which takes 1 parameter named `str`

`return str;` - the return statement is used to compute a value or result

`reverseString("hello");` - here we see the function invoking or calling a string argument "hello" 

**If you're new to programming then you might be wondering what does this all mean? How does this all come together?**
Let me break this down and explain:
* Instead of `reverseString` and `str`, FCC could use `myFunction` and `words` so don't worry about the actual name itself. The function and parameter names do not affect how we approach or solve the bonfire. However FCC bonfires require the original function names to pass all the tests so do not change the default function names. 
* Click the Run tests green button and we'll see the bonfire has 4 requirements. This is important to know because we're not just trying to reverse "hello", we will have to reverse 3 strings. Bonfire test requirements:
    1. return a string
    2. "hello" becomes "olleh"
    3. "Howdy" becomes "ydwoH"
    4. "Greetings from Earth" becomes "htraE morf sgniteerG" 
* When we click the Run tests green button, "hello" appears on the black console below the Reset button. "hello" appears because the function was executed and the `return` statement returned the value of `str`
* `str` is actually a variable for the string "hello", this is important because if we change "hello" to "reverse this string" (keep the quotes) or any string and we click the Run tests green button, the black console will show whatever is between those quotes `"    "`. 
* Remember our bonfire objective? That's right, we have to reverse a string. Now let's think about it, if `str` is a variable for the string "hello", it becomes clear that we just have to reverse `str`. The string can be anything and we will reverse it by reversing `str`.

### Solution
**SPOILER: Here I will go through the bonfire step-by-step on how to solve so if you prefer to solve it by yourself then stop here.**

FCC gave us a hint for this bonfire: _You may need to turn the string into an array before you can reverse it._

How do we turn a string into an array? We can use the `split()` method like this:

```js
return str.split(); // console output ["hello"]
```

Now that it's an array, we can reverse it by using the `reverse()` method like this:

```js
return str.split().reverse(); // console output ["hello"]
```

Click the Run tests button and we'll see "hello" appears on the console...why didn't "hello" get reversed? Let's take a look at how the `reverse()` method works with this example:

```js
var myArray = ['one', 'two', 'three']; // this is an array with 3 elements
myArray.reverse(); // console output ['three', 'two', 'one']
```

Using the same example, this is how our codes will look like:

```js
var myArray = ['hello']; // this is an array with 1 element
myArray.reverse(); // console output ['hello']
```

Notice the difference? `Reverse()` method reverses an array based on the elements so we have to split `str` into an array of characters before we could reverse it by adding `''` (also known as an empty string) to `split()` method's parameter. From Mozilla:
>If separator is an empty string, str is converted to an array of characters.

Now our new code looks like this:

```js
return str.split('').reverse(); // console output [ 'o', 'l', 'l', 'e', 'h' ]
```

Our final step is to turn `str` back into a string as required by the bonfire. We can use the `join()` method like this: 

```js
return str.split('').reverse().join(''); // console output olleh
```

If we use `return str.split('').reverse().join();` instead then the output is a string of characters separated by commas: `o,l,l,e,h` which is not what we want so just like the `split()` method, we add `''` to the `join()` method's parameter. 

### Conclusion
This bonfire is not a difficult bonfire but some campers over-complicate it by creating a new function, trying to reverse all 3 of the strings at the same time, writing their codes outside of the `reverseString` function, etc. In fact, the solution is provided by Mozilla on the `split()` method page. [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)

The methods we learn on this bonfire will be helpful in future bonfires so it really helps to understand them. Here's a few more information about these methods:
* The `split()` method is a string method that _only_ works for strings 
* The `reverse()` method is an array method that _only_ works for arrays
* The `join()` method is an array method that _only_ works for arrays

Comments? Suggestions? Questions? Message me on FCC @kirah1314 good luck and happy coding!