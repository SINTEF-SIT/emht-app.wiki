## User interaction flow

The application checks the AccountManager for the number of accounts registered on our authority (account type). If there is no account registered, it will prompt the user to login in.

When the account is successfully added to the AccountManager (i.e. the user enters the server address, username and password and the application is able to retrieve a session token) the MapsActivity is shown.

![User interaction flow](https://raw.githubusercontent.com/SINTEF-SIT/emht-app/master/wiki_resources/emht_flow.png)

## Activities

### MapsActivity

The main activity of the app. Shows a map with markers positioned at the locations of the incidents reported to the field worker.


#### Markers

The markers are generated with a custom icon showing a red triangle with a number above. The number shows where the alarm is in the queue of alarms. The user is only allowed to select the first alarm for assessment.

### AuthenticatorActivity

The login view that is displayed when the AccountManager is requested to add an account or when it is unable to sign in the current user (e.g. when the password for the user is changed on the server).

### DashboardActivity

Launched when the user selects an assignment in the map.

#### Fragments

There are three main fragments in the dashboard, replicating most of the functionality of the server.

- Registration
- Assessment
- Actions

In addition there is a DrawerFragment used to hold the slide-in menu.

The fragments are represented in two distinctly different ways, depending on the screen size of the device (i.e. if the device is a tablet or a phone). In the case of a phone, the fragments will be shown one at a time with a pager above that lets the user switch between them. In the case of a tablet all three fragments will be shown given equal width of the screen.