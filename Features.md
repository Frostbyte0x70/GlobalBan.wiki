This page documents the main features of the bot.

# Global bans
The main feature of GlobalBan is the ability to share bans across all servers the bot has been added to. To do this, simply run the `/gban` command from one of the servers, and a ban request will be sent to all other servers. Whether the ban request actually results in the user being banned in the other servers depends on which of them trust your server (see [trust list](#trust-list) below).

<img width="700" alt="gban command" src="https://github.com/user-attachments/assets/48c2a7e6-4086-48f6-a2ab-ab7db9e20ef3" />

If another server issues a global ban, you will receive an alert in your server:

<img width="700" alt="ban message" src="https://github.com/user-attachments/assets/821f04cc-69c2-4402-aa0b-7ef8bfd6e481" />

# Trust list
Each server keeps its own list of trusted servers. Global bans issued from servers you trust will be automatically applied in your server as well. You can view and edit the list of trusted servers using the `/trusted` command. Additionally, you can decide if new servers the bot is added to should be trusted by default or not with `/settings trust_new_servers`.

Global bans issued from untrusted servers will display an alert, giving you the option to manually apply the ban if you wish.

<img width="700" alt="untrusted alert" src="https://github.com/user-attachments/assets/9030786f-6f38-4947-8642-d390d6ed299d" />

# Global alerts
You can use the `/alert` command to send a global alert about a user. This can be helpful if you'd like to warn all other servers about a member in particular without banning them outright.

<img width="700" alt="alert" src="https://github.com/user-attachments/assets/921ef5d7-7581-4e6a-b3d4-a3f8daddc565" />

# Slash commands
This bot uses Discord's built-in slash command feature, so server admins can freely set who can use each command through `Server Settings > Integrations`.

<img width="400" alt="command permissions" src="https://github.com/user-attachments/assets/b7b68152-f945-4a47-8097-8dc3caba5f9d" />

The full list of commands is documented in [Commands](Commands).