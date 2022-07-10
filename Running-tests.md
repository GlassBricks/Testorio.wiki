## Registering tests

To register your mod with Testorio, add this to the end of your control.lua:

```lua
if script.active_mods.testorio then
    require("__testorio__.init")(
      {<list of test files (require paths)>},
      {<test config (optional, see the corresponding wiki page)>}
    )
end
```

You do _not_ have to add `testorio` as a dependency of your mod.

The test files will only be loaded if both the `testorio` mod is active _and_ your mod is selected for testing. You should not import test files in "regular" code, as testorio may not be active.

If your import files in your tests that are not loaded otherwise, make sure this does not affect mod behavior, or you may run into inconsistencies. You can make sure a file is always loaded by `require`ing it in `control.lua`.

## Running tests

1. Make sure both `testorio` and your mod is enabled
2. Open/create a world/scenario
3. Click the "tests" button in the upper left corner, and select your mod from the list. If you do not see your mod listed, make sure you have added the above snippet to your `control.lua`.
4. Click "Run"

## Test output

By default, an in-game gui will appear which displays the test output. If the gui is disabled, by default the test output will be printed to the chat instead. The test output will also be printed to the factorio log file. If [factorio DebugAdapter](https://github.com/justarandomgeek/vscode-factoriomod-debug) is detected, the output will instead be printed to the debug console with clickable links.

This behavior can be adjusted in the [[test run config|Test run config]].

## Rerunning tests

You can rerun tests by clicking the "Reload & Run" button in the config gui, after tests have finished. This will add "no_rerun" to the tag blacklist, so you can exclude tests that cannot be rerun (e.g. if it interacts with the world in a non-resettable way).

## See also

- [[Test run config]]
- [[Test scenarios]]
