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
## Customer Items
An customer item defines a custom customer to add to the game.

All properties are supplied by the net.RoboPhredDev.PotionCraft.Crucible.NPC plugin unless otherwise noted.

### id
*required*

Specifies the internal name this customer template will go by. It can be used by other mods to reference your customer.

### inheritFrom
The customer template name of a base game customer to copy from. The customer will be cloned from the base game customer, meaning any option you do not specify will be copied from this customer.

Your customer will be created from a story customer with unique quests.

For base game story customers, the following template names are available:

```
Brewer
EvilDude
Fisherman
Guard
MonsterHunter
Witch

```
For Crucible-added customers, the template name will be `<mod_id>.<customer_id>`.

If left unspecified, "Brewer" will be used as the default.

### appearance
A collection of properties controlling the appearance of the customer.

If unspecified, the crucible customer will appear exactly the same as the inherited from customer.

#### headShape
A collection of properties controlling the appearance of the customer's head shape.

If unspecified, the head shape of the customer specified by inheritFrom is used.

##### mask
The head shape mask sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### background
The head background sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### contour
The head contour sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### scratches
The scratches background sprite. This should be the name of a png file inside your mod folder. This image should contain the "scratches" which will be overlayed on the head background.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### hairStyle
A collection of properties controlling the appearance of the customer's hair.

If unspecified, the hair of the customer specified by inheritFrom is used.

##### frontLeft
The frontLeft sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### frontRight
The frontRight sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#####back
The back sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### face
A collection of properties controlling the appearance of the customer's face.

If unspecified, the face of the customer specified by inheritFrom is used.

##### positiveReaction
The positiveReaction sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### negativeReaction
The negativeReaction sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### idle
The idle sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

##### anger1
The anger1 sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### anger2
The anger2 sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### happy1
The happy1 sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

#### eyes
A collection of properties controlling the appearance of the customer's eyes.

If unspecified, the eyes of the customer specified by inheritFrom is used.

##### leftEye
The leftEye sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### rightEye
The rightEye sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.


#### body
A collection of properties controlling the appearance of the customer's bace.

If unspecified, the bace of the customer specified by inheritFrom is used.

##### torso
The torso sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### leftArm
The leftArm sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

##### rightArm
The rightArm sprite. This should be the name of a png file inside your mod folder.

If unspecified, this sprite will be replaced with a blank sprite meaning nothing will be shown for this sprite.

### quests
This property takes an array of objects describing each unique quest.

#### closenessRequirement
*required*
*Ranges from 0 to infinity.*
The closeness level required for this quest to appear. Each time a player succesfully complete's an customer's quest the closeness level of the customer will rise. This quest (and corresponding dialogue tree) will only appear once a certain closeness level has been reached.

It is possible to specify a quest/dialogue for every level of closeness or any subset of the total closeness levels. For example if you wanted a customer to have three quests which form a story and then have the customer continue coming in with a repeating quest you could define four quests ranging from closeness level 0-3. 

path
This property controls the path that the ingredient will apply to the player's potion when used. This property uses the [SVG Path](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths) format, and supports the H/h (horizontal line), V/v (vertical line), L/l (line), and C/c (cubic bezier curve) commands. Paths can be easily created visually using vector art programs like Inkscape or Adobe Illustrator, or web tools like [SvgPathEditor](https://yqnn.github.io/svg-path-editor/). Keep in mind the limited command set though, as these tools occasionally try to use other unsupported commands.

Note that paths cannot start from anywhere other than the current potion bottle location, and they cannot teleport without leaving a trail. Because of these limitations, the M/m move commands act as L/l line commands.

The path command can take two forms:

# Path specified as text
path: "L 1,3"
or

# Path specifies with transforms
path:
  scaleX: 2
  scaleY: 3
  data: "L 1,3"
The second form allows you to apply scale transformations to your path. This can be useful if you are porting a path previously created for the Pantry custom ingredients mod, which used an upside-down coordinate system. Setting scaleY to -1 will let these paths be used without modification.

grindStartPercent
This value specifies how much of the path is available by default, and how much must be unlocked by grinding the ingredient with the morter. The value must be larger than 0, and less than 1. A value of 0.1 will make 10% of the path be available pre-ground, a value of 0.5 will make 50% of the path be available, and so on.

Note that you cannot use 1 to make an ingredient that does not ever need to be ground, due to the way PotionCraft interprets ingredient paths. You can instead use a value very close to 1, like 0.999.

