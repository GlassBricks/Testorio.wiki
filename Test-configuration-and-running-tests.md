## Registering tests

To register your mod with Testorio, add this to the end of your control.lua:
```lua
if script.active_mods.testorio then
    require("__testorio__.init")(
      {<list of test files (require paths)>},
      {<test config (optional, see below)>}
    )
end
```

You do _not_ have to add `testorio` as a dependency for your mod.

The test files & setup will only be loaded if both the `testorio` mod is active _and_ your mod is selected for testing.

You should not import test files in "regular" code, as testorio may not be active.

If your tests import files that are not loaded otherwise, make sure this does not affect mod behavior. In general, the only such files should be utilities. You can make sure a file is always loaded by `require`ing it in `control.lua`.

## Running your tests

1. Make sure both `testorio` and your mod/scenario is enabled
2. Open any world/a particular test scenario
3. Click the "tests" button in the upper left corner
4. Select your mod from the list. If you do not see your mod listed, make sure you have added the above snippet to your control.lua, and click "Reload".
5. Click "Reload & Run", or "Run Now" to skip reload.

## Test output
By default, the test output behaves as follows:

A in-game progress gui will appear which includes the test output. If the gui is disabled, the test output will be printed to the chat instead. The test output will also be printed to the factorio log file. If [factorio DebugAdapter](https://github.com/justarandomgeek/vscode-factoriomod-debug) is detected, the output will instead be printed to the debug console with clickable links.

This behavior can be adjusted in the config (see below):
## Test config

You can optionally specify options in a table as a second parameter to `require("__testorio__/init")`:

| field                       | Default value                                        | Description                                                                                                                                                                   |
|-----------------------------|------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| show_progress_gui           | true                                                 | Show the in-game progress gui. If disabled, test output will be put in chat instead.                                                                                          |
| default_timeout             | 3600                                                 | Default timeout for "asynchronous" tests                                                                                                                                      |
| default_ticks_between_tests | 0                                                    | Default ticks to wait between tests                                                                                                                                           |
| game_speed                  | 1000                                                 | game speed to set when tests are run. This is only set once at the beginning of a test run                                                                                    |
| log_level                   | `"debug"` if debugadapter is enabled, else `"basic"` | One of `"basic"`, `"debug"`, or `"trace"`, in increasing verbosity. Controls the level of detail in test output                                                               |
| log_to_game | !show_progress_gui | if test output should be logged to in-game chat |
| log_to_DA | true | if test output should be logged to debugadapter debug console |
| log_to_log | !log_to_DA | if test output should be logged to factorio log file |
| test_pattern                | none                                                 | If specified, only tests with a path matching the given string pattern are run. Test paths are in the form `(file) > (describe block name) > (more if nested) > (test name)`. |
| tag_whitelist               | none                                                 | If specified, only tests with this tag will be run                                                                                                                            |
| tag_blacklist               | none                                                 | If specified, tests with this tag will be skipped                                                                                                                             |
| before_test_run             | none                                                 | A function to call immediately before tests are run. Note that this is also called again if a test that uses `after_mod_reload` or `after_script_reload` is run.              |
| after_test_run              | none                                                 | A function to call immediately after a test run completes, no matter the result.                                                                                              |

