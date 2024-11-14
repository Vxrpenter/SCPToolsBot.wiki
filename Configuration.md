# Startup Options
```yaml
# The bot token get from here https://discord.com/developers/
token: ""
# The guild id. Get using developer mode in discord and then right-clicking on the server, then copy id
# \__ go to Settings > Advanced > Developer Mode
guild_id: ""

# Translations
load_translation: "en_us"
```
> [!CAUTION]
> These values are needed for the bot startup, if they are not present, the bot will intentionally crash

### `TOKEN`
> The token can be found on discord developer portal by creating a new application and then resetting the token, copying it and pasting it inside the config file. 

### `GUILD_ID`
> The guild id can be optianed by activating developer mode and rightclicking on server and then copying the id

### `LOAD_TRANSLATION`
> Which translation file from the folder should be loaded in? (Default `en_US`)

---

# Debugging
```yaml

# Should debug mode be activated?
debug: false
# Should additional debug info be displayed?
advanced_debug: false
```
### `DEBUG`
> Defines if debug information like database usage should be displayed in the console

### `ADVANCED_DEBUG`
> Defines if advanced debug info with small values should be written to the console

---

# Database
```yaml
database:
  # Which predefined database set should be used, choose between [NONE, SQLITE]
  # ** WARNING ** if you set this to none, and no other database option is given the process will crash on startup
  use_predefined_database_sets: "SQLITE"
  # ** WARNING ** When using custom, you may experience issues. This is a work in progress feature, so it is unstable, please report problems on the GitHub page (currently not working)
  # Which type of custom db should be used: [SQLITE, MySQL, Postgresql, MongoDB, MariaDB]
  custom_type: ""
  # Here you can input a custom database url to connect to. This will only work when setting predefined to NONE
  custom_url: ""
  # Here you have input the custom db password
  custom_username: ""
  # Here you have to enter the password of your db session
  custom_password: ""

```

### `USE_PREDEFINED_DATABASE_SETS`
> Just selects which of the predefined databases to use. These have been tested well with the bot and will set themself up automatically, currently only SQLite is supported

> [!CAUTION]
> The custom database function is not implemented yet

### `CUSTOM_TYPE`
> What type of custom database should be used, choose from SQLite, MySQL, Postgresql, MongoDB or MariaDB

### `CUSTOM_URL`
> the url of your custom database. Can be a path to a directory or an ip and port for an external database server

### `CUSTOM_USERNAME`
> If your database does not have users then ignore this. Enter the username of the user you want to access the databse with

## `CUSTOM_PASSWORD`
> If your database does not have users then ignore this. Enter the password for the user that you defined by name already if there is one set. If the user does not require a password, which is a really bad idea, then you can just leave this empty and the bot will try to connect without a password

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

# Regulars

```yaml
regulars:
  # Should example configuration be created (deactivate if you want to delete the example config)
  create_example_configuration: true
  # Should the bot only load from specified folder within the /regulars/ folder?
  only_load_certain_folder: false
  # Specify which folders should be specified if the option above is active
  only_load_folders: []
```

### `CREATE_EXAMPLE_CONFIGURATION`
> this just specifies if you want to create an example config file. You can deactivate this after you understand how the formatting works

### `ONLY_LOAD_CERTAIN_FOLDERS`
> when you have many regulars saved in the folder, but only right now want to use some specific ones you can activate this

### `ONLY_LOAD_FOLDERS`
> only takes effect if `only_load_folders` is active. Specifies the folders that should be loaded

---

# Notice of Departure

```yaml
notice_of_departure:
  # Which channel should the form be sent to be accepted by moderators?
  decision_channel_id: ""
  # Which channel should the departures be sent to?
  notice_channel_id: ""
  # List of role's that are able to accept/dismiss/revoke notices (INPUT ID'S ONLY)
  roles_access_notices: []
  # ONLY CHANGE THIS IF YOU KNOW WHAT YOU'RE DOING
  check_on_startup: true
  # Put the following in the type: [NANOSECONDS, MICROSECONDS, MILLISECONDS, SECONDS, MINUTES, HOURS, DAYS]
  check_type: "HOURS"
  # The rate at that the notices are checked.
  check_rate: 1
```

### `DECISION_CHANNEL_ID`
> Id of the channel to send the initial accept/decline notice of departure method for staff to decide. Get the id by right-clicking the channel and copying the id

### `NOTICE_CHANNEL_ID`
> Id of the channel to send the final accepted notice messages to, sort of used to keep track of them. Get the id by right-clicking the channel and copying the id

### `ROLES_ACCESS_NOTICES`
> List of role-ids that are able to access the descision and notice tickets and interact with the buttons

### `CHECK_ON_STARTUP`
> Should the notices be check up on startup or not (does not actually do anything rn because the code just went missing, WTF)

### `CHECK_TYPE`
> TimeUnit that the `ScheduledExecutorService` utilizes. You can choose between these values [NANOSECONDS, MICROSECONDS, MILLISECONDS, SECONDS, MINUTES, HOURS, DAYS]

### `CHECK_RATE`
> The rate at that the notices are checked, this is basically the number thats applied to the type you slected above and you should keep this in mind when using smaller TimeUnits and not adjusting this correctly may lead to problems later on. For example heavy performance issues caused from too many actions accuring

---

# Cedmod

> [!CAUTION]
> Api features can only be enabled when requested specificaly and are not on by default (I can't change any of that so if you want to use them you have to request it to be enabled for your instance)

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
