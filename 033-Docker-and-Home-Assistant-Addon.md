Open3e can also be used within a docker image and as Home Assistant Add-On (when the CAN Adapter is plugged into the device which is running Home Assistant.

# Using the Open3e docker image

Based on my learning's from the Home Assistant Add-On the docker image was optimized. It is now a multi-stage image to minimize the image size as well it starts with a script. The script checks if a devices.json exists in the data folder and starts open3e based the args file (same handling for the args file as above, but it needs to be created before the first run). 
If the devices.json doesn't exists it runs automatically open3e depict system. 

If you used the previous docker image in the below proposed docker compose you can easily migrate, just by pulling the newest tag: fleckem/open3e:v0.7.12.

You need to prepare an args file, place it into a ./data/ folder and you are all set. The container decides whether to run depict system or not based on the information given. If you want to rerun depict system for any reason, just rename (or remove) the devices.json and it will run it again.

Here is the sample docker compose file:

```
services:

  open3e:
    container_name: open3e
    image: "fleckem/open3e:v0.7.12"
    network_mode: "host"
    volumes:
      - "./data/:/open3e/"
    restart: always
    logging:
      driver: "json-file"
      options:
       max-file: "2"
       max-size: "10m"
```

**Bus guard (from open3e 0.8.0):** open3e processes share a hold of the bus guard via a status file in `/tmp`. Containers do not share `/tmp`. If open3e runs in more than one container on the same CAN interface (e.g. `fleckem/open3e` and `fleckem/open3e-depict`), set the environment variable `OPEN3E_BUSGUARD_DIR` in all of them to a mounted folder, e.g. `/open3e`:

```
    environment:
      - OPEN3E_BUSGUARD_DIR=/open3e
      - TZ=Europe/Berlin
```

If you change the hold with `--guard-hold`, use the same value in all containers: the status file holds the time of the last critical frame, each process applies its own hold. `TZ` is optional: without it, messages of the guard show times in UTC.

Before running the container images you should follow the best practices to persistently map the CAN adapter: [USB udev](https://github.com/open3e/open3e/blob/master/bestPractices/USB%20Adapter%20and%20udev.md)

Currently I am building these images myself and pushing them to my personal [Docker Hub](https://hub.docker.com/u/fleckem). I try to update as soon as a new merge to master happens, but cannot 



# Home Assistant Add-On

Use at your own risk. Please share Feedback to the Addon in the following thread: [Open3E Discussion](https://github.com/open3e/open3e/discussions/216)

This Add-on connects to a USB Can adapter which is plugged into the Home Assistant device. It runs the Open3e inside and can connect to Mqtt application to read and potentially write to Viessmann E3 platform devices (Heat Pump, Venting System, Solar Inverter etc.)

It requires the Mosquitto MQTT broker to be installed in Home Assistant. It will use the Home Assistant build in capability to publish and subscribe to the MQTT Broker the data comming from the CAN adapter.

On the configuration only the Topics need to be adjusted if others than the default ones are going to be used:

![grafik](https://github.com/user-attachments/assets/9a159438-a1d6-4e2e-a668-3ae7a4a6df9b)



### Configuration Options:

* can: -> should be can0 if not found check network interfaces on your Home Assistant and adjust accordingly
* Listen_Topic: -> the topic where the Add-On is listening to commands 
* Server_Topic: -> the topic where open3e is publishing on 
* MQTT_FormatString: -> Leave the default option or check the documentation at [Open3e](https://github.com/open3e/open3e) for valid options 
* MQTT_ClientID: -> ClientID how the Add-On shows up in the MQTT Broker


Startup of the Add-On, where initially the command open3e_depictsystem runs:


![grafik](https://github.com/user-attachments/assets/d8622870-4aec-4cbd-814e-d9179b4756a6)


Using the Add-On for Demo purposes with the MQTT-Explorer and sending a command to the Listen_Topic Endpoint and seeing the reply on the open3e Topic:

![grafik](https://github.com/user-attachments/assets/8e58748a-d475-4892-92b2-ef9f94d088c7)



Please note that Add-ons only work on HAOS and Supervised installations see: https://www.home-assistant.io/installation/


# Legacy Docker image (left for reference) Not maintained anymore!

The first docker images are split into a container image for the command open3e_depictSystem and open3e. To keep the images as minimal as possible they are based on the official Python Alpine images. (You find this documentation also in the sub-folder docker in this repo)

Before running the container images you should follow the best practices to persistently map the CAN adapter: [USB udev](https://github.com/open3e/open3e/blob/master/bestPractices/USB%20Adapter%20and%20udev.md)

For initially creating the devices.json and the Open3Edatapoints you run the open3depict image:

sudo docker run -d --name open3edepict --network host -e CLI_ARGS="-c can0" -v ./data:/open3e fleckem/open3e-depict

* Network Host is needed, so the container can interact with the CAN-Interface
* CLI_ARGS is used to handover the open3e_depictSystem CLI_ARGS (e.g. naming of the CAN-Interface)
* mapping a local volume on the host (e.g. ./data) to have the devices.json and the Open3Edatapoints persistently stored
* the image name need to be adjusted if it is your own build

After the container has run you need to remove the exited container with sudo docker rm CONTAINER__ID

When open3e_depictSystem is finished you need to create an args file within ./data on your host machine. It is important that the file is named "args" without any file extension. You can refer to the args file in the main repository as reference https://github.com/open3e/open3e/blob/master/args

When the args file is complete simply start the container and you are able to interact with it through MQTT which is configured in the args file.

Example of a simple docker compose file for running open3e in Docker:

``` 
services:

  open3e:
    container_name: open3e
    image: "fleckem/open3e:v0.5.7"
    network_mode: "host"
    volumes:
      - "./data/:/open3e/"
    restart: always
    logging:
      driver: "json-file"
      options:
       max-file: "2"
       max-size: "10m"
```


