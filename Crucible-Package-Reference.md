# NPCs
Supplied by plugin: RoboPhredDev.PotionCraft.Crucible.NPCs

The customers property takes an array of [Customer Items](https://github.com/AndrewFahlgren/potioncraft-crucible/wiki/Crucible-Package-Reference#customer_itmes) and the traders property takes an array of [Trader Items](https://github.com/AndrewFahlgren/potioncraft-crucible/wiki/Crucible-Package-Reference#npc_items)

```
customers:
 - id: my_customer
   # ...customer properties
traders:
 - id: my_trader
   # ...trader properties
   ```
# Customer Items
An customer item defines a custom customer to add to the game.

All properties are supplied by the net.RoboPhredDev.PotionCraft.Crucible.NPC plugin unless otherwise noted.

## id
*required*

Specifies the internal name this customer template will go by. It can be used by other mods to reference your customer.

## inheritFrom
The customer template name of a base game customer to copy from. The customer will be cloned from the base game customer, meaning any option you do not specify will be copied from this customer.

Your customer will be created from a story customer with unique quests.

For base game story customers, the following template names are available:

```
Brewer
Fisherman
Guard
MonsterHunter
Witch

```
For Crucible-added customers, the template name will be `<mod_id>.<customer_id>`.

If left unspecified, "Brewer" will be used as the default.

## maximumCloseness

*1-100*

Specifies the maximum closeness level that can be acheived with this customer. Each time a player succesfully complete's a customer's quest the closeness level of the customer will rise. Once the maximum closeness is reached this customer will stop spawning.

Effectivly this value will specify the total number of succesful visits for the customer.

Currently the only NPCs which can spawn indefinitely are traders and faction based customers.

If left unspecified, this value will be inherited from the inheritFrom customer.

## chanceToAppear
*Optional*

*0-10*

Specifies the chance for this customer to appear on any given day. This can be any number greater than 0 but the default for typical plot npcs is 1. This number only comes into play if there are multiple plot/modded customers off cooldown and able to spawn on the same day.

If left unspecified a value of 1 will be used as the default. This will result in a typical spawn rate.

## minimumDaysOfCooldown
*Optional*

*1-infinite*

Specifies the lower bound used when randomizing a customer's cooldown after a visit. If this is set to the same value as maximumDaysOfCooldown the cooldown will be non-random.

If left unspecified, this value will be inherited from the inheritFrom customer.

## maximumDaysOfCooldown
*Optional*

*1-infinite*

Specifies the upper bound used when randomizing a customer's cooldown after a visit. If this is set to the same value as minimumDaysOfCooldown the cooldown will be non-random.

If left unspecified, this value will be inherited from the inheritFrom customer.

## maximumDaysOfCooldown
*Optional*

*1-infinite*

Specifies the upper bound used when randomizing a customer's cooldown after a visit. If this is set to the same value as minimumDaysOfCooldown the cooldown will be non-random.

If left unspecified, this value will be inherited from the inheritFrom customer.

## visualMood
*Optional*

*Bad, Normal or Good*

Specifies the default visual mood of the customer.

If left unspecified, this value will be inherited from the inheritFrom customer.

## gender
*Optional*

*Male or Female*

Specifies the gender of the customer. This value is currently used to pick between reactions in some cases.

If left unspecified, this value will be inherited from the inheritFrom customer.

## hagglingThemes
*Optional*

A collection of properties specifing the haggling theme to use at each haggling dificulty level.

Available themes to choose from are:
```
Alchemy
Alcohol
Assassination
Emotions
Fishing
Food
Herbs
Magic
Minerals
Monsters
Mushrooms
Music
Reading
Terrains
Wealth
Weapons
Weather
```

If left unspecified, this value will be inherited from the inheritFrom customer.

### veryEasyTheme
*Required*

Specifies the theme used for the very easy haggle difficulty.

### easyTheme
*Required*

Specifies the theme used for the easy haggle difficulty.

### mediumTheme
*Required*

Specifies the theme used for the medium haggle difficulty.

### hardTheme
*Required*

Specifies the theme used for the hardhaggle difficulty.

### veryHardTheme
*Required*

Specifies the theme used for the very hard haggle difficulty.

## appearance
A collection of properties controlling the appearance of the customer.

If unspecified, the crucible customer will appear exactly the same as the inherited from customer.

### headShape
A collection of properties controlling the appearance of the customer's head shape.

If unspecified, the head shape of the customer specified by inheritFrom is used.

#### mask
The head shape mask sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### background
The head background sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### contour
The head contour sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### scratches
The scratches background sprite. This should be the name of a png file inside your mod folder. This image should contain the "scratches" which will be overlayed on the head background.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

### hairStyle
A collection of properties controlling the appearance of the customer's hair.

If unspecified, the hair of the customer specified by inheritFrom is used.

#### frontLeft
The frontLeft sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### frontRight
The frontRight sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### back
The back sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

### face
A collection of properties controlling the appearance of the customer's face.

If unspecified, the face of the customer specified by inheritFrom is used.

#### positiveReaction
The positiveReaction sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### negativeReaction
The negativeReaction sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### idle
The idle sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

#### anger1
The anger1 sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### anger2
The anger2 sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### happy1
The happy1 sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

### eyes
A collection of properties controlling the appearance of the customer's eyes.

If unspecified, the eyes of the customer specified by inheritFrom is used.

#### leftEye
The leftEye sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### rightEye
The rightEye sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

### beard
A collection of properties controlling the appearance of the customer's beard.

If unspecified, the beard of the customer specified by inheritFrom is used.

#### background
The beard background sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### contour
The beard sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### scratches
The scratches background sprite. This should be the name of a png file inside your mod folder. This image should contain the "scratches" which will be overlayed on the beard background.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

### body
A collection of properties controlling the appearance of the customer's bace.

If unspecified, the bace of the customer specified by inheritFrom is used.

#### torso
The torso sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### leftArm
The leftArm sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### rightArm
The rightArm sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

## quests
This property takes an array of objects describing each unique quest.

### closenessRequirement
*required*

*Ranges from 0 to infinity.*

The closeness level required for this quest to appear. Each time a player succesfully complete's a customer's quest the closeness level of the customer will rise. This quest (and corresponding dialogue tree) will only appear once a certain closeness level has been reached.

It is possible to specify a quest/dialogue for every level of closeness or any subset of the total closeness levels. For example if you wanted a customer to have three quests which form a story and then have the customer continue coming in with a repeating quest you could define four quests ranging from closeness level 0-3. You would also need to set a maximumCloseness greater than 3 to allow for more than 3 visits.

### quest
*required*

A collection of properties specifying the non-dialogue details of a quest.

#### id
Specifies the internal name this quest will go by. This may be useful for debugging your mod in game.

If unspecified an id will be generated for you.

#### karmaReward
This property specifies the amount of reputation gained/lost on completion of the quest.

If unspecified the corresponding quest from the customer specified by inheritFrom will be used.

#### desiredEffects
A collection of effect names which can satisfy the quest. This should be the internal name used for this effect. The full list to choose from is here:

```
Healing
Poison
Fire
Frost
Explosion
WildGrowth
Strength
Dexterity
Swiftness
Lightning
Mana
StoneSkin
Sleep
Light
Charm
Slowness
Rage
MagicalVision
Acid
Libido
Invisibility
Levitation
Necromancy
PoisonProtection
LightningProtection
FireProtection
FrostProtection
Gluing
Slipperiness
Stench
AcidProtection
AntiMagic
Shrinking
Enlargement
Rejuvenation
Inspiration
Fragrance
Fear
Hallucinations
Luck
Curse
```

For Crucible-added effects, the template name will be `<mod_id>.<effect_name>`.

If left unspecified, the effects from the corresponding quest from the customer specified by inheritFrom will be used.

#### subsequentVisitsQuestText
This quest text will be used on subsequent visits if the quest is left uncompleted.

This can take two forms.

By setting it to a text value, you can specify the text in all languages:
```
subsequentVisitsQuestText: Hey, I still need that potion.
```
Or, you can set it to a map of text in different languages:
```
subsequentVisitsQuestText:
  en: Hey, I still need that potion.
  es: Oye, todavía necesito esa poción.
  ```

#### generateRandomMandatoryRequirements
This is a property specifying whether or not random mandatory requirements will be generated.

Setting this to false will prevent mandatory requirements from being generated for this customer (outside of your manually specified mandatory requirements).

Setting this to true will compeltely override any mandatory requirements you specify for this quest and allow random mandatory requirements to be generated like for any other quest.

If left unspecified, the value will be set to false.

#### generateRandomOptionalRequirements
This is a property specifying whether or not random optional requirements will be generated.

Setting this to false will prevent optional requirements from being generated for this customer (outside of your manually specified optional requirements).

Setting this to true will compeltely override any optional requirements you specify for this quest and allow random optional requirements to be generated like for any other quest.

If left unspecified, the value will be set to false.


#### mandatoryRequirements
This property takes an array of objects describing each mandatory potion requirement.

If left unspecified, mandatory requirements may still be generated depending on how generateRandomMandatoryRequirements is set.

For details on how to specify requirements see: [Quest Requirements](https://github.com/AndrewFahlgren/potioncraft-crucible/wiki/Crucible-Package-Reference#quest_requirements)


#### optionalRequirements
This property takes an array of objects describing each optional potion requirement.

If left unspecified, optional requirements may still be generated depending on how generateRandomOptionalRequirements is set.

For details on how to specify requirements see: [Quest Requirements](https://github.com/AndrewFahlgren/potioncraft-crucible/wiki/Crucible-Package-Reference#quest_requirements)

#### Quest Requirements
Each requirement is specified using seperate fields. Some requirements will only require a single field to be specified and some may require two fields to be specified.

##### additionalEffect
If set to true this property will specify an additional effects requirement.

Example:
```
optionalRequirements:
  - additionalEffect: true
```

##### onlyStrongPotions
If set to true this property will specify a requirement that the potion contain a level 3 effect which satisfies the quest.

Example:
```
optionalRequirements:
  - onlyStrongPotions: true
```

##### onlyWeakPotions
If set to true this property will specify a requirement that the potion contain a level 1 effect which satisfies the quest.

Example:
```
optionalRequirements:
  - onlyWeakPotions: true
```

##### maximumIngredients
*Value range: 1-3*
If specified this property will specify a requirement that a potion have only n types of different ingredients where n is a value between 1 and 3.

Example:
```
optionalRequirements:
  - maximumIngredients: 3
```

##### ingredientNotAllowed
If specified this property will specify a requirement that a potion not contain a specific ingredient. The value of this property should be set to a valid ingredient id. You can find a full list of valid ingredient ids (and how to reference mod ingredient ids) [here](https://github.com/RoboPhred/potioncraft-crucible/wiki/Crucible-Package-Reference#customer_itmes).

Example:
```
optionalRequirements:
  - ingredientNotAllowed: Waterbloom
```

##### needAtleastOneIngredient
If specified this property will specify a requirement that a potion contain at least one of a specific ingredient. The value of this property should be set to a valid ingredient id. You can find a full list of valid ingredient ids (and how to reference mod ingredient ids) [here](https://github.com/RoboPhred/potioncraft-crucible/wiki/Crucible-Package-Reference#customer_itmes).

Example:
```
optionalRequirements:
  - needAtleastOneIngredient: Waterbloom
```

##### mainIngredient
If specified this property will specify a requirement that at least half of the potion's ingredients are a specific ingredient. The value of this property should be set to a valid ingredient id. You can find a full list of valid ingredient ids (and how to reference mod ingredient ids) [here](https://github.com/RoboPhred/potioncraft-crucible/wiki/Crucible-Package-Reference#customer_itmes).

Example:
```
optionalRequirements:
  - mainIngredient: Waterbloom
```

### dialogue
*required*

A collection of properties specifying the full dialogue tree for the customer interaction at this closeness level.

Dialogue is specified in a tree format using dialogue nodes and answers. Dialogue nodes specify some sort of dialogue and a list of answers the player can choose from. Answer nodes specify the text of the answer as well as what happens when that answer is chosen. This can be done by specifying another dialogue node with the nextNode property or by marking it as a isConversationEndAnswer. If neither property is set the answer will simply return to the previous dialogue node.

#### dialogueText
*required*
A property defining the customer's dialogue text for this dialogue node.

This can take two forms.

By setting it to a text value, you can specify the text in all languages:
```
dialogueText: Hey, I need a potion.
```
Or, you can set it to a map of text in different languages:
```
dialogueText:
  en: Hey, I need a potion.
  es: Oye, necesito una poción.
  ```

#### isQuestNode
*optional*

This is a property specifying whether or not this dialogue node is a quest node. Only one quest node can be specified per dialogue tree.

Setting this to true will treat this dialogue as a quest node. This will mean that only a single answer will be allowed and the scales will be available for a potion to be offered to the customer.

If left unspecified, the first dialogue node will be selected as the quest node. When constructing customers this field is purely optional and only useful if you want to lead the conversation with dialogue instead of starting right off with the quest.


#### answers
*optional*

*1-4*

A collection of properties specifying all possible player responses for this dialogue node.

If left unspecified, a back button will be created for you in cases where a back button is necessary.

Answer nodes specify the text of the answer as well as what happens when that answer is chosen. This can be done by specifying another dialogue node with the nextNode property or by marking it as a isConversationEndAnswer or isBackToBeginningAnswer. If none of these properties are set the answer will simply return to the previous dialogue node.

Only a single answer node may be specified for quest nodes (the first dialogue node by default). On non-quest nodes up to 4 answers can be specified. If none of the 4 answers are back buttons and there is no way back by exploring the dialogue tree the last answer will be removed and a back button will replace it to prevent soft locks.

Note: you do not need to include answer nodes for the default answers for quest nodes. These include:

*Give potion
Start haggle
End dialogue*



##### answerText
*required*

A property defining the response text for this answer node.

This can take two forms.

By setting it to a text value, you can specify the text in all languages:
```
answerText: Why do you need this potion?
```
Or, you can set it to a map of text in different languages:
```
answerText:
  en: Why do you need this potion?
  es: ¿Por qué necesitas esta poción?
  ```
##### nextNode
*Optional*

A collection of properties which specify a dialogue node. For a full description of the available properties see [dialogue](https://github.com/AndrewFahlgren/potioncraft-crucible/wiki/Crucible-Package-Reference#dialogue)

If unspecified this answer will be treated as a back button, going back to the previous node unless isConversationEndAnswer or isBackToBeginningAnswer is specified.

##### isConversationEndAnswer
*Optional*

This is a property specifying whether or not this answer node will end the conversation when chosen by the player.

Setting this to true will treat this answer as an end of conversation node.

If left unspecified, the value will be set to false.

##### isBackToBeginningAnswer
*Optional*

This is a property specifying whether or not this answer node will work as a back button which returns to the first dialogue node.

Setting this to true will treat this answer as a back to beginning node meaning when this answer is selected the player will be returned to initial dialogue node.

If left unspecified, the value will be set to false.

# Trader Items
An trader item defines a custom trader to add to the game.

All properties are supplied by the net.RoboPhredDev.PotionCraft.Crucible.NPC plugin unless otherwise noted.

## id
*required*

Specifies the internal name this trader template will go by. It can be used by other mods to reference your trader.

## inheritFrom
The trader template name of a base game trader to copy from. The trader will be cloned from the base game trader, meaning any option you do not specify will be copied from this trader.

For base game traders, the following template names are available:

```
Herbalist
Mushroomer
Dwarf
WMerchant
Alchemist
```
For Crucible-added traders, the template name will be `<mod_id>.<trader_id>`.

If left unspecified, "Herbalist" will be used as the default.

## minimumKarmaForSpawn
*Optional*

*-100-100*

Specifies the lower bound used when determining if a trader can spawn based on karma (reputation).

If left unspecified, this value will be inherited from the inheritFrom trader.

## maximumKarmaForSpawn
*Optional*

*-100-100*

Specifies the upper bound used when determining if a trader can spawn based on karma (reputation).

If left unspecified, this value will be inherited from the inheritFrom trader.

## unlockAtChapter
*Optional*

*1-10*

Specifies the chapter at which this trader unlocks.

If left unspecified, this value will be inherited from the inheritFrom trader.

## minimumDaysOfCooldown
*Optional*

*1-infinite*

Specifies the lower bound used when randomizing a customer's cooldown after a visit. If this is set to the same value as maximumDaysOfCooldown the cooldown will be non-random.

If left unspecified, this value will be inherited from the inheritFrom customer.

## maximumDaysOfCooldown
*Optional*

*1-infinite*

Specifies the upper bound used when randomizing a customer's cooldown after a visit. If this is set to the same value as minimumDaysOfCooldown the cooldown will be non-random.

If left unspecified, this value will be inherited from the inheritFrom customer.

## maximumDaysOfCooldown
*Optional*

*1-infinite*

Specifies the upper bound used when randomizing a customer's cooldown after a visit. If this is set to the same value as minimumDaysOfCooldown the cooldown will be non-random.

If left unspecified, this value will be inherited from the inheritFrom customer.

## maximumCloseness
*Optional*

*1-100*

Specifies the maximum closeness level that can be acheived with this trader. Each time a player succesfully complete's a trader's quest (or buys/sells when there is no quest) the closeness level of the trader will rise. Raising this can be useful if you want to create more quests or have more visits between quests.

If left unspecified, this value will be inherited from the inheritFrom customer.

## dayTimeForSpawn
*Optional*

*0-100*

Specifies the time of day the trader will arrive. A value of 0 will cause the trader to appear at the start of the day and a value of 100 will cause the trader to come at the end of the day.

If left unspecified, this value will be inherited from the inheritFrom trader.

## gold
*Optional*

*1-infinite*

Specifies the amount of gold the trader will have on them when they visit.

If left unspecified, this value will be inherited from the inheritFrom trader. By default this value is 1000.

## visualMood
*Optional*

*Bad, Normal or Good*

Specifies the default visual mood of the trader.

If left unspecified, this value will be inherited from the inheritFrom trader.

## gender
*Optional*

*Male or Female*

Specifies the gender of the trader. This value is currently used to pick between reactions in some cases.

If left unspecified, this value will be inherited from the inheritFrom trader.

## tags
*optional*

A collection of internal crucible tags. Custom ingredients can use these tags to add their ingredients to your custom trader.

These are the current tags which are automatically created for base game traders. If any of these tags are added to your trader then custom ingredients which target one of those tags will also be applied to your trader's inventory.

```
SellsHerbs
SellsMushrooms
SellsCrystals
SellsAlchemyMachine
SellsOrganic
SellsInorganic
SellsIngredients
IsHerbalist
IsMushroomer
IsDwarfMiner
IsAlchemist
IsTravelingMerchant
```

If left unspecified, the trader will have no tags.

## items
A collection of objects which specify the items the trader will sell at each level of closeness.

### inventoryItemName
*Required*

This is the in game name of the item to be sold. This can be the name of any inventory item which includes ingredients, salts, and tradable upgrades (i.e alchemy machine parts and recipe book pages).

You can find a full list of valid ingredient ids (and how to reference mod ingredient ids) [here](https://github.com/RoboPhred/potioncraft-crucible/wiki/Crucible-Package-Reference#customer_itmes).

This is a full list of the other available inventory item names currently available.

```
Life Salt
Moon Salt
Philosopher's Salt
Sun Salt
Void Salt
Alchemy Machine Upgrade 1
Alchemy Machine Upgrade 2
Alchemy Machine Upgrade 3
LifeSalt Recipe Upgrade
MoonSalt Recipe Upgrade
PhilosophersSalt Recipe Upgrade
SunSalt Recipe Upgrade
VoidSalt Recipe Upgrade
Oil Upgrade
Wine Upgrade
Recipe Book Slots Upgrade
```

### closenessRequirement
*Required*
*0-maxCloseness*

This property specifies the closeness level required for this item to show up in the trader's inventory. It should range from 0 to the maximum trader closeness specified using the maxCloseness property.

### chanceToAppear
*Required*
*0-1*

This property specifies the chance for this item to appear in the trader's inventory. This is a number between 0 and 1 where 0.5 is equivalent to 50%

### minCount
*Required*
*1-infinity*

This property specifies the minimum number of an item which can appear in a trader's inventory. If this value is set to the same value as maxCount there will be no randomness to the count of the item if it spawns in the trader's inventory.

### maxCount
*Required*
*1-infinity*

This property specifies the maximum number of an item which can appear in a trader's inventory. If this value is set to the same value as minCount there will be no randomness to the count of the item if it spawns in the trader's inventory.

## hagglingThemes
*Optional*

A collection of properties specifing the haggling theme to use at each haggling dificulty level.

Available themes to choose from are:
```
Alchemy
Alcohol
Assassination
Emotions
Fishing
Food
Herbs
Magic
Minerals
Monsters
Mushrooms
Music
Reading
Terrains
Wealth
Weapons
Weather
```

If left unspecified, this value will be inherited from the inheritFrom customer.

### veryEasyTheme
*Required*

Specifies the theme used for the very easy haggle difficulty.

### easyTheme
*Required*

Specifies the theme used for the easy haggle difficulty.

### mediumTheme
*Required*

Specifies the theme used for the medium haggle difficulty.

### hardTheme
*Required*

Specifies the theme used for the hardhaggle difficulty.

### veryHardTheme
*Required*

Specifies the theme used for the very hard haggle difficulty.


## appearance
A collection of properties controlling the appearance of the trader.

If unspecified, the crucible trader will appear exactly the same as the inherited from trader.

### headShape
A collection of properties controlling the appearance of the trader's head shape.

If unspecified, the head shape of the trader specified by inheritFrom is used.

#### mask
The head shape mask sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### background
The head background sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### contour
The head contour sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### scratches
The scratches background sprite. This should be the name of a png file inside your mod folder. This image should contain the "scratches" which will be overlayed on the head background.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

### hairStyle
A collection of properties controlling the appearance of the trader's hair.

If unspecified, the hair of the trader specified by inheritFrom is used.

#### frontLeft
The frontLeft sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### frontRight
The frontRight sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### back
The back sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

### face
A collection of properties controlling the appearance of the customer's face.

If unspecified, the face of the customer specified by inheritFrom is used.

#### positiveReaction
The positiveReaction sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### negativeReaction
The negativeReaction sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### idle
The idle sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

#### anger1
The anger1 sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### anger2
The anger2 sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### happy1
The happy1 sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

### eyes
A collection of properties controlling the appearance of the trader's eyes.

If unspecified, the eyes of the trader specified by inheritFrom is used.

#### leftEye
The leftEye sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### rightEye
The rightEye sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.


### beard
A collection of properties controlling the appearance of the trader's beard.

If unspecified, the beard of the trader specified by inheritFrom is used.

#### background
The beard background sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### contour
The beard sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### scratches
The scratches background sprite. This should be the name of a png file inside your mod folder. This image should contain the "scratches" which will be overlayed on the beard background.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

### body
A collection of properties controlling the appearance of the trader's bace.

If unspecified, the bace of the trader specified by inheritFrom is used.

#### torso
The torso sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### leftArm
The leftArm sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### rightArm
The rightArm sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

## quests
This property takes an array of objects describing each unique quest.

### closenessRequirement
*required*

*Ranges from 0 to infinity.*

The closeness level required for this quest to appear. Each time a player succesfully complete's a trader's quest or (buy/sell when there is no quest) the closeness level of the trader will rise. This quest (and corresponding dialogue tree) will only appear once a certain closeness level has been reached.

It is possible to specify a quest/dialogue for every level of closeness or any subset of the total closeness levels.

### quest
*required*

A collection of properties specifying the non-dialogue details of a quest.

#### id
Specifies the internal name this quest will go by. This may be useful for debugging your mod in game.

If unspecified an id will be generated for you.

#### karmaReward
This property specifies the amount of reputation gained/lost on completion of the quest.

If unspecified the corresponding quest from the customer specified by inheritFrom will be used.

#### desiredEffects
A collection of effect names which can satisfy the quest. This should be the internal name used for this effect. The full list to choose from is here:

```
Healing
Poison
Fire
Frost
Explosion
WildGrowth
Strength
Dexterity
Swiftness
Lightning
Mana
StoneSkin
Sleep
Light
Charm
Slowness
Rage
MagicalVision
Acid
Libido
Invisibility
Levitation
Necromancy
PoisonProtection
LightningProtection
FireProtection
FrostProtection
Gluing
Slipperiness
Stench
AcidProtection
AntiMagic
Shrinking
Enlargement
Rejuvenation
Inspiration
Fragrance
Fear
Hallucinations
Luck
Curse
```

For Crucible-added effects, the template name will be `<mod_id>.<effect_name>`.

If left unspecified, the effects from the corresponding quest from the customer specified by inheritFrom will be used.

#### subsequentVisitsQuestText
This quest text will be used on subsequent visits if the quest is left uncompleted.

This can take two forms.

By setting it to a text value, you can specify the text in all languages:
```
subsequentVisitsQuestText: Hey, I still need that potion.
```
Or, you can set it to a map of text in different languages:
```
subsequentVisitsQuestText:
  en: Hey, I still need that potion.
  es: Oye, todavía necesito esa poción.
  ```

#### generateRandomMandatoryRequirements
This is a property specifying whether or not random mandatory requirements will be generated.

Setting this to false will prevent mandatory requirements from being generated for this trader (outside of your manually specified mandatory requirements).

Setting this to true will compeltely override any mandatory requirements you specify for this quest and allow random mandatory requirements to be generated like for any other quest.

If left unspecified, the value will be set to false.

#### generateRandomOptionalRequirements
This is a property specifying whether or not random optional requirements will be generated.

Setting this to false will prevent optional requirements from being generated for this trader (outside of your manually specified optional requirements).

Setting this to true will compeltely override any optional requirements you specify for this quest and allow random optional requirements to be generated like for any other quest.

If left unspecified, the value will be set to false.


#### mandatoryRequirements
This property takes an array of objects describing each mandatory potion requirement.

If left unspecified, mandatory requirements may still be generated depending on how generateRandomMandatoryRequirements is set.

For details on how to specify requirements see: [Quest Requirements](https://github.com/AndrewFahlgren/potioncraft-crucible/wiki/Crucible-Package-Reference#quest_requirements)


#### optionalRequirements
This property takes an array of objects describing each optional potion requirement.

If left unspecified, optional requirements may still be generated depending on how generateRandomOptionalRequirements is set.

For details on how to specify requirements see: [Quest Requirements](https://github.com/AndrewFahlgren/potioncraft-crucible/wiki/Crucible-Package-Reference#quest_requirements)

#### Quest Requirements
Each requirement is specified using seperate fields. Some requirements will only require a single field to be specified and some may require two fields to be specified.

##### additionalEffect
If set to true this property will specify an additional effects requirement.

Example:
```
optionalRequirements:
  - additionalEffect: true
```

##### onlyStrongPotions
If set to true this property will specify a requirement that the potion contain a level 3 effect which satisfies the quest.

Example:
```
optionalRequirements:
  - onlyStrongPotions: true
```

##### onlyWeakPotions
If set to true this property will specify a requirement that the potion contain a level 1 effect which satisfies the quest.

Example:
```
optionalRequirements:
  - onlyWeakPotions: true
```

##### maximumIngredients
*Value range: 1-3*
If specified this property will specify a requirement that a potion have only n types of different ingredients where n is a value between 1 and 3.

Example:
```
optionalRequirements:
  - maximumIngredients: 3
```

##### ingredientNotAllowed
If specified this property will specify a requirement that a potion not contain a specific ingredient. The value of this property should be set to a valid ingredient id. You can find a full list of valid ingredient ids (and how to reference mod ingredient ids) [here](https://github.com/RoboPhred/potioncraft-crucible/wiki/Crucible-Package-Reference#customer_itmes).

Example:
```
optionalRequirements:
  - ingredientNotAllowed: Waterbloom
```

##### needAtleastOneIngredient
If specified this property will specify a requirement that a potion contain at least one of a specific ingredient. The value of this property should be set to a valid ingredient id. You can find a full list of valid ingredient ids (and how to reference mod ingredient ids) [here](https://github.com/RoboPhred/potioncraft-crucible/wiki/Crucible-Package-Reference#customer_itmes).

Example:
```
optionalRequirements:
  - needAtleastOneIngredient: Waterbloom
```

##### mainIngredient
If specified this property will specify a requirement that at least half of the potion's ingredients are a specific ingredient. The value of this property should be set to a valid ingredient id. You can find a full list of valid ingredient ids (and how to reference mod ingredient ids) [here](https://github.com/RoboPhred/potioncraft-crucible/wiki/Crucible-Package-Reference#customer_itmes).

Example:
```
optionalRequirements:
  - mainIngredient: Waterbloom
```

### dialogue
*required*

A collection of properties specifying the full dialogue tree for the trader interaction at this closeness level.

Dialogue is specified in a tree format using dialogue nodes and answers. Dialogue nodes specify some sort of dialogue and a list of answers the player can choose from. Answer nodes specify the text of the answer as well as what happens when that answer is chosen. This can be done by specifying another dialogue node with the nextNode property or by marking it as a isConversationEndAnswer. If neither property is set the answer will simply return to the previous dialogue node.

#### dialogueText
*required*
A property defining the customer's dialogue text for this dialogue node.

This can take two forms.

By setting it to a text value, you can specify the text in all languages:
```
dialogueText: Hey, I need a potion.
```
Or, you can set it to a map of text in different languages:
```
dialogueText:
  en: Hey, I need a potion.
  es: Oye, necesito una poción.
  ```

#### isQuestNode
*optional*

This is a property specifying whether or not this dialogue node is a quest node. Only one quest node can be specified per dialogue tree.

Setting this to true will treat this dialogue as a quest node. This will mean that only a single answer will be allowed and the scales will be available for a potion to be offered to the trader.

When constructing traders this field will be ignored for the first dialogue node. Traders must start with a regular dialogue node.

If left unspecified for all dialogue nodes, the second dialogue node will be selected as the quest node.

#### answers
*optional*

*1-4*

A collection of properties specifying all possible player responses for this dialogue node.

If left unspecified, a back button will be created for you in cases where a back button is necessary.

Answer nodes specify the text of the answer as well as what happens when that answer is chosen. This can be done by specifying another dialogue node with the nextNode property or by marking it as a isConversationEndAnswer or isBackToBeginningAnswer. If none of these properties are set the answer will simply return to the previous dialogue node.

Only a single answer node may be specified for a quest dialogue node. On non-quest nodes up to 4 answers can be specified. If none of the 4 answers are back buttons and there is no way back by exploring the dialogue tree the last answer will be removed and a back button will replace it to prevent soft locks.

Note: you do not need to include answer nodes for the default answers for quest nodes. These include:

*Give potion
Start haggle
End dialogue*



##### answerText
*required*

A property defining the response text for this answer node.

This can take two forms.

By setting it to a text value, you can specify the text in all languages:
```
answerText: Why do you need this potion?
```
Or, you can set it to a map of text in different languages:
```
answerText:
  en: Why do you need this potion?
  es: ¿Por qué necesitas esta poción?
  ```
##### nextNode
*Optional*

A collection of properties which specify a dialogue node. For a full description of the available properties see [dialogue](https://github.com/AndrewFahlgren/potioncraft-crucible/wiki/Crucible-Package-Reference#dialogue)

If unspecified this answer will be treated as a back button, going back to the previous node unless isConversationEndAnswer or isBackToBeginningAnswer is specified.

##### isConversationEndAnswer
*Optional*

This is a property specifying whether or not this answer node will end the conversation when chosen by the player.

Setting this to true will treat this answer as an end of conversation node.

If left unspecified, the value will be set to false.

##### isBackToBeginningAnswer
*Optional*

This is a property specifying whether or not this answer node will work as a back button which returns to the first dialogue node.

Setting this to true will treat this answer as a back to beginning node meaning when this answer is selected the player will be returned to initial dialogue node.

If left unspecified, the value will be set to false.