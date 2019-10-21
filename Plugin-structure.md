# <!> This page is heavily work in progress and is subject to change as the API is being refined </!>

# Plugins

A **plugin** is a set of files which can extend the functionality of Discotron. They usually add new commands to the bot, but can also extend the dashboard by adding new statically hosted pages, for example.

Instead of providing an open interface, you are limited to interacting with the API through a set of module exports that are expected to be provided.

As of now, plugins can not define their own node modules via package.json files.

# Repositories

What you're adding to Discotron isn't an individual plugin. Instead, you add a **repository**. That is, a collection of plugins stored within a single git repo.

If you don't know what git is, I suggest doing a lot more research before digging deeper into development!

By [adding a repository](https://github.com/forwards-long-jump/discotron/wiki/Dashboard#Plugins) via its clone URL to Discotron, you effectively clone the repository and execute its code on the server. This implies that you **completely trust the code of the plugins you are loading**!

## Location

Repositories are downloaded into a subfolder of your [instance's folder](https://github.com/forwards-long-jump/discotron/wiki/Configuration-files) called `repositories`. The folder's names include a unique id, to avoid naming conflicts between repositories.

# Creating a basic plugin

The basic workflow of creating a plugin starts by creating a git repository for it. This only needs to include the folder `plugins`, which in turn can include one or more folders, each named after the respective plugin you wish to create.

The only file of relevance is a `index.js` file, which has to be placed in a plugin's folder. The folder structure looks similar to this:

```
my-repo
   .git (may be hidden)
   plugins
      my-test-plugin
         index.js
```

Try pasting the following sample code into the index.js file:

```js
module.exports.config = {
    name: "My Test Plugin",
    id: "my-test-plugin",
    description: "Test plugin for Discotron.",
    defaultPermission: "everyone",
    version: "1.0.0",
    author: "Me"
};

module.exports.commands = [{
    trigger: "hello",
    triggerType: "command",
    help: "Responds with 'Hello, world!'",
    scope: "everywhere",
    action: (msg) => msg.reply("Hello, world!");
}];
```

For brevity, a lot of parameters are left out here. See below for a more complete overview.

You can now push your changes to a remote git repository (e.g. upload on GitHub) and [try cloning it in Discotron](https://github.com/forwards-long-jump/discotron/wiki/Dashboard#Plugins).

TODO image of plugin and bot command working

For more inspiration, check out the [Discotron sample plugins repository](https://github.com/Blatoy/discotron-general-plugins). It covers some more complicated use cases of the API.

# Plugin API

TODO list of all parameters, possible values and description...