If you save a game as a Scenario when it is already configured to run tests for a particular mod, when a new save from that scenario is created, tests will run automatically on load.

This can be useful to create automatic test runs by launching factorio via the cli: `factorio --load-scenario myMod/TestScenario` will automatically start factorio and run tests.

You can still use the map editor to edit the world: If the world is loaded via the map editor, tests won't automatically run.