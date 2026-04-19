Creating a gauge is a simple thing to do. First you have to create your own class for the gauge, which must be extending `AbstractPanelBehaviour`, or any sub-class

```java
public class ExampleBehaviour extends AbstractPanelBehaviour {
    public ExampleBehaviour(PanelType<?> type, FactoryPanelBlockEntity be, FactoryPanelBlock.PanelSlot slot) {
        super(type, be, slot);
    }

// [...]
}
```

# Registering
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

Since the class is abstract, we must implement some first methods, so I'm gonna review them one by one
## GetItem
Get item is pretty self explanatory. A gauge is not an item nor a block. Is **PART** of a block, and this method defines what item should be used for drops and display
```java
@Override
public Item getItem() {
}
```
## GetModel
Get model is as well a simple concept. This is the partial model that will be used by this gauge in 3D rendering!
```java
@Override
public PartialModel getModel(FactoryPanelBlock.PanelState panelState, FactoryPanelBlock.PanelType panelType) {
}
```

# AddConnections
Here is the core idea of our gauge. We decide everything in here!
Add connection is invoked when our gauge is constructed and never again, so be aware of the fact that connections cannot be dinamically added/removed during the existence of that gauge. Connections can though change what VALUE they pass, and that's dynamic

```java
@Override
public void addConnections(PanelConnectionBuilder builder) {
  builder.registerInput(DeployerPanelConnections.REDSTONE);
  builder.registerOutput(DeployerPanelConnections.NUMBERS, () -> 12);
  builder.registerBoth(DeployerPanelConnections.STRING, () -> this.somestoredString)
}
```

The three methods shown above are the key of connections:
## Registering an input
Registering an input is used by other gauges to know that THAT connection can be established between these two gauges. If a gauge outputs redstone but the other doesnt input it, they won't allow redstone to pass through.
## Registering an output
Registering an output is used for the same concept as input, if your gauge outputs redstone but another doesn't, redstone connection will not be enstablished. The lamba at the end defines what value your gauge is currently outputting, so other gauges can read it!
## Registering both
Registering both does both things at the same time

## Multiple connections
Multiple connections are possible! If two gauges share more than 1 connection (let's say both redstone and numbers can pass through), only one can be choosen at a time, and they can be cycled with a wrench

## Available connections
Currently available connections are
- Numbers, passing floats
- Redstone, passing booleans
- String, passing, guess what, strings
- Stock, allowing to create orders just like factory gauge

Custom connections can be registered but it's always recommended to just open a github issue and propose to add it. I'm very open to new ideas and this will not make another dependency-requirement (Create + Deployer + Your mod + Another mod that wants to use the connection)

## Default connections
Factory gauges are really fancy, they provide every connection available
### Outputs
- Stock connection, they output the item that other gauges can use for recipe
- Numbers, they output the number of items in storage dinamically
- Redstone, they output if the threshold has been reached or not
- String, they output the address
### Inputs
- Stock connections, they read items to create the recipe and know what to order
- Numbers, they read the numbers connections coming in, sum them and set that as threshold
- Redstone, they read that to lock/unlock the gauge
- String, they read that to update the address dynamically

# How to read connections
One important thing is how to read connections. There's already builtin methods for that so that it simplifies the process of gathering ALL the pointing gauges, links and extra coming in (not only gauges can be connected to gauges, but also other stuff!)

## `getAllValues(...)`
This method will gather a list of all values from inputs, but let's make an example to understand it

```java
private void myFunc() {
  List<Boolean> inputs = getAllValues(DeployerPanelConnections.REDSTONE.get());
  //[...]
}
```

We now have a list of all incoming redstone sources... but **WAIT!**
```java
private void myFunc() {
  //[List<Boolean> inputs =...]
  if(inputs == null) return; //Always check for null!
}
```

If the list is NULL (not empty), it means something went wrong with the reading. It might be because of invalid sources or unloaded chunks, and in this case we should NOT use this data nor update ours, to wait for correct data to arrive another time. Imagine your super-computer built with gauges changes data randomly because a chunk is unloaded... very bad!

### What is in the list?
In the list are all the values that:
- Provide redstone
- Are currently in redstone connection mode cycle

## `getAllValuesWithSource(...)`
This method is exactly the same as the other one, but returns a `List<ConnectionValue<T>>` instead of a `List<T>`... why is that?
We return this simple record that includes both the value you're looking for, and a `FactoryPanelConnection`. Factory panel connection contains all the data necessary to know where and who is the panel connected that sent that data. It's useful if you want to do different things with different panels giving the same connection

# Notifying
When a panel updates his data, he can call `notifyOutputs()` to notify all output panels.
When a panel is notified, it calls `notifiedFromInput()`. You can implement your update logic here if your panel is instant
This can lead to infinite cycles. To avoid infinite recursion, we implemented a max amount of times a panel can be notified in the same tick. This can be changed through config, and defaults to 16!