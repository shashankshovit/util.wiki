Advanced Object class which lets you clone/deep copy objects and arrays. Whoa, toString() method doesn't give you [object Object]!

## List of methods
* **clone (static)**: Lets you deep copy an object. Reinitializes all copies of objects as ObjectPlus objects.
* **toString**: Overrides the default Object.toString() and prints the key values in readable format instead of printing [object Object].

## Demo
[You can find the demo html here.](https://github.com/shashankshovit/util/blob/master/ObjectPlusDemo.html)

## Examples
1. Clone
```
let arr = [1,2,3];
let ob = {b: 1, c: arr}; // {b: 1, c: [1,2,3]}
ob.c == arr; // true
let obj = {a: ob}; // {a: {b: 1, c: [1,2,3]}}
obj.a == ob; // true
obplus = ObjectPlus.clone(obj); // {a: {b: 1, c: [1,2,3]}}
obplus.a == ob; // false
obplus.a.c == arr; //false
```
2. toString
```
let ob = {a : 1, b: 2};
console.log(ob + ''); // [object Object]
let obplus = new ObjectPlus(ob);
console.log(obplus + ''); // { a: 1, b: 2 }
```