This guide (more of an example) can be considered advanced. If you haven't read [Guide: Making a simple external plugin](../wiki/Guide:-Making-a-simple-external-plugin), do it now.

Making two plugins communicate is very simple. All the functionality you need is provided by Vapor's API.

**example-emitter**

```js
module.exports = function(VaporAPI) {
    var Steam = VaporAPI.getSteam();

    VaporAPI.registerHandler({
            emitter: 'steamFriends',
            event: 'friendMsg'
        },
        function(user, message, type) {
            if(type === Steam.EChatEntryType.ChatMsg) {
                VaporAPI.emitEvent('upperCasedFriendMessage', user, message.toUpperCase(), type);
            }
        }
    );
};
```

**example-responder**

```js
module.exports = function(VaporAPI) {
    var log = VaporAPI.getLogger();

    VaporAPI.registerHandler({
            emitter: 'plugin',
            plugin: 'example-emitter',
            event: 'upperCasedFriendMessage'
        },
        function(user, message, type) {
            log.info('Received message from example-emitter: ' + message);
        }
    );

};
```

This example is slightly impractical. In reality, `example-responder` could simply listen to `friendMsg` the same way `example-emitter` does.

The real usage comes from complex plugins, e.g. where one plugin handles trade offers and another one logs them to your own database.