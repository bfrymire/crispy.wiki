| Function | Checks that |
|--|--|
| `assertEqual(a, b)` | `a == b` |
| `assertNotEqual(a, b)` | `a != b` |
| `assertTrue(x)` | `bool(x) == true` |
| `assertFalse(x)` | `bool(x) == false` |
| `assertIsNoone(x)` | `x == -4` |
| `assertIsNotNoone(x)` | `x != -4` |
| `assertIsUndefined(x)` | `is_undefined(x)` |
| `assertIsNotUndefined(x)` | `!is_undefined(x)` |

<samp><b>assertEqual(first, second, [msg=undefined])</b></samp>
<br>
<samp><b>assertNotEqual(first, second, [msg=undefined])</b></samp>
<br>
<samp>assertEqual</samp> will check if <samp>first</samp> and <samp>second</samp> are the same type. If they are not, the test will immediately fail and log an error message. If they are the same type, the test checks whether or not <samp>first</samp> and <samp>second</samp> are equal based on the function name.

<samp><b>assertTrue(expr, [msg=undefined])</b></samp>
<br>
<samp><b>assertFalse(expr, [msg=undefined])</b></samp>
<br>
<samp>assertTrue</samp> will try and convert <samp>expr</samp> into a boolean value. If it's unable to do so, the test will immediately fail and log an error message. After successfully converting the <samp>expr</samp>, the test checks whether or not <samp>bool(expr)</samp> is true based on the function name.

<samp><b>assertIsNoone(expr, [msg=undefined])</b></samp>
<br>
<samp><b>assertIsNotNoone(expr, [msg=undefined])</b></samp>
<br>
The keyword <samp>noone</samp> has a value of -4. Checks whether or not <samp>expr</samp> is -4 based on the function name.

<samp><b>assertIsUndefined(expr, [msg=undefined])</b></samp>
<br>
<samp><b>assertIsNotUndefined(expr, [msg=undefined])</b></samp>
<br>
Checks whether or not <samp>expr</samp> is undefined based on the function name.