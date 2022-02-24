<samp>TestRunner</samp>, <samp>TestSuite</samp>, and <samp>TestCase</samp> all have a <samp>setUp()</samp> and <samp>tearDown()</samp> function that comes with pre-defined instructions. By providing a function, the function will be ran alongside the pre-defined instructions.

<samp><b>setUp([function])</b></samp>
<br>
Provide a function to run during <samp>setUp()</samp>. If anything other than a function is provided, an error message will be thrown.

<samp><b>tearDown([function])</b></samp>
<br>
Provide a function to run during <samp>tearDown()</samp>. If anything other than a function is provided, an error message will be thrown.

```js
// Create TestCase
test_example = new TestCase(function() {
	// The _number variable is defined in the setUp() function
	self.assertEqual(_number, 24);
}, "test_example");

// Define setUp() function
test_example.setUp(function() {
	// Here we're defining a variable to use in our test
	_number = 24;
});

// Define tearDown() function
test_example.tearDown(function() {
	// We can call our _number variable in the tearDown() too
	show_debug_message("Your number is: " + string(_number));
});
```

In the example above, we're able to add instructions to this <samp>TestCase.setUp()</samp> and <samp>TestCase.tearDown()</samp> functions. These functions are very powerful. Notice in the example that we're able to define a variable to the <samp>TestCase</samp> in the <samp>setUp()</samp> function and be able to call upon it in the <samp>TestCase</samp> struct and <samp>tearDown</samp> function. Passing variables in this fashion applies the variables directly to the structure. This could possibly lead to you overwriting variables and breaking the objects. Be careful with these functions.

## Parent Variable

When a TestCase gets added to a TestSuite, or a TestSuite gets added to a TestRunner, it becomes a child of that object. That object can now be accessed through `parent`. This is useful for `setUp` and `tearDown` methods to access that object through the variable `parent`.