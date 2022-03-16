This guide will provide a walkthrough on the steps required to start running the IoT Traffic Sound application in a home environment.

## Prerequisites
The following items are required before getting started:
* Computer
  * This application leverages the IoT Inspector which will require a device to be able to identify IoT devices on the current network.

**NOTE: At this time, this suite of application has been tested on a Ubuntu 20.04 LTS environment.  This should also work on \*nix OSes, but will need to be tested.**
    
## Setup
There are a few environment variables that can be used to configure the message that would be outputted to an audio device/peripheral.  At this time, these should be configured in the `audio` block `iot-traffic-sound/server/config/environment/index.js`:
```
ENABLE_AUDIO: true
WARNING_TRAFFIC_TTS: "A flow of potentially concerning traffic has been identified from a device on the network."
TRACKING_TRAFFIC_TTS: "A flow of tracking traffic has been identified from a device on the network."
```

## Running the application
To run IoT Traffic Sound standalone, simply navigate to the directory where you cloned this project, on a terminal, and run:
```
npm start
```