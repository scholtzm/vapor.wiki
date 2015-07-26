This guide consists of 2 parts. First part shows simple code example - Hello World. Second part explains, how to make a simple external plugin which will punish any user using swear words in chat.

## Part 1: Hello World!

Every plugin has to export a single function which takes a single argument - instance of Vapor API.

Let's look at this simple example:

```js
// We will export anonymous function which accepts single argument
module.exports = function(VaporAPI) {

    // Get active SteamFriends handler instance
    var steamFriends = VaporAPI.getHandler('steamFriends');

    // Get Steam - for the chat enum
    var Steam = VaporAPI.getSteam();

    // Register handler for the 'friendMsg' event
    VaporAPI.registerHandler({
            emitter: 'steamFriends',  // This event is emitted by 'steamFriends'
            event: 'friendMsg'        // Event name is 'friendMsg'
        },

        // This function will be executed every time the 'friendMsg' event fires
        function(user, message, type) {

            // This is why we called 'getSteam()' earlier - we are only interested in 'ChatMsg' type
            if(type === Steam.EChatEntryType.ChatMsg) {

                // We use the client instance to send the 'Hello World!' message back to the user
                steamFriends.sendMessage(user, "Hello World!");
            }
        }
    );

};
```

Yep, that was pretty simple. Let's create an external plugin from scratch.

## Part 2: Simple chat filtering plugin

You should have node.js and npm installed before starting this part. Knowing your way around command line / terminal is useful. If you know how node.js modules work, this will be trivial to follow.

The goal of this guide is to create an external Vapor plugin which is going to listen to chat messages and if the other users uses a swear word, we will punish him.

**Here are our plugin requirements:**
- list of swear words has to be configurable
- 2 punishment actions will be available - warning message or kick from friends list
  - punishment also has to be configurable

With these in mind, let's start.

Open command line or terminal and type:

```sh
mkdir vapor-guide
cd vapor-guide
```

"vapor-guide" is the name of the plugin we are going to use in this tutorial. It can be actually anything. Ideally, it should be prefixed with "vapor-" although it's not required.

Next:

```sh
npm init
```

Follow the on-screen instructions. If it asks for name, type the same name you picked in the previous step. Almost all options can be left to default (just press Enter). A new `package.json` file will be created in the same folder.

Next, create an empty file called `index.js`:

```sh
touch index.js
```

Open this file in your favourite text editor. In this case, I'm using Sublime Text but any text editor will work:

```sh
subl index.js
```

Let's edit the `index.js` and add our main plugin function:

```js
module.exports = function(VaporAPI) {
};
```

At this point, our code works but it won't do much.

We mentioned 2 settings in our requirements. Let's step aside and define those.

This is a JSON definition of our plugin config. Just to make it clear, this piece of code **WILL NOT** go to `index.js` but rather Vapor's `config.json`. This is just for reference, don't edit your `config.json` yet.

```json
{
    "words": [ "cow", "pig", "rat" ],
    "action": "warning"
}
```

There are 2 settings:
- `words` is an array of strings
- `action` is string; value should be either `warning` or `kick`

OK, let's add some code to our `index.js`:

```js
module.exports = function(VaporAPI) {

    var steamFriends = VaporAPI.getHandler('steamFriends');
    var Steam = VaporAPI.getSteam();
    var config = VaporAPI.getConfig().plugins[VaporAPI.pluginName];
    var log = VaporAPI.getLogger();
    var utils = VaporAPI.getUtils();

    var words = config.words || [];
    var action = config.action || "warning"

    VaporAPI.registerHandler({
            emitter: 'steamFriends',
            event: 'friendMsg'
        },
        function(user, message, type) {
            if(type === Steam.EChatEntryType.ChatMsg) {
                // Add code which will process the 'message'
            }
        }
    );

};
```

At this point, the code should be fairly self-explanatory.

There are 3 new method calls:
- `getConfig()` - returns Vapor's config object
  - `getConfig().plugins[VaporAPI.pluginName]` - returns plugin-specific config object
- `getLogger()` - returns Vapor logger
- `getUtils()` - returns instance of Utils class

Now, let's add a function which will process the chat message:

```js
// This function is new
function containsSwearWord(text, wordList) {
    for (var i = 0; i < wordList.length; i++) {
        if(text.indexOf(wordList[i]) > -1) {
            return true;
        }
    }

    return false;
}

module.exports = function(VaporAPI) {

    var steamFriends = VaporAPI.getHandler('steamFriends');
    var Steam = VaporAPI.getSteam();
    var config = VaporAPI.getConfig().plugins[VaporAPI.pluginName];
    var log = VaporAPI.getLogger();
    var utils = VaporAPI.getUtils();

    var words = config.words || [];
    var action = config.action || "warning"

    VaporAPI.registerHandler({
            emitter: 'steamFriends',
            event: 'friendMsg'
        },
        function(user, message, type) {
            if(type === Steam.EChatEntryType.ChatMsg) {

                // New code starts here
                if(utils.isAdmin(user)) {
                    return;
                }

                if(containsSwearWord(message, words)) {
                    if(action === "warning") {
                        steamFriends.sendMessage(user, "Please, do not use swear words.");
                    } else if(action === "kick") {
                        steamFriends.removeFriend(user);
                        log.warn("User with SteamID " + user + " was removed for swearing!");
                    } else {
                        log.error("Unknown action: " + action);
                    }
                }
                // New code ends here

            }
        }
    );

};
```

We added a new function which checks text for certain words. This function is used to process each chat message. We also ignore all messages from admins.

At this point, `index.js` is complete.

Last thing to do is to test our plugin. You can either:
- copy the "vapor-guide" folder to Vapor's "node_modules" folder or
- use `npm link` command (which is a lot better and let's you keep clean folder structure)

You'll also have to modify your `config.json` and add "vapor-guide":

```json
"plugins": {
  "vapor-guide": {
    "words": [ "cow", "pig", "rat" ],
    "action": "warning"
  }
}
```

And that is all folks. Launch your bot and start swearing. :smile: