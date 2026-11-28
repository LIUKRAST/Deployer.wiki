Creating a gauge is a simple thing to do. First you have to create your own class for the gauge, which must extend `AbstractPanelBehaviour`, or any sub-class:

```java
public class ExampleBehaviour extends AbstractPanelBehaviour {
    public ExampleBehaviour(PanelType<?> type, FactoryPanelBlockEntity be, FactoryPanelBlock.PanelSlot slot) {
        super(type, be, slot);
    }

// [...]
}
```

AbstractPanelBehaviour is... obviously... abstract! So we will implement methods, but we will cover them later in this page.

Some sub-classes give you more for free:
- `ScrollPanelBehaviour` / `NumericalScrollPanelBehaviour` / `ScrollOptionPanelBehaviour`: gauges with a value you set by holding right-click;
- `OrderingPanelBehaviour`: gauges that order things like Create's factory gauge;
- `StockPanelBehaviour`: ordering gauges for a custom [stock inventory type](Stock-inventory-types).

# Registering

## The panel itself
Gauges must be registered through our special registry:
```java
public class MyPanels {
  private static final DeferredRegister<PanelType<?>> REGISTER = DeferredRegister.create(DeployerRegistries.PANEL, "YOUR_MODID");

  public static final DeferredHolder<PanelType<?>, PanelType<ExampleBehaviour>> EXAMPLE = REGISTER.register("example", () -> new PanelType<>(ExampleBehaviour::new, ExampleBehaviour.class));

  public static void init(IEventBus eventBus) {
    REGISTER.register(eventBus);
  }
}
```

### With Registrate
If your mod uses Registrate (like Create does), it works too: Registrate can register into any registry.
```java
public static final RegistryEntry<PanelType<?>, PanelType<ExampleBehaviour>> EXAMPLE =
    REGISTRATE.simple("example", DeployerRegistries.PANEL_KEY, () -> new PanelType<>(ExampleBehaviour::new, ExampleBehaviour.class));

public static final ItemEntry<PanelBlockItem> EXAMPLE_ITEM =
    REGISTRATE.item("example", p -> new PanelBlockItem(EXAMPLE::get, p)).register();
```

## The item
Once the panel itself is registered, we must register an item for it:
```java
public class MyItems {
  private static final DeferredRegister.Items REGISTER = DeferredRegister.createItems("YOUR_MODID");

  public static final DeferredItem<PanelBlockItem> EXAMPLE = REGISTER.register("example", () -> new PanelBlockItem(MyPanels.EXAMPLE::get, new Item.Properties()));
}
```
Use `LogisticallyLinkedPanelBlockItem` instead if the gauge must be tuned to a logistics network (like Create's factory gauge).

And reference it in your AbstractPanelBehaviour:
```java
public class ExampleBehaviour extends AbstractPanelBehaviour {
  //[...]
  @Override
  public Item getItem() {
    return MyItems.EXAMPLE.get();
  }
}
```

# Adding a model
A partial model is also required for our gauge! It is what players see when the gauge is placed on a block (the item keeps its normal item model).
```java
@Override
public PartialModel getModel(FactoryPanelBlock.PanelState panelState, FactoryPanelBlock.PanelType panelType) {
  // Your partial model here
}
```

# Saving data
Never override `read`, `write` or `writeSafe` (they are `final`). Use the "easy" hooks, which only receive your gauge's own tag:
```java
@Override
public void easyWrite(CompoundTag nbt, HolderLookup.Provider registries, boolean clientPacket) {
  nbt.putInt("Value", value);
}

@Override
public void easyRead(CompoundTag nbt, HolderLookup.Provider registries, boolean clientPacket) {
  value = nbt.getInt("Value");
}
```
`easyWriteSafe` is called when the gauge is copied into a schematic or blueprint: write there only the settings that make sense in another place (not positions or network ids).

Your panel is ready to go, you can now proceed to [Adding functionality to a gauge](Adding-functionality-to-a-gauge)
