# Reference 17: Shop and Economy System

Covers: Gold economy design (faucets and sinks), shop data structure, ShopService,
shop UI, item pricing by tier, and keeping the economy balanced over time.

---

## 17.1 Faucets and Sinks

Every in-game economy needs sources of currency (faucets) and ways to spend it (sinks).
Without sinks, gold accumulates until it becomes meaningless. ⁽[²³²](citations.md#232)⁾ ⁽[²³³](citations.md#233)⁾

### Gold Faucets (sources)
- Enemy drops (primary source in combat)
- Selling items from the bank
- Thieving skill (if implemented)

### Gold Sinks (spending destinations)
- Buying better food from the shop
- Buying consumable potions
- Buying equipment directly (bypassing Smithing)
- Upgrading bank slot capacity
- Unlocking new skill areas or content
- Prestige upgrades (if priced in gold as well as prestige tokens)

Rule: every tier of content should have at least one meaningful gold sink. If gold
accumulates with no way to meaningfully spend it, it stops feeling like a resource.

---

## 17.2 Pricing Items by Tier

Price items so that the shop remains relevant throughout the game. A tier 1 item
priced at 50 gold should still feel affordable at tier 1 and trivially cheap at tier 3,
giving the player a sense of economic power growth.

| Tier | Level Range | Typical Item Price | Gold Income Rate |
|------|------------|-------------------|-----------------|
| 1 | 1-14 | 50-200 gold | 10-50 gold/hr |
| 2 | 15-29 | 500-2,000 gold | 200-500 gold/hr |
| 3 | 30-49 | 5,000-20,000 gold | 2,000-8,000 gold/hr |
| 4 | 50-69 | 50,000-200,000 gold | 20,000-80,000 gold/hr |

Items in the shop should cost roughly 30-60 minutes of farming income for their tier.
This keeps purchases meaningful without making them feel impossible.

---

## 17.3 Shop Data Resource

```gdscript
# ShopItemData.gd -- defines one item available for purchase in the shop
class_name ShopItemData
extends Resource

@export var resource_id: String = ""
@export var item_id: String = ""             # the item granted on purchase
@export var display_name: String = ""
@export var description: String = ""
@export var icon: Texture2D

@export var gold_cost: int = 0               # cost in gold
@export var quantity_per_purchase: int = 1   # how many items per purchase

# Optional limits
@export var max_purchases: int = 0           # 0 = unlimited
@export var restock_time: float = 0.0        # seconds between restocks (0 = always available)

# Requirements to see the shop item
@export var required_level_skill: String = ""
@export var required_level: int = 0
```

---

## 17.4 Complete ShopService

```gdscript
# ShopService.gd
class_name ShopService
extends RefCounted

# Purchase count per shop item (for limited items)
var _purchase_counts: Dictionary = {}  # shop_item_id -> count

# All shop items loaded from GameData
# GameData.shop_items: Dictionary = {}  (add alongside items/enemies/recipes)

func can_purchase(shop_item_id: String) -> bool:
    var shop_item = GameData.get_shop_item(shop_item_id)
    if shop_item == null:
        return false

    # Check gold
    if Services.inventory.get_quantity("gold") < shop_item.gold_cost:
        return false

    # Check purchase limit
    if shop_item.max_purchases > 0:
        var count = _purchase_counts.get(shop_item_id, 0)
        if count >= shop_item.max_purchases:
            return false

    # Check level requirement
    if shop_item.required_level_skill != "":
        var player_level = Services.skills.get_level(shop_item.required_level_skill)
        if player_level < shop_item.required_level:
            return false

    return true

func purchase(shop_item_id: String, quantity: int = 1) -> bool:
    var shop_item = GameData.get_shop_item(shop_item_id)
    if shop_item == null:
        return false

    # Check all units can be purchased
    var total_cost = shop_item.gold_cost * quantity
    if Services.inventory.get_quantity("gold") < total_cost:
        return false

    # Check purchase limit
    if shop_item.max_purchases > 0:
        var current = _purchase_counts.get(shop_item_id, 0)
        var affordable_qty = min(quantity, shop_item.max_purchases - current)
        if affordable_qty <= 0:
            return false
        quantity = affordable_qty

    # Deduct gold
    Services.inventory.remove_item("gold", shop_item.gold_cost * quantity)

    # Grant items
    Services.inventory.add_item(
        shop_item.item_id,
        shop_item.quantity_per_purchase * quantity
    )

    # Record purchase
    _purchase_counts[shop_item_id] = _purchase_counts.get(shop_item_id, 0) + quantity

    Services.events.shop_purchase_completed.emit(shop_item_id, quantity)
    return true

func get_purchase_count(shop_item_id: String) -> int:
    return _purchase_counts.get(shop_item_id, 0)

func serialize() -> Dictionary:
    return {"purchase_counts": _purchase_counts.duplicate()}

func deserialize(data: Dictionary) -> void:
    _purchase_counts = data.get("purchase_counts", {}).duplicate()
```

Add to `EventBus.gd`:

```gdscript
signal shop_purchase_completed(shop_item_id: String, quantity: int)
```

Add to `Services.gd`:

```gdscript
shop = ShopService.new()
```

---

## 17.5 Shop UI

```gdscript
# ShopPanel.gd
extends VBoxContainer

@onready var item_list = $ScrollContainer/ItemList
@onready var gold_label = $GoldLabel

func _ready() -> void:
    Services.events.item_added.connect(_on_inventory_changed)
    Services.events.item_removed.connect(_on_inventory_changed)
    Services.events.shop_purchase_completed.connect(_on_purchase)
    _populate()

func _populate() -> void:
    for child in item_list.get_children():
        child.queue_free()

    gold_label.text = "Gold: " + NumberFormatter.format(
        Services.inventory.get_quantity("gold")
    )

    var all_shop_items = GameData.shop_items.values()
    for shop_item in all_shop_items:
        # Skip items the player has not unlocked visibility for
        if shop_item.required_level_skill != "":
            var lvl = Services.skills.get_level(shop_item.required_level_skill)
            if lvl < shop_item.required_level:
                continue  # not yet visible

        var row = _create_item_row(shop_item)
        item_list.add_child(row)

func _create_item_row(shop_item: ShopItemData) -> HBoxContainer:
    var row = HBoxContainer.new()

    var icon = TextureRect.new()
    icon.texture = shop_item.icon
    icon.custom_minimum_size = Vector2(40, 40)
    row.add_child(icon)

    var name_label = Label.new()
    name_label.text = shop_item.display_name
    name_label.size_flags_horizontal = Control.SIZE_EXPAND_FILL
    row.add_child(name_label)

    var cost_label = Label.new()
    cost_label.text = NumberFormatter.format(shop_item.gold_cost) + " gp"
    row.add_child(cost_label)

    # Quantity controls for bulk purchases
    var qty_spin = SpinBox.new()
    qty_spin.min_value = 1
    qty_spin.max_value = 100
    qty_spin.value = 1
    qty_spin.custom_minimum_size = Vector2(70, 0)
    row.add_child(qty_spin)

    var buy_btn = Button.new()
    buy_btn.text = "Buy"
    buy_btn.disabled = not Services.shop.can_purchase(shop_item.resource_id)
    buy_btn.pressed.connect(
        func(): Services.shop.purchase(shop_item.resource_id, int(qty_spin.value))
    )
    row.add_child(buy_btn)

    # Show remaining stock for limited items
    if shop_item.max_purchases > 0:
        var bought = Services.shop.get_purchase_count(shop_item.resource_id)
        var remaining = shop_item.max_purchases - bought
        var stock_label = Label.new()
        stock_label.text = "(%d left)" % remaining
        row.add_child(stock_label)

    return row

func _on_inventory_changed(_item_id: String, _qty: int) -> void:
    _populate()

func _on_purchase(_shop_item_id: String, _qty: int) -> void:
    _populate()
```

---

## 17.6 Sample Shop Contents

| Shop Item | Item Granted | Quantity | Cost | Notes |
|-----------|------------|---------|------|-------|
| Cooked Shrimp (bulk) | Cooked Shrimp | 50 | 500 gp | Tier 1 food |
| Cooked Tuna (bulk) | Cooked Tuna | 25 | 5,000 gp | Tier 3 food |
| Bronze Sword | Bronze Sword | 1 | 200 gp | Bypasses Smithing |
| Iron Dagger | Iron Dagger | 1 | 1,500 gp | Bypasses Smithing |
| Bank Upgrade (x1) | Bank slot +25 | 1 | 10,000 gp | Max 5 purchases |
| Auto Eat Upgrade | Auto Eat tier up | 1 | 50,000 gp | Max 3 purchases |
| Rune Pouch | Rune Pouch | 1 | 25,000 gp | Holds runes for magic |

---

## Sources

[232] medium.com/1kxnetwork sinks-faucets-virtual-game-economies -- faucet and sink design
[233] medium.com/@msahinn21 designing-game-economies -- inflation, economy balance

---

*Back to [Prestige System](16-prestige.md) | Next: [Dungeons](18-dungeons.md)*
