These HTTP error codes in particular should have some error handling in place:

- 500: Internal server error
    - We should retry the request at a later time (if applicable)
- 303: Redirect
    - Probably means that our token has expired / is null. Proper handling should be to invalidate token and retry request. AccountManager will handle the updating of the user credentials in the event that they have been changed on the backend.
- 400: Bad request
    - Probably syntax error in the JSON data. Should not happen.
- 403: Unauthorised
    - Probably means that the alarm we are trying to update has been assigned to someone else.
- 404: Not found
    - We are trying to update something that does not exist. Should not happen.

Exceptions for the response codes above are implemented in RestAPIClient. They are thrown whenever encountered and are to be caught higher up in the execution chain (i.e. the SyncAdapter).