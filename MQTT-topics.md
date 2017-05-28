# Overview
In the HAPI system devices are either modules or nodes. Both types of devices can have sensors and controls attached to them. Modules are based on Raspberry Pis, while nodes are based on arduinos.  
The philosophy is that any module can be the master module and assume the role of local broker. Nodes never do this.  
The communication of sensor data or control commands relies on the MQTT protocol.
This protocol has two important modes called publishing and subscribing.  
A HAPI device can publish its sensor data and subscribe to controls for action.  
A HAPI device could also subscribe to sensor data for processing and generate controls based on schedules or on data values.  
  
A HAPImodule can both publish and subscribe to data as well as publish and subscribe to controls.  
A HAPImodule can also assume the role of the MQTT broker.
A HAPInode can only publish data and subscribe to controls.  

# device naming
Each device has a unique ID derived from its type and its unique mac address that is hardcoded into the device at the time of manufacture. This ID and the ID of the Asset attached to the device uniquely identifies the topic that sensor data is published to or that control information is received from.   
## HAPImodule
HAPImodules have a name of the form HN1xxxxxx, where HN1 identifies that this is a module (Raspberry Pi Zero) and xxxxxx is the low three bytes of the mac address of its WiFi module. (The high three bytes identify the manufacturer of the WiFi integrated circuit).  
In python, the mac value is found using:  
`from uuid import getnode as get_mac`  
`mac = get_mac()`  
## HAPInode
Each node has a unique ID derived from its type (a node and its arduino type) and its unique mac address that is hardcoded into the device at the time of manufacture.
HAPInodes have a name of the form HNnxxxxxx, where HNn identifies that this is a node (ESP32(5), ESP8266(4), or mega2560(3)) and xxxxxx is the low three bytes of the mac address of its WiFi module. (The high three bytes identify the manufacturer of the WiFi integrated circuit).   
In arduino with a WiFi module, the mac value is found using:  
`mac = WiFi(mac); `  
## Sample MQTT topics
Each topic consists of the root of the topic, e.g. STATUS, ASSET, CONFIG.
The next part is the activity associated with the topic, e.g. QUERY, RESPONSE, SET, CLEAR
### Status Query
Query the status of ALL devices  
STATUS/QUERY/  
### Status Response
STATUS/RESPONSE/HN1123456  
Message contains JSON encoded fields identifying the device, name, and assets.  
Msg: {"device": "HN1123456", "name": "TomatoBay1", "Asset": "[hum,tmp,wtm,lux]"}
### Asset Query
Query the value of the hum (humidity) asset of all devices with humidity assets  
ASSET/QUERY/+/hum  
### Asset Response
ASSET/RESPONSE/HN1123456/hum  
Message contains JSON encoded fields identifying the device, time, asset value, and units.  
Msg: {"device": "HN1123456", "time": 123456, "hum": 67, "units": "%"}
 
