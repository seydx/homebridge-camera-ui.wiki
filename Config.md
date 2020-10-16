# Example config.json

Below you can see a full config.json with two cameras.

```
{
    "bridge": {
        "name": "Homebridge",
        "username": "0E:15:CC:8A:E9:1E",
        "port": 51609,
        "pin": "983-44-986"
    },
    "plugins": [
        "homebridge-camera-ui"
    ],
    "accessories": [],
    "platforms": [
        {
            "name": "CameraUI",
            "port": 8181,
            "auth": "form",
            "debug": true,
            "reset": false,
            "language": "auto",
            "mqtt": {
                "active": true,
                "host": "192.168.178.123",
                "port": 1883,
                "topic": "homebridge/motion",
                "on_message": "ON"
            },
            "http": {
                "active": false,
                "port": 7777,
                "localhttp": false
            },
            "ssl": {
                "active": false,
                "key": "/path/to/key/server.key",
                "cert": "/path/to/cert/server.crt"
            },
            "options": {
                "videoProcessor": "ffmpeg",
                "interfaceName": "eth0",
                "ffmpegExecPath": "/usr/bin/ffmpeg"
            },
            "cameras": [
                {
                    "name": "DLink One",
                    "manufacturer": "DLink",
                    "model": "DLink 123",
                    "serialNumber": "12345",
                    "firmwareRevision": "1.0",
                    "motion": true,
                    "switches": true,
                    "motionTimeout": 0,
                    "videoConfig": {
                        "source": "-i rtsp://192.168.178.1/onvif1",
                        "stillImageSource": "-i rtsp://192.168.178.1/onvif1",
                        "maxStreams": 2,
                        "maxWidth": 1280,
                        "maxHeight": 720,
                        "maxFPS": 30,
                        "socketPort": 8100
                    }
                },
                {
                    "name": "Xiaomi Home",
                    "manufacturer": "Xiaomi",
                    "model": "Xiaomi 123",
                    "serialNumber": "123456",
                    "firmwareRevision": "1.0",
                    "motion": false,
                    "videoConfig": {
                        "source": "-i rtsp://192.168.178.11/ch0_0.h264",
                        "stillImageSource": "-i rtsp://192.168.178.11/ch0_0.h264",
                        "maxStreams": 2,
                        "maxWidth": 1920,
                        "maxHeight": 1080,
                        "maxFPS": 25,
                        "maxBitrate": 1000,
                        "socketPort": 8300
                    }
                }
            ],
            "platform": "CameraUI"
        }
    ]
}
```


## Part 1: User Interface

For the User interface, only few things are required to run correctly.

**Example:**

```
{
  "platform": "CameraUI",
  "name": "CameraUI",
  "port": 8181,
  "auth": "form",
  "debug": true,
  "reset": false,
  "language": "auto"
}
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


