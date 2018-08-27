# Table of contents
- [Features](#features)
- [Column](#column)
- [Dataset Table Properties](#dataset-table-properties)
- [Dataset Table Events](#dataset-table-events)
- [Dataset Table API](#dataset-table-api)

# Features

# Column

| Type   | Property          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| String    | headerGroup |  |  |
| String    | headerGroupStyleClass | | |
| String    | headerTitle | | The column's header text. |
| String    | headerStyleClass | | The column's header style Classes. |
| String    | dataprovider | | |
| String    | styleClass | | Column style Classes. |
| Boolean   | visible | true | If the column is visible or not. |
| Number    | width | 0 | Set the column's width. Auto-size itself when the width is 0. |
| Number    | minWidth | | Set the column's minimum width. |
| Number    | maxWidth | | Set the column's maximum width. |
| Boolean   | enableRowGroup | true | Allow the user to group or ungroup the column. |
| Number    | rowGroupIndex | -1 | Set the rowGroupIndex to group on the column; the index defines the order of the group when there are multiple grouped columns. The index is 0-based. Set the rowGroupIndex to -1 when the column is not used as group criteria. |
| Boolean   | enablePivot | false | |
| Number    | pivotIndex | -1 | |
| String    | aggFunc | "" | |
| Boolean   | enableFilter | false | |
| Boolean   | enableSort | true | If the column can be sorted. |
| Boolean   | enableResize | true | If the column can be resized. |
| Boolean   | enableToolPanel | true | If the column should be visible in the tool panel. |
| Boolean   | autoResize | true | If the column should auto resize when the table's width is changing. |
| String    | cellStyleClassFunc | | |
| String    | cellRendererFunc | | |
| String    | format | | |
| String    | formatType | TEXT | |
| String    | id | | Used to set the column id (colId) property in the serialized column state json string of getColumnState and onColumnStateChanged. |


# Grouping Table Properties

| Type   | Property          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| Column         | columns           |  | List all columns to be used in table as dataprovider. |
| Number         | responsiveHeight | 300 | |
| Number         | rowHeight | 25 | |
| String         | rowStyleClassFunc | | |
| String         | styleClass | ag-bootstrap | |
| Boolean        | visible | | |
| Boolean        | enableColumnResize | true | |
| Boolean        | enableSorting | true | |
| Boolean        | pivotMode | false | |
| IconConfig     | iconConfig | | |
| String         | groupStyleClass | | |
| Boolean        | useLazyLoading | false | |
| Boolean        | multiSelect | false | |
| Number         | headerHeight | 33 | |
| ToolPanelConfig| toolPanelConfig | | |
| Map            | gridOptions | | |
| Map            | localeText | | |
