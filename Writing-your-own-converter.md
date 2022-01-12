First, check out how to [[Output]].

Converters have the task of converting some value into another format, thus they only need to define and export one function:

Take a look at [the converter template](https://github.com/Ryz3D/closedHAB/blob/master/setup/addons/template_conv.js).

```js
convert(value, context) => any
```

They receive the same context as an addon, but also an input value from an interface or the previous converter.

The context contains the following data and functions (V1.0):
| ID | Description | (Return) Type |
|----|-------------|------|
| ``setup`` | Unmodified setup object from setup file | object |
| ``registerVar(var)`` | Registers new variable | ClosedBase |
| ``unregisterVar(id)`` | Unregisters existing variable by ID | -|
| ``findVar(id)`` | Finds and returns variable by ID | number |
| ``listVars()`` | Lists all variable IDs | [string] |
| ``back(id, data)`` | Calls all backwardConverters on data for variable by ID | any |
| ``forw(id, data)`` | Calls all forwardConverters on data for variable by ID | any |