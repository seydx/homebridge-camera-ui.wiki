## Part 1: Interface

**Example:**

```
"platform": "CameraUI",
"name": "CameraUI",
"port": 8181,
"auth": "form",
"debug": false,
"reset": false,
"language": "auto",
"theme": "auto"
```

#### General

| Attributes | Required | Usage | Default | Options |
|------------|----------|-------|---------|---------|
| platform   |    X     |  Platform Name  | Must be CameraUI
| name       |          |  Name for the plugin | CameraUI
| port       |    X     |  Port for the User Interface Server | 8181 
| auth       |    X     |  Authentication | form | form/none
| debug      |          |  Additional logging | false | true/false
| reset      |          |  Resetting master credentials | false | true/false 
| language   |          |  Language of the User Interface | auto | auto/de/en
| theme      |          |  Theme for the UI | auto | 