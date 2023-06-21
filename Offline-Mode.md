The offline mode is a way to use apps without a permanent internet connection. It downloads all data
beforehand and then, while offline, lets it be shown, edited, deleted and inserted. Once you go back
online, all the changes are synchronized with the server. But for this, several steps must be taken
first.

# Prerequisites

## In the JVx application

A dedicated synchronization work-screen for the purpose of going offline. This work-screen must have
the following:

* DataBooks/DataProvider/Tables - Every data source you want access to while offline must be
  contained in this work-screen.
* An OfflineButton (JVx.mobile) - A dedicated button that signals the Flutter app to go offline when
  it is pressed.
    * Can still have an event action. When pressed, the action will be executed on the server. After
      the action has been executed, signals the Flutter app to go offline. Any preparation steps the
      app should take before going offline should be done in this action.

**Beware!** All the offline accessible data must be fetched first. Either in the event action of the
OfflineButton or before. The server does not explicitly fetch all data sources before going offline.
Once you have all this, there is nothing else to do other than pressing the OfflineButton.

## In the Flutter application

To use the data, you need offline CustomScreens which are registered in the AppManager. On how to do
this, read [here!](https://github.com/sibvisions/flutter_jvx/wiki/Custom-Screens)

The difference in setting up an offline screen vs an online screen is negligible. The only real
difference is which data provider to use for the subscription. While online, a screen communicates
his data requests with the server and must therefore use a data provider currently open on the
server. An offline screen does not have this limitation. It can access all data provider which have
been in the dedicated synchronization work-screen at the time of going offline.

### Which screen can access which data

Synchronization work-screen "Sync" + an online/offline custom screen "Custom"

While online, the screen "Custom" is not allowed to access data in data books not already contained
in the server side screen "Custom". If it is an online screen that does not send online
requests ([?](https://github.com/sibvisions/flutter_jvx/wiki/Custom-Screens#screen-properties)), it
can't access any data at all.

While offline, the screen "Custom" is now allowed to access all data books which were present in the
screen "Sync" at the time of going offline. It is not allowed to access data provider of his online
past. As communication with the server is cut and the data provider has not been downloaded while
going offline.

| Screen Name     | Custom | Online | Offline | Sends Requests | Open Data Provider Server-side | Can access data provider Online/Offline |
|-----------------|--------|--------|---------|----------------|--------------------------------|-----------------------------------------|
| Sync            | No     | Yes    | No      | Yes            | A, B, C                        | A, B, C / none                          |
| Online          | Yes    | Yes    | No      | Yes            | D                              | D / none                                |
| Online w/o Send | Yes    | Yes    | No      | No             | D                              | none / none                             |
| Offline         | Yes    | No     | Yes     | No             | none                           | none / A, B, C                          |
| On/Off          | Yes    | Yes    | Yes     | Yes            | E                              | E / A, B, C                             |

# Going offline

To go offline, simply press the OfflineButton. A progress bar will be shown, detailing the steps
being taken by the app to go offline.

![grafik](https://github.com/sibvisions/flutter_jvx/assets/72435900/194d9686-fc29-47ce-ab8d-3907909fd931)

## Indicator

To further signal the user that the app is currently offline, a banner will be shown underneath the
app bar, while the app bar itself paints itself grey.

![grafik](https://github.com/sibvisions/flutter_jvx/assets/72435900/2eefccfa-1f9a-4ef5-9c46-2342b7fdc976)

## Under the hood

The following section provides a high-level overview of the procedure involved in transitioning an
application to offline mode.

1. Button Press
    - The server will be notified that the button has been pressed.
    - If an event action has been set, it will be executed.
2. Preparation
    - Locks the phone, so it can't go to sleep.
    - Updates configuration settings and saves the necessary information, such as which work-screen
      to use for the future synchronization.
    - A progress dialog is displayed.
3. Fetching Data  ("Fetching offline data")
    - Fetches all relevant data from the server (All data provider contained in this work-screen)

4. Database Initialization ("Processing data")
    - Creates an offline repository, which then handles all requests formerly going to the server.
    - Initializes an offline database (SQLite).
        - Creates a table for all the metadata of the synchronized data provider
        - Creates a table for every synchronized data provider
        - The database is populated with the relevant data obtained from the data providers.
5. Cleaning Up:
    - The synchronization screen gets closed on the server and locally deleted.
    - An exit command is sent to the server and prepare for offline functionality.
    - Replaces the online repository with the offline one.
        - Stops the online repository to prevent further communication with the server.
    - The menu model, used for displaying menus, is cleared to reflect the offline state.
    - The progress dialog is closed, ensuring a clean user interface.

# Going back online

A button in the appbar of the menu lets you synchronize the data.
![grafik](https://github.com/sibvisions/flutter_jvx/assets/72435900/1eaece46-0f7b-41c0-9306-43fe423041e9)

There are 2 options of going online. One ("YES") synchronizes all the changes made while offline,
and the other ("Discard changes") lets you go online without synchronizing. Both will show a
progress bar, much like going offline, yet the former additionally shows the synchronization
progress, while the latter will delete all your local changes and just skip the data transfer.

"No" or clicking outside the dialog will just close it and effectively stay in the offline mode.

![grafik](https://github.com/sibvisions/flutter_jvx/assets/72435900/43c2a700-a3ce-4eef-a5ef-f6c05ea99817)

To prevent accidental discarding of changes, a follow-up question will appear.

![grafik](https://github.com/sibvisions/flutter_jvx/assets/72435900/bafa3d21-b826-4efa-b9b6-99e7c5a18c28)

## Order of DataBook-synchronization

DataBooks can't just be synchronized in any order, as this would could result in foreign key constraint exceptions. Like inserting a record in a DataBook that references another record that has yet to be written in the referenced DataBook. Therefore DataBooks get sorted by their master references. First are all DataBooks with no master reference, then all DataBooks with only one master reference above them, then those with 2 master reference DataBooks above them (Meaning that their master reference DataBook has a master reference) and so on and so on.

Once all DataBooks are sorted, the records get synchronized. The actions themselves [insert/update/delete] are ordered too.

1. Inserts all records of all DataBooks, in the order previously established.
2. Updates all records of all DataBooks, in the order previously established.
3. Deletes all records of all DataBooks, but in the **reverse** order previously established.

## Synchronization of erroneous data

The synchronization will, should any incompatibilities emerge (e.g. a new unique constraint on a
column on the server which didn't exist when going offline), skip over incompatible records instead
of halting/terminating the entire process. Afterwards, a summary will be shown, and the device will
be left in offline mode.

All successfully synchronized records will be excluded from further synchronization attempts.
Any changes to already synchronized items will of course be synchronized at the next attempt.

## Under the hood

1. Initialization
    - Creates an online repository, which then handles all requests going to the server.
    - Sends a startup notification to the server.
    - Signals the server to open the screen for the synchronization.
    - A dialog with a progress bar gets opened.
    - Locks the phone, so it can't go to sleep.
2. Synchronizing Data
    - Sorts the DataBooks according to their master references.
    - Sends all the changes of the DataBooks to the server in the following order:
        - Inserts
        - Updates
        - Deletes
    - Separately counts successfully and failed records to display in a summary.
3. After Synchronizing
    - If any records were successful or failed, shows a summary in the progress dialog.
    - If no records were needed to be synchronized, closes the dialog.
4. If any record failed
    - Switches back to the offline repository.
    - Stays in offline mode and ends here.
5. If all records were a success
    - Deletes all tables created for this application in the database and closes it.
    - Clears out all the data currently in memory.
    - Closes the screen on the server.
    - Restarts session on the server.
6. Any other error during execution of the synchronization
    - Will stay in offline mode.
    - No data will be deleted.
    - On the next re-sync, every completely synced DataBook (Even with failed records), will not be
      synced again, only if new changes have occurred.
    - Opens a dialog stating that there has been an error, with the option of immediately retrying
      the synchronization.

![grafik](https://github.com/sibvisions/flutter_jvx/assets/72435900/c508277e-f674-43da-991c-f472737ef9b1)

# Glossar
* Online repository: The class that handles requests and knows where to send them to the server. The intermediate between server and client requests.
* Offline repository: The class that also handles requests but does not forward them to a server, instead knows how to process requests locally.
* Master reference: They represent 1:n or n:m relationships. The master reference represents the databook holding entries which are referenced by their respective details. E.g. A "Person" DataBook and a "Car" DataBook. If every car has one owner, then the "Person" DataBook would be the master reference of the "Car" DataBook. If every car has multiple passengers, then the "Car" DataBook would be the master reference of the "Person" DataBook