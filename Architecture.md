## Events triggering the SyncAdapter

The SyncAdapter is triggered on these occasions:

- When the user initially logs in (creates the account).
- When the GCM registration ID is updated.
- When the user sends the alarm to the central.
- When a GCM notification containing a "message" with the content "sintef.android.emht.gcm.new_assignment" is received.