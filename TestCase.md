# TestCase(name, func, [struct])

Creates a Test case struct to run assertions.

A `TestCase()` is used to contain the test and the outcome log of the test.

| Argument | Type | Description |
| -- | -- | -- |
| name | String | Unique String to name the test |
| func | Function | Function that runs the test assertion |
| [struct] | Struct | Struct to be passed into `crispyStructUnpack()` |

<br>

## Methods

### .createTestMethod(func)

Turns the passed function into a method variable used for the test.

**Returns:** N/A

| Argument | Type | Description |
| -- | -- | -- |
| func | Function | Function that runs the test assertion |

<br>

### .addLog(log)

Adds a Log to the array of logs.

**Returns:** N/A

| Argument | Type | Description |
| -- | -- | -- |
| log | Struct | Log to add to logs |

<br>

### .clearLogs()

Clears array of Logs.

**Returns:** N/A

| Argument | Type | Description |
| -- | -- | -- |
| None |||

<br>

## Assertion Methods

Assertion methods are meant to be ran from within the `test` method that gets passed to `TestCase()` as the `func` argument.

Each time an assertion method is called for a `TestCase`, a new `crispyLog` is created to record the outcome of the `test` method.

While it is possible to use multiple assertion calls for a single `TestCase`, it is best practice to limit one assertion per `TestCase`.

<br>

### .assertEqual(first, second, [message])

Tests that `first` and `second` are equal.

If `first` and `second` are not the same data type, the assertion fails and logs a message.

**Note:** This method may not work as expected for some data types because it compares if the direct values are equal. In GameMaker, the contents of data types such as arrays or structs cannot be compared using equals _(==)_. This can be tested on your own by running the following:

```gml
show_message("Equal arrays: " + ([] == [] ? "true" : "false"));  // "Equal arrays: false"
show_message("Equal structs: " + ({} == {} ? "true" : "false")); // "Equal structs: false"
```

However, [array_equals()](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Variable_Functions/array_equals.htm) is a built-in function in GameMaker that can check if two arrays are equal. At this point, using [assertTrue()](#asserttrueexpression-message) or [assertFalse()](#assertfalseexpression-message) would be a better assertion method to use for your `TestCase`. There is currently no built-in function for checking if the contents of two structs are equal.

**Returns:** N/A

| Argument | Type | Description |
| -- | -- | -- |
| first | Any | First value for assertion |
| second | Any | Second value for assertion |
| [message] | String | Custom helper text to write to the log on failure |

**Example:**

```gml
new TestCase("test_example", function() {
    var _min = min(50, 5, 10);
    assertEqual(5, _min, "Expected the minimum to be 5.");
});
```

<br>

### .assertNotEqual(first, second, [message])

Tests that `first` and `second` are not equal.

**Note:** See the note above in [assertEqual](#assertequalfirst-second-message).

**Returns:** N/A

| Argument | Type | Description |
| -- | -- | -- |
| first | Any | First value for assertion |
| second | Any | Second value for assertion |
| [message] | String | Custom helper text to write to the log on failure |

**Example:**

```gml
new TestCase("test_example", function() {
    assertEqual(10, "apple", "Expected 10 not to be equal to \"apple\".");
});
```

<br>

### .assertTrue(expression, [message])

Test whether the provided `expression` is true.

The function will first try and coerce the `expression` data type to a boolean. If the data type is unable to be successfully coerced to a boolean, the test fails and logs a message.

**Returns:** N/A

| Argument | Type | Description |
| -- | -- | -- |
| expression | Any | Expression to check |
| [message] | String | Custom helper text to write to the log on failure |

**Example:**

```gml
new TestCase("test_example", function() {
    assertTrue(10 > 2, "Expected 10 > 2 to be true.");
});
```

<br>

### .assertFalse(expression, [message])

Test whether the provided `expression` is false.

The function will first try and coerce the `expression` data type to a boolean. If the data type is unable to be successfully coerced to a boolean, the test fails and logs a message.

**Returns:** N/A

| Argument | Type | Description |
| -- | -- | -- |
| expression | Any | Expression to check |
| [message] | String | Custom helper text to write to the log on failure |

**Example:**

```gml
new TestCase("test_example", function() {
    assertFalse(10 == 3, "Expected 10 == 3 to be false.");
});
```

<br>

### .assertIsNoone(expression, [message])

Test whether the provided `expression` is noone.

**Returns:** N/A

| Argument | Type | Description |
| -- | -- | -- |
| expression | Any | Expression to check |
| [message] | String | Custom helper text to write to the log on failure |

**Example:**

```gml
new TestCase("test_global_surface_is_noone", function() {
    assertIsNoone(global.surf, "Expected global.surf to be noone.");
});
```

<br>

### .assertIsNotNoone(expression, [message])

Test whether the provided `expression` is not noone.

**Returns:** N/A

| Argument | Type | Description |
| -- | -- | -- |
| expression | Any | Expression to check |
| [message] | String | Custom helper text to write to the log on failure |

**Example:**

```gml
new TestCase("test_potion_is_not_near_after_consuming", function() {
    var _player = parent.player;
    var _potion = parent.potion;
    _player.consume(_potion);
    assertIsNoone(instance_nearest(_player.x, _player.y, obj_potion_health), "Expected instance_nearest obj_potion_health to be noone after consuming.");
});
```