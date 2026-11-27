Players order and browse resources from the Stock Keeper and the Redstone Requester. Deployer adds **tabs** to both screens, so each [stock inventory type](Stock-inventory-types) can have its own page. All registrations below are client side.

# Stock Keeper tabs
Register a factory that builds your tab from a `KeeperSourceContext`:
```java
ClientRegisterHelpers.registerStockKeeperTab(FluidTabScreen::new);
```
```java
public class FluidTabScreen extends StockTabScreen<Fluid, FluidStack> {
  public FluidTabScreen(KeeperSourceContext context) {
    super(context, MyItems.FLUID_ICON.get(), MyStockTypes.FLUID.get());
  }
}
```
- `StockTabScreen<K, V>` is a complete tab for a stock type: list, search, categories, ordering. Override what you need.
- `KeeperTabScreen` is the bare base, for tabs that show something else.
- A tab sends orders by implementing `ProvidesOrder`; `StockTabScreen` already does.

## The context
`KeeperSourceContext` is where a tab reads its data: the stock snapshot of each type, categories, hidden categories, active links and the player. Deployer builds one for every Stock Keeper screen.

Another screen (for example a portable stock requester) can host the same tabs: implement `KeeperSourceContext` and build the tabs from `ClientRegisterHelpers.getKeeperTabs()`.

# Redstone Requester tabs
```java
ClientRegisterHelpers.registerRedstoneRequesterTab(MyStockTypes.FLUID.get(), FluidRequesterTabScreen::new);
```
The factory receives the requester menu, the type and the order saved in the requester. Extend `RequesterTabScreen<V>`.

# Gauge slots
When your gauge is used as an input of a Create factory gauge, its slot in the factory gauge screen is drawn by a `GaugeSlot`:
```java
ClientRegisterHelpers.registerGaugeSlot(MyPanels.FLUID.get(), FluidGaugeSlot::new);
```
