Create adds factory gauges, but we have to review the idea of Gauge (also known in code as "panel" in most occurrences).

A gauge is a **NODE**, a quarter of a block big, attached to the face of a block.
It has **connections**, coming in or going out of the gauge.

Factory gauges use these connections to order items, but we generalized this concept to a new range of connections!
Some gauges might transfer redstone, while others might transfer numbers, text, and so on.
This is the first core idea to understand the development of a gauge:
a gauge is a node that takes data, and outputs other data.

Connections can also come from blocks that are not gauges (levers, signs, display links...), see [Panel connections](Panel-connections).

In code, a gauge is a `FactoryPanelBehaviour` living in one of the four slots of Create's `FactoryPanelBlockEntity`. Deployer gauges extend `AbstractPanelBehaviour`, which extends `FactoryPanelBehaviour`, so Create treats them like its own gauges.

You can now proceed to [Creating a gauge](Creating-a-gauge)
