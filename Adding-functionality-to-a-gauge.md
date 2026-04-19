As said in the introduction, gauges are nodes. They are meant to do 3 things:
- Receive data from inputs
- Process data and notify outputs
- Do something else (example, order items)

# Registering connections
Your first phase is to register what your gauge will read from other panels, and what would output
```java
@Override
public void addConnections(PanelConnectionBuilder builder) {
  builder.registerOutput(DeployerPanelConnections.REDSTONE, () -> yourvalue);
  builder.registerInput(DeployerPanelConnections.NUMBERS);
}
```
**Registering an input is mandatory if you want to read it. Trying to get numbers input if numbers is not registered will crash**

Your main really useful method is `notifiedFromInput`. This method is invoked when another panel modified his data and decided it's time for yours to receive it!
```java
@Override
public void notifiedFromInput() {
  // Your logic here
}
```

To read values, it's very important that you use the specific method
```java
@Override
public void notifiedFromInput() {
  List<Float> readValues = getAllValues(DeployerPanelConnections.NUMBERS.get());
}
```
This will read from panels, links and everything else that can point to a gauge, and also filters only the numbers connections!

It's always recommended to cancel the update when the list is null. It means that one of the connected gauges is in an unloaded chunks!
```java
//[...]
if(readValues == null) return;
```

You can then do whatever you want with your data. We recommend checking from examples from our mod Create: Extra Gauges
Once you update your data, remember to notify other panels
```java
//[...]
notifyOutputs();
```