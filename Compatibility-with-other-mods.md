# Optional mixins: Compat Manager
Deployer bundles **Compat Manager**, which loads a mixin only when the mod it targets is installed. Put the mixins for another mod in a package named `compat.<modid>` inside your mixin package and use its plugin in your mixin config:
```json
{
  "package": "com.example.mymod.mixin",
  "plugin": "net.liukrast.compat.DefaultMixinPlugin",
  "mixins": [
    "compat.jei.SomeJeiClassMixin"
  ]
}
```
`compat.jei.SomeJeiClassMixin` is applied only when JEI is loaded. Compat Manager 1.0.8 or newer is needed (older versions did not filter these mixins).

# Create: Factory Logistics
Deployer 1.0.0 and Extra Gauges can be installed together with [Create: Factory Logistics](https://modrinth.com/mod/QMGO17gm) 1.6.1 or newer. Factory Logistics replaces (`@Overwrite`) some packager and requester methods. If your mod injects into the same methods:
- injections at `HEAD`, `RETURN` or `TAIL` of an overwritten method apply on top of Factory Logistics if your mixin has `priority = 1100`;
- injections in the middle of an overwritten method cannot apply. Move them to a mixin that is skipped when Factory Logistics is loaded (Deployer and Extra Gauges use a `mixin.withoutfl` package and a mixin plugin for this).

See [fl.md](https://github.com/LIUKRAST/Deployer/blob/master/fl.md) for what works for players.
