# TestRunner(name, [struct])

`TestRunner()` is a constructor that creates a runner that orchestrates the encapsulated TestSuites and TestCases to run their processes to perform the tests and display the outcome of the tests.

| Argument | Type | Description |
| -- | -- | -- |
| name | String | Unique String to name the runner|
| [struct] | Struct | Struct to be passed into `crispyStructUnpack()` |

<br>

## Methods

### .addLog(log)

Adds a Log to the array of logs.

**Returns:** N/A

| Argument | Type | Description |
| ---- | ---- | ---- |
| log | Struct | crispyLog struct to add to captured logs |

<br>

### .captureLogs(inst)

Adds a Log to the array of logs.

**Returns:** N/A

| Argument | Type | Description |
| ---- | ---- | ---- |
| log | Struct | crispyLog struct to add to captured logs |

<br>

