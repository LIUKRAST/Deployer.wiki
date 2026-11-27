Deployer 1.0.0 is the first stable release.

# What is API
Every public class, method and field is API, **except**:
- everything in a `mixin` package (`mixin`, `mixin.accessors`, `mixin.withoutfl`, `mixin.compat.*`);
- everything marked `@ApiStatus.Internal`, including most interfaces in `mixinExtensions`;
- methods documented as "do not invoke".

`mixinExtensions.LLBExtension` is the exception: it is the documented extension point for logistically linked behaviours of other mods (Repackaged uses it for Create Stock Bridge).

# What we promise
- **Patch versions (1.0.x)**: fixes only.
- **Minor versions (1.x)**: new features and new API. Nothing is removed or changed in a way that breaks a compiled mod. Something may be deprecated, and it keeps working until 2.0.
- **2.0**: breaking changes are collected there.

Behaviour that the javadoc says is not part of the contract can change in a minor version. For example, the order and timing of gauge updates within a tick will change when event-driven propagation lands.

# Upgrading from 0.1.x
The 1.0.0 changelog lists every breaking change, with what to use instead. The main ones:
- `AbstractPanelBehaviour.read`, `write`, `writeSafe`, `notifyOutputs` are `final`: use `easyRead`, `easyWrite`, `easyWriteSafe`, `notifiedFromInput`;
- `PanelConnectionBuilder.put` is removed: use `registerBoth`;
- Stock Keeper tabs take only a `KeeperSourceContext` (no menu);
- `StockInventoryType.IStorageHandler.isBulky` now means what its name says.
