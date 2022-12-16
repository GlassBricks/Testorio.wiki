You can optionally pass a config table as a second parameter to `require("__testorio__/init")`:

| field                       | Default value      | Description                                                                                                                                                                   |
|-----------------------------|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| show_progress_gui           | true               | Show the in-game progress gui. If disabled, by default test output will be put in chat instead.                                                                               |
| default_timeout             | 3600               | Default timeout for "asynchronous" tests                                                                                                                                      |
| default_ticks_between_tests | 1                  | Default ticks to wait between tests                                                                                                                                           |
| game_speed                  | 1000               | Game speed to set when tests are run. This is only set once at the beginning of a test run.                                                                                   |
| log_to_game                 | !show_progress_gui | If test output should be logged to in-game chat                                                                                                                               |
| log_to_DA                   | true               | If test output should be logged to debugadapter debug console                                                                                                                 |
| log_to_log                  | !log_to_DA         | If test output should be logged to factorio log file                                                                                                                          |
| log_passed_tests            | true               | If passed tests should be shown in test output                                                                                                                                |
| log_skipped_tests           | false              | If skipped tests should be shown in test output                                                                                                                               |
| test_pattern                | none               | If specified, only tests with a path matching the given string pattern are run. Test paths are in the form `(file) > (describe block name) > (more if nested) > (test name)`. |
| tag_whitelist               | none               | A table (list) of string tags. If specified, only tests with all these tags will be run                                                                                       |
| tag_blacklist               | none               | A table (list) of string tags. If specified, tests with any of these tags will be skipped                                                                                     |
| load_luassert               | true               | If luassert will be loaded as globals in tests.                                                                                                                               |
| before_test_run             | none               | A function to call immediately before tests are run                                                                                                                           |
| after_test_run              | none               | A function to call immediately after a test run completes                                                                                                                     |

## See also

- [[Running tests]]
- [[Remote interface]]
