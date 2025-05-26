# Simple example
Before any menu will work you need init default menu contoller handlers with `MenuController.initHandlers()`, if you wish you could pass as argument event node, that process inventories events, by default it is `MinecraftServer.getGlobalEventHandler()`. 
```kotlin
fun main(args: Array<String>) {
    val minecraftServer = MinecraftServer.init()
    // Initialize Quasar Menus
    MenuController.initHandlers()
    // Other server initialization processes
}
```

Simplest menu can be created as:
```kotlin
val menu = Menu(9, 3, false)
menu.setTitle(Component.translatable("text.game.class_choice"))
menu.setStack(4, 1, ItemStack.of(Material.DIAMOND).withCustomName(Component.text("Click me!"))) { event ->
    event.isCancelled = true
    event.player.sendMessage("Hello!")
    menu.close()
}
menu.addViewer(player)
```
Result:<br/>
![image](https://github.com/user-attachments/assets/53caba17-4bd6-4bd7-bac2-a70bbddc2a4c)

# Custom elements
Each menu contain gui elements and you can create them by implementing `GuiElement`. <br/>
Here is default implementation for item stack (`StackElement`).
```kotlin
class StackElement(
    private val stack: ItemStack,
    override var x: Int = 0,
    override var y: Int = 0,
    private val onClick: Consumer<InventoryPreClickEvent> = Consumer {  }
): GuiElement {

    constructor(stack: ItemStack, onClick: Consumer<InventoryPreClickEvent> = Consumer { }): this(stack, 0, 0, onClick)

    override val width: Int = 1
    override val height: Int = 1

    override fun onClick(event: InventoryPreClickEvent) {
        onClick.accept(event)
    }

    override fun rebuildDisplay(layout: Layout) {
        layout.set(0, stack)
    }
}
```
For example, let's made custom element that just fill it layout with stack:
```kotlin
class BackgroundElement(override val width: Int, override val height: Int) : GuiElement {
    override var x: Int = 0
    override var y: Int = 0

    override fun onClick(event: InventoryPreClickEvent) {
        event.isCancelled = true
    }

    override fun rebuildDisplay(layout: Layout) {
        layout.fill(ItemStack.of(Material.GRAY_STAINED_GLASS_PANE))
    }
}
```
You can use it as:
```kotlin
val menu = Menu(9, 3, false)
menu.setTitle(Component.translatable("text.game.class_choice"))
menu.setElement(0, 0, BackgroundElement(9, 3))
menu.addViewer(player)
```

But be aware with gui elements. It can't overlaps other one! So if you try to set two elements at one position or on other element you will get exception.