> # Join permissions (Group)
*When new players join they'll join into the members permissions.*
* **/team join mcs_member**
* **/team join mcs_vip**
* **/team join mcs_builder**
* **/team join mcs_moderator**
* **/team join mcs_admin**
* **/team join mcs_owner**

> ## Owner Commands:
* **/trigger setspawn** - Summons a invisible armorstand to allow players to teleport to spawn.

> ### Admin, Permissions:
* **/trigger kill_floor_entity set (ticks)** - Kills All floor entities at tick amount time. Example, 5 ticks will be 5 mins.

> ### Admin, Warp Commands:
* **/trigger warp_name** - Renames warp of specified warp [id].
* **/trigger create_warp** - Saves warps [Id, Name, Dimension, X,Y,Z] & places into database warps.
* **/trigger del_warp** - Deletes warp from database of warps.

> ## Admin, Cooldown Commands:
- **/trigger tp_cooldown set [tick]** - Sets a cooldown for teleporting such as (homes and spawn)
- **/trigger tp_cooldown set 1** - Resets Cooldown to **"0"** so instant teleporation.
- **/trigger tp_cooldown set 3** - Sets cooldown to **"3 seconds"** to teleport to the destination.

> ### Moderator, Commands:
* **/trigger spectator** - Changes gamemode into Spectator mode.
* **/trigger god** - Grants player resistance X. Once triggered again to disable.
* **/trigger warps** - Displays a list of warps.
* **/trigger warp** - Teleports player to a warp example: **/trigger warp set [id]**
* **/trigger day** - Sets time to day.
* **/trigger afternoon** - Sets time to afternoon.
* **/trigger night** - Sets time to night.
* **/trigger clear** - Clears weather of rain / lightning.

> ## VIP, Commands:
* **/trigger gravestone** - Teleports player to [Dimension, X,Y,Z] gravestone where player died.
* **/trigger creative** - Changes gamemode into Creative mode. With (limited creative) player must have a **EMPTY Inventory** to toggle this command.
* **/trigger survival** - Changes gamemode into survival.

> ## Member, Teleportation:
* **/trigger tpa** - requests all users a teleportation in chat.
* **/trigger tpaccept** - toggles when player in chat is requesting a teleportation!

> ### Member [Sethomes]
* **/trigger sethome_1** - Sets players first, home.
* **/trigger sethome_2** - Sets players second, home.
* **/trigger sethome_3** - Sets players third, home.

> ### Member [Homes]
* **/trigger home_1** - Teleports player to their first, home.
* **/trigger home_2** - Teleports player to their second, home.
* **/trigger home_3** - Teleports player to their third, home.

> ### Member [Delete Homes]
* **/trigger delhome_1** - Deletes players first, home.
* **/trigger delhome_2** - Deletes players second, home.
* **/trigger delhome_3** - Deletes players third, home.

> ## Member [Spawn/Rules/Sit] Commands:
* **/trigger sit** - Allows the player to sit on [Floor, Slab, or stair].
* **/trigger spawn** - Teleports player to spawn.