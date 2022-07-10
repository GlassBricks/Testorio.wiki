## Remote interface

If a mod is registered with testorio _and_ is selected to be run, the `"testorio"` `remote` interface is available. This may be useful if you want to control test running in your own scripting.

Example usage:

```lua
if remote.testorio then
    local mod_under_test = remote.call("testorio", "modName") 
end
```

---

The following functions are available (other functions are considered internal):

### `modName()`

Gets the name of the mod registered.

### `runTests()`

Starts running tests, if not already running.

### `isRunning()`

Gets whether tests are currently running.

### `getResults()`

Returns a table with the following fields:

- `ran: number`: how many tests were run (so far)
- `passed: number`: how many tests passed
- `faile: numberd`: how many tests failed
- `skippe: numberd`: how many tests were skipped
- `todo: number`: how many tests were marked as todo (skipped)
- `describeBlockErrors: number`: how many describe blocks failed
- `status: string | nil`:
    - `nil` if tests have not yet finished running
    - `"passed"` if all tests passed, and there are no todo tests
    - `"failed"` if any tests failed
    - `"todo"` if all tests passed, but there are todo tests
