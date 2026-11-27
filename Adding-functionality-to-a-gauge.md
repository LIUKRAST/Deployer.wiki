As said in the introduction, gauges are nodes. They are meant to do 3 things:
- Receive data from inputs
- Process data and notify outputs
- Do something else (example, order items)

# Registering connections
Your first phase is to register what your gauge will read from other panels, and what it will output:
```java
@Override
public void addConnections(PanelConnectionBuilder builder) {
  builder.registerOutput(DeployerPanelConnections.REDSTONE, () -> yourvalue);
  builder.registerInput(DeployerPanelConnections.NUMBERS);
}
```
`registerBoth` registers an input and an output of the same type at once.

**Registering an input is mandatory if you want to read it. Trying to get numbers input if numbers is not registered will crash.**

The built-in connections are in `DeployerPanelConnections`: `REDSTONE` (Boolean), `NUMBERS` (Float), `STRING` (String) and `STOCK_CONNECTION` (used by ordering gauges). You can add your own, see [Panel connections](Panel-connections).

# Reacting to inputs
Your main really useful method is `notifiedFromInput`. This method is invoked when one of your inputs may have changed and it's time for yours to update!
```java
@Override
public void notifiedFromInput() {
  // Your logic here
}
```

To read values, it's very important that you use the specific method:
```java
@Override
public void notifiedFromInput() {
  List<Float> readValues = getAllValues(DeployerPanelConnections.NUMBERS.get());
}
```
This will read from panels, links and everything else that can point to a gauge, and also filters only the numbers connections!
`getAllValuesWithSource` returns the same values together with the connection they come from, if you need to tell inputs apart.

It's always recommended to cancel the update when the list is null. It means that one of the connected gauges is in an unloaded chunk!
```java
//[...]
if(readValues == null) return;
```

You can then do whatever you want with your data. We recommend checking the examples in our mod [Create: Extra Gauges](https://github.com/LIUKRAST/CreateExtraGauges).

# Notifying outputs
Once you update your data, remember to notify other panels, but only if your output actually changed:
```java
//[...]
if(newValue != value) {
  value = newValue;
  blockEntity.notifyUpdate();
  notifyOutputs();
}
```

Things to know:
- `notifyOutputs` and `checkForRedstoneInput` are `final`: react in `notifiedFromInput`, never override them.
- Your targets are updated within the same tick, but their order, and whether they are updated before `notifyOutputs` returns, is **not** part of the API. Do not read a target's state right after calling it.
- A gauge is updated at most `factoryPanelMaxCyclesPerTick` times per tick (server config, default 16), so loops between gauges cannot freeze the server.

# Interactions with blocks
A gauge can behave differently depending on the block it is placed on (Extra Gauges' String Gauge rewrites package addresses when placed on a packager):
```java
@Override
public void addInteractions(PanelInteractionBuilder builder) {
  builder.registerEntity("rewriter", AllBlockEntityTypes.PACKAGER.get());
}

// later
if(hasInteraction("rewriter")) { ... }
```
`registerBlock`, `registerState`, `registerEntity` and `register` accept a block, a state predicate, a block entity (type or predicate) or a full `(level, pos, state)` predicate. `getInteractionBlockEntity(key)` returns the matching block entity.

# Bulb and tooltip
- `getBulbState()` returns `DISABLED`, `RED`, `GREEN` or `TINTED`. With `TINTED`, override `getBulbTint()` to pick the color.
- Override `getLabel()` and the other `FactoryPanelBehaviour` methods as you would for a Create gauge.
