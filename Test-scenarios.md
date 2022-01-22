You can create a "test scenario" if you save a game as a scenario, when a particular mod is already selected to be run (from the "tests" window opened in the upper-left corner). When a new save is created from the scenario, tests will run automatically.

You can use still use the _map editor_ (from the main menu) to edit the scenario; tests won't automatically run if the scenario is opened via the map editor.

This can be used to create automatic test runs by launching factorio via the cli: `factorio --load-scenario myMod/TestScenario` will automatically start factorio and run tests.
