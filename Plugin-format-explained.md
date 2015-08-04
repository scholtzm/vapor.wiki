# Introduction

Vapor plugins are simple JavaScript objects with 2 properties:

* "name" (`string`) - unique identifier
* "plugin" (`function`) - the main plugin function

To make things simple, here are couple examples, which you can use as a scaffolding for your own plugin.

#### Examples

_**my-plugin.js**_
```js
exports.name = 'my-plugin';

exports.plugin = function(VaporAPI) {
    // Do something...
}
```

_**another-plugin.js**_
```js
module.exports = {
    name: 'another-plugin',
    plugin: function(VaporAPI) {
        // Do something...
    }
}
```

Both examples are equal and they can be used the same way:

```js
var myPlugin = require('/path/to/my-plugin.js');
var anotherPlugin = require('/path/to/another-plugin.js');

// Init Vapor etc.

bot.use(myPlugin);
bot.use(anotherPlugin);
```

You can also define the plugin as anonymous object:

```js
bot.use({
    name: 'anonymous',
    plugin: function(VaporAPI) { /* Do something... */ }
});
```

For short plugins, this will work just fine but eventually you will probably want to decompose your code.

And of course, don't forget to checkout [examples](../blob/master/examples) provided directly in the repo.

