## Quickstart

1. Add one or more test file to your mod, like below:
```lua
-- my-first-test.lua
test("Hello, World!", function()
    assert.not_equal("Hello", "World")
    assert.are_equal(game.surfaces[1].name, "nauvis")
end)
```
2. Add this to the bottom of your control.lua:
```lua
if script.active_mods.testorio then
    require("__testorio__.init")({"my-first-test"}) -- a list of test files (require paths)
end
```
3. Open factorio and download testorio from the mod portal
4. Open/create any save:
- Click the "Tests" button in the top left corner
- Select your mod
- Click "Run Tests"

Happy testing!

## Also see

- [Defining tests](Defining tests)
- [Test configuration and running tests](Test configuration and running tests)
- [Type definitions and Tools](Tye definitions and Tools)
- [In-world tests](In-world tests)
- [Test scenarios](Test scenarios)
