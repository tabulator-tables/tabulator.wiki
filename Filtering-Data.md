Tabulator allows you to filter the table data by any field in the data set.

To set a filter you need to call the ***setFilter*** method, passing the field you wish to filter, the comparison type and the value to filter for.
```js
	$("#example-table").tabulator("setFilter", "age", ">", 10);
```

Tabulator comes with a number of filter comparison types including:
- **=** - Displays only rows with data that is the same as the filter
- **&lt;** - displays rows with a value less than the filter value
- **&lt;=** - displays rows with a value less than or qual to the filter value
- **&gt;** - displays rows with a value greater than the filter value
- **&gt;=** - displays rows with a value greater than or qual to the filter value
- **!=** - displays rows with a value that is not equal to the filter value
- **like** - displays any rows with data that contains the specified string anywhere in the specified field. (case insesitive)

By default tabulator will assume you want to use the "=" comparison unless otherwise stated. This allows for the short hand use of the function:
```js
	$("#example-table").tabulator("setFilter", "name", "bob");
```

You can only have one filter active at a time, calling setFilter a second time will over write the previous filter.

Filters will remain in effect until they are cleared, including during ***setData*** calls.

### Custom Filter Functions
If you want to perform a more complicated filter then you can pass a callback function to the setFilter Method
```js

	function customFilter(data){
		//data - the data for the row being filtered
		return data.name == "bob" && data.height < 3; //must return a boolean, true if it passes the filter.
	}

	$("#example-table").tabulator("setFilter", customFilter);
```


### Get Current Filter
To find out what filter is currently applied to the table you should use the ***getFilter*** method.
```js
	$("#example-table").tabulator("getFilter");
```
If there is no filter set, this will return ***false***, otherwise it will return an object with the filter information.
```js
{
	"field":"age",
	"type":">",
	"value":10,
}
```

### Clearing Filters
To remove filters from the table you should use the ***clearFilter*** method.
```js
	$("#example-table").tabulator("clearFilter");
```
alternatively you can also call the ***setFilter*** method with no parameters to clear the filter.
```js
	$("#example-table").tabulator("setFilter");
```