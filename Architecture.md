## Initial start of application

The application checks the AccountManager for the number of accounts registered on our authority (account type). If there is no account registered, it will prompt the user to login in.

When the account is successfully added to the AccountManager (i.e. the user enters the server address, username and password and the application is able to retrieve a session token) the MapsActivity is shown.

## Models

The models in the application are replicated from the models in the server. Some additional fields are added to the alarm model for keeping track of whether the alarm is the active assignment and whether the alarm is to be uploaded to the server on the next sync.

## Jackson

The translation and communication of the models to and from the server is achieved using the Jackon library and its Object mapper. A custom filter has been implemented to keep Jackson from retrieving the additional fields that the ORM sets on the models.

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