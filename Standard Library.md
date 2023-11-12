# Standard Library
The standard libraries of JsonPatcher are a set of functions that are always available to use in your programs.
They are imported automatically and can be used without any extra setup.

## Math
The math library contains many functions for performing mathematical operations.
The library can be accessed through the `math` variable.

Available constants: `PI`, `E`, `NaN`, `POSITIVE_INFINITY`, `NEGATIVE_INFINITY`

Available functions: `asin`, `sin`, `sinh`, `acos`, `cos`, `cosh`, `atan`, `tan`, `tanh`, `exp`, `log`, `log10`, `sqrt`, `cbrt`, `ceil`, `floor`, `abs`, `signum`, `min`, `max`

## Strings
The strings library contains many functions for manipulating strings.
Most of them can be used as methods on strings, but some are only available in the library (currently only `join` and `asString`).
The library can be accessed through the `strings` variable.

|    Function    |                            Arguments                             |  Returns  | Description                                                                                           |
|:--------------:|:----------------------------------------------------------------:|:---------:|:------------------------------------------------------------------------------------------------------|
|   `replace`    | `string: string`<br/>`pattern: string`<br/>`replacement: string` | `string`  | Replaces all instances of `pattern` in `string` with `replacement`.                                   |
| `replaceRegex` | `string: string`<br/>`pattern: string`<br/>`replacement: string` | `string`  | Replaces all matches of the regular expression `pattern` in `string` with `replacement`.              |
|    `split`     |             `string: string`<br/>`delimiter: string`             |  `array`  | Splits the string into into an array with the specified delimiter                                     |
| `toLowerCase`  |                         `string: string`                         | `string`  | Converts the string to lowercase with the root locale                                                 |
| `toUpperCase`  |                         `string: string`                         | `string`  | Converts the string to uppercase with the root locale                                                 |
|     `trim`     |                         `string: string`                         | `string`  | Trim the string by removing leading and trailing whitespace                                           |
|  `trimStart`   |                         `string: string`                         | `string`  | Trim the string by removing leading whitespace                                                        |
|   `trimEnd`    |                         `string: string`                         | `string`  | Trim the string by removing trailing whitespace                                                       |
|  `startsWith`  |              `string: string`<br/>`prefix: string`               | `boolean` | Returns true if the string starts with the specified prefix                                           |
|   `endsWith`   |              `string: string`<br/>`suffix: string`               | `boolean` | Returns true if the string ends with the specified suffix                                             |
|   `contains`   |             `string: string`<br/>`substring: string`             | `boolean` | Returns true if the string contains the specified substring                                           |
|    `length`    |                         `string: string`                         | `number`  | Returns the length of the string in unicode code units                                                |
|   `isEmpty`    |                         `string: string`                         | `boolean` | Returns true if the string is empty (length == 0)                                                     |
|   `isBlank`    |                         `string: string`                         | `boolean` | Returns true if the string only contains whitespace characters                                        |
|    `charAt`    |               `string: string`<br/>`index: number`               | `string`  | Returns a string consisting of only the character at the specified index                              |
|    `chars`     |                         `string: string`                         |  `array`  | Returns an array of strings with each character from this string                                      |
|  `substring`   |               `string: string`<br/>`from: number`                | `string`  | Returns a substring from the specified index (inclusive) to the end of the string                     |
|  `substring`   |       `string: string`<br/>`from: number`<br/>`to: number`       | `string`  | Returns a substring from the specified start index (inclusive) to the specified end index (exclusive) |
|   `asString`   |                           `value: any`                           | `string`  | Converts any value to a string                                                                        |
|     `join`     |              `array: array`<br/>`string: delimiter`              | `string`  | Converts all values in the array to a string and concatenates them with the delimiter in between      |

## Arrays
The arrays library contains functions for manipulating arrays.
All of them can be used as methods on arrays.
The library can be accessed through the `arrays` variable.

