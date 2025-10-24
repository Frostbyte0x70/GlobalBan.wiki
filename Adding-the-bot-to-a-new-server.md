This page documents the steps that should be followed to add the bot to a new server.

# Preliminary steps (host)
These steps must be performed by the host of the bot. If you're reading this as a server admin who wants to add the bot to your server, you can skip this section.

First, the host of the bot must run `/whitelist add <server id>` to allow the bot to be added to the desired server. Otherwise, the bot will leave the server right after being added.

Then the host must retrieve the invite link of the bot. This link is printed to the console after the bot starts. It's also available at https://discord.com/developers/applications after marking the bot as public

# Inviting the bot
The bot can be added to the new server by using the invite link provided by the host. The bot requires the **Ban Members** permission to work. Make sure you enable it when adding it to the server, or right after doing so if the bot does not request it.

Once the bot is added to the server, you can use slash commands to interact with it.

> [!IMPORTANT]
> Slash commands sometimes take a while to update. If you cannot see any commands for the bot, try waiting a couple minutes or reloading your Discord client.

# Bot role
When you invite the bot, a new role with the same name as the bot will be created. The bot can only ban people whose highest role is under the bot role, so make sure to move the bot role up in the role list so bans are correctly applied. However, you shouldn't place it above your moderator role for security reasons.

# Settings
Once the bot is in the server, one of the first things you should do is review its settings and set the values you wish. For a full list of settings, check [Server settings](Server-settings). At the very least, make sure to **set a notifications channel** so you can receive messages from the bot. This channel should be a private channel visible only to your moderators.

You can check the current value of all settings with `/settings show`.

# Set command permissions
Commands have a default permission required to use them (as listed in [Commands](Commands)). However, you can individually configure which roles and users can use each command, and which channels it can or cannot be used in. You should make sure that your moderators and admins can use the different commands. To set command permissions, go to `Server Settings > Integrations`. You must have both the Manage Server and Manage Roles permissions to do this.

# Review trusted servers
When a server issues a global ban, it will only be automatically applied in your server if the origin server is on your trusted servers list. By default, this list only includes the main server that hosts the bot. You can run `/trusted show` to check what servers the bot is in, and add the ones you'd like to trust with `/trusted add <server id>`. To trust all existing servers, you can use `/trusted add all`.

You will still receive ban requests from non-trusted servers, but you can choose whether to manually apply the ban or not for each request.

You can also use `/settings trust_new_servers` to set whether new servers the bot is added to will be trusted by default or not (existing servers must be manually added to the trusted list).