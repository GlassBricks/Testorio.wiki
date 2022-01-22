You can optionally specify test run config in a table as a second parameter to `require("__testorio__/init")`:

| field                       | Default value                                        | Description                                                                                                                                                                   |
|-----------------------------|------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| show_progress_gui           | true                                                 | Show the in-game progress gui. If disabled, by default test output will be put in chat instead.                                                                               |
| default_timeout             | 3600                                                 | Default timeout for "asynchronous" tests                                                                                                                                      |
| default_ticks_between_tests | 1                                                    | Default ticks to wait between tests                                                                                                                                           |
| game_speed                  | 1000                                                 | game speed to set when tests are run. This is only set once at the beginning of a test run.                                                                                   |
| log_level                   | `"debug"` if DebugAdapter is enabled, else `"basic"` | One of `"basic"`, `"debug"`, or `"trace"`, in increasing verbosity. Controls the level of detail in test output.                                                              |
| log_to_game                 | !show_progress_gui                                   | if test output should be logged to in-game chat                                                                                                                               |
| log_to_DA                   | true                                                 | if test output should be logged to debugadapter debug console                                                                                                                 |
| log_to_log                  | !log_to_DA                                           | if test output should be logged to factorio log file                                                                                                                          |
| test_pattern                | none                                                 | If specified, only tests with a path matching the given string pattern are run. Test paths are in the form `(file) > (describe block name) > (more if nested) > (test name)`. |
| tag_whitelist               | none                                                 | If specified, only tests with this tag will be run                                                                                                                            |
| tag_blacklist               | none                                                 | If specified, tests with this tag will be skipped                                                                                                                             |
| before_test_run             | none                                                 | A function to call immediately before tests are run. Note that this is also called again if a test that uses `after_mod_reload` or `after_script_reload` is run.              |
| after_test_run              | none                                                 | A function to call immediately after a test run completes, no matter the result.                                                                                              |

## See also

- [[Running tests]]
