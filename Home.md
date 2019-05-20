# VTeleport - A Teleportation Request Minecraft Datapack
VTeleport allows players to send teleport requests to other players. The request can be confirmed or denied. Players are teleported to each other only with permission when requests are confirmed. Since this is a datapack with a high potential for day 1 compatibility with new Minecraft versions, servers using this datapack to handle requests will be able to update to new Minecraft releases immediately.
## Setup
Download the latest released zip file from the [releases page](https://github.com/Trainraider/VTeleport/releases) and place it in the datapacks folder inside your Minecraft world's folder. The datapack will load automatically when the world starts, or with the command `/reload`. This datapack _should_ be compatible with Minecraft version 1.13 and all future releases, until current commands are removed or syntax is altered.
## Usage
Currently there are 5 commands:
* `/trigger tpbook` - Gives you a book with with all the VTeleport commands as clickable text.
* `/trigger tpa` - Initiate a teleport request. GUI will appear allowing you to send the request. If the request is confirmed, you get teleported _to_ the other player.
* `/trigger tpahere` - Initiate a teleport request. GUI will appear allowing you to send the request. If the request is confirmed, the other player gets teleported _to_ you.
* `/trigger tpcancel` - Cancel the current request. You have a button that does the same thing after running the tpa command.
* `/function vteleport:admin/uninstall` - Completely uninstalls datapack, deletes all data, scores, tags, etc, before disabling datapack.