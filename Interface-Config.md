## Interface

**Example:**

```
{
  "platform": "CameraUI",
  "name": "CameraUI",
  "port": 8181,
  "debug": false,
  "language": "auto",
  "theme": "auto"
  "atHomeSwitch: true
  ...
}
```

#### General

| Attributes | Required | Usage | Default | Options |
|------------|----------|-------|---------|---------|
| platform   |    X     |  Platform Name  | Must be CameraUI
| name       |          |  Name for the plugin | CameraUI
| port       |    X     |  Port for the User Interface Server | 8181 
| debug      |          |  Additional logging | false | true/false
| language   |          |  Language of the User Interface | auto | auto/de/en/nl
| theme      |          |  Theme for the UI | auto | auto, light-pink, light-blue, light-yellow, light-green, light-gray, dark-pink, dark-blue, dark-yellow, dark-green, dark-gray
| atHomeSwitch      |          |  Exposes a 'at home' switch to HomeKit to enable/disable at home for the interface settings within HomeKit. | false | true/false