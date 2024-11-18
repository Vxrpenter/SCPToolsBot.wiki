# `Regular Possible Errors`

<h4>Got error: "Couldn't commence HTTP request to get banID, is the user banned?"</h4>

> This means that no banId could be found meaning that the user isn't banned

<h4>Got error: "Unbanning of <ID> ID failed, does it exist? (HTTP-Code)"</h4>

> This means that the unban process failed because the user is not banned/the ban id is invalid and does not exist


<h4>Got error: "GUILD ID NULL... SHUTTING DOWN"</h4>

> The bot needs a guild id set in the `config.yml` to work, like this for example: `guild_id: "<id in here>"`

---

# `Database Errors`

<h4>Sqlite data.db file not creating</h4>

> [!TIP]
> this has been fixed from `v.0.3.0` and onwards

> This is a strange error that has in testing primarily appeared on linux machines. Fix this by creating data.db file manually in the `/sqlite/` directory

<h4>Sqlige creating `data.db` somewhere else with weird name</h4>

> upgrade to version `0.3.0` or higher
---

# `HTTP Error codes`

<h4>HTTP Error Code "400"</h4>

> Bad Request meaning that the server will not process the request because it is considered to be containing a client error. This code should never appear in normal use so please create an issue if it does

<h4>HTTP Error Code "401"</h4>

> This means that the request was unauthorized which could mean that there is a problem with your cedmod api key. Check it, if it still exists or if you entered it incorrectly

<h4>HTTP Error Code "403"</h4> 

> Means almost the same as 401 so try the same solution for the problem

<h4>HTTP Error Code "404"</h4>

> This is the error code for **Not Found** meaning that for example, your instance could not be found/it does simply not exist

---

> [!NOTE]
> If you are getting an error, not stated in this documentation and are not able to fix it, please create an issue so that it can be fixed