This utility would make your type checking while development easier. Instead of checking a whole lot of conditions, you can use this utility which provides a number of pre written checks which are frequently required by developers.

All the methods are static methods. Hence, object instantiation isn't required.

## List of methods:
* **isNumber**: Checks if the given value is a number. Eg, -3, 0, 56, 34.5
* **isInteger**: Checks if the given value is an integer. Eg, -3, 0, 56
* **isFloat**: Checks if the given value is floating number. Eg, 34.5
* **isWholeNumber**: Checks if the given value is a whole number. Eg, 0, 56
* **isNumberPossible**: Checks if the given value can be parsed to number. Eg, '56'
* **isString**: Checks if the given value is a string. Eg, 'hello', String('world')
* **isBoolean**: Checks if the given value is boolean. Eg, true, false
* **isEmpty**: Checks if the given value is empty. It checks for null, undefined, 0, false, empty string, empty object.
* **isNullable**: Checks if the given value is equivalent to null. Eg, null, undefined.
* **isArray**: Checks if the given value is an Array. Eg, [1,2,3]
* **isObject**: Checks if the given value is an object. Eg, {a: 1}
* **isSet**: Checks if the given value is a set. Eg, new Set([1,1,2])
* **isFunction**: Checks if the given value is a function. Eg, function(){}

## Demo
[You can find the demo html here.](https://github.com/shashankshovit/util/blob/master/Type.html)

## Examples
1. Type.isNumber(56), Type.isNumber(new Number(56)) // true
2. Type.isInteger(-3), Type.isNumber(new Number(-3)) // true
3. Type.isNumberPossible('56') // true
4. Type.isEmpty({}), Type,isEmpty([]) // true
5. Type.isFunction(function(){}) // true