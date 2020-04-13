# Registering endpoints

## Plugin endpoints
// TODO

## Internal endpoints
Files created in `/dashboard/backend/endpoints` are automatically served on `/api/discotron/<path>/<filename>`

## How to register actions
Actions can be registered by exporting `get`, `post`, `put`, `delete` like this:
```js
module.exports.get = {
    authentication: "", /* Can be one of the following: owner, guildAdmin, loggedIn, everyone */
    timeToLive: 0, /* only for get */
    action: (userData, trustedData) => {
        // userData:  contains anything sent from the api
        // trustedData: contains userId or guildId if they can be trusted
        // throw new WebApiError("Invalid data provided!", "invalid-data");
        return {users: []};
    }
};
```

Values returned in the `action` function will be JSON.stringified and sent to the client. `get` endpoints *must* return a not `undefined` value or an error will be raised.

`WebApiError` exceptions will be "transfered" to the client and in the dashboard, a red banner displaying the message will show up if the action is not caught. `WebApiError` takes 2 parameters: `message` and `code`. `message` is the text displayed in the red banner.
