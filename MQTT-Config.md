## MQTT

**Example:**

```
"mqtt": {
  "active": false,
  "host": "192.168.178.123",
  "port": 1883,
  "topic": "homebridge/motion",
  "on_message": "ON"
}
```

#### General

| Attributes | Required | Usage | Default | Options |
|------------|----------|-------|---------|---------|
| active   |          |  Activates MQTT Broker for MQTT-based automation. If not set, MQTT support is not started. | false | true/false
| host    |          | Defines the hostname or IP of the MQTT broker to connect to for MQTT-based automation. If not set, MQTT support is not started.
| port    |          | MQTT Port | 1883
| username    |          | MQTT Username
| password    |          | MQTT Password
| topic    |          | The base MQTT topic to subscribe to. | homebridge/motion
| on_message    |          | MQTT On message to trigger ON state