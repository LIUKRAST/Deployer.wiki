A **stock inventory type** teaches Create's logistics a new kind of resource. With one registered type, your resource can be packaged by a packager, sent through the network, counted by Stock Keepers, ordered by gauges and requesters, and promised like items.

[Repackaged](https://github.com/LIUKRAST/Repackaged) adds fluids (`FluidStockInventoryType`) and energy (`EnergyStockInventoryType`) this way: read them alongside this page.

# Generics
`StockInventoryType<K, V, H>`:
- `K` is the **key**, what identifies the resource (for items: `Item`, for fluids: `Fluid`);
- `V` is the **value**, a key with an amount (for items: `ItemStack`, for fluids: `FluidStack`);
- `H` is the **handler**, where values are stored (for items: `IItemHandler`, for fluids: `IFluidHandler`).

# Registering
```java
public class MyStockTypes {
  private static final DeferredRegister<StockInventoryType<?,?,?>> REGISTER = DeferredRegister.create(DeployerRegistries.STOCK_INVENTORY, "YOUR_MODID");

  public static final DeferredHolder<StockInventoryType<?,?,?>, StockInventoryType<Fluid, FluidStack, IFluidHandler>> FLUID =
      REGISTER.register("fluid", MyFluidStockType::new);
}
```
Add the translation key `stock_inventory_type.<namespace>.<path>` for its name.

# The four handlers
Your type implements four handlers.

**`IValueHandler`** works on single values: codecs, counting, copying, comparing (`hashStrategy`), and `test(filter, level, value)` to match Create filters. `getStepSize` sets how much a scroll changes an amount.

**`IStorageHandler`** reads and writes handlers:
- `getSlots`, `getStackInSlot`, `extract`, `fill`, `insertItem`, `setInSlot`;
- `maxCountPerSlot`: how much one package slot holds;
- `getMaxPackageSlots`: how many slots a package has;
- `isBulky(key)`: `true` if a package holding this key must not hold anything else (like Create's items that cannot fit inside containers);
- `create(slots)`: a new empty handler, used to build packages.

**`INetworkHandler`** gives the summary classes (`createSummary`, `empty`) used to count resources on a network, the codec of request promises, and the data component used for orders.

**`IPackageHandler`** turns handlers into package items and back (`setBoxContent`, `getContents`), gives a random box for visuals, and the data components that store order data on packages.

# Packagers
A packager for your type extends `AbstractPackagerBlockEntity<K, V, H>` (the block can be a `SimplePackagerBlock`):
```java
public class FluidPackagerBlockEntity extends AbstractPackagerBlockEntity<Fluid, FluidStack, IFluidHandler> {
  @Override
  protected CapManipulationBehaviourBase<IFluidHandler, ?> createTargetInventory() { ... }

  @Override
  public StockInventoryType<Fluid, FluidStack, IFluidHandler> getStockType() {
    return MyStockTypes.FLUID.get();
  }
}
```
It works with Packager Links, Frogports, Re-Packagers and orders like Create's packager. Boxes of other types are passed through instead of being unpacked.

## Unpacking into special blocks
By default a packager unpacks into the handler of the block it faces (`defaultUnpackProcedure` of your type). Register a `GenericUnpackingHandler` for blocks that need special care:
```java
MyStockTypes.FLUID.get().registry.register(Blocks.CAULDRON, (level, pos, state, side, values, orderContext, simulate, packager) -> { ... });
```

# Gauges for your type
Extend `StockPanelBehaviour<K, V>` to get an ordering gauge for your type. `getMultiplierMode()` returns the units the player can pick (for fluids: mB, B, KB). Override `getMaxRestockAmount()` to split restocks into smaller orders.

Next: [Stock Keeper and Requester tabs](Stock-Keeper-and-Requester-tabs)
