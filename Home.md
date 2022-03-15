Welcome to the IoT Traffic System - a suite of applications that will demonstrate whether the current network has potential data privacy risks using modalities to notify the user.

## Components

### IoT Inspector
This application was forked from https://github.com/nyu-mlab/iot-inspector-local, created by Danny Y. Huang.  A few tweaks on this fork have been made for debugging purposes, and ensuring it's ability to run within a docker container.

### IoT Traffic Lights
This application makes use of the IoT Inspector API to be able to capture the amount of data inbound/outbound for different interfaces/IoT devices.  The data is aggregated using a NoSql data store, MongoDB, where the values will be normalized to match the range of values accepted by the Philip's Hue Lights API.  The values are then used to set the light bulb's brightness and color settings depending on the type of traffic.

To use the IoT Traffic Lights in action, [please follow the guide here](https://github.com/tashrafy/iot-traffic-system/wiki/IoT-Traffic-Lights).

### IoT Traffic Sound
This application follows the similar method of capturing and aggregating data from IoT Inspector.  The values are then used to play audio depending on the type of traffic.  The audio will output from the sound card any desired peripheral e.g. Bluetooth devices.  This audio can be configured as it uses Google's TTS (Text-to-Speech) service.

### Hue Emulator
This JAVA based application helps setup an emulator to use the Hue API for IoT Traffic Lights for debugging/testing purposes, without requiring a real Philip's Lightbulb.