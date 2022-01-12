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