Testorio takes inspiration from other popular testing frameworks, such as [jest](https://jestjs.io/) and [busted](https://olivinelabs.com/busted/).

## Defining tests

You can set up your tests using `describe` and `test`/`it` blocks. These take a description/name, and a function to be run for the test.

```lua
test("a file-level test", function()
    assert.are_equal("nauvis", game.surfaces[1].name)
end)

it("should work flawlessly", function()
    -- some more testing
end)

describe("a block", function()
    -- you can have many nested describe blocks:
    describe("nested", function()
        describe("the factory", function()
            it("must grow", function()
            end)
        end)
    end)
    test("inside describe", function()
    end)
end)
```

Tests will be run from top to bottom.

Testorio bundles the [luassert](https://github.com/Olivine-Labs/luassert) library and exposes them as global variables, for you to use in your assertions.

Because of how Testorio runs, code that interacts with the game, needs to be run in an event, or takes significantly long to run, should be put in either a `test` or a lifecycle hook (see below). Code outside (in describe blocks or in the root level) will run when the file is loaded.

## Setup and Teardown

You can use the `before_each` and `after_each` hooks that will be run before/any tests, and `before_all` and `after_all` to for one-time functions that will be run before/after the describe block.

These hooks will be scoped to the `describe` block or file they are defined in.

`after_xxx` hooks will always run regardless of if a test passed or failed.

```lua
before_all(function()
    setup_the_world()
end)

after_all(function()
    clean_up_the_world()
end)

before_each(function()
    prepare_the_factory()
end)

after_each(function()
    reset_the_factory()
end)

test("some test", function()
    -- some test that interacts with the world
end)
test("another test", function()
    -- 
end)
```

## Test options

### Skipping tests

use `test.skip`, `it.skip` to (temporarily) skip a single test, or use `describe.skip` to skip an entire describe block:

```lua
test.skip("a test that can wait for now", function() ... end)
describe.skip("a block", function()
   -- everything in here will be skipped
end)
```

### Focused tests

Use `test.only`, `it.only`, or `describe.only` to only run those tests in the next test run:

```lua
test.only("this one", function() ... end)
describe("a block", function()
   -- everything in here will be skipped unless it also has .only
end)
```

You probably would want to remove `.only` at some later point.

### Todo

You can use `test.todo(description)` to add a placeholder for tests you plan to do later:

```
test.todo("find more iron")
```

## Each tests

To run the same tests on multiple data, you can use `test.each` or `describe.each`. The first parameter is a list of arguments. The name of the test/describe block will be formatted with `string.format` with each test parameter. The elements will be passed to your test function:

```lua
test.each({2, 6, 8}, "%d is even", function(v)
    assert.are_equal(0, v % 2)
end)
```

If all the items in the data parameter are themselves lists, then they are treated as a list of parameters:

```lua
test.each({
 {1, 1, 2},
 {3, 4, 7},
 {2, 2, 5}
}, "%d + %d = %d", function(a, b, c)
    assert.are_equal(c, a + b)
end)
```

## "Asynchronous" tests

"Asynchronous" tests in Testorio test that may run across multiple Factorio ticks.

To create an async tests, call `async()` in the test, and `done()` when the test is done.

To assist in creating async tests, you can use `on_tick(fn)` to add a function that will run every tick during this test, and `after_ticks(ticks, fn)` to add a function that will be called at a later time:

Example:

```lua
test("Items appear if I wish for it", function()
    local chest = a_surface.find_entities_filtered{name="iron-chest"}
    wish_for_items()
    async()
    on_tick(function()
        assert.is_true(chest.valid) -- no disappearing chests
    end)
    after_ticks(80, function()
        assert.is_true(chest.get_inventory(defines.inventory.chest).get_item_count() > 1
        done()
    end)
end)
```

You can optionally pass a timeout as a number of ticks to `async`. **The default timeout is 60*60 ticks, or 1 minute in-game.** This can be changed in the [[test configuration|Test configuration and running tests]].

### Tags

You can add "tags" to a test or describe block by calling `tags` right before the definition of the test/block:

```lua
tag("tag1", "tag2")
test("a tagged test", function() ... end)
```
Adding a tag to a describe block will add the tags to all the tests inside it.

Tests can then be whitelisted/blacklisted from test run via the test run config. See [[Test configuration and running tests]] for more details.

## Ticks between tests

By default, there is 1 ticks wait between each test. If you would like specify a time to wait between tests, you can specify `ticks_between_tests(ticks)`. This will affect the current describe block/file only:

```lua
ticks_between_tests(1)
test("a test", function()
end)
test("a different test", function()
 -- This will wait 1 tick after the completion of the previous test before running
end)
```

## Testing save/reload

Testorio supports testing save/reload, by adding `after_mod_reload(fn)` or `after_script_reload(fn)` after the definition of a test:

```lua
test("reload test", function()
    -- setup
end).after_mod_reload(function()
    -- This will run after on_load event
    assert.not_nil(getmetatable(global.something))
end)
```

This will also add the tags `"after_mod_reload"` or `"after_script_reload"` to the test.

`after_mod_reload(fn)` and `after_script_reload(fn)` call `game.reload_mods()` and `game.reload_script()`, respectively.

**WARNING**: A save/reload will _completely rerun all files_, meaning all effects of the test, hooks, and anything else not stored in `global` or otherwise not surviving a reload will be reset:
```lua
local foo = 0
test("reload test", function()
    foo = 1
end).after_mod_reload(function()
    -- The effect of foo = 1 is lost after the game is reloaded
    assert.equal(0, foo)
end)
```

This is also why it is required to specify a separate scope, so it is less easy to mistakenly run into issues.

This works internally by saving some data to the global table on where to resume test running.

