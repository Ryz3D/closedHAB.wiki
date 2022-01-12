## Homekit Bridge addon

### Setup

| ID | Default | Description |
|----|---------|-------------|
| name | "closedHAB" | Name of the Homekit Bridge |
| user | "CC:22:3D:E3:CE:31" | Adress of the Homekit Bridge (do not change unless the bridge stops working) |
| pin | "031-45-154" | PIN to add to Homekit network |
| port | 51826 | Homekit Port |
| publish | {} | Published variables, explained in the following: |

### Publish

This object includes all Homekit Accessories that are added. You can give the Accessory a unique ID and name like this:
```yml
addons:
  homekit:
    setup:
      publish:
        homekit_lamp:
          name: "My Lamp"
```

In order to connect your closedHAB variables, use Homekit Services ("Lightbulb") and specific Characteristics ("On" and "Brightness"):
```yml
addons:
  homekit:
    setup:
      publish:
        homekit_lamp:
          name: "My Lamp"
          services:
            Lightbulb:
              On:
                id: lamp_switch
                forwardConverters:
                  - id: parseBool
              Brightness:
                id: lamp_brightness
```

Another example using the Rollershutter Service:
```yml
addons:
  homekit:
    setup:
      publish:
        homekit_shutter:
          name: "Rollershutter"
          services:
            WindowCovering:
                TargetPosition:
                  id: shutter_pos
                CurrentPosition:
                  id: shutter_pos
```
