Grouping Grid is a **read-only** table providing advanced functionalities such as row grouping.

This table component is designed to work with large data, potentially infinite, since data is loaded lazily into the table even when grouped; group nodes are loaded lazily with incremental scrolling and children of groups are loaded only when the nodes are expanded; also children of groups are loaded incrementally with scrolling.

**Important !** Grouping is not yet supported for foundset having multiple primary key columns. To use grouping feature of this component the foundset **MUST** have a single primary key.

**Note**: since all data is loaded lazily on demand, the grid doesn't provide any built in aggregation functionality such as count, sum, max, min etc.

![Grouping Grid](https://content.screencast.com/users/paronne/folders/Jing/media/2ca0768f-31b7-46ef-943b-f321efbed884/2017-09-19_1326.png)

It can be used both in responsive forms and absolute forms. If used in responsive mode, its 'responsiveHeight' property must be set in *Properties View* (which is the fixed height it will occupy). 

The table fetch data from a foundset; as common table components it can be bound to the form's foundset, to a related foundset, to a separate foundset or to a named foundset. It has typical table features, (fixed) table header, formats, styling, column resize, column sort, valuelist support (for translating a real value to a display value). The model and API can be seen in Servoy Developer.

When there are no groups it behaves like a common readOnly table, however it has a limited set of features compared to the default table of Servoy or the [Servoy Extra Table](https://github.com/Servoy/servoy-extra-components/wiki/Table).

The table can be grouped on any foundset's dataprovider or related dataprovider by setting the _rowGroupIndex_ in the column's properties. The grouped columns can be configured at design time and the user can change grouping criteria at runtime if enableRowGroup is true.
 
**Important !** Calculations Aggregations or form variables SHOULD not be used in group mode and _enableRowGroup_ MUST be set to false.

TODO: Read the feature list.

The table is configurable from *Properties View* - in Developer. 
