This page documents the steps that must be followed to setup a new instance of the bot.

# Hosting and configuration
To use this bot, you must host an instance yourself. The bot needs to be hosted on a server and connected to a database.

The bot requires some configuration values that must be set through environment variables. You can view those settings on the [Environment settings](Environment-settings) page.

The main server will be the first server you add the bot to, and from where you'll run management commands.

To get a token for your bot, you must register it on https://discord.com/developers/applications. If you want others to be able to add the bot to their servers themselves, you need to mark the bot as public. Otherwise, you'll only be able to add it yourself to servers where you have the Manage Server permission.

# Adding the bot to the main server
Once the bot is running, you can use the invite link printed to the console to invite it to the main server. Restart the bot after inviting it, so it can register the main-server-only commands. Once the bot is in the server and its commands are registered, you can use slash commands to interact with it.

> [!IMPORTANT]
> Slash commands sometimes take a while to update. If you cannot see any commands for the bot, try waiting a couple minutes or reloading your Discord client.

After adding the bot to the main server, you can follow the steps in [Adding the bot to a new server](Adding-the-bot-to-a-new-server) to configure it. You don't need to whitelist the server before adding the bot to it.

# Whitelist management
Once the bot is running on the main server, you can use the `/whitelist` command to add other servers to the whitelist. Servers must be whitelisted before the bot can be added to them.