|  Function  |                         Arguments                          | Returns | Description                                                                                                                                                                                                            |
|:----------:|:----------------------------------------------------------:|:-------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  `insert`  |    `array: array`<br/>`index: number`<br/>`value: any`     | `array` | Inserts the specified value at the specified index. The inserted value will be found that the index after the insertion.                                                                                               |
|   `push`   |              `array: array`<br/>`value: any`               | `array` | Appends the specified value to the end of the array. Returns the array.                                                                                                                                                |
|   `pop`    |                       `array: array`                       |  `any`  | Removes the last element from the array and returns it.                                                                                                                                                                |
|  `remove`  |              `array: array`<br/>`value: any`               | `array` | Removes the first occurrence of the specified value from the array. Returns the array.                                                                                                                                 |
| `removeAt` |             `array: array`<br/>`index: number`             | `array` | Removes the value at the specified index from the array. Returns the array.                                                                                                                                            |
|   `map`    |          `array: array`<br/>`function: function`           | `array` | Applies the specified function to each element in the array, creating a new array and returns the result.                                                                                                              |
|  `mapped`  |          `array: array`<br/>`function: function`           | `array` | Applies the specified function to each element in the array modifying them in place                                                                                                                                    |
|  `filter`  |          `array: array`<br/>`function: function`           | `array` | Applies the specified function to each element in the array, creating a new array with only the elements that returned true.                                                                                           |
| `filtered` |          `array: array`<br/>`function: function`           | `array` | Applies the specified function to each element in the array, removing the elements that returned false.                                                                                                                |
|  `reduce`  | `array: array`<br/>`function: function`<br/>`initial: any` |  `any`  | Iterates through the array applying the specified function to each element and the current state, beginning with the initial value and being replaced by the returned value from the function. Returns the last state. |
|  `slice`   |             `array: array`<br/>`from: number`              | `array` | Returns a slice of the array from the specified index (inclusive) to the end of the array.                                                                                                                             |
|  `slice`   |     `array: array`<br/>`from: number`<br/>`to: number`     | `array` | Returns a slice of the array from the specified start index (inclusive) to the specified end index (exclusive).                                                                                                        |

The length of an array is available as a property on the array:
```py
var a = [1, 2, 3];
a.length; # 3
```

## Functions
The functions library contains functions for manipulating functions.
Currently, it consists of 4 functions: `bind`, `then`, `identity` and `constant`.
`bind` and `then` can be used as methods on functions.

|  Function  |                        Arguments                        |  Returns   | Description                                                                                                   |
|:----------:|:-------------------------------------------------------:|:----------:|:--------------------------------------------------------------------------------------------------------------|
|   `bind`   |           `function: function`<br/>`arg: any`           | `function` | Binds the specified argument to the function as it's first argument.                                          |
|   `bind`   | `function: function`<br/>`arg: any`<br/>`index: number` | `function` | Binds the specified argument to the function at the specified index.                                          |
|   `then`   |        `function: function`<br/>`then: function`        | `function` | Creates a new function that calls the first function and then calls the second function on it's return value. |
| `identity` |                                                         | `function` | Returns a function that returns its single argument.                                                          |
| `constant` |                      `value: any`                       | `function` | Returns a function that always returns the specified value.                                                   |


## Debug
The debug library contains functions for debugging and error handling.
The library can be accessed through the `debug` variable.

| Function |             Arguments              | Returns | Description                                                                                                    |
|:--------:|:----------------------------------:|:-------:|:---------------------------------------------------------------------------------------------------------------|
|  `log`   |            `value: any`            | `null`  | Logs the specified value.                                                                                      |
| `throw`  |            `value: any`            | `null`  | Throws an error with the specified value.                                                                      |
| `assert` |            `value: any`            | `null`  | Throws an error if the specified value is false after being converted to a boolean.                            |
| `assert` | `value: any`<br/>`message: string` | `null`  | Throws an error with the specified message if the specified value is false after being converted to a boolean. |