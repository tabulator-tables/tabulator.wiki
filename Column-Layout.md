Column visibility can be set in a number of different ways.

### Column Definition Visibility
You can set the column visibility when you create the column definition array:
```js
{title:"Name", field:"name", visible:false}, //create hidden column for the field "name"
```
By default columns are set with a ***visible*** parameter value of **true**.

### Show Column Function
You can show a hidden column at any point using the ***showCol*** function. Pass the field name of the column you wish to show as the first parameter of the function.
```js
$("#example-table").tabulator("showCol","name") //show the "name" column
```

### Hide Column Function
You can hide a visible column at any point using the ***hideCol*** function. Pass the field name of the column you wish to hide as the first parameter of the function.
```js
$("#example-table").tabulator("hideCol","name") //hide the "name" column
```

### Toggle Column Function
You can toggle the visibility of a column at any point using the ***toggleCol*** function. Pass the field name of the column you wish to toggle as the first parameter of the function.
```js
$("#example-table").tabulator("toggleCol","name") ////toggle the visibility of the "name" column
```