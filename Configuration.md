# Startup Options
```yaml
# The bot token get from here https://discord.com/developers/
token: ""
# The guild id. Get using developer mode in discord and then right-clicking on the server, then copy id
# \__ go to Settings > Advanced > Developer Mode
guild_id: ""
```
> [!CAUTION]
> These two values are needed for the bot startup, if they are not present, the bot will intentionally crash

### `TOKEN`
> The token can be found on discord developer portal by creating a new application and then resetting the token, copying it and pasting it inside the config file. 

### `GUILD_ID`
> The guild id can be optianed by activating developer mode and rightclicking on server and then copying the id

---

# Activity Configuration

```yaml
# The activity type of the bot [COMPETING, CUSTOM_STATUS, LISTENING, PLAYING, WATCHING]
activity_type: "PLAYING"
# The text being displayed
activity_content: "/help"
```

### `ACTIVITY_TYPE`
> The activity type is how the `activity_content` is going to be displayed, for example _"Playing /help"_ in this case. Only choose the listed activity types or this will produce an error

### `ACTIVITY_CONTENT`
> What is going to be displayed alongside the type

---

# Rules

```yaml
# Rules Settings
rules:
  pastebin: ""
  embed_footer: "Official Server Ruleset"
```

### `PASTEBIN`
> Your servers rules pastebin id

### `EMBED_FOOTER`
> What do you want to be displayed on the embed footer?

---

# Commands

```yaml
# Commands that are activated by default remove to deactivate, default ["help", "template"]]
commands: ["help", "template"]
```

### `COMMANDS`
> This is a list of commands that are enabled so if you want to disable a command just remove it from this list and it will no longer be loaded on startup

---

# Command Settings

```yaml
# Command settings
# 'default_permissions' is pretty clear, find all permissions in this Javadoc https://docs.jda.wiki/net/dv8tion/jda/api/Permission.html.
command_settings:
  help:
    default_permissions: ["ADMINISTRATOR"]
    description: "Command annotations and explanations"
  template:
    default_permissions: ["ADMINISTRATOR"]
    description: "Command for pasting certain templates"
```

### `DEFAULT_PERMISSIONS`
> A list of the permissions you need to use this command, you can add all permission contained in this [Javadoc](https://docs.jda.wiki/net/dv8tion/jda/api/Permission.html.). All need to be in `CAPS` so make sure they are to avoid errors

### `DESCRIPTION`
> Description of the command displayed when used

---

# Support Settings

```yaml
  # Enter ROLEIDS of roles to automatically add to new tickets
  roles_access_support_tickets: []
  # Enter ROLEIDS of roles that should be able to interact with unban requests
  roles_access_unban_tickets: []
  # Which channel should unban requests be send to
  unban_channel_id: ""
```

### `ROLES_ACCESS_SUPPORT_TICKETS`
> Which roles are to be automatically added to newly created support tickets. This list has to contain the exact role id or else it will produce errors. Get it by activating developer mode and then rightclicking on the role in the server settings and then copying the id

### `ROLES_ACCESS_UNBAN_TICKETS`
> This is a list of roles that are able to interact with send unban request, enter the roleid like stated below or else this will also produce error codes

### `UNBAN_CHANNEL_ID`
> This is the channel that unban requests are send to, get the channelid by again activating developer mode, right clicking on the channel and then copying the id. If the id is incorrect this will again produce an error

---

# Cedmod

```yaml
cedmod:
  # Should Cedmod integration features be established or deactivated?
  active: false
  # Include https://
  instance_url: ""
  # Exclude Bearer, just plain api key
  api_key: ""
  # This bot is only able to unban people that are on this banlist (feature for multi banlist bans coming in the future)
  master_ban_list_id: ""
```

### `ACTIVE`
> Are cedmod features allowed or not, this will deactivate automatic unbans and more if set to `false`, set to `true` to activate

### `INSTANCE_URL`
> Your instancle url, syntax is this `www.PROJECT.cmod.app`. Please dont paste any https:// in there, because it will break and produce multible errors and even crashes

### `API_KEY`
> Your cedmod api key. To get it, go all the way down in the settings and then create a new a api user and give it all permissions or atleast the ones this bot need which are unbanning abilites. Then click on `VIEW` to see the key, if you click on it 2 times, the old key will be deleted <div><img src="https://github.com/user-attachments/assets/89674e36-8187-4916-8989-c22f849fbd38"/><img src="https://github.com/user-attachments/assets/3bffbc3f-52ef-4281-bbae-948c794f0ac0"/><img src="https://github.com/user-attachments/assets/facfd65a-0ff2-4b49-b132-1df9000c348b"/></div>

### `MASTER_BAN_LIST_ID`
> Get your masterbanlistid by going to Management > Banlist, and then copying the key of your main ban list, only players on this list will be able to be unbanned by this bot so you are able to put users that should not be unbannable by this bot on another banlist <div><img src="https://github.com/user-attachments/assets/3e48f75f-0740-48f4-9adc-2500d954995d"/><img src="https://github.com/user-attachments/assets/a12a95da-317f-47ad-96bf-d4bcdd893bb4"/></div>
