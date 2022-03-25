This guide will provide a walkthrough on the steps required to start running the IoT Traffic Lights application in a home environment.

## Prerequisites
The following items are required before getting started:
* Philip's Hue Lightbulb
  * NOTE: Any Philip's Hue bulb, lights, lamps, lighting strip that makes use of the Hue Bridge should work.
* Hue Bridge
  * This will allow for the device to communicate over the local area network.
* Computer
  * This application leverages the IoT Inspector which will require a device to be able to identify IoT devices on the current network.
    * Tools
      * [docker-compose](https://docs.docker.com/compose/install/)
 
**NOTE: At this time, this suite of application has been tested on a Ubuntu 20.04 LTS environment.  This should also work on \*nix OSes, but will need to be tested.**
    
## Setup
This section will assist the user on setting up and configuring their Hue Bridge.  The original setup guide to ensure that your Hue Bridge and devices are up and running can be found here: https://developers.meethue.com/develop/get-started-2/#follow-3-easy-steps

### Step 1: Connect the Hue Bridge with your Philip's Lights
The following video provides an easy-to-follow setup of the Hue Bridge (only 0:00 - 9:00 required): https://www.youtube.com/watch?v=TL-K4Gm0fis

### Step 2: Identify the IP Address of the Bridge Network
This can either be found by
* Using the broker server discover process by accessing the link at: https://discovery.meethue.com/
* Using the Philip's Hue Mobile App: https://user-images.githubusercontent.com/2449346/160029425-2c0b8b0b-bd74-4860-bc24-1ab4b4319e3c.mp4

NOTE: The IP address retrieved will be used for the HUE_DOMAIN environment variable.

### Step 3: Create an Authorized User to allow for communication with Philip's devices

NOTE: The identifier for the newly created authorized user will be used for the HUE_USER environment variable.  The Philip's device that will be used with this application will have an identifier that will be used for the HUE_LIGHT_ID environment variable.

Running through the guide will assist you in creating a new user to be able to interface with Philip's Hue API.  Once you've obtained the user identifier as per the guide, replace the value in `docker-compose.yaml` for **HUE_USER**.  To obtain the **HUE_DOMAIN** value, paste this URL into the browser to obtain the IP address of the Hue Bridge: https://discovery.meethue.com/.  Finally, to obtain the light identifier for the device you would like to use with IoT Traffic Lights, paste this URL into the browser: 

```
https://<HUE_DOMAIN>/api/<HUE_USER>/lights
```
You should be able to find the desired lighting device assigned to an integer value.  This integer value will represent the **HUE_LIGHT_ID**.

Once the **HUE_DOMAIN**, **HUE_USER**, and the **HUE_LIGHT_ID** have been obtained and assigned in `docker-compose.yaml`, you are now ready to run the application.

## Running the application
To run IoT Traffic Lights, simply navigate to the directory where you cloned this project, on a terminal, and run:
```
docker-compose up
```

At this point, IoT Inspector will initiate and start collecting devices on the network.  This list can be viewed at: http://127.0.0.1:46241/get_device_list.  As these devices are discovered, we will be subscribing to them in the background to begin collecting data on it's traffic. Soon, the aggregated data collected will begin to send requests to the Philip's Hue API, changing the brightness and hue based on the traffic data.

TODO:
- add values for hue
- add guide for changing frequency