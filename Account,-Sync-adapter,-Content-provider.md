## Account

The account handling of the app is implemented using Androids AccountManager. The implementation assumes that there will only be one account per device (i.e. no support for switching between accounts).

### Token management

When the user successfully logs in the username and password as well as the URL of the server is stored on the account object. The AccountManager will try to retrieve the session token for the user from the server. If the server provides a 301 status code when the AccountManager submits its credentials, the password for the account is removed and the user is again presented with the login view. This should only be the case if the password for the user is changed or if the user is deleted on the backend.

## SyncAdapter

The sync adapter tries to perform three tasks whenever it is triggered:

- Send alarms marked as complete back to the server.
- Retrieve all new alarms from the server.
- If applicable, send the GCM registration ID to the server.

### SyncResult

If the sync adapter fails to perform its tasks it will update either __numIoExceptions__ or __numAuthExceptions__ of the SyncResult. This will let the Android OS know that it needs to retry the sync at a later time. **The default delay is 30 seconds that doubles at each repetitive fail.**

## Content provider

The content provider is only implemented as a stub as required by the Android SyncAdapter. The actual content in the app is handled by Sugar ORM.