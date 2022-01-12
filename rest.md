## REST addon

### Setup

| ID | Default | Description |
|----|---------|-------------|
| get | "" | Perform regular get requests |
| getMethod | "GET" | HTTP Method to use for get |
| set | "" | Send value to API |
| setMethod | "GET" | HTTP Method to use for set |
| body | "{}" | Body to send for set request |
| placeholder | "{}" | Placeholder to replace with value for set request |
| headers | {} | Extra headers to send with requests |
| interval | 6000 | Interval between get requests (timer resets on outgoing set) |
| timeout | 2000 | Timeout for HTTP requests |
| encoding | "utf-8" | Encoding of the request and response body |
| verbose | false | Enable extra logging output |

### Register Setup

You can set any setting in the addon setup or the variable setup
