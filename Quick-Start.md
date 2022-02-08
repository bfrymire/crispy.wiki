The most basic elements that Crispy needs to function are a TestRunner, TestSuite, and TestCase.

1. Create TestRunner
1. Create TestSuite
1. Add TestSuite to TestRunner
1. Create TestCase
1. Add TestCase to TestSuite
1. Run TestRunner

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