# Basic Hierarchy
There is one `regulars` folder that contains all regular groups. Groups are stored in individual folders that can have any name you want to give them. In these folders there need to be one `manifest.json` and a `config.json`. The config contains the role information with playtime requirements and the manifest the name of the group and if there is a specific group role that should be applied. 

![grafik](https://github.com/user-attachments/assets/9a77c538-34cc-4b40-a400-815a4ab624da)

---

# `Manifest.json`
This is the general `manifest.json`, there shouldn't be any field names altered only the content and values
```json
{
  "name" : "",
  "description" : "",
  "custom_role" : {
    "use" : false,
    "id" : ""
  }
}
```

### `NAME`
> the name of the regular group

### `DESCRIPTION`
> Short summary of the group

### `USE`
> Should the group use a custom overall group role that is going to be ap

### `ID`
> If there is a group role then add the id here

---

# `Config.json`
This is the general `config.json`, there shouldn't be any field names altered only the content and values. You can also add as many fields as you want, this is pretty scalable
```json
{
  "roles" : [{
    "id" : "",
    "description" : "",
    "playtime_requirements" : 25
  },
    {
      "id" : "",
      "description" : "",
      "playtime_requirements" : 50
    },
    {
      "id" : "",
      "description" : "",
      "playtime_requirements" : 100
    },
    {
      "id" : "",
      "description" : "",
      "playtime_requirements" : 200
    }]
}
```

### `ID`
> The id of the playtime role

### `DESCRIPTION`
> A short description of the roles purpose/lore or smth. else

### `PLAYTIME_REQUIREMENTS`
> How much playtime must a user have to aquire this role