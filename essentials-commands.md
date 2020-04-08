# Essentials
##### The commands for essentials page will not show or tell you what essentials is but rather attempt to explain how to use the commands correctly first time! For an explanation of what the clans plugin is/does for plebzone, please see [this page](https://github.com/Big-Meli/plebzone/wiki/essentials) 

To begin, we'll give a quick list of the commands and what they do, and then for a brief on how to use them!

````yaml
/tpask <offline player>
/tpaccept <offline player>
/tpdeny <offline player>
/setwaypoint <text>
/removewaypoint <text?
/waypoint <text>
/waypoints
````

### `/tpask <offline player>`
This command will send a teleport request to the player, just like explained on the clans plugin page, the fact that it says <offline player> shouldn't be taken literally because it accepts all types of players. More importantly for this command, the player MUST be online for you to be able to send them a teleport request. The request is for you to be able to teleport to them.

It also has an alias, for example, if i wanted to request a teleport to a player called Big_Meli, i would do one of the following:
* `/tpask Big_Meli`
* `/tpa Big_Meli`
And if they were online, it would work. After the request is sent, the person has 2 minutes to either accept or deny it, with the commands coming up. If it is not accepted after 2 minutes, it's automatically rejected

### `/tpaccept <offline player>`
This command will accept a teleport request from the argument player if that teleport request exists. For example, if i had received a teleport request from a player called Big_Meli, to accept the request to teleport to me, i would do `/tpaccept Big_Meli`. This however only works within 2 minutes of the request being sent

### `/tpdeny<offline player>`
This command will deny a teleport request from the argument player if that teleport request exists. For example, if i had received a teleport request from a player called Big_Meli, to deny the request to teleport to me, i would do `/tpdeny Big_Meli`.