## Type definitions

Type definitions are available for Testorio for IDE support:

If using `lua` and type documentation comments (e.g. sumenko lua, emmyLua, luanalysis):

- Copy the `testorio.def.lua` at the root of this repository somewhere, and include it in your project.

These type definitions currently do not also include module declarations.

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

## testorio-tools

The `testorio-tools` npm package contains factorio-mod-linker, a cli tool (`fml`) which creates symlinks in your factorio mods folders to mod development folders.

After installing, run `fml --help` for more details.
