This page lists all commands that can be used with this bot. For each command, the default permission required to use it is listed, but those can be changed by server admins under `Server Settings > Integrations`.

# Mod commands
## `/alert <user> <message>`
Sends an alert to all servers about a user.

Default permission: *Ban members*.

## `/gban <user> <reason>`
Sends a global ban request for the given user for the given reason. The ban will be automatically applied in all servers that trust yours. Other servers will be given the option to apply the ban manually.

Default permission: *Ban members*.

# Admin commands
## `/settings show`
Display settings for the current server.

Default permission: *Manage server*.

## `/settings <setting> <value>`
Change the value of a setting for the current server.
Check [Server settings](Server-settings) for a list of all the available settings.

Default permission: *Manage server*.

## `/trusted show`
Show the full list of servers the bot has been added to, and which of them are on the trusted list of the current server.

Default permission: *Manage server*.

## `/trusted <add|remove> <server id|all>`
Adds or removes a server from this server's trusted list. If the second parameter is 'all', all existing servers will be added or removed from the server's trusted list.

Note that this command is only used for existing servers. New servers the bot is added to will be trusted or not depending on the value of the `trust_new_servers` setting.

Default permission: *Manage server*.

# Host commands (main server only)
## `/whitelist show`
Show the list of servers the bot can be added to.

Default permission: *Administrator*.

## `/whitelist <add|remove> <server id>`
Add or remove a server from the whitelist. If you remove a server from the list, the bot will immediately leave that server.

Default permission: *Administrator*.