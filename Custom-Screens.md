In this section, we will explore the seamless integration of custom JVx screens into our app. By
leveraging the power of Flutter, developers can extend the functionality of the application with
specialized screens that integrate natively. This documentation provides guidelines on integrating
custom JVx screens, allowing you to create tailored user interfaces that seamlessly blend with the
rest of the app.

# How to register a custom screen
See [here](https://github.com/sibvisions/flutter_jvx/wiki/App-Manager#how-to-register-a-custom-screen).

# Data Subscriptions

Used to subscribe to data changes in [IUiService].

As an app is used, data undergoes changes. All JVx screens are already subscribed to data changes,
but custom screens and their widgets must subscribe to these changes themselves. To do this,
DataSubscriptions are utilized. When parts of a provider are updated (e.g. metadata or the data
itself), the widgets that have registered a callback will receive these changes.

Example for a data provider and a column:

```dart
static const String CONTACT_DATA_PROVIDER = "JVxMobileDemo/Con-CG/contacts#4";
static const String COLUMN_NAME_PHONE = "PHONE";
```

## registerDataSubscription

Every component/widget that should get notified about relevant changes to a data provider must be
subscribed. The first requirement is that the widget is a StatefulWidget to hold the data.
Furthermore, stateful widgets know when they are created and when they are disposed of. (initState &
dispose) Functions you must use to subscribe/unsubscribe these subscriptions.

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

| Property                  | Required | Description                                                                                                                                                                                                 |
|---------------------------|:--------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| subbedObj                 |    X     | Reference to creator of this subscription.                                                                                                                                                                  |
| dataProvider              |    X     | Data provider from which data will be fetched.                                                                                                                                                              |
| onSelectedRecord          |    O     | Will be called when the selected row changes. If the selected row is not yet fetched, returns null.                                                                                                         |
| onDataChunk               |    O     | Will be called when the data in the subscribed range changes.                                                                                                                                               |
| dataColumns               |    O     | Which columns to subscribe to. If null, all will be retrieved. Works for both onDataChunk and onSelectedRecord. The order of this list is important, as it will be used to determine the order of the data. |
| from                      |    O     | Index from which data will be fetched. Must be >= 0 if onDataChunk is not null.                                                                                                                             |
| to                        |    O     | Index to which data will be fetched. If null or -1 - will return all data from provider and fetches all if necessary.                                                                                       |
| onMetaData                |    O     | Will be called if the meta data changes.                                                                                                                                                                    |
| onDataToDisplayMapChanged |    O     | Will be called if data maps of referenced data books are changed.                                                                                                                                           |
| onReload                  |    O     | Called with the selected row index of the data provider when it has been reloaded by the server. The return value of this function then acts as the new `to` of this subscription.                          |
| onPage                    |    O     | Will be called when a data page is reloaded.                                                                                                                                                                |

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

onDataChunk can only be used if from is >= 0. Will receive records up to `to`. If no `to` is set,
will receive all the data of this data provider.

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
