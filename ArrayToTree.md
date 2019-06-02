This utility class accepts an array of objects having key value pairs with some mandatory keys as 'parent', 'id' using which the library formats the result in the form of object building hierarchy.

This utility file was primarily build for the usage of Gantt.

## Dependencies
* Type (Type.js)
* ObjectPlus (ObjectPlus.js)

## List of methods
* **findParentsFor**: Finds the appropriate parents from the given list.
* **convert**: The main method which converts the array of elements with parents details to the tree hierarchy.

## Demo
[You can find the demo html here.](https://github.com/shashankshovit/util/blob/master/ArrayToTreeDemo.html)

## Examples
```
let sampleData = [
	{ id: 'item1', name: "Grand Pa (Dad's)", parent: null },
	{ id: 'item2', name: "Grand Ma (Dad's)", parent: 0 },
	{ id: 'item3', name: "Grand Pa (Mom's)", parent: ''},
	{ id: 'item4', name: "Grand Ma (Mom's)", parent: 0},
	{ id: 'item5', name: 'Dad', parent: ['item1', 'item2'] },
	//{ id: 'item5', name: 'Dad', parent: 'item1' },
	{ id: 'item6', name: 'Mom', parent: ['item3', 'item4'] },
	{ id: 'item7', name: 'Me', parent: ['item6', 'item5'] },
	{ id: 'item8', name: 'My Sis', parent: ['item5', 'item6'] },
	{ id: 'item9', name: 'Cousin', parent: 'item15' },
	{ id: 'item10', name: 'My Kid', parent: ['item7', 'item11'] },
	{ id: 'item11', name: 'My Wife', parent: 'item7' },
	{ id: 'item12', name: "My Kid's Gf", parent: 'item10' },
	{ id: 'item13', name: "My sis's friend", parent: 'item8' },
	{ id: 'item14', name: "My sis's enemy", parent: 'item0' },
	{ id: 'item15', name: "Uncle", parent: ['item1', 'item2'] },
];
let converter = new ArrayToTree(sampleData);
let structuredData = converter.convert();
```
[Hierarchy created would look something like this](https://github.com/shashankshovit/util/blob/master/arraytotree.png)