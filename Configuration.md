Configuration file uses JSON to store the values.

Default configuration file in this repo (sample.config.json) looks like this:

```json
{
  "username": "",
  "password": "",
  "displayName": "",
  "state": "online",
  "admins": [ "" ],
  "logs": {
    "dateFormat": "YYYY-MM-DD HH:mm:ss",
    "consoleLevel": "info",
    "fileLevel": "debug"
  },
  "plugins": {}
}
```

Let's go through the options.

## Options

Option | Type | Description | Possible choice (* marks any)
------ | ---- | ----------- | ---------
username | `string` | Steam account username | *
password | `string` | Steam account password | *
displayName | `string` | Name that will be used | *
state | `string` | Initial online state | [Note #1]
admins | `Array.<string>` | Array of 64 bit Steam IDs | *
logs | `Object` | Settings for logger | *
dateFormat | `string` | Date format string | *
consoleLevel | `string` | Logging level of console | `debug`, `info`, `warn`, `error`
fileLevel | `string` | Logging level of file | `debug`, `info`, `warn`, `error`
plugins | `Object` | Plugins to be loaded | *

**Notes:**

1. Values come from [EPersonaState enum](https://github.com/SteamRE/SteamKit/blob/master/Resources/SteamLanguage/enums.steamd#L34-L46). Vapor is fairly flexible when dealing with this value, therefore it's not case sensitive nor does it have to be complete, e.g. "trade" is translated to "Looking to Trade". The value shouldn't contain any spaces though.

## Example

An average configuration file could look like this:

```json
{
  "username": "MyUsername",
  "password": "MyPassword",
  "displayName": "Vapor Bot",
  "state": "lookingtotrade",
  "admins": [ "76561197960435530", "76561197968459473" ],
  "logs": {
    "dateFormat": "DD.MM.YYYY HH:mm:ss",
    "consoleLevel": "debug",
    "fileLevel": "debug"
  },
  "plugins": {
    "decline-group-invites": {},
    "decline-trade-requests": {},
    "vapor-friendslist": {
      "limit": 100,
      "welcomeMessage": "Hello! Thanks for adding me."
    },
    "vapor-storehouse": {}
  }
}
```

**username, password, displayName** - these are pretty clear

**state** - initial online state will be set to "Looking to Trade"

**admins** - there are 2 admins

**logs** - `dateFormat` has been slightly changed and also `consoleLevel` has been set to `debug`

**plugins** - we are loading 4 plugins:

1. `decline-group-invites` - has no special settings (denoted by empty settings object `{}`)
2. `decline-trade-requests` - has no special settings either
3. `vapor-friendslist` - has special settings, `limit` and `welcomeMessage`
4. `vapor-storehouse` - has no special settings

In-depth explanation of plugins is provided in this wiki.