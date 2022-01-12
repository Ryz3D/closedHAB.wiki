## Description

The setup .yaml files are the most important ones for your closedHAB instance. By default they are located in ``setup/addon_setup`` (and any subfolder) and are defined by having the ending .yaml (you can change the default matcher ``/^\w+.yaml/`` in main.js). The intent is to provide addons with data that often differs between different installations or networks, but also act as an input for options that are not required because of a default value.

## Setup Example

If you want to include the Z-Way addon for example, you simply create a ``zway_setup.yaml`` in the folder ``setup/addon_setup``, which may look something like this:

```yml
addons:
  zway:
    setup:
      server: "http://zway:8083"
      auth: "Basic aHR0cHM6Ly93d3cueW91dHViZS5jb20vd2F0Y2g/dj1kUXc0dzlXZ1hjUQ=="
    register:
      shutter_height:
        setup:
          device: 2
          class: SwitchMultilevel
          get: false
```

## Addons

Providing a ``zway`` tag inside of ``addons`` tells closedHAB to import ``setup/addons/zway.js`` and load it with the given data.

Everything inside ``setup`` is simply passed to the addon, which handles the processing of this data, there is a documentation for these addons:

* [[close]]
* [[homekit]]
* [[rest]]
* [[zway]]

If these are not enough, try [[Writing your own addon]].

## Variables

The data provided in ``register`` will be used to create _variables_ using the given addon. Variables are things like numbers, strings, arrays or even objects. In this case we want to add a rollershutter so we pass in a number variable which provides the target height for the Z-Way device. This variable is called ``shutter_height`` and will be created by the entry in ``register``. The connection to the addon is done through the variable's ``setup`` object, in this case it defines which Z-Way device to use aswell as some other stuff.

It is recommended to have a naming convention for your variables, making them easier to use. I typically use the format ``room_device_variable``, like ``kitchen_lamp_switch``. This is important because the variables do not store any information on what device they belong to. So if you have a dimmable light you might need two variables, like ``kitchen_lamp_switch`` and ``kitchen_lamp_brightness``.

## Converters

Sometimes the data type or format doesn't quite fit the addon, so for maximum reusability you can use _converters_. Let's set up a Z-Way socket for example:
```yml
addons:
  zway:
    setup:
      server: "http://zway:8083"
      auth: "Basic aHR0cHM6Ly93d3cueW91dHViZS5jb20vd2F0Y2g/dj1kUXc0dzlXZ1hjUQ=="
    register:
      socket_switch:
        setup:
          device: 3
```

This is enough to connect to the device and turn it on and off via the variable ``socket_switch`` where "off" is equivalent to 0 but "on" is represented by 255. In closedHAB most values should be scaled between 0 and 1, so you can do just that with the ``scale`` converter, like this:
```yml
addons:
  zway:
    setup:
      server: "http://zway:8083"
      auth: "Basic aHR0cHM6Ly93d3cueW91dHViZS5jb20vd2F0Y2g/dj1kUXc0dzlXZ1hjUQ=="
    register:
      socket_switch:
        setup:
          device: 3
        forwardConverters:
          - id: scale
            setup:
              quotient: 255
        backwardConverters:
          - id: scale
            setup:
              factor: 255
```

The setup should be self-explanatory (it is specific to the converter though) and as for the names "forward" means _towards_ closedHAB (in this case a value sent by the socket) and "backward" means _back_ to the interface (a value sent by closedHAB, to be sent by the addon). In this example we scale down any incoming values by 255 and scale them back up before sending them to the device. Thus the Z-Way interface receives valid 0-255 values, while closedHAB internally uses valid 0-1 values.

You may have also noticed that the individual converters are preceded by ``-`` making them lists. You can add as many converters as you need and they will always be executed top to bottom (also the case for backwardConverters, the first entry in the list will always be the first to execute).

Default converters are:

| ID | Description |
|----|-------------|
| combine | Combines multiple variables and texts into one string |
| index | Returns element of given index from input array |
| json | (Parses object) and returns object at given path |
| log | Logs and returns input |
| parseBool* | Parses boolean or "true"/"false" string to 0-1 |
| parseFloat | Parses string to float |
| parseSwitch* | Parses "ON"/"OFF" string to 0-1|
| round | Rounds value to precision (default 0) |
| scale | Multiplies by factor and/or divides by quotient |
| split | Splits string by seperator ``sep``, optionally runs "mapper" converters over every entry, returns array |

\* = supports ``back: true`` option to reverse functionality

If these are not enough, try [[Writing your own converter]].

## File splitting

Setup files can get a little long, so splitting them up is a very good idea. You can split them however you like, I personally like one file per room or complicated device.

For the above examples you could create a folder ``setup/addon_setup/zway`` and put two such files in it (splitting up into devices is also no problem):

zway.yaml
```yml
addons:
  zway:
    setup:
      server: "http://zway:8083"
      auth: "Basic aHR0cHM6Ly93d3cueW91dHViZS5jb20vd2F0Y2g/dj1kUXc0dzlXZ1hjUQ=="
```

my_room.yaml
```yml
addons:
  zway:
    register:
      shutter_height:
        setup:
          device: 2
          class: SwitchMultilevel
          get: false
      socket_switch:
        setup:
          device: 3
        forwardConverters:
          - id: scale
            setup:
              quotient: 255
        backwardConverters:
          - id: scale
            setup:
              factor: 255
```

Now you can easily disable a room (by giving it the file extension .NOyaml for example) and have your settings nicely organised.

The setup files will be combined by closedHAB, arrays and objects with the same path will be (recursively) extended, for example:
```yml
a:
  field1:
    - one
    - two
```

and

```yml
a:
  field1:
    - three
  field2: b
```

will result in

```yml
a:
  field1: # order is not guaranteed
    - one
    - two
    - three
  field2: b
```

Don't split arrays if order matters across multiple files, as there is no guarantee which of the two arrays will be the first (so ``[three, one, two]`` would also be possible for ``field1``).

If two values are given for one path you will get either value, so also don't do this, you should see a warning if this happens.