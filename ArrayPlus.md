This utility incorporates many methods which would ease your development such as 'first', 'last'.
As some other languages, this utility makes javascript powerful to have circular array where you can access a value with negative indexes.

## Dependencies
- Type (Type.js)
- ObjectPlus (ObjectPlus.js)

## Note
* This class expects an array literal to instantiate unlike regular Array instantiation.
* Developers are encouraged to use property _fromIndex()_ instead of regular array value access _somearray[index]_ for circular array benefits.
* Before any operation, Sets present in the list are converted to arrays. Please make sure you reconvert them to sets before usage.

## List of methods
* **first** (getter method): First element in the array.
* **last** (getter method): Last element in the array.
* **sum** (getter method): Sum of all numbers in the array. Concatenation (value retured by toString method) in case of other data types.
* **fromIndex**: Fetches value from particular index. Useful mostly for circular arrays.
* **merge**: Allows merge of two arrays. Developers are allowed to provide their custom merge rules. However, in this case, they must return the final merged array. In case, a custom merge rule isn't provided, merge happens based on predefined merge rules. Although, developers can specify which array being primary array as merge rules change based on the selection of primary array. Predefined rules are described below:
  - Primary array element is number:
    - Secondary array element is number: Adds the values
    - Secondary array element can be converted to number: Convert the secondary value to number, and add.
    - Secondary array element is string: Concatenates the values with primary value as prefix.
    - Secondary array element is array: Push primary value to secondary value array.
    - Secondary array element is object: Add key value (both being primary element value) to secondary value object.
  - Primary array element is string:
    - Secondary array element is number/string/boolean/array/object: Concatenate the values with primary array value being first.
  - Primary array element is array:
    - Secondary array element is number/string/boolean/object: Add the secondary element to the array.
    - Secondary array element is array: Concatenate the two array elements.
  - Primary/Secondary array element is null/undefined: Consider the other non-null value.

## Demo
[You can find the demo html here.](https://github.com/shashankshovit/util/blob/master/ArrayPlusDemo.html)

## Examples
1. first/last/sum
```
let arr = new ArrayPlus([1,2,3,4,5], {circular: false});
console.log(arr.first); // 1
console.log(arr.last); // 5
console.log(arr.sum); // 15
let arr2 = new ArrayPlus(['hello', 'world']);
console.log(arr2.sum); // helloworld
```

2. circular array
```
let arr = [1,2,3];
console.log(arr[4]); // undefined
let arrp = new ArrayPlus(arr); // by default, circular flag is set to true
console.log(arr.fromIndex(4)); // 1
console.log(arr.fromIndex(-1)); // 3
console.log(arr.fromIndex(7)); // 1
```

3. merge
```
let arr1 = new ArrayPlus([1,2,3,4,5,'hello','world',[11], [12], [13], {a:1}]);
//let arr2 = arr1.merge([new list], {rule: function(){}, primary: first/second})
let arr2 = arr1.merge([8,'foo',[12],{b:1},'3',[1,2],{x:1},[22], {g:5},'t',{b:3},'foo']);
// [9,'2foo',[12,3],{b:1,4:4},8,'hello1,2','world{ x: 1 }',[11,22], [12,{g:5}],[13,'t'],{a:1,b:3},'foo']
```