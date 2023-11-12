# Functions
Functions are an important part of most programming languages.
They allow you to reuse code and make it easier to read and understand.

## Calling Functions
Functions are called by using parentheses with arguments inside after a function reference. 
The reference can be a variable, a property on an object, the result of a function call, or any other value.
```py
math.sin(1);
```

## Defining Functions
Functions are defined by the function keyword, followed by an optional name, a list of arguments, and a body.
If the name is omitted then the function declaration will return a function value. 
If the name is present then the function will be bound to an immutable variable with that name.
```py
function add(a, b) {
    return a + b;
}

var subtract = function(a, b) {
    return a - b;
};
```

## Arguments
When defining a function you specify the arguments that it should accept as a comma separated list of names in the parentheses.
The special name `$` can be used to bind an argument as the root object of the body. 
If this isn't done, the root object is the one of defining scope.

When calling a function the arguments are passed in inside the parentheses of the call in the same order as in the definition.
The argument counts have to match exactly for any custom defined functions. Standard library functions may have variants with different argument counts.

## Functions as Values
In jsonpatcher functions are values, just like objects and arrays.
They can be stored in variable, passed as arguments, and returned from functions.

## Return Values
Functions can return values by using the `return` keyword. The values are then accessible to the caller. 
You can also return without a value, in which case the return value will be `null`.
If you return outside a function you will end the program.