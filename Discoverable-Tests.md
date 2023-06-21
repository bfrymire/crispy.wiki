Unit tests can be organized inside a script, then discovered by a <samp>TestRunner</samp>.

<samp>TestRunner<b>.discover([test_suite=undefined], [script_start_pattern="test\_"])</b></samp>
<br>
Function for discovering individual test functions within scripts, and adds them to a TestSuite.

<b>test_suite</b> (`undefined` by default)
<br>
A <samp>TestSuite</samp> can be passed to this argument to capture the tests.
Discovered functions will be automatically added to the `test_suite`.
If no <samp>TestSuite</samp> is passed into the function, one will be created with the name "\_\_discovered_test_suite\_\_". The suite will be added to the runner that called `discover`.

<b>script_start_pattern</b> (`"test_"` by default)
<br>
String that script functions need to start with in order to be discoverable. Cannot be an empty string.

----

<b>Note:</b>

Test scripts are discovered by checking a range of ID numbers where scripts and their contained functions would be found. There is currently no way in the language to distinct a script from its contained functions. This makes it possible to have the entire script accidentally added as a <samp>TestCase</samp> test.

To prevent this, do not name scripts by the same naming convention when running <samp>TestRunner.discover()</samp>. Remember that by default, <samp>script_name_start</samp> is "test\_", but this value can be manually changed each time <samp>discover()</samp> is ran.

----