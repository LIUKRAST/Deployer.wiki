Welcome to the Deployer wiki!

Deployer is a library for [Create](https://modrinth.com/mod/create) add-ons. It lets your mod add:
- **gauges** (factory panels) that read and send redstone, numbers, text or your own data types;
- **stock inventory types**: new things that Create's logistics can package, order and count (fluids and energy in [Repackaged](https://modrinth.com/mod/D6daOdv9) are built this way);
- tabs in the Stock Keeper and Redstone Requester screens for those types;
- small helpers for common Create code.

[Create: Extra Gauges](https://github.com/LIUKRAST/CreateExtraGauges) and [Repackaged](https://github.com/LIUKRAST/Repackaged) are complete examples of mods built on Deployer.

# Depending on Deployer
Add our maven to the repositories block:
```gradle
repositories {
    maven { url = "https://maven.liukrast.net" }
}
```

and Deployer to your dependencies:
```gradle
dependencies {
    implementation("net.liukrast:deployer-1.21.1:${deployer_version}")
}
```

Versions are listed at https://maven.liukrast.net/net/liukrast/deployer-1.21.1/

Deployer is a separate mod that players install, so declare it in your `neoforge.mods.toml` instead of bundling it:
```toml
[[dependencies.your_mod_id]]
    modId = "deployer"
    type = "required"
    versionRange = "[1.0.0,2.0.0)"
    ordering = "AFTER"
    side = "BOTH"
```

Deployer bundles [Constants Manager](https://github.com/LIUKRAST/ConstantsManager) and [Compat Manager](https://github.com/LIUKRAST/CompatManager), so you get them on the classpath too.

# Versions and API stability
Starting with 1.0.0, Deployer follows semantic versioning:
- **1.x**: no breaking changes. Mods built against 1.0.0 keep working with every 1.x release, so `[1.0.0,2.0.0)` is a safe range.
- New features arrive in minor versions (1.1, 1.2...), fixes in patch versions.
- Everything inside a `mixin` package and everything marked `@ApiStatus.Internal` is **not** API and can change in any release.

See [API stability](API-stability) for the details.

# Pages
- Gauges: [What is a gauge](What-is-a-gauge), [Creating a gauge](Creating-a-gauge), [Adding functionality to a gauge](Adding-functionality-to-a-gauge), [Panel connections](Panel-connections)
- Logistics: [Stock inventory types](Stock-inventory-types), [Stock Keeper and Requester tabs](Stock-Keeper-and-Requester-tabs)
- [Helpers](Helpers)
- [Compatibility with other mods](Compatibility-with-other-mods)
- [API stability](API-stability)
