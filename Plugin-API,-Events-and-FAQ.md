Plugins are self-contained code snippets. Through plugins, one can define bots behaviour whether it is chat messaging, trading or friends list management.

## Built-in plugins vs. External plugins

There are two types of plugins:
- built-in plugins
- external plugins

*Built-in plugins* are part of this repo, they are universal, very short and provide only very simple functionality - something that doesn't necessarily need to be external.

The list of built-in plugins including their descriptions can be found in [docs/BUILT-IN-PLUGINS.md](../blob/master/docs/BUILT-IN-PLUGINS.md).

*External plugins* provide advanced functionality - friends list management, trade offer management, website interaction. These may or may not be specific to your own needs but they are certainly large enough to be separate from this repo.

## Possibilities

Every Vapor plugin has full access to following:

- complete access to all [node-steam](https://github.com/seishun/node-steam)'s enums, properties, methods and events
- access to [node-steam-groups](https://github.com/scholtzm/node-steam-groups)' methods
- custom Vapor API methods

For more information regarding node-steam and node-steam-groups, you should read their respective README files.

## Vapor API

Vapor provides simple API for plugins. This API gives you access to active Steam client and Steam enums as well as let's you emit custom events or register handlers for other events.

Latest API docs can be found in the [docs/API.md](../blob/master/docs/API.md) file which is included in this repo.

## Events

There are several event emitters in Vapor:
- `vapor` - active Vapor instance
- `client` - active Steam client
- `steamUser`, `steamFriends`, `steamTrading`, `steamGameCoordinator` - active Steam handlers
- `plugin` - custom plugin

#### vapor

Vapor emits events and any plugin can register appropriate callback function.

Event | Data | Description
----- | ---- | -----------
cookies | cookies | Array of cookies provided by Steam's `ISteamUserAuth/AuthenticateUser/v1` web API method. This method is called automatically by Vapor after successful login. This functionality was previously provided by node-steam's `webLogOn` method.
ready | - | Vapor has completely logged into Steam network.

#### steam & handlers

Active Steam client and handlers also emits events. These are described in [node-steam's README file](https://github.com/seishun/node-steam/blob/master/README.md).

#### plugin

Any plugin may emit their own events. This is done using the [API.emitEvent(event, data)](../blob/master/docs/API.md#apiemiteventevent-data) method.

Other plugins may listen to these events using the [API.registerHandler(options, callback)](../blob/master/docs/API.md#apiregisterhandleroptions-callback) method.

This is especially useful if you want to write two or more plugins which have to be coordinated.

An example of this functionality is provided in [Guide: Communication across multiple plugins](../wiki/Guide:-Communication-across-multiple-plugins)

## FAQ

#### Should my code be Vapor plugin or a regular node.js module?

Can your code benefit from Vapor events and/or Vapor API? Make it a Vapor plugin.

Can your code work on its own? Make it a regular node.js module.

E.g. If you want to make a wrapper for, let's say third party API, make it a regular node.js module. If your code adjusts bot's behaviour, write a plugin. In many cases, you will most likely combine these 2 approaches.

#### Are there any plugin name conventions?

Ideally, all publically released Vapor plugins should be prefixed with "vapor-" to make it clear that this is indeed a Vapor plugin.

#### Should I write a built-in plugin or external plugin?

You should always write an external plugin. Vapor is meant to be a project which you don't (have to) modify and which is easily updated by running `git pull`. If you have an idea for very simple built-in plugin, open an issue in this repo or make a pull request.