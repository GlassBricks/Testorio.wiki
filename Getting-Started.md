## Quickstart

1. Add one or more test files to your mod, like below:

```lua
-- my-first-test.lua
test("Hello, World!", function()
    assert.not_equal("Hello", "World")
    assert.are_equal(game.surfaces[1].name, "nauvis")
end)
```

2. Add the following to the bottom of your `control.lua`:

```lua
if script.active_mods.testorio then
    require("__testorio__.init")({"my-first-test"}) -- a list of test files (require paths)
end
```

3. Open factorio and download the mod `Testorio`
4. Open or create any world
5. Click the "Tests" button in the top left corner, and select your mod
6. Click "Run Now"

Happy testing!

**See the sidebar for pages with more details.**
