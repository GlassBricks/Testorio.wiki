It can be difficult to create some in-world setups programmatically. For these scenarios, Testorio provides utilities to create tests that run in a particular world/scenario and interact with pre-made setups.

## Enabler tool

Testorio adds an "enabler" selection tool in-game which allows you to enable or disable (set active or inactive) all entities in an area. You can obtain this in the shortcuts window (usually bottom left corner).

Use normal selection to enable entities, and alt-select to disable entities.

## Area utils

The `__testorio__.testUtil.areas` module provides some utilities for testing in-world setups.

If using TypescriptToLua with [[type definitions|Type definitions and tools]], type definitions for these modules are included.

### enable_all, disable_all

`function enable_all(surface: SurfaceIdentification, area: BoundingBox | string | number): (LuaSurface, BoundingBox)`

`function disable_all(surface: SurfaceIdentification, area: BoundingBox | string | number): (LuaSurface, BoundingBox)`

These functions will enable or disable all entities (set active to true or false) in a given area on a surface. The area can be specified either with a BoundingBox or with the name/id of a _script area_ (script areas can be created in the map editor).

Returns the resulting lua surface and bounding box, as two return values.

### test_area

`function test_area(surface: SurfaceIdentification, area: BoundingBox | string | number): (LuaSurface, BoundingBox)`

Behaves similarly to `enable_all`, but also checks that all entities were previously disabled. This ensures that no entities were active before the test is run, possibly causing inconsistent behavior if other tests take multiple ticks were run before.

Example, with the shown apparatus:

[[images/test-area-example.png]]

```lua
local areas = require("__testorio__.testUtil.areas")
local disable_all = areas.disable_all
local test_area = areas.test_area
test("inWorld", function()
    local surface, area = test_area(1, "Test1")
    local chest = surface.find_entities_filtered({area = area, name = "steel-chest"})[1]
    assert.equal(0, chest.get_inventory(defines.inventory.chest).get_item_count("iron-plate"))
    async()
    after_ticks(150, function()
        disable_all(surface, area)
        assert.equal(
            5,
            chest.get_inventory(defines.inventory.chest).get_item_count("iron-plate")
        )
        done()
    end)
end)
```
