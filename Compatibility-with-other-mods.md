# Optional mixins: Compat Manager
Deployer bundles [Compat Manager](https://github.com/LIUKRAST/CompatManager), which loads a mixin only when the mod it targets is installed. Put the mixins for another mod in a package named `compat.<modid>` inside your mixin package and use its plugin in your mixin config:
```json
{
  "package": "com.example.mymod.mixin",
  "plugin": "net.liukrast.compat.DefaultMixinPlugin",
  "mixins": [
    "compat.jei.SomeJeiClassMixin"
  ]
}
```
`compat.jei.SomeJeiClassMixin` is applied only when JEI is loaded.

# Create: Factory Logistics
Deployer can be installed together with [Create: Factory Logistics](https://modrinth.com/mod/QMGO17gm) 1.6.1 or newer. See [fl.md](https://github.com/LIUKRAST/Deployer/blob/master/fl.md) for what works for players.
