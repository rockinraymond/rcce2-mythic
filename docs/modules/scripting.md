<!-- body { color:black background-color:white } a:link{ color:#0070FF } a:visited{ color:#0070FF } --> RealmCrafter: Community Edition Documentation

## OpenBank

`OpenBank(actor)` opens the connected player's Bank window from a server
script. The Bank has 50 item slots and a separate money balance; players can
move backpack items between the two inventories and deposit or withdraw a
chosen money amount. The window is opened only by calling this command.

```blitzbasic
OpenBank(Actor())
```

## OpenCrafting

`OpenCrafting(actor, scriptName, functionName = "Main", contextItemHandle = 0,
windowTitle = "Crafting", combineButtonText = "Combine", selectionHint =
"Click backpack items to add.")` opens the crafting window for a connected
player. The player can select up to four items from their backpack and press
the supplied combine-button text. The selection hint appears above the slots.
The selected items are not consumed by the interface.

On **Combine**, the server starts the named function in the named script with
the player as `Actor()`. `Parameter(1)` through `Parameter(4)` return the
selected backpack positions, numbered from 1, in crafting-slot order with
empty slots omitted. These values can be passed directly to
`ActorBackpack(actor, position)` or `BackpackCount(actor, position)`. Unused
parameters return an empty string. A repeated position means the player
selected multiple units from that stack.
The crafting callback should re-read and validate the selected items, then
consume ingredients only after confirming the recipe. Closing the window or
pressing **Cancel** does not invoke the callback.

An optional fourth argument can carry an item-instance handle to the callback
as `Parameter(5)`. This is intended for flows such as enchanting an item while
using the four UI slots to select gems:

```blitzbasic
OpenCrafting(Actor(), "EnchantItem", "ApplyGems", targetItemHandle, "Enchant Item", "Enchant", "Select gems.")
```

The fifth and sixth arguments customize the window title and combine button.
The seventh argument customizes the selection hint. Empty strings use the
default text. Each label is limited to 120 characters.

```blitzbasic
Function OpenAlchemy()
	OpenCrafting(Actor(), "AlchemyCrafting", "BrewPotion", 0, "Alchemy", "Brew Potion", "Select ingredients.")
End Function
```

The alchemy recipes are in
[AlchemyCrafting.rsl](../../data/Server%20Data/Scripts/AlchemyCrafting.rsl).
There are recipes for all 14 potions currently defined by the game, using two
to four ingredients. Success is `30% + 2%` per Alchemy point above a recipe's
required skill, clamped to 5-95%. On failure, one random ingredient can be
lost; the loss chance is `85% - 2%` per point above the requirement, clamped
to 5-95%. `/CraftingTest` opens this recipe window and supplies a Berry and
Mushroom for the basic Healing Potion recipe. The Water inventory action
**Brew** opens the same window and consumes that Water when a valid recipe
attempt is made. Brewing shows a progress bar that takes longer for recipes
with more ingredients and completes faster with higher Alchemy. Ingredients
and gems use the registered icons under
`data/Textures/Items/CraftingMaterials` and `data/Textures/Items/Gems`.
Maien stocks the alchemy reagents and Jeroh stocks the gems.

[EnchantItem.rsl](../../data/Server%20Data/Scripts/EnchantItem.rsl) uses the
item-instance handle supplied by the Enchant button, then opens the crafting
window for one-to-four gems. Weapons, armor, rings, and amulets can be enchanted.
The recipes cover 36 configured attributes/skills and all 15 damage types;
Health, Mana, Spirit, Druidic Spells, Illusion Spells, and Necromancy are excluded.
One, two, three, or four gems set the base bonus to +1, +2, +3, or +4.
Equipment skills scale by 5; Movement and ATK Speed Bonus also scale by 5,
while Carry Weight Mod scales by 10. Repeated gems are allowed: the distinct
gem types choose the effect, and the total number of gems chooses its strength.
Damage-type recipes add resistance to armor and jewelry, but change a weapon's
damage type instead.
GM-only `/EnchantingTest` grants four test gems and opens the Enchant window
for the first equipped weapon, armor piece, ring, or amulet. Equip a target item
before using it; try one gem first when testing at a low Enchanting skill.
GM-only `/EnchantingCombos` prints the 162 distinct-gem combinations in chat
batches, with each combination's effect and required skill. Repeated-gem
selections remain valid in crafting but are omitted from this listing.

The gem order is Ruby, Sapphire, Topaz, Amethyst, Diamond, Emerald, Garnet, and
Malachite. A single gem chooses Strength through Charisma in that order.
Distinct pairs are enumerated in that order and choose Swords through Carry
Weight Mod. Distinct triples choose among the 15 resistances, wrapping after
Death Ray.
Four-distinct-gem combinations cycle through the complete target list from
Strength through Death Ray. Repeated gems count toward strength but not toward
the number of distinct gems.

The Enchanting maximum is raised to 100 when the player opens Enchant or
Disenchant. The required skill is 20, 45, 60, or 85 for one, two, three, or four
gems. Success chance is `65 + Enchanting - required skill`, clamped to 5-95%.
On failure, the chance to lose one selected gem is
`75 - (Enchanting - required skill) / 2`, clamped to 10-90%.
Enchanting shows a progress bar that takes longer with more gems and completes
faster with higher Enchanting. Repairing also shows a progress bar; more damaged
or rarer items take longer, while higher Armorer skill and the existing Toughness
bonus shorten the repair time.

Disenchant is available on enchanted equipment. It consumes that exact item
instance, then makes independent gem-return rolls for each changed attribute
or resistance. Each effect returns one to four gem rolls based on its bonus
size (skill/Movement/ATK Speed bonuses scale by 5, Carry Weight Mod by 10);
the chance per gem is `35 + Enchanting * 3 / 5`, capped at 95%. A changed weapon
damage type adds one more salvage roll. Its progress bar takes longer for items
with more enchanted properties and completes faster with higher Enchanting.
Disenchanting grants 20 base Enchanting XP plus 5 XP per modified property,
including a changed weapon damage type.
Salvage compares the item instance against its original template values.

The optional template-value arguments support this comparison:

```blitzbasic
ItemAttribute(itemHandle, attributeName, isResistance = 0, useTemplateValue = 0)
ItemDamageType(itemHandle, useTemplateValue = 0)
```

Set `useTemplateValue` to `1` to read the unmodified item template. For safe
removal of one particular same-name item, `GiveItem` accepts an optional exact
item-instance handle as its fourth argument; it is valid only when removing:

```blitzbasic
GiveItem(actor, itemName, -1, itemHandle)
```

For example, a crafting callback can resolve its first selected ingredient:

```blitzbasic
Item = ActorBackpack(Actor(), Int(Parameter(1)))
```
