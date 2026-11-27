Deployer ships helpers for code that most Create add-ons write again and again. They are in `net.liukrast.deployer.lib.helper`.

# Constants
Create one `Constants` object per mod and keep it in a static field:
```java
public static final Constants CONSTANTS = Constants.of("your_mod_id");

ResourceLocation id = CONSTANTS.id("my_block");          // your_mod_id:my_block
Component name = CONSTANTS.translatable("gui.title");    // key your_mod_id.gui.title
CONSTANTS.getLogger().info("Loaded");
```
The loader-independent part (ids, logger, protocol version, registry helpers, `translatable`/`literal`/`translationKey`) comes from **Constants Manager** (`net.liukrast.constants.Constants`), a tiny library bundled with Deployer. Deployer's `Constants` extends it with Create helpers: `createDeferred`, `wrapWithShiftSummary` and Catnip `LangBuilder` helpers (`langBuilder`, `blockName`, `itemName`, `fluidName`, `number`, `translate`, `text`).

If you only need the constants and not Deployer, depend on Constants Manager alone and jar-in-jar it:
```gradle
implementation(jarJar("net.liukrast:constants_manager-1.21.1:1.0.0"))
```

# CreateHelpers
Access to Create internals without mixins of your own, for example:
- `getIconX(AllIcons)`, `getIconY(AllIcons)`, `iconVertex(...)`: draw Create icons in your own renderers;
- `getGenericRepackageHelper(RepackagerBlockEntity)`: the Re-Packager logic that also handles custom stock types.

# ClientRegisterHelpers
Client-side registrations:
- `registerStockKeeperTab`, `registerRedstoneRequesterTab`, `registerGaugeSlot`: see [Stock Keeper and Requester tabs](Stock-Keeper-and-Requester-tabs);
- `registerPanelRenderer`: draw extra things on every gauge (called with the gauge, partial ticks, pose stack, buffer, light and overlay);
- `registerPanelTicker`: run code every client tick for every gauge;
- `registerPackageRenderer4ChainConveyor`, `registerPackageRenderer4Entity`, `registerPackageVisual4ChainConveyor`, `registerPackageVisual4Entity`: render custom packages on chain conveyors and as entities;
- `registerSpecialHovering`, `registerSpecialGoggle`: extra tooltip and goggle information;
- `getSelectedRequesterTab(RedstoneRequesterScreen)`: the tab open in a requester screen, or `null`.

# Other helpers
- `GuiRenderingHelpers`: drawing fluids and amounts in screens.
- `PonderSceneHelpers` and the `helper.ponder` package: Ponder scenes with gauges (connections, arrows, powered state, text on gauges). Extra Gauges' scenes use them.
- `CodecHelpers`, `MinecraftHelpers`, `VisualHelpers`: small utilities.
