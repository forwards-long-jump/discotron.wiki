# Code style
We use eslint to validate the style of our code, check the `.eslintrc` file to see which rules we use. In general, try to match the code style of the rest of the code and you will be fine. When you make a pull request we automatically check your code style and you will be notified if you have to change it.

# Naming
We try to use the same naming convention as the Discord.js for names related to Discord, e.g:
* Discord server = `guild`
* Discord user = `user`
* Discord bot we are hosting = `client`
* Discord username = `username`
* Discord "tag" (e.g: #1234) = `discriminator`
* Discord full username (e.g: Username#1234) = `tag`
* Discord ids = `(user|group|guild)Id`

Discotron can load "repositories" which contain a collection of "plugins" (to avoid mixing them with node's *modules*). [More info](https://github.com/forwards-long-jump/discotron/wiki/Plugin-structure)

# Dashboard lazy loading
Models for the dashboard may load some data only when they are needed, e.g:
`name`, `discordId`, `commandPrefix` are always loaded when the guild is created but `members`, `roles`, `channels` are only loaded when they are accessed for the first time.

Properties that are always loaded can be accessed like a normal property, e.g: `guild.name` but properties loaded as needed must be accessed using their getter which returns a promise, e.g: `guild.getMembers().then(/*...*/)`

# Misc
* Private members are prefix by "_" and must not be accessed from outside the class
* Use getters and setters inside the class itself when applicable