groundColor
Specifies the color of the ground substance that appears when grinding this ingredient.

This can be a color code in a #rrggbb hexadecimal format, or a map of r, g and b values between 0 and 1.

isTeleportationIngredient
This specifies whether the ingredient makes the potion perform a "teleport" effect, as seen on the crystal ingredients in the base game.

Teleportation effect ingredients will follow the path automatically and without coming into contact with any bones along the path.

stackItems
This property takes an array of objects describing the items that appear when the player drags this ingredient out into the world.

Each stack item has the following properties:

sprite
A file path (relative to this mod's folder) of the sprite to render for this stack item.

collision
SVG path data describing the shape of the hitbox for this item when the item collides against the world (shelves, tables, ground)

This property uses the [SVG Path](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths) format, and supports the M/m (move) H/h (horizontal line), V/v (vertical line), and L/l (line) commands. Paths can be easily created visually using vector art programs like Inkscape or Adobe Illustrator, or web tools like [SvgPathEditor](https://yqnn.github.io/svg-path-editor/). Keep in mind the limited command set though, as these tools occasionally try to use other unsupported commands.

Note that collision currently only supports making the figure out of straight lines, so the C/c bezier curve commands do not function here.

The value of this property can take two forms: A svg path string, or an object containing the path and scale data:

collision: "M 5,5 L2,3 L3,2"
or

collision:
  data: "M 5,5 L2,3 L3,2"
  scaleX: 0.5
  scaleY: 0.5
selfCollision
SVG path data describing the collision of this item against other stack items, particularly when inside the mortar.

In general, this collision shape should be smaller than the sprite, to allow the stack items to compress up when placed into the mortar and ground.

Otherwise, this option has the same behavior characteristics as collision above.

positionInStack
A vector describing the position of this item when the entire stack of items is being held by the player. When making ingredients that contain multiple items, this is used to position each item relative to the mouse.

It can take the form of a comma seperated string, or an object with x and y values:

positionInStack: 2,3
or

positionInStack:
  x: 2
  y: 3
angleInStack
The angle this item takes when the entire stack of items is being held by the player.

This takes a number that represents the value in degrees.

grindsInto
This takes an array of more stack items. These items will replace the current item when the ingredient is ground in the morter.

Note that you have the option of specifying one or more items. Specifying one item is useful when setting up progressively ground sprites for a single item. Specifying multiple items can be useful when making items that need to split or break into multiple fragments.

This property is recursive, and each object in the array supports all stackItem properties.

isStackItemSolid
If set to true, the stack items will behave as solid objects when being ground in the mortar. Solid items must be crushed with some force, while non solid items smoothly grind as the pestle comes in contact with them.

soldBy
Supplied by plugin: RoboPhredDev.PotionCraft.Crucible.NPCs

Specifies one or more npc traders to sell this ingredient.

soldBy:
  - npcTemplateName: "HerbalistNpc 1"
    minCount: 2
    maxCount: 4
    chanceToAppear: 0.4
  - npcTag:
      - SellsOrganic
    minCount: 2
    maxCount: 4
    chanceToAppear: 0.4
The npc to sell the ingredient can be specified in one of two ways: The npc template can be specified directly, or a 'npc tag' can be specified.

NPC Tags
NPC Tags are the recommended way to set up ingredient sales, as they allow your ingredient to be sold by npcs added by other mods, or any future npcs the game may add during development. Each tag corresponds to an attribute an npc may have. Crucible comes with several tags automatically applied to the base game npcs, and mods may define their own custom tags.

The tags that Crucible configures by default are:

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
IsGroundhogDayNpc
For example, to make your ingredient be sold by the alchemist after the infinite repeating day has been reached, you can specify:

soldBy:
  npcTag: 
    - IsAlchemist
    - IsGroundhogDayNpc
Or, if you want your ingredient to be sold by anyone who sells crystals:

soldBy:
  npcTag: SellsCrystals
NPC Templates
PotionCraft uses a complex template system to generate its npcs. If you know the name of the specific template of the npc trader you want to sell your ingredient, you can specify it with npcTemplateName.

minCount
The minimum number of items this npc will stock. If the npc decides to stock the item (see chanceToAppear), then the number of items they will have will be between this and maxCount.

maxCount
The maximum number of items this npc will stock. If the npc decides to stock the item (see chanceToAppear), then the number of items they will have will be minCount and this.

chanceToAppear
The percent chance of this item appearing when the npc trader visits. This is in a decimal form; 0.5 is 50%, 1 is 100%.