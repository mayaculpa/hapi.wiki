# Overview
The communication of sensor data or control commands relies on the MQTT protocol.
This protocol has two important modes called publishing and subscribing.  
A HAPI device can publish its sensor data and subscribe to controls for action.  
A HAPI device could also subscribe to sensor data for processing and generate controls based on schedules or on data values.  
  
A HAPImodule can both publish and subscribe to data as well as publish and subscribe to controls.  
A HAPInode can only publish data and subscribe to controls.  

# device naming
## HAPImodule
Each module has a unique ID derived from its type (a module) and its unique mac address that is hardcoded into the device at the time of manufacture.  
HAPImodules have a name similar to HN1xxxxxx, where HN1 identifies that this is a module (Raspberry Pi Zero) and xxxxxx is the low three bytes of the mac address of its WiFi module. (The high three bytes identify the manufacturer of the WiFi integrated circuit).  
## HAPInode
Each node has a unique ID derived from its type (a node and its arduino type) and its unique mac address that is hardcoded into the device at the time of manufacture.
HAPInodes have a name similar to HN1xxxxxx, where HN1 identifies that this is a module (Raspberry Pi Zero) and xxxxxx is the low three bytes of the mac address of its WiFi module. (The high three bytes identify the manufacturer of the WiFi integrated circuit). 
