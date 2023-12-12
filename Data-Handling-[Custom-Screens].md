In this section, we will explore the seamless integration of custom screens into our app and fill them with data. Developers can extend the functionality of the application with specialized screens that integrate natively.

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

## How to receive data
```dart
DataBook.subscribeToDataBook(DataSubscription pDataSubscription);
```

Every component/widget that should get notified about relevant changes to a data provider must be
subscribed. Should any data change, the relevant callback functions are called with the data that has changed. It is recommended to handle subscriptions in stateful widgets, as these widget know when they are created and disposed of, making these functions ideal to initiate a subscription and dispose of it.

In your `State.initState()` method register your state to receive data updates.

```dart
DataBook.subscribeToDataBook(
  pDataSubscription: DataSubscription(
    pSubObject: this,
    pDataProvider: model.dataProvider,
    pFrom: 0,
    pTo: FlTableWrapper.DEFAULT_ITEM_COUNT_PER_PAGE * pageCount,
    pOnSelectedRecord: _receiveSelectedRecord,
    pOnDataChunk: _receiveTableData,
    pOnMetaData: _receiveMetaData,
    pOnReload: _onDataProviderReload,
    pOnDataToDisplayMapChanged: _onDataToDisplayMapChanged,
    pOnPage: _onPage,
    pDataColumns: null,
  ),
);
```

## How to stop receiving data
Dispose your subscription in your `State.dispose()` method.

```dart
DataBook.unsubscribeToDataBook(pSubObject: this);
```

## What is a data subscription?

A _DataSubscription_ defines in what way you want to be subscribed to a data provider. Whether you only want to receive the currently selected record, all data or just a small subsegment of the data.  

| Property                  | Required | Description                                                                                                                                                                                                 |
|---------------------------|:--------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| subbedObj                 |    X     | Reference to creator of this subscription.                                                                                                                                                                  |
| dataProvider              |    X     | Data provider from which data will be fetched.                                                                                                                                                              |
| onSelectedRecord          |    O     | Will be called when the selected record changes. If the selected record is not yet fetched, returns null.                                                                                                         |
| onDataChunk               |    O     | Will be called when the data in the subscribed range changes.                                                                                                                                               |
| dataColumns               |    O     | Which columns to subscribe to. If null, all will be retrieved. Works for both onDataChunk and onSelectedRecord. The order of this list is important, as it will be used to determine the order of the data. |
| from                      |    O     | Index from which data will be fetched. Must be >= 0 if onDataChunk is not null.                                                                                                                             |
| to                        |    O     | Index to which data will be fetched. If null or -1 - will return all data from provider and fetches all if necessary.                                                                                       |
| onMetaData                |    O     | Will be called if the meta data changes.                                                                                                                                                                    |
| onDataToDisplayMapChanged |    O     | Will be called if data maps of referenced data books are changed.                                                                                                                                           |
| onReload                  |    O     | Called with the selected records index of the data provider when it has been reloaded by the server. The return value of this function then acts as the new `to` of this subscription.                          |
| onPage                    |    O     | Will be called when a data page is reloaded.                                                                                                                                                                |

### Object: DataRecord

Received via the onSelectedRecord callback.

Null if no record is selected or if the selected record is not fetched.

| Property          | Description                                                         |
|-------------------|---------------------------------------------------------------------|
| index             | Index of this record.                                               |
| selectedColumn    | The name of the selected column.                                    |
| columnDefinitions | Info about the columns.                                             |
| values            | Values of this record, order corresponds to order of ColumnDefinitions |

You can then use `dataRecord?.values` to retrieve the data.

### Object: DataChunk

Received via the onDataChunk callback.

| Property         | Description                                                                                         |
|------------------|-----------------------------------------------------------------------------------------------------|
| data             | Map that holds the requested data. `Key` is the index in the DataBook.                              |
| columnDefinition | List of all column definitions, order is the same as the columnNames requested in DataSubscription. |
| from             | Index of the first record                                                                           |
| to               | Index of the last fetched record                                                                    |

You can then use `dataChunk.data` to retrieve the data.

# Filter
_Filter_ is a simple chain of `AND`. Every column has to have their exact values. 

```dart
  Filter({
    required this.columnNames,
    required this.values,
  });
```

# FilterCondition
_FilterCondition_ is the more complex type of filter. It is possible to chain multiple conditions, add them into one. 

```dart
  FilterCondition({
    this.columnName,
    this.value,
    this.operatorType = OperatorType.AND,
    this.compareType = CompareType.EQUALS,
    this.not = false,
    this.condition,
    this.conditions = const [],
  });
```

**_CompareType_ accepted values**

* EQUALS
* LIKE
* LIKE_IGNORE_CASE
* LESS
* LESS_EQUALS
* GREATER
* GREATER_EQUALS

# DataBook
The DataBook class exposes several static methods that help you manipulate data more easily.

## Property: showDialogOnError
This property is added to these static methods. Default is `true`. If true, errors are shown as a dialog to the user. If false, the error will instead just be logged to the console.

## Return bool
The return bool gives an indication whether the future has completed successfully or not. True that the future completed successfully, false otherwise.

## Filter the databook
Either filter or filterCondition must be provided, but never both. None of both resets the filter and "unfilters" the databook. Filters the databook according to the provided filter. 

```dart
Future<bool> filterRecords({
    required String pDataProvider,
    Filter? pFilter,
    FilterCondition? pFilterCondition,
    bool showDialogOnError= true,
  })
```

**Example**

Filters a databook to only show records which have the value `1969` in the column `BIRTHYEAR`.

```dart
DataBook.filterRecords(pDataProvider: pDataProvider, pFilter: Filter(columnNames: ["BIRTHYEAR"], values: [1969]));
```

## Select/Deselect a record
Selects the first record which fulfills the filter. A column can be optionally selected.

```dart
static Future<bool> selectRecord({
    required String pDataProvider,
    required Filter pFilter,
    String? pColumn,
    bool showDialogOnError= true,
  })
```

**Example**

```dart
DataBook.selectRecord(pDataProvider: pDataProvider, pFilter: Filter(columnNames: ["ID"], values: [0]));
```


To deselect any record, `.deselectRecord` is to be used.

```dart
static Future<bool> deselectRecord({
    required String pDataProvider,
    bool showDialogOnError= true,
  })
```

## Delete a record
Deletes the first record which fulfills the provided filter.
If no filter is provided, the currently selected record will be deleted.

```dart
Future<bool> deleteRecord({
    required String pDataProvider,
    Filter? pFilter,
    FilterCondition? pFilterCondition,
    int? pRowIndex,
    bool showDialogOnError= true,
  }) 
```

**Example**

```dart
DataBook.deleteRecord(pDataProvider: pDataProvider, pFilter: Filter(columnNames: ["ID"], values: [0]));
```
## Insert a record
Inserts a record to the data.

```dart
Future<bool> insertRecord({
    required String pDataProvider,
    bool showDialogOnError= true,
  })
```
## Update a record
Updates the first record, which fulfills the provided filter, with the new column/value pairs.
If no filter is provided, the currently selected record will be updated instead.

The values and columns must be in the same order.

```dart
static Future<bool> updateRecord({
    required String pDataProvider,
    required List<String> pColumnNames,
    required List<dynamic> pValues,
    Filter? pFilter,
    bool showDialogOnError= true,
  })
```

**Example**

```dart
DataBook.updateRecord(pDataProvider: pDataProvider, pFilter: Filter(columnNames: ["ID"], pColumnNames: ["Name"], pValues: ["Testname"]);
```