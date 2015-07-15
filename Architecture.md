## Events triggering the SyncAdapter

The SyncAdapter is triggered on these occasions:

- When the user initially logs in (creates the account).
- When the GCM registration ID is updated.
- When the user sends the alarm to the central.
- When a GCM notification containing a "message" with the content "sintef.android.emht.gcm.new_assignment" is received.

## External libraries

The following libraries are utilised in this application:

- Google Play Services
    - GCM notifications and GPS API.
- EventBus
    - Triggers events in the application. Simplifies communication between Activities, Services etc.
- Sugar ORM
    - ORM for Android using SQLite as backend. Used to store models.
- Jackson
    - Parses POJO to JSON and vice versa. Used for communicating models with the server.
- SlidingUpPanel
    - Notes panel.
- AChartEngine
    - Graphing of sensor data.
- Android Maps Utils
    - Google Maps API V2.
- UniversalImageLoader
    - Disk and memory caching of tiles in implemented TileProvider.