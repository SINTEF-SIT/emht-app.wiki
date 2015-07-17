## Initial start of application

The application checks the AccountManager for the number of accounts registered on our authority (account type). If there is no account registered, it will prompt the user to login in.

When the account is successfully added to the AccountManager (i.e. the user enters the server address, username and password and the application is able to retrieve a session token) the MapsActivity is shown.

## Models

The models in the application are replicated from the models in the server. Some additional fields are added to the alarm model for keeping track of whether the alarm is the active assignment and whether the alarm is to be uploaded to the server on the next sync.

The models are stored in a SQLite database using the Sugar ORM.

## Jackson

The translation and communication of the models to and from the server is achieved using the Jackon library and its Object mapper. A custom filter has been implemented to keep Jackson from retrieving the additional fields that the ORM sets on the models.

## Background services

The application runs a number of background services that either listens on intents broadcasted by the Android OS or communicates the devices location to the server and retrieves sensor data from the server.

### SyncService

Registers our SyncAdapter with the Android OS.

### RegistrationIntentService

Registers the GCM registration ID in the SharedPreferences. Triggers an event to perform a sync.

### EMHTGcmListenerService

Listens for new GCM notifications. Triggers an event to perform a sync in case of a GCM notification containing a "message" with the content "sintef.android.emht.gcm.new_assignment".

### EMHTInstanceIDListenerService

Updates the GCM registration ID in case it is ever refreshed.

### BootReceiver

Starts the ServerSync on device boot.

### AuthenticatorService

Registers our AccountAuthenticator with the Android OS.

### NetworkChangeReceiver

Listens for network events (i.e. WiFi switched on/off etc) and triggers an event to set the appropriate variable in ServerSync depending on whether we have network connectivity or not.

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