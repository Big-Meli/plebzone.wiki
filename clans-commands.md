# Clans Commands
##### The commands for clans page will not show or tell you what clans is but rather attempt to explain how to use the commands correctly first time! For an explanation of what the clans plugin is/does for plebzone, please see [this page](https://github.com/Big-Meli/plebzone/wiki/clans) 

To begin, we'll give a quick list of the commands and what they do, and then for a brief on how to use them!

````yaml
/clan [<text>]
/clans
/clan-create <text>
/clan-invite <text> <offline player>
/clan-chat
//clan-wand
//clan-claim <text>
//clan-claim-calculate
````

### `/clan [<text>]`
This command allows you to look up the information of a clan or see your own clans information! The fact that the arguments are in square brackets means that you don't have to put anything in! 

For looking up the information of any clan, you would do `/clan clanname`. For example `/clan zoomers` would show me the information of a clan called zoomers. Although this works, if you want to see the information of your own clan, it's not very efficient because as well as extra words, it also doesn't give you all information available to clan members! So let's see how we'd do that.

To look up the information of the clan that you are in, you would simply do `/clan` which sends you information like the clan balance, how many claim blocks are available, etc! So if i were in a clan called boomers for example, i would do `/clan` to get the information of that clan

### `/clans`
This command is extremely simple to use and is great for finding out things that aren't put in the `/clan` command such as placements for the season etc! It will give you a list of all clans and how they are doing in terms of what position they are as the season develops!

To use this command, you need only do `/clans` and it will work! Nothing else needed, no information needed to use it, no permissions needed to use it, you only need to do `/clans`! How easy was that!?

### `/clan-create <text>`
This command allows you to start/found/create a brand new clan that you and others (explained later) can join! It's easy to use but there are two catches:
* You can't already be in a clan (Attempting to use this command while in a clan will give you an error) 
* You can't choose the name of a clan that already exists! Choose your own name >:(
To use this command, you would do `/clan-create clanname`. For example, if i wanted to create a clan called millenials, i would do the following command, `/clan-create millenials`, and if i wasn't in a clan and that clan didn't already exist, i would have successfully started and become the leader of a clan called `millenials`! 

This command does allow names with spaces however as the developer, i don't recommend it as it may be deleted if future versions of the clan plugin through bug fixes in the same season of the clan creation may see that clan names with spaces are discontinued in terms of support!

### `/clan-invite <text> <offline player>`
This command allows you to send, accept or reject an invitation from a player. Don't be fooled by the fact that it says `<offline player>`, this type accepts online and offline players, it is just there so that you can accept, reject and them to and from people who aren't online at the moment.

To use this command, there are 3 different options that you can put for the second argument (`<text>`). For these examples, i will assume that the player i am sending, accepting and rejecting an invitation to/from is `Big_Meli`:
* `/clan-invite send Big_Meli` would send an invite to a player called Big_Meli
* `/clan-invite accept Big_Meli` would accept an invite from a player called Big_Meli
* `/clan-invite reject Big_Meli` would reject an invite from a player called Big_Meli
when you join a clan, your invites list is deleted!
You can only accept or reject an invite from someone if you:
* Aren't in a clan
* Have an invite from them

### `/clan-chat <text>`
The alias for this command is `/cc <text>` e.g you can use the latter format as opposed to the former for time saving reasons!

This command will send a message to each player who is a member of the clan! So for example, if i wanted to tell everyone in the clan that the farm is not working, but didn't want others to know, i would do one of the following:
* `/clan-chat The farm isn't working guys!`
* `/cc The farm isn't working guys!`

### `//clan-wand`
This command is what will give you the tool to select different positions for the region of your clan claim, right click to set the first position, left click to set the second position, for now, that's all you need to know!

### `//clan-claim <text>`
<text> is discontinuing support, please use `//clan-claim`
This command will only work if you are the leader of the clan you are in, if you want a region claimed, ask the clan leader

This command will claim the blocks in your selected region for your clan, however to use it you must have a region selected. It will claim blocks as if the first and second positions are opposite corners of a square and so you could build this square to mark out exactly what you want claimed!

If your clan has enough claim blocks, you will have claimed the region, the starting amount of claim blocks for any clan is 4(16x16x16) claimblocks so i think it should be enough. I understand that even with me saying it, it's much easier to explain in person so if you can't quite grasp it from here, i wouldn't mind explaining it over a voice call!

Once the region is claimed, only you and your clan members will be able to access it! So no unannounced resource shortages and no griefers!

### `//clan-claim-calculate`
This command is rather simple, like `//clan-claim` you need to have first and second positions set for it to calculate the region however with this one, it will tell you how many blocks are in the region and won't take them away from your clan total for if you want to make adjustments!