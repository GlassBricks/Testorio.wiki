If you save a game as a Scenario when it is already configured to run tests for a particular mod, when a new save is created from the scenario, tests will run automatically.

This can be useful to create automatic test runs by launching factorio via the cli: `factorio --load-scenario myMod/TestScenario` will automatically start factorio and run tests.

You can still use the map editor to edit the scenario: if the world is loaded via the map editor, tests won't automatically run.