First, check out how to [[Output]].

Take a look at [the addon template](https://github.com/Ryz3D/closedHAB/blob/master/setup/addons/template.js).

Addons should define and export the following functions:
| ID | Parameters | Return Type |
|----|------------|-------------|
| ``run`` | context | - |
| ``stop`` | - | Promise |
| ``register``* | id, setup | - |

\* = Optional

``run(context)`` is only called once, when the addon is loaded. So you should save the context for later use. This would be a good place for starting a server instance.

``stop()`` is also called once, when the module is being unloaded. For a reload closedHAB loads the module again completely. This would be a good place for closing a server.

``register(id, setup)`` is called for every variable the addon is supposed to register. You need to create an instance (of ClosedVar, ClosedEvent or ClosedChannel) and call ``context.registerVar`` with it. Then you should connect your interface with the variable through ``var.sub``, ``var.get`` and ``var.send``.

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