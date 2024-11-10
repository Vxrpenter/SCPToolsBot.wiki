# `Regular Possible Errors`

**Got error: _"Couldn't commence HTTP request to get banID, is the user banned?"_**

> This means that no banId could be found meaning that the user isn't banned

**Got error: _"Unbanning of <ID> ID failed, does it exist? (HTTP-Code)"_**

> This means that the unban process failed because the user is not banned/the ban id is invalid and does not exist


**Got error: _"GUILD ID NULL... SHUTTING DOWN"_**

> The bot needs a guild id set in the `config.yml` to work, like this for example: `guild_id: "<id in here>"`

---

# `Database Errors`

**Sqlite `data.db` file not creating**

> This is a strange error that has for our testing primarily appeared on linux machines. Fix this by creating data.db file manually in the `/sqlite/` directory

---

# `HTTP Error codes`

**HTTP Error Code _`"400"`_** 

> Bad Request meaning that the server will not process the request because it is considered to be containing a client error. This code should never appear in normal use so please create an issue if it does

**HTTP Error Code _`"400"`_** 

> This means that the request was unauthorized which could mean that there is a problem with your cedmod api key. Check it, if it still exists or if you entered it incorrectly

**HTTP Error Code _`"403"`_** 

> Means almost the same as 401 so try the same solution for the problem

**HTTP Error Code _`"404"`_**

> This is the error code for **Not Found** meaning that for example, your instance could not be found/it does simply not exist

---

> [!NOTE]
> If you are getting an error, not stated in this documentation and are not able to fix it, please create an issue so that it can be fixed