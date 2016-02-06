A number of events are fired as the Tabulator is loaded and rendered:

Event | Description
---|---
dataLoading|Data is being loaded (from string, array or AJAX source)
dataLoadError|There is has been an error loading data from an AJAX source
dataEdited|A function that edits data has completed (cell edit, add row, delete row)
renderStarted|Table is has started to render
renderComplete|Table is has finished being rendered
sortStarted|Table has started sorting
sortComplete|Table has finished sorting
filterStarted|Table Filter has started
filterComplete|Filter has been applied to table