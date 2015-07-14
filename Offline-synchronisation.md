The following cases have been considered. The implemented solution is outlined below each case.

- Alarms downstream
    - Only triggered when the user initially logs in and on GCM notifications. Both these scenarios requires that the user is online. Handled by the Android SyncAdapter.

- Alarm upstream
    - Triggered by the user and handled by the Android SyncAdapter.

- Initial login
    - Requires connectivity.

- Location upstream
    - Previous locations when the user was offline is not needed by this system. Therefor location updates are suspended when the user is offline.

- GCM registration ID upstream
    - Triggered by the GcmListenerService and handled by the Android SyncAdapter.

- Sensors data downstream
    - Skip polling of sensor data if device is offline. Only poll sensors when dashboard view is active.

## NetworkChangeReceiver

The NetworkChangeReceiver listens on the android.net.conn.CONNECTIVITY_CHANGE intent and sets the appropriate variable in ServerSync depending on whether we have internet connectivity or not. This variable is checked each time the app wants to update its location to the server or download sensor data. If the device is offline the app will not update or download information.