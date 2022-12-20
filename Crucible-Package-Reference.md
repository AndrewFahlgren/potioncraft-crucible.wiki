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

If unspecified, not sure...

##### background
The head background sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

##### contour
The head contour sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

##### scratches
The scratches background sprite. This should be the name of a png file inside your mod folder. This image should contain the "scratches" which will be overlayed on the head background.

If unspecified, not sure...

#### hairStyle
A collection of properties controlling the appearance of the customer's hair.

If unspecified, the hair of the customer specified by inheritFrom is used.

##### frontLeft
The frontLeft sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

##### frontRight
The frontRight sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

#####back
The back sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

#### face
A collection of properties controlling the appearance of the customer's face.

If unspecified, the face of the customer specified by inheritFrom is used.

##### positiveReaction
The positiveReaction sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

##### negativeReaction
The negativeReaction sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

##### idle
The idle sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

##### anger1
The anger1 sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

##### anger2
The anger2 sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...

##### happy1
The happy1 sprite. This should be the name of a png file inside your mod folder.

If unspecified, not sure...
