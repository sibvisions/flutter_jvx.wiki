In this section, we will explore the seamless integration of custom JVx screens into our app. By
leveraging the power of Flutter, developers can extend the functionality of the application with
specialized screens that integrate natively. This documentation provides guidelines on integrating
custom JVx screens, allowing you to create tailored user interfaces that seamlessly blend with the
rest of the app.

# registerScreen - [App Manager](https://github.com/sibvisions/flutter_jvx/wiki/API#appmanager)

Registers a Custom Screen which either replaces an existing screen or adds a new one. 
Should be put into the constructor of the App Manager.

Although it is recommended to provide your own menu item via `menuItem`,
especially when creating a new screen or replacing a screen in offline mode,
there are ways to evade a missing menu item:

* In case of a replacing screen and the screen is only shown online,
  the menu item provided by the original screen is being used.
* Otherwise, a menu item is constructed using the values from `customScreen`.

A `menuItem` is always required when registering an offline screen (`CustomScreen.offline`).

```dart
static const String HELLO_ID = "Hello";
```

```dart
registerScreen(
  CustomScreen(
    key: HELLO_ID,
    sendOpenScreenRequests: false,
    screenTitle: "Hello",
    screenBuilder: (context, screen) => const HelloCustomWidget(),
  ),
  menuItem: CustomMenuItem(
    label: "Hello",
    group: "Example",
    // Shortcut for Font Awesome Icons
    faIcon: FontAwesomeIcons.star,
  ),
);
```

## Screen properties

| Property               | Description                                                                                 |
|------------------------|---------------------------------------------------------------------------------------------|
| key                    | Unique ID used to identify and possibly replace a screen.                                   |
| sendOpenScreenRequests | (ShowOnline `true` must be true) Whether this screen should send open screen requests to the server. (Does not send request while in offline mode.) |
| screenTitle            | Title displayed in the AppBar when this screen is active.                                   |
| screenBuilder          | If provided, the builder is used to wrap or replace the original screen.                    |

## Menu item properties

| Property         | Description                                                          |
|------------------|----------------------------------------------------------------------|
| label            | The label text of the menu item.                                     |
| alternativeLabel | An alternative, mostly shorter, version of the label. Will be shown in the default sidemenus. If not provided, uses label instead.|
| group            | The group name under which this item should appear.                  |
| faIcon           | Shortcut to provide a FontAwesome Icon without using `imageBuilder`. |
| imageBuilder     | Builder for custom icons.                                            |

# Data Subscriptions
Used to subscribe to data changes in [IUiService]. 

As an app is used, data undergoes changes. All JVx screens are already subscribed to data changes, but custom screens and their widgets must subscribe to these changes themselves. To do this, DataSubscriptions are utilized. When parts of a provider are updated (E.g. meta data or the data itself), the widgets that have registered a callback will receive these changes.

Example for a dataprovider and a column:

```dart
static const String CONTACT_DATA_PROVIDER = "JVxMobileDemo/Con-CG/contacts#4";
static const String COLUMN_NAME_PHONE = "PHONE";
```

## registerDataSubscription

Every component/widget that should get notified about relevant changes to a data provider must be subscribed. The first requirement is that the widget is a StatefulWidget to hold the data. Futhermore Stateful widgets know when they are created and when they are disposed of. (initState & dispose) Functions you must use to subscribe/unsubscribe these subcriptions.

In your `State.initState()` method register your state to receive data updates.

```dart
IUiService().registerDataSubscription(
  pDataSubscription: DataSubscription(
    subbedObj: this,
    dataProvider: model.dataProvider,
    from: 0,
    to: FlTableWrapper.DEFAULT_ITEM_COUNT_PER_PAGE * pageCount,
    onSelectedRecord: _receiveSelectedRecord,
    onDataChunk: _receiveTableData,
    onMetaData: _receiveMetaData,
    onReload: _onDataProviderReload,
    onDataToDisplayMapChanged: _onDataToDisplayMapChanged,
    dataColumns: null,
  ),
);
```

## disposeDataSubscription

Dispose your subscription in your `State.dispose()` method.

```dart
IUiService().disposeDataSubscription(pSubscriber: this);
```


## DataSubscription

| Property          | Required | Description                                                         |
|-------------------|:--------:|-----------------------------------------------------------|
| subbedObj | X |Reference to creator of this subscription.                                               |
| dataProvider| X |Data provider from which data will be fetched.                                               |
| onSelectedRecord| O | Will be called when the selected row changes. If the selected row is not yet fetched, returns null. |
| onDataChunk| O |Will be called when the data in the subscribed range changes. |
| dataColumns| O |Which columns to subscribe to. If null, all will be retrieved. Works for both onDataChunk and onSelectedRecord. The order of this list is important, as it will be used to determine the order of the data. |
| from | O |Index from which data will be fetched. Must be >= 0 if onDataChunk is not null.                                              |
| to| O |Index to which data will be fetched. If null or -1 - will return all data from provider and fetches all if necessary. |
| onMetaData| O |Will be called if the meta data changes.                                              |
| onDataToDisplayMapChanged| O |Will be called if data maps of referenced data books are changed. |
| onReload| O |Called with the selected row index of the data provider when it has been reloaded by the server. The return value of this function then acts as the new `to` of this subscription.|
| onPage| O | Will be called when a data page is reloaded. |


### onSelectedRecord
Will be called if the currently selected record of a data provider changes. 

```dart
IUiService().registerDataSubscription(
  pDataSubscription: DataSubscription(
    subbedObj: this,
    dataProvider: CONTACT_DATA_PROVIDER,
    dataColumns: [COLUMN_NAME_PHONE],
    onSelectedRecord: (DataRecord? dataRecord) {
      // ...
      setState(() {});
    },
  ),
);
```

#### DataRecord

Null if no record is selected or if the selected record is not fetched.

| Property          | Description                                                         |
|-------------------|---------------------------------------------------------------------|
| index             | Index of this record.                                               |
| selectedColumn    | The name of the selected column.                                    |
| columnDefinitions | Info about the columns.                                             |
| values            | Values of this row, order corresponds to order of ColumnDefinitions |

You can then use `dataRecord?.values` to retrieve the data.

### onDataChunk

Will be called if the data in the subscribed range has been changed.

onDataChunk can only be used if from is >= 0. Will receive records up to `to`. If no `to` is set, will receive all the data of this dataprovider.

#### DataChunk

| Property         | Description                                                                                         |
|------------------|-----------------------------------------------------------------------------------------------------|
| data             | Map that holds the requested data. `Key` is the index in the DataBook.                              |
| columnDefinition | List of all column definitions, order is the same as the columnNames requested in DataSubscription. |
| from             | Index of the first record                                                                           |
| to               | Index of the last fetched record                                                                    |


You can then use `dataChunk.data` to retrieve the data.

```dart
IUiService().registerDataSubscription(
  pDataSubscription: DataSubscription(
    subbedObj: this,
    dataProvider: CONTACT_DATA_PROVIDER,
    from: 0,
    dataColumns: [COLUMN_NAME_EVENT, COLUMN_NAME_DAYS_FROM_TODAY],
    onDataChunk: (DataChunk dataChunk) {
       // ...
      setState(() {});
    },
  ),
);
```