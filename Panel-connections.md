A **panel connection** is a type of data that flows between gauges: redstone, numbers, text... Each one is a `PanelConnection<T>` registered in `DeployerRegistries.PANEL_CONNECTION`.

# Built-in connections
| Connection | Type | Used for |
|---|---|---|
| `DeployerPanelConnections.REDSTONE` | `Boolean` | on/off signals |
| `DeployerPanelConnections.NUMBERS` | `Float` | numbers |
| `DeployerPanelConnections.STRING` | `String` | text |
| `DeployerPanelConnections.STOCK_CONNECTION` | `StockConnection<?>` | ordering gauges, recipes |

# Adding your own connection
```java
public class MyConnections {
  private static final DeferredRegister<PanelConnection<?>> REGISTER = DeferredRegister.create(DeployerRegistries.PANEL_CONNECTION, "YOUR_MODID");

  public static final DeferredHolder<PanelConnection<?>, PanelConnection<Integer>> COLOR =
      REGISTER.register("color", () -> new PanelConnection<>(ConnectionLine.createStatic(0xFF8800, false, true)));
}
```
The constructor takes the function that colors the connection line. `ConnectionLine.createStatic(color, dots, flowing)` gives every line the same look; `ConnectionLine.pack(color)` or `pack(color, dots, flowing)` lets you pick a look from the value (the redstone connection is bright red when powered and dark red when not).

# Reading from blocks that are not gauges
Blocks without a gauge can still be a source for a connection. Deployer uses this for levers, analog levers, signs and clipboards. Register a listener for the blocks you support:
```java
DeployerPanelConnections.NUMBERS.get().addListener(
    (level, state, pos, be) -> Optional.of((float) state.getSignal(level, pos, Direction.NORTH)),
    Blocks.LEVER, AllBlocks.ANALOG_LEVER.get());
```
The listener returns the current value, or `Optional.empty()` if the block cannot provide one anymore (the connection is then removed). Keep it cheap, because it may run often. Register listeners once the blocks exist, for example on `LevelEvent.Load` like Deployer does.

## Telling gauges that the value changed
Gauges re-read their extra sources periodically. If your block changes often or needs a fast reaction, call this from the server after every change:
```java
PanelConnection.notifySource(level, pos);
```
Calling it is always safe. It is optional today and will make connected gauges update right away once event-driven propagation lands (planned for 1.x, without API changes).

# Values from other kinds of block entities
Block entities that hold a `FactoryPanelSupportBehaviour` (like Create's display links and redstone links) can implement `ProvidesConnection` to expose values. `AbstractPanelSupportBehaviour` is a ready base for support behaviours of your own.
