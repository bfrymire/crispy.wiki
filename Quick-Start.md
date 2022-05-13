The most basic elements that Crispy needs to function are a TestRunner, TestSuite, and TestCase.

1. Create TestRunner
1. Create TestSuite
1. Add TestSuite to TestRunner
1. Create TestCase
1. Add TestCase to TestSuite
1. Run TestRunner

Create a new object that will be your test object to hold the Crispy tests.

In the Create Event, add the following code:

```gml
// Create TestRunner
runner = new TestRunner("runner");

// Create TestSuite
suite = new TestSuite("suite");

// Add TestSuite to TestRunner
runner.addTestSuite(suite);

// Create TestCase
test_sum = new TestCase("test_sum", function() {
	var _sum = 2 + 3;
	assertEqual(_sum, 5);
});

// Add TestCase to TestSuite
suite.addTestCase(test_sum);

// Run TestRunner
runner.run();
```

This will create and run the tests. You'll see the outcome of the test in the GameMaker Output Window. The test object can be destroyed after you're done with it as long as the tests have been cleaned up successfully during their `tearDown` method if needed. Crispy is safe to be [Garbage Collected](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Garbage_Collection/Garbage_Collection.htm).