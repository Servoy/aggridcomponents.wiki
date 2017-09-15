Grouping Grid is a **read-only** table providing advanced functionalities such as row grouping.

This table component is designed to work with large data, potentially infinite, since data is loaded lazily into the table even when grouped; group nodes are loaded lazily with incremental scrolling and children of groups are loaded only when the nodes are expanded; also children of groups are loaded incrementally with scrolling.

**Note**: since all data is loaded lazily on demand, the grid doesn't provide any built in aggregation functionality such as count, sum, max, min etc.

It can be used both in responsive forms and absolute forms. If used in responsive mode, its 'responsiveHeight' property must be set in *Properties View* (which is the fixed height it will occupy). 

It has typical table features, (fixed) table header, formats, styling, column resize, column sort, valuelist support (for translating a real value to a display value). The model and API can be seen in Servoy Developer.

The table is configurable from *Properties View* - in Developer. 
