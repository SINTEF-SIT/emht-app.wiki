# Development environment setup

The project was developed using Android Studio.

## Android Manifest

Under **<root>/app/src/** copy _ExampleAndroidManifest.xml_ to _AndroidManifest.xml_.

Find the following section

`        <!-- Google Maps API Key -->
        <meta-data android:name="com.google.android.geo.API_KEY" android:value="secret"/>`

and change _secret_ to your Google Maps API key. (Go to this page for retrieving a key if you do not have one.)[https://developers.google.com/maps/documentation/android-api/]

## Generate Google Play Services configuration file

Go to (Set up a GCM Client App on Android)[https://developers.google.com/cloud-messaging/android/client]

Under "Get a configuration file"
Input _App name_ (e.g. EMHT) and _Android package name_ (e.g. sintef.android.emht) then select _Cloud messaging_ as enabled service.

Place the generated **google-services.json** in **<root>/app**.
