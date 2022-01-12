## Z-Way addon

### Setup

You can override these in the register setup too.

| ID | Default | Description |
|----|---------|-------------|
| server | "" | URL to Z-Way server |
| auth | "" | HTTP Authorization Header to send (typically ["Basic YWRtaW46c21hcnRob21l"](https://datatracker.ietf.org/doc/html/rfc7617)) |

### Register Setup

| ID | Default | Description |
|----|---------|-------------|
| device | 0 | ID of Z-Way device (see /expert/#/device/status on your Z-Way Server) |
| get | true | Perform regular get requests |
| set | true | Send value to API |
| floatCheck | true | Ignore values from get that are not a number |
| class | "Basic" | Z-Way Class (see chapter 7 of [this](https://www.generationrobots.com/media/Domotique/Z-Way-developers-documentation.pdf)) |
| readFunc | "Get()" | Z-Way function to call for get request |
| getFunc | "data.level.value" | Z-Way path for reading value after get request |
| setFunc | "Set({})" | Z-Way function to call for set request |
| placeholder | "{}" | Placeholder to replace with value for set request |
| headers | {} | Extra headers to send with requests |
| interval | 10000 | Interval between get requests (timer resets on outgoing set) |
| timeout | 1000 | Timeout for Z-Way API |
