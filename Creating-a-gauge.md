Creating a gauge is a simple thing to do. First you have to create your own class for the gauge, which must be extending `AbstractPanelBehaviour`, or any sub-class

```java
public class ExampleBehaviour extends AbstractPanelBehaviour {
    public ExampleBehaviour(PanelType<?> type, FactoryPanelBlockEntity be, FactoryPanelBlock.PanelSlot slot) {
        super(type, be, slot);
    }

// [...]
}
```

AbstractPanelBehaviour is... obviously... abstract! So we will implement methods, but we will cover them later in this page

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

## The item
Once the panel itself is registered, we must register an item for it
```java
public class MyItems {
  private static final DeferredRegister.Items REGISTER = DeferredRegister.createItems("YOUR_MODID");

  public static final DeferredItem<PanelBlockItem> EXAMPLE = REGISTER.register("example", () -> new PanelBlockItem(MyPanels.EXAMPLE::get, new Item.Properties()));
}
```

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
A partial model is also required for our gauge!
```java
@Override
public PartialModel getModel(FactoryPanelBlock.PanelState panelState, FactoryPanelBlock.PanelType panelType) {
  // Your partial model here
}
```
Your panel is ready to go, you can now proceed to [Adding functionality to a gauge](Adding-functionality-to-a-gauge)