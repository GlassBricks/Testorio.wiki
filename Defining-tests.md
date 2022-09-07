Testorio takes inspiration from other popular testing frameworks such as [jest](https://jestjs.io/)
and [busted](https://olivinelabs.com/busted/).

## Defining tests

You can set up tests using `describe` and `test`/`it`. These take a description/name and a function to be run.

```lua
test("a file-level test", function()
    assert.are_equal("nauvis", game.surfaces[1].name)
end)

describe("a block", function()
    test("inside describe", function()
    end)
    
    -- you can have many nested describe blocks:
    describe("nested", function()
        describe("the factory", function()
            it("must grow", function()
            end)
        end)
    end)
end)
```

Tests will be run from top to bottom.

For assertions, Testorio bundles the [luassert](https://github.com/Olivine-Labs/luassert) library and exposes the api as
global variables.

Code that interacts with the game, needs to be run in an event, or takes significantly long to run must be put a `test`
or a lifecycle hook (see below). Code outside, in describe blocks or at the root level, will run when the file is
loaded.

## Setup and teardown

You can use `before_each` and `after_each` to add code that will be run before/after each test in a file/describe block.
Similarly, you can use `before_all` and `after_all` for code that will be run before/after _all_ tests.

These hooks will be scoped to the `describe` block or file they are called in.

Additionally, there is the `after_test` hook, which should be called _within_ a test. This is meant for declaring
cleanup code that will be used within the current test only, regardless of whether it passes or fails.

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
    after_test(function()
        clean_up_for_this_test_only()
    end)

    assert(...)
end)
```

## Skipping tests

Use `test.skip`/`it.skip` to (temporarily) skip a single test. Use `describe.skip` to skip an entire describe block.

```lua
test.skip("a test that can wait for now", function() ... end)
describe.skip("a block", function()
   -- everything in here will be skipped
end)
```

## Focused tests

Use `test.only`, `it.only`, or `describe.only` to only run those tests in the next test run.

```lua
test.only("this one", function() ... end)
describe("a block", function()
   -- everything in here will be skipped unless it also has .only
end)
```

If a describe block with `.only` has nested items with `.only`, then only the inner `.only` items will be run.
This allows you to narrow the test focus without having to remove the outer `.only`.

```lua
describe.only("a block", function()
   test.only("this one", function() ... end)
   test("this one will be skipped", function() ... end)
end)
```

You likely want to remove `.only` at a later point.

## Todo tests

You can use `test.todo(description)` to create placeholder for tests you plan to implement later. These will show up in
the test output.

```lua
test.todo("find more iron")
```

## Each tests

To run a test on multiple data, you can use `test.each` or `describe.each` with a list of arguments, as shown below. The
name of the test/describe block will be formatted with `string.format` with each test argument, and the arguments will
be passed to your test function:

```lua
test.each({2, 6, 8})("%d is even", function(v)
    assert.are_equal(0, v % 2)
end)
```

If all the argument are lists, then they are treated as lists of parameters:

```lua
test.each({
 {1, 1, 2},
 {3, 4, 7},
 {2, 2, 5}
})("%d + %d = %d", function(a, b, c)
    assert.are_equal(c, a + b)
end)
```

## "Asynchronous" tests

"Asynchronous" tests in Testorio are tests that may run across multiple game ticks.

To assist in async tests, you can use `on_tick(fn)` to add a function that will run every tick during this test.
Returning `false` from this function will remove it from the list of functions to run.
Additionally, there is `after_ticks(ticks, fn)`, which will call a function that will be called at a later time.

By default, the test will be complete after there are no more `on_tick` or `after_ticks` functions to run.
You can change this behavior by calling `async()` so the test will continue running, and then call `done()` to manually
end
the test.

```lua
test("Items appear if I wish for it", function()
    local chest = a_surface.find_entities_filtered{name="iron-chest"}
    wish_for_items()
    after_ticks(80, function()
        assert.is_true(chest.get_inventory(defines.inventory.chest).get_item_count() > 1
    end)
end)

test("custom async test", function()
    async()
    after_ticks(80, function()
        assert.is_true(chest.get_inventory(defines.inventory.chest).get_item_count() > 1
        done() -- end the test
    end)
end)
```

**The default timeout of an async test is 60\*60 ticks, or 1
minute in-game.** This can be changed by passing a custom timeout to `async(timeout)`, or the default timeout can be
changed
in the [[test run config|Test run config]].

## Tags

You can add tags to a test or describe block by calling `tags` right before the definition:

```lua
tag("tag1", "tag2")
test("a tagged test", function() ... end)
```

Adding a tag to a block will affect all the tests/blocks inside it.

Tests can be whitelisted/blacklisted by tag via the [[test run config|Test run config]].

## Ticks between tests

By default, tests are run 1 tick apart. You can use `ticks_between_tests(ticks)` to specify a different wait time
between tests (including 0 ticks). This will affect the rest of the describe block/file only:

```lua
ticks_between_tests(2)
test("a test", function()
end)
test("a different test", function()
 -- this will wait 2 tick after the completion of the previous test before running
end)
ticks_between_tests(3)
test("a another test", function()
 -- this will wait 3 ticks
end)
```

You can specify a different default ticks_between_tests in the [[test run config|Test run config]].

## Testing save/reload behavior

You can test save/reload behavior by adding `after_mod_reload(fn)` or `after_script_reload(fn)` after the definition of
a test. These call `game.reload_mods()` and `game.reload_script()`, respectively.

This will also add the [tag](#Tags) `"after_mod_reload"` or `"after_script_reload"` to the test.

**WARNING**: A save/reload will **rerun** all files, meaning all effects of the test and hooks, and anything else not
properly stored in `global` will be reset.

```lua
test("reload test", function()
    -- setup
end).after_mod_reload(function()
    -- This will run after game.reload_mods()
    assert.not_nil(getmetatable(global.foo))
end)
```

```lua
local foo = 0
test("reload test", function()
    foo = 1
end).after_mod_reload(function()
    -- The effect of foo = 1 is lost after the game is reloaded
    assert.equal(0, foo)
end)
```

This works internally by saving some data to the global table on where to resume running tests.
