# Discotron instances

A **Discotron instance** is a set of **configuration files** which define the entire persistent state of the application.

By default, this is located inside of the `instance` folder in Discotron's root.

If you ever wish to reset the state of Discotron (a "fresh installation"), clear out this folder.

## Contents

A Discotron instance contains the following files

- bot.json
  - Server-side configuration (Discord bot, web server, node.js)
- dashboard.js
  - Client-side configuration (dashboard, client js)
- discotron.db
  - Server-side SQLite database storage (plugin information, persistent caches). This file is created by SQLite on startup and populated via [database migrations](https://github.com/forwards-long-jump/discotron/wiki/Database-migrations).
- repositories
  - Folder containing all plugins, each folder is its own Git repository
  - Deleting a repository folder does not fully remove the plugins, as they are also stored in the database. Remove using the dashboard instead
- .installed
  - This file is created once the install script has finished, so it will no longer try running

## Changing an instance

While the installation script automatically populates a fixed `instance` folder, you can change the location of the instance when launching Discotron. Specify the [--config-path](https://github.com/forwards-long-jump/discotron/wiki/Command-line-interface#--config-path-or--c) launch parameter to specify the location of a custom instance folder (relative to the working directory). This folder must already contain all the required files, so it is recommended to copy the contents of your original `instance` folder as a template.
