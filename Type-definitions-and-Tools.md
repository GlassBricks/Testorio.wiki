## Type definitions

Type definitions are available for Testorio for IDE support:

If using `lua` and type documentation comments (e.g. sumenko lua, emmyLua, luanalysis):
 - Copy the `testorio.def.lua` at the root of this repository somewhere, and include it in your project.
 - These type definitions currently does not also include module declarations.

If using [TypescriptToLua](https://typescripttolua.github.io/) together with [typed-factorio](https://github.com/GlassBricks/typed-factorio):
 - Install the `testorio` npm package
 - Add the following to your `tsconfig.json`:
```diff
{
    "compilerOptions": {
        "types": [
            ...,
+           "testorio"
        ]
    },
    "tstl": {
+       "noResolvePaths": ["__testorio__/init"]
    }
}
```

## Factorio mod linker

The `testorio` npm package also comes with factorio-mod-linker, a cli tool (`fml`), which creates symlinks of mod development folders in your factorio mods folder.

You need to have a `.factoriorc(.yml, .json)` file which contains the field `factorio_mods_path`, specifying the path to the target factorio mods folder.

After installing, run `fml --help` for more details.
