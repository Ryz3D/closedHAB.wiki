## PWA and REST API "close"

### Setup

| ID | Default | Description |
|----|---------|-------------|
| port | 8080 | Port for Web and API server |
| auth | "" | Expected Authorization header like "Basic YWRtaW46c21hcnRob21l" (do not set for no login) |
| cors | "" | Allow-Origin header to set ("echo" for any origin) |
| notFoundPath | "" | Redirect to this path instead of 404 |
| converters | [] | Converters for REST API |

For the default [close frontend](https://github.com/Ryz3D/close-frontend) you need to set ``notFoundPath: "/"``.

To host a different frontend, place its files into ``setup/addons/close/public``.

### Converters

To use a variable in close, you will need to add it to the ``converters`` object like so:
```yml
addons:
  close:
    setup:
      notFoundPath: "/"
      converters:
        kitchen_lamp_switch:
          forwardConverters:
            - id: parseFloat
```

The converters work as described [here](https://github.com/Ryz3D/closedHAB/wiki/setup%2A.yaml#converters).

### Layouts

The layouts for the frontend are located in ``setup/addons/close/layouts`` and also .yaml files. Their structure looks like this:
```yml
grid:
  -  # This is a row
    -  # This is a column
      - type: toggle # Each control has its own row
        text: Kitchen
        var: kitchen_lamp_switch
    -  # This is another column
      - type: button
        text: icon-up arrow-
        var: shutter_pos
      - type: button
        text: icon-down arrow-
        var: shutter_pos
```

![Preview of above UI](https://i.imgur.com/pAsjz9C.png)

With ``text: icon- -`` or ``icon:`` [these](https://react.semantic-ui.com/elements/icon/) are available (you can use multiple per text).

The following control types are available:
* **button** (You can set ``icon: up arrow`` or ``text: icon-up arrow-``)
* **buttongroup** (Set ``buttons: []``)
* **header**
* **slider** (Try ``vertical: true``, ``color: hue``, ``color: "#f00"``, ``rating: true`` and ``hideLabel: true``)
* **text** (Can have ``var`` too)
* **toggle**

Most controls also accept a ``header`` option to show a text about what they control.