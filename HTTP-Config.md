## HTTP

**Example:**

```
"http": {
  "active": false,
  "port": 7777,
  "localhttp": false
}
```

#### General

| Attributes | Required | Usage | Default | Options |
|------------|----------|-------|---------|---------|
| active   |          |  Activates HTTP Server for HTTP-based automation. If not set, HTTP support is not started. | false | true/false
| port    |          | The port to listen on for HTTP-based automation. If not set, HTTP support is not started.
| localhttp    |          | Only allow HTTP calls from localhost. Useful if using helper plugins that translate to HTTP. | false | true/false