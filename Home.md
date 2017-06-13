# Welcome

This wiki page describes my modest work on Home Assistant. I'm trying to explain what I've done in my repository.

Home Assistant is a great piece of home automation software. It's easy to get working and tweak, and it supports a lot of devices.

## Adding better support for PT-2262 sensors

I've recently started to get into home automation and I've bought a few devices (motion sensors, door opening sensors) on chinese marketplaces. Those devices works quite well and are really cheap. I find them perfect for fiddling with H.A.

Most of those devices are equipped with a PT-2262 sensor, a radio-wave transmitter that is supported by the RFXCom transceiver, under the "Lighting4" protocol.

Home-Assistant has support for RFXCom with the "rfxtrx" platform. I've started playing around with it and I've found that it was lacking some features:
 
* The rfxtrx devices are switches, rollershutters, and sensors. Rfxtrx "sensors" are used for measuring temperature, humidity and so on. Not suitable for motion or door sensors. 
* Apart from switches, there is no convenient way to represent a PT-2262-based device.

Another problem surfaced: from what I've seen in the code, the "Lighting4" protocol is not supported the way it should be: a PT-2262 data packet contains 12 bits, combining two things:
* The device identifier ("address bits")
* Optionally, some data ("data bits").

[The PT- 2262 technical specification](http://www.princeton.com.tw/Portals/0/Product/PT2262_5.pdf) says that the length of address and data bits are variable. Devices may for example have the following combination:
* 12 address bits, 0 bit.
* 6 address bits, 6 data bits.
* 8 address bits, 4 data bits.

One problem inherent to that chip is that there is no way to "guess" which configuration a PT-2262 chip is using, unless having a look at the packets sent by the sensor upon its activation. 

Data bits are also set by each sensor manufacturer, some devices even allow the end-user to change their values using jumpers on the PCB. So there is *absolutely no way to know in advance* what data bits values mean.

Getting the number of data bits for a device can be done under the RFXmngr utility, by triggering the sensor and having a look at the binary words logged in the console window.

In Home-Assistant, when the rfxtrx component receives a Lighting4 packet, it does not separate address and data bits. A device id is made of the whole set of address and data bits. Consequently, one Lighting4 device is identified by several device ids!

## The rfxtrx binary sensor component
After browsing the H.A. source code, I've seen that a component class would better suit my needs than the ones available at the moment: binary sensors.

Binary sensors have only two states: "on" and "off". Just like most motion sensors ("on" = movement, "off" = no movement), and door sensors ("on" = "open", "off" = "closed").

In order to address my problems, I've decided to write a binary sensor component using the rfxtrx platform.

### About the implementation
Of course, at the moment, rfxtrx binary sensors work only with Lighting4 protocol devices. The code should be quite easily refactored for other rfxtrx-supported protocols and devices. I've also considered creating a specialized "pt2262" binary sensor platform, but I think it would be difficult to maintain such a specific component. I consider my code to be a "usable work in progress".

### Configuring the devices

#### Automatic add does not work

After knowing all the technical details from above, you can understand why adding those devices automatically in HASS is not really useful except for getting the right values for device ids and commands. Adding a PT-2262 based device must be done by hand eventually.

#### New configuration parameters

Some specific configuration parameters are needed in order to manage our PT-2262 devices:

* we need a way to separate address and data bits
* we need to know how to map the "on" and "off" states to data bit values.

Therefore, I've added 3 configuration attributes: "data_bits", "cmd_on", "cmd_off".

#### The "data_bits" attribute
This attribute is an integer value, telling how many bits in a Lighting4 packet should be considered as "data bits". The default value is "0", meaning that the device id only identifies the sensor. Set to 4 or 6, depending on your PT-2262 sensor. When setting a value to "4" or "6", the rfxtrx binary sensor component uses bitmasks to separate the device id from the command. For Lighting4 packet received, the platform will first look for a device with fully matching device id. If none found, it will look for a device id that matches the masked Ligthing4 packed value.

#### The "cmd_on" and "cmd_off" attributes
Once the "real" device id has been isolated in the Lighting4 packet, we have to get the data bits values and map them to the sensor statuses ("on" and "off"). The "cmd_on" and "cmd_off" attributes exist just for that:

* "cmd_on" contains the data bits value encountered when the sensors sends a "on" event
* "cmd_off" contains the data bits value encountered when the sensors sends a "off" event

#### The "off_delay" attribute
Many motion sensors (and some other devices) only sends "on" events. They stay "on" for a few seconds or minutes before they go back to a sleeping state. 

During that period of time, they will not send any other "on" event even if they detect motion (for saving batteries). Most of them will also not even send a "going back to sleeping state" event. 

For that kind of sensor, the "off_delay" attribute defines a delay after which the sensor component (in H.A.) will automatically go back to the "off" state.

#### Example
Let's see an example configuration. 

    platform: rfxtrx
    devices:
        0913000022670e013b70:
          name: window_room1
          sensor_class: opening
          data_bits: 4
          cmd_on: 0x0e
          cmd_off: 0x07
        09130000b209c6013b80:
          name: motion_room1
          sensor_class: motion
          off_delay: 5

The first device "window_room1" is a window sensor, using 4 data bits. Its "actual" device id is "226700". Using the "cmd_on" and "cmd_off" values, HASS is able to recognize the device and the command when a Lighting4 packet is received, and react properly.

Combining the actual device id with the "cmd_on" and "cmd_off" values, one can guess that HASS will have the "window_room1" sensor react when the following "device_id" values are transmitted:

  * "22670e": device id "226700" is switched "on"
  * "226707": device id "226700" is switched "off"

The second device "motion_room1" is a motion sensor, with no data bit in its id. It sends only "on" events, and goes back to sleep after 5 seconds. In that case there is no need for "data_bits", "cmd_on" and "cmd_off".