
### Movable Columns
To allow the user to move columns along the table, set the ***movableCols*** parameter in the options:
```js
$('#example-table'),tabulator({
	movableCols: true, //enable user movable rows, by default this is set to false
})
```
This will allow users to drag columns around using the column headers at the top of the table.

**NOTE:** icon/button columns and row handle columns are not movable.

When a column has been successfully moved, the ***colMoved*** callback will be triggered.
```js
$("#example-table").tabulator({
	colMoved:function(field, columns){
		//field- the filed name of the moved column
		//columns- the updated columns config array
	}
});
```
### Resizeable Columns
By default it is possible to manually resize columns by dragging the borders of the column headers.

To disable this option globally set the ***colResizable*** option to false when you create your Tabulator.
```js
$("#example-table").tabulator({
	colResizable:false, // this option takes a boolean value (default = true)
});
```

### Column Visibility
Column visibility can be set in a number of different ways.

##### Column Definition Visibility
You can set the column visibility when you create the column definition array:
```js
{title:"Name", field:"name", visible:false}, //create hidden column for the field "name"
```
By default columns are set with a ***visible*** parameter value of **true**.

##### Show Column Function
You can show a hidden column at any point using the ***showCol*** function. Pass the field name of the column you wish to show as the first parameter of the function.
```js
$("#example-table").tabulator("showCol","name") //show the "name" column
```

##### Hide Column Function
You can hide a visible column at any point using the ***hideCol*** function. Pass the field name of the column you wish to hide as the first parameter of the function.
```js
$("#example-table").tabulator("hideCol","name") //hide the "name" column
```

##### Toggle Column Function
You can toggle the visibility of a column at any point using the ***toggleCol*** function. Pass the field name of the column you wish to toggle as the first parameter of the function.
```js
$("#example-table").tabulator("toggleCol","name") ////toggle the visibility of the "name" column
```

### Persistent Column Layout

Tabulator can store the layout of columns in a cookie so that each time a user comes back to the page, the table is laid out just as they left it. To enable this feature set the ***columnLayoutCookie*** options parameter to ***true***

```js
$("#example-table").tabulator({
	columnLayoutCookie:true, //Set column layout persistence cookie
});
```

If you are planning on having multiple tables on the same page with ***columnLayoutCookie*** set to ***true*** then Tabulator needs a way to uniquely identify each table. There are two ways to do this either set the ***id*** attribute on the element that will hold the Tabulator, Tabulator will automatically use this id as a reference for the cookie.
```html
<div id="example-table"></div>
```
Or if you do not want to give an id to the table holding element you can set the tabulator options parameter ***columnLayoutCookieID*** to a unique string value for that table.
```js
$("#example-table").tabulator({
	columnLayoutCookieID:"example1", //cookie id string, can only be numbers, letters, hyphens and underscores.
	columnLayoutCookie:true, //Set column layout persistence cookie
});
```

