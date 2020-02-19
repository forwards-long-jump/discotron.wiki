In order to change the database schema, **migrations** must be used.

These are basically files that define a unique version of the database, and instructions on how to upgrade to / downgrade from that version.

Existing data in the database should NOT be lost, so ensure that it is carried over. This is complicated by the fact that SQLite does not have functions to add columns (a temporary table must be created). It is recommended to use a program such as [SQLite Studio](https://sqlitestudio.pl/) to edit the schema and copy the SQL code that it generates for you, as it creates the data migration boilerplate automatically.

# Creating a new migration

Simply place a new file into the `bot/migrations` folder to register it as a migration. It has to be formatted like `yyyy-mm-dd-name.js` in order to be accepted as a migration (use the commit's date).

Migrations are executed alphabetically, so ensure that your migration is the last in the list. Discotron will always upgrade itself to the latest version on startup.

The file itself is a node module which can export the following functions:

- `up(): string` Returns the SQL code needed to upgrade to this version.
- `down(): string` Returns the SQL code needed to downgrade from this version.

**TODO: up and down callback functions**

Be aware that the SQL code must be a (multi-line) string, and not a string array. SQL comments are not allowed and will throw an error. You should wrap the entire code in a transaction if you are doing multiple changes at once, to ensure that one error will not leave the database in a half-upgraded state.

# Configuration

**TODO: Config options to choose specific version to migrate to. Allow downgrade option